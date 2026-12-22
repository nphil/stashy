# CLAUDE.md — Stashy

Lean entry point, kept short on purpose (it loads into every session). The deep reference is
**`docs/ENGINEERING_NOTES.md` — read the relevant section there BEFORE touching a subsystem.**
Update both as you work; the next model inherits them.

## What Stashy is
Native **iOS 27 SwiftUI** app (Liquid Glass) — a client for a self-hosted **Stash** media server
(`stashapp/stash`). Sideloaded via **Feather/AltStore** (unsigned IPA) onto an iPhone 17 Pro.
Priorities in order: **fast playback/scrubbing → direct-play first → on-device FFmpeg fallback →
minimal server load → privacy.** The owner (nphil) is on Windows: **no local Mac — CI is the only
compiler.** Repo `nphil/stashy` is the ONLY repo you may read/write. App code: `ios/Stashy/`;
`android/` is empty (later).

## Build loop — internalize this first
- CI: `.github/workflows/ios-build.yml` (`xcode-27` runner, iOS 27 SDK), every push to **any branch**;
  only `main` publishes a release. **`.md`-only AND `stash-plugin/**`-only pushes do NOT trigger a build**
  (`paths-ignore`) — those commits are free. No test target exists: CI = compile + package (~2–3 min).
- **The Build step fails FAST on compile errors**: it greps the raw xcodebuild output for
  `file:line:col: error:`, prints them + GitHub annotations, then `exit 1`. A red Build step with
  annotated errors = compile failure. On failure NO release publishes, so the installed IPA keeps
  working (broken push = low blast radius). Recurring failure class = **Swift 6 strict-concurrency** —
  self-review every diff before pushing (§2).
- **A red run ≠ a compile error — check WHICH step died.** "Resolve Swift packages" times out fetching
  the six FFmpeg xcframework zips (retries 3× since v1.0.367); that's infra, re-run, don't "fix" code
  that never reached the compiler. §1.
- On success CI pushes a version-bump `[skip ci]` commit + a tagged Release with the IPA, so
  `origin/main` moves without you: **always `git fetch origin main && git rebase origin/main` before
  `git push`.**
- **After every push, verify a NEW release with a CHANGED IPA byte size** (`get_latest_release`).
- XcodeGen-generated from `ios/project.yml` (globs `Stashy/` — new `.swift` auto-included; never touch
  a `.pbxproj`). iOS 27 minimum (owner, 2026-11-24), Swift 6, `SWIFT_STRICT_CONCURRENCY: complete`.
- **Never hand-edit versions or `apps.json`** — CI owns them.
- You cannot run the app. Reason hard about compile correctness (especially concurrency) before
  pushing; the owner tests each build on device.

## Standing rules (owner — do not violate)
- **Releases come only from `main`.** A small, confident change goes straight to `main`. Anything that
  may need more than one try (new Apple API, toolchain/engine bump, concurrency-heavy diff) goes to a
  branch first: push, read the branch check (compile-only, never releases), fix there, then fast-forward
  `main` once it's green — one release, no red `main` runs. No PRs unless asked. Procedure: §1.
- Every commit ends with two trailers: `Co-Authored-By: <current Claude marketing name>
  <noreply@anthropic.com>`, plus `Claude-Session: <session URL>` when known. Committer email must be
  `noreply@anthropic.com` (a stop hook enforces it; `git commit --amend --no-edit --reset-author`).
- **NEVER put a raw API model identifier** (the lowercase-hyphenated ID) in any artifact — commits,
  code, comments, docs. Chat replies only. The marketing name in the trailer is the one exception.
- GitHub scope = `nphil/stashy` only. No PRs unless asked. Don't `sleep` on CI — poll
  `get_workflow_run` / use scheduled wakeups.
- **Small single-purpose commits** — the one big multi-feature blob shipped the -3000 regression.
- **Telemetry (`Services/RemoteLog.swift` → ntfy) is a KEPT feature — do NOT remove** (owner decision
  2026-07-16). Opt-in: off by default, server URL + topic configurable in Settings → Diagnostics.
- **The foreground download path and basic playback are load-bearing** — the owner daily-drives this
  app. Don't refactor them casually.
- **NEVER delete a scene from Stash while keeping its disk file.** The delete dialog offers only
  "Delete Download from Phone" (local copy, scene stays) and "Delete from Stash & Disk" (v1.0.300).
- The owner is exacting about UI feel: native animation physics/inertia, glass that still looks
  native, Apple-Photos gesture parity, precise sizing. Ship polished, expect iteration.
- **No scrollbars anywhere** (indicators globally off in `StashyApp.init()` + `.scrollIndicators(.hidden)`
  in `ContentView`). Add `.scrollIndicators(.hidden)` on any new `ScrollView`/`List`.

## Landmines (one-liners — full stories in ENGINEERING_NOTES)
- **The -3000 download saga is CLOSED — do NOT reinvestigate, and NEVER bump the background-session
  suffix again (v1.0.332).** iOS's background hand-over is simply unavailable to this app on this
  device; everything runs in-process. Evidence + decision table §3.
- **Download durability invariants (every one was a shipped bug):** a byte on disk is never dropped by
  a recoverable error; parts live in **Application Support**, NEVER `Caches`; progress derives ONLY from
  part-file size; a resume blob is banked from the FAILED task's `userInfo` and never wiped; a cold
  relaunch restores items `.paused` (every continue-branch must adopt them); the space preflight sizes
  on `totalBytes − partSize`. §3.
- **Background runtime is SOLVED** (`DownloadKeepAlive`, v1.0.339; device-proven 290 s / 725 MB): a
  `beginBackgroundTask` window is ~26 s and can't be extended but CAN be replaced forever *if* the app
  holds an active `AVAudioSession` + `audio` background mode — end the assertion BEFORE re-taking (the
  window is per-**app**). Anything else holding a `beginBackgroundTask` pins it and you die at 26 s.
  Portable recipe §3.
- **These grant no unattended runtime:** `BGProcessingTask` (idle-only catch-up, never seen firing),
  `BGContinuedProcessingTask` (never fired here — REMOVED v1.0.340), Live Activities (display only). Push
  registration is `didFinishLaunchingWithOptions` ONCE — a second call KILLS the app. §3.
- **Free space: `volumeAvailableCapacity`, NEVER `…ForImportantUsage`** (the latter counts purgeable
  caches — read 40 GB on a 4.1 GB-free phone). §3.
- **Multi-threaded downloading is GONE (v1.0.313) — do not reintroduce:** one connection sustains
  ~85–100 MB/s on the LAN; parallelism only pays on high-RTT/lossy links. §3.
- **`Double.isFinite` does NOT guard `Int(_:)` — `greatestFiniteMagnitude` IS finite** (only `.infinity`
  /`.nan` fail). `backgroundTimeRemaining` returns it; clamp by MAGNITUDE before any Double→Int or you
  trap (crashed on background, v1.0.332→333). §2.
- **Poll loops behind visible UI must NEVER self-terminate** (broke v1.0.296 jobs panel, again v1.0.345
  slow-mo): abandon only on loss of INTENT, and gate the poll on the FULL set of conditions the action
  itself checks. Stash's `jobQueue` returns `null` (not `[]`) for an empty queue — decode optionally. §6.
- **A stuck remux is restarted, never waited out** (v1.0.375): the player reports waiting to the engine
  (`setPlayerWaiting`), and the stall watch restarts a run that neither fetches nor grows for 1 s. No
  fixed timers; "Waiting for the network" only for genuine network waits. Don't add a timeout. §5.
- **Fetch URL→server (plugin ≥0.5.0):** DRM streams (SAMPLE-AES/FairPlay/Widevine) CANNOT be downloaded
  — not a bug, don't build a bypass; clear HLS/MP4 works. Resolver replays Origin + a cookie jar
  (`--cookies`). Submit sheet = one field + one button whose verb comes from `LinkProbe` (HEADERS decide
  file vs page, never the extension; never reads a body) — no instruction text, keep it that way. Plugin
  zip + `index.yml` sha256 MUST be rebuilt together; `stash-plugin/**` pushes don't trigger CI. §8.
- **Stash sends NO defaults to `metadataScan`/`metadataGenerate` — an omitted flag is `false`** (the
  Tasks-page ticks are applied by the BROWSER). A bare scan input ingests files and generates nothing,
  and **no later scan can backfill it**: once a file has a scene, `handlerRequiredFilter` skips the
  scan-time generators forever (only Generate, or `rescan`, repairs it). Always send
  `StashTaskDefaultsCache.load(client:)`. §6. Fixed v1.0.369 / plugin 0.5.4.
- **Verify Apple API signatures BEFORE pushing** (CI is the only compiler, ~6–8 min/guess): fetch the
  exact decl from `developer.apple.com/tutorials/data/documentation/<framework>/<symbol>.json`. Failable
  vs non-failable inits differ across sibling APIs. §1.
- **SwiftUI View arg order:** adding a property (esp. a `@Binding`) means call-site labelled args must
  match declaration order — Swift won't reorder, and the error is cryptic. §6.
- **Glass reads flat over flat `Material`/another glass** — it only shows character over vibrant/varied
  content. The floating filter panel is glass; its chips are solid `filterPill`s. §6.
- **`VTFrameProcessor` (AI slow-mo):** `-19730 "not initialized"` really means UNSUPPORTED INPUT — feed
  420v biplanar YUV (not BGRA) and respect the device max dimension. `probeMaxSizeIfNeeded()` measures it
  once/device+OS (1280×720 on iPhone 17 Pro/iOS 26); don't simplify it to a constant. `SlowMoInterpolator`.
- **iOS 26 zoom-transition source-card freeze** (Apple FB21961572): workaround `.zoomReturnScrollGate(depth:)`
  (600 ms `scrollDisabled` after a pop); geometry/config fixes don't work — remove when iOS 27 fixes it. §6.
- **`onGeometryChange` on a per-frame value is a scroll-perf trap** (tracking `.frame(in:.global)` →
  `@State` re-renders every cell at 120 Hz); store it in a reference box if you only need it later. §6.
- **Popovers:** host from a stable ZStack sibling (`FilterPopoverAnchor`), never a conditional/churning
  view. Bit us three times. §6.
- **A `Menu` label's system highlight is a SQUARE unless you declare the shape** — it reads
  `contentShape`, and a `.background(_:in:)` shape is invisible to it (grey slab flashes on dismiss,
  v1.0.370). Any capsule/round menu label needs `menuHighlightShape()` /
  `.contentShape(.contextMenuPreview, <shape>)`; `filterPill` + `capsuleField` already do it. §6.
- Most CI failures were **Swift 6 strict-concurrency** — read the patterns before writing async code. §2.
- **Scene names render through `StashScene.displayTitle`** (title → file basename → "Untitled"), never
  `scene.title ?? "Untitled"`; file-name fallbacks truncate in the MIDDLE (the tail holds the extension). §6.
- `AppDelegate` lives in `Services/OrientationLock.swift`. Ratings are `rating100` 0–100 (UI stars =
  value/20); favorites are booleans. Adding a `DownloadState` case = update the exhaustive switches in
  `DownloadsView`. The video engine (FFmpeg + remux + transcoders) = SPM package
  `nphil/videoengine`, product `VideoEngine`, **`exactVersion` pin** — bumping it is a deliberate
  edit (majors break API); glue in `Services/EngineAdapters.swift`; no AV1 encode. §5.

## Docs map — what to read when
- **`docs/ENGINEERING_NOTES.md`** — deep reference: §1 CI, §2 Swift 6 concurrency, §3 downloads +
  background mechanics, §4 transcode, §5 playback, §6 UI/library patterns, §7 misc gotchas, §8 release
  history + **fetch-URL pipeline** + shipped-feature log, §9 XR glasses. Read before touching a subsystem.
- **`docs/ROADMAP.md`** — master roadmap + owner wishlist.
- **`docs/OUTSTANDING_2026-07-01.md`** — prioritized punch list (snapshot @ v1.0.101; see its header note).
- **`docs/DOWNLOADS_PLAN_2026-07-01.md`** — original downloads design (two claims corrected since).
- **`docs/OPTIMIZATION_PLAN_2026-06-30.md`** — completed perf pass; §5 = reference-only telemetry-removal
  checklist (RemoteLog is KEPT); playback learnings.
- **`docs/PERF_STABILITY_REVIEW_2026-07-01.md`** — 31 perf/stability findings with status (#25 reverted —
  do not re-apply). Check before re-analyzing perf.

## Current state (keep short — current release + work queue only)
- **Enhance picture (engine 3.0.0, opt-in, OFF by default, device-unverified):** gear menu → Enhance (scaler + sharpen + deband on the GPU, SDR only); see §5. Supersedes the reverted AI-upscaling attempt.
- **Latest release: v1.0.382** (plugin **0.5.4**; engine 2.1.0, ranked by-name scene scrape over community scrapers when stash-boxes find nothing (§6), automatic PiP, chapters, server-fetch Live Activity, scrape progress, ntfy delivery status — all untested on device). CI green. The -3000 investigation is closed.
- **CI builds with Xcode 27 / the iOS 27 SDK** (`xcode-27` runner, 2026-11-06); deployment target stays
  26. Glasses register via `UISceneAccessory` on iOS 27 (`GlassesSession.registerAccessory`), the plist
  route still serves iOS 26. **Video engine 3.0.2** (pinned 2026-11-24, iOS 27 only; its opt-in `PictureEnhancer` is adopted as "Enhance picture", above; v1.0.376: `FrameExtractor` scrub previews when Stash has no
  sprite); its HDR/audio/subtitle claims await the engine's device test sheets. §5.
- **Mini player REMOVED, PiP is automatic only** (2026-11-23): no mini bar, no PiP button; the window opens by itself
  when the app backgrounds mid-playback. Player teardown is still DEFERRED off the dismiss (`NowPlaying.retire`; it
  caused the only 120 Hz scroll hitch). Never `model.stop()` straight from `onDisappear`. §5.
- **Server fetches have a Live Activity** (v1.0.376); `ServerFetchStore` polls 3 s while minimised. The owner's
  "missing card" report was server fetches, which never had one — not an iOS 27 regression. §3.
- **RemoteLog**: ntfy.sh's quota is per home IP and is usually exhausted — use `https://ntfy.nateshome.net`
  (anonymous write-only on `stashy`/`stashy-*`; read via HomeLabber `sqlite3 -readonly
  /mnt/nvme/appdata/Ntfy/cache.db`). Settings shows delivery status + Send Test. §7.
- **Scene names fall back to the file name** (v1.0.366): `StashScene.displayTitle` everywhere, middle
  truncation, card capped at 52 chars. §6.
- **Downloads** work end-to-end: app-open ~100 MB/s, byte-exact resume through crashes / relaunch /
  suspension; **background runtime is solved** (`DownloadKeepAlive`, on by default). One-at-a-time queue
  with Start All / Pause Queue. Queue invariants in §3 — read before touching the queue manager.
- **Scan vs Generate fixed** (v1.0.369 + plugin 0.5.4): every scan Stashy queued used to generate
  NOTHING (covers/previews/sprites/phashes) because Stash applies no server-side defaults; the app and
  the plugin now send `configuration.defaults.scan`. New **Generate** chip (jobs panel, library-wide)
  and **Generate Media** (scene •••, one scene) backfill scenes that came in bare — a rescan can't. §6.
- **Converted files re-attach to their Stash scene** (plugin 0.6.0, 2026-11-23; server-side, no app build): FileFlows
  (`revenz/fileflows:stable`, auto-updating on purpose — NOT pinned) converts RecycleBin → `/mnt/user/Stuff`; the
  plugin's `Re-attach Converted Files` task + `Scene.Create` hook merge each result into the lost scene (same name
  key, length ±1 s, one candidate) so history/tags/rating survive. Host User Script `convert-pipeline` (every 5 min;
  source `stash-plugin/host/convert-pipeline.sh`) runs the task, scans (saved scan defaults, those paths only) any new
  `/stuff2` video Stash has no scene for once its size held for a run, and ntfy-alerts `homelabber` on breakage. **No new
  steps in this script without nphil's express permission** (2026-12-22). AV1 videos skip the conversion inside the
  FileFlows flow itself (step "Is it AV1?"), because the Tesla P40 cannot decode AV1. FileFlows' FFmpeg is the "FFmpeg FileFlows Edition" DockerMod + `/app/common` volume (the old `FFmpeg6` mod cannot
  install on the Ubuntu 26.04 base). Outputs are tagged `hvc1` (iPhone direct play). FileFlows' REST API is off and a
  direct DB edit failed (reverted), so change the flow in its web UI. Stash never scans on its own.
- **Jobs panel is a real status readout** (v1.0.370): title (plugin boilerplate trimmed) → bar → `79% ·
  3m 12s · +1 queued` → the live `subTasks` Stash is working on right now → the job's error. Task chips
  are a 2-column grid, not a flow. §6.
- **Fetch URL → server SHIPPED** (v1.0.359–367 + plugin 0.5.0–0.5.3): paste or resolve a link → the
  server (yt-dlp) downloads into the library + scans it; live "On Server" cards (speed/size/ETA,
  pause/resume/cancel/queue). On nphil's server the plugin's "Fetch destination folder" is `/stuff2/stashy-fetch`
  (hard drives); the default folder is on the SSD. In-app immersive WKWebView resolver captures button-gated + streaming links
  (Origin + cookie-jar replay); **DRM streams are out of scope** (§8 fetch entry). The submit sheet is
  one field + one `LinkProbe`-driven button (v1.0.367) — no instruction text, don't add any back.
- **CI can no longer redden for non-code reasons** (v1.0.367–368): package-resolution retries, runs
  queue instead of overlapping, version comes from tags, bump commits build on current `main`. §1.
- **XR glasses (Viture Pro) SHIPPED** (v1.0.348–357): glasses-first browse + playback, transient OSD
  pills, hardware-volume-only. §9 is the deep reference. Joystick / two-finger-mute / hold-2× were
  removed — don't re-add.
- **Metadata scrape/edit** refreshes the detail + lists in place (no pagination reset).
- **Next candidates (see ROADMAP):** Netflix fullscreen player UI (biggest ★ player item); concurrent-
  queue server transcode (needs a Stash-scheduling spike); WYSIWYG layout editor /
  AI zoom-follow / filmstrip timeline. Resumable transcode, Blur Media (Privacy Mode) and RemoteLog
  telemetry are DONE/kept — don't re-plan them.
