# UPDATED PRODUCT DIRECTION — 2026-12-27 (supersedes earlier scope below)

## Definitive goal

Replace the current SimpMusic-derived player with a minimal, standalone Wear OS **local podcast/audio player** for episodes already downloaded by the user's separate Podcast Manager.

The uploaded WearMedia APK is the functional reference and a possible implementation base. Use it to reproduce the relevant player experience or, if technically and legally feasible, use its implementation as a base. The APK is not source code; do not assume its internals are reusable or copy proprietary code/assets. Inspect its behavior and architecture, then choose the cleanest maintainable implementation. If its app architecture cannot be extracted/reused cleanly, implement an original focused player (Media3 is a candidate) rather than carrying the current SimpMusic platform forward.

### Keep — required product scope
- Local audio playback from podcast files already on the watch.
- A reliable playback queue and core transport controls.
- Artwork / thumbnail display for episodes, using embedded metadata and/or sidecar artwork where available.
- Watch-native haptic feedback and gesture interactions for playback control.
- Watch storage visibility and basic local file management.
- Basic local playlist management.
- Playback position persistence and sensible resume behavior for long podcast episodes.
- Modular boundaries that make eventual bundling/integration with Podcast Manager straightforward.

### Explicitly out of scope — do not implement or preserve
- YouTube / YouTube Music integration, API keys, scraper, auth, online metadata and streaming.
- Phone-to-watch file transfer.
- RSS subscription management, podcast discovery, or episode downloading. Podcast Manager owns acquisition and downloads.
- Offline music download/synchronization systems.
- Equalizer and sleep timer.
- Accounts, login, streaming services, online search/discovery, artist/album browsing, lyrics, recommendations, and unrelated SimpMusic features.
- The companion app, unless a concrete dependency is discovered that is essential to local watch playback. Do not retain it merely because it exists in the current repo.

### Product responsibility split
- Podcast Manager: finds/downloads podcasts and organizes the downloaded files.
- Wear OS player: indexes and plays those files on the watch.
- Future combined product: share a clean local library/data contract and reusable playback component; avoid hard-coupling the player to Podcast Manager before bundling is actually implemented.

### APK reference
User-provided archive: `WearMedia+Music+Player+Wear+OS_4.6.228_122800_APKPure.zip`.
Archive contents include `qubin.de.wearmedia.apk` and APK split/configuration files. Treat this as a behavior/feature reference. The user explicitly selected only:
- watch music playback and queue — copy relevant implementation/behavior;
- local music and podcast playback — copy relevant implementation/behavior;
- watch storage and file management — copy relevant implementation/behavior;
- playlist management — copy relevant implementation/behavior.
All other WearMedia functions are explicitly excluded as listed above.

### Revised implementation plan
1. Inspect the uploaded WearMedia APK's manifest, resources, DEX structure, assets, permissions, and relevant playback/storage/UI behavior. Establish whether it is practical to use as a base; record evidence and limitations.
2. Inspect the current WearOSMediaPlayer repo and CI state. Do not continue feature work on the old SimpMusic architecture by default.
3. Make a minimal architecture decision:
   - Prefer reusing a clean, license-compatible WearMedia implementation if its source and license can be obtained and are suitable.
   - Otherwise replace the current app's UI/domain/service stack with a small local-only Media3-based implementation.
4. Define the local library contract: supported audio formats, MediaStore/folder indexing, metadata/artwork resolution, stable file identity, playlist persistence, queue, and playback-position persistence.
5. Implement the watch player shell and core local playback, then artwork, queue, haptics/gestures, storage/file management, and playlists.
6. Remove SimpMusic/YouTube dependencies, services, DI, auth, network permissions, modules and companion build targets once no longer referenced. Do not merely hide their UI or leave unused YouTube runtime dependencies.
7. Add focused unit tests and CI build/lint checks. Verify APK dependency contents to confirm YouTube/scraper/J2V8 are absent.
8. Deliver a watch debug APK and concise install/test instructions; validate on the user's Pixel Watch.

### Working rules
- Commit directly to `main` by default.
- Do not ask the user to re-confirm the above scope.
- Do not add phone transfer, RSS/download management, offline sync, equalizer, sleep timer, or online services as “nice-to-haves”.
- Avoid lengthy progress narration. Continue with the next concrete implementation step and report verified changes, tests, and blockers.
- Do not claim the APK is reusable until source/license/technical feasibility is established.
- Preserve appropriate licenses and attributions for any reused implementation.


## Implementation progress — 2026-12-27

Current source repository HEAD: `ea2b0d1eb75df0c7512ba25d51ab478078a33e72`.

The current repository is now pruned to a clean Wear-only player:
- `settings.gradle.kts` includes only `:wearApp`.
- Removed the old SimpMusic phone app, companion app, core/data/domain/service/media modules, MediaServiceCore submodule, old docs/assets/tests and legacy build/release scripts from the current tree.
- Removed `release-signing.json` from the tracked tree and added it to `.gitignore`. The old Git history is not rewritten; if that file ever contained real credentials, rotate them and decide separately whether history cleanup is required.
- README now documents the focused local player, Podcast Manager folder/sidecar contract, and build/install steps.
- Version catalog reset to 0.1.0 / versionCode 1.
- App ID is `com.superchilpil.podcastplayer`; app label is `Podcasts`.
- Manifest contains only watch/audio-read/media-playback permissions and the new activity + MediaSessionService. No YouTube, network, Data Layer or companion components are declared.
- CI builds only the watch APK; companion packaging and submodule checkout are removed.

New source files:
- `wearApp/src/player/java/com/superchilpil/podcastplayer/MainActivity.kt`: local library UI, playback controls, queue view, playlists, swipe-to-skip with haptic feedback, artwork display, sidecar folder selection and consent-based file deletion.
- `wearApp/src/player/java/com/superchilpil/podcastplayer/PlaybackService.kt`: Media3 ExoPlayer + MediaSessionService; persists queue and current position for resume after process restarts.
- `wearApp/src/player/java/com/superchilpil/podcastplayer/LocalAudioRepository.kt`: MediaStore scan of `Music/Podcasts/`, including playlist subfolders and embedded album artwork; optional SAF access to `.wearosmediaplayer/episodes/` and `.wearosmediaplayer/thumbnails/` to merge Podcast Manager title/channel/playlist metadata and thumbnail art.
- `wearApp/src/player/java/com/superchilpil/podcastplayer/PlaylistStore.kt`: persistent local playlist create/add/remove/delete storage.

CI verification:
- Run #103: https://github.com/superchilpil/WearOSMediaPlayer/actions/runs/52150175144
- Commit: `ea2b0d1eb75df0c7512ba25d51ab478078a33e72`
- Gradle unit-test task: completed successfully; no dedicated new player behavior tests have been added yet.
- Lint: passed.
- Debug APK assembly: passed.
- Watch ZIP packaging and artifact upload: passed.
- Artifact name: `Podcasts-watch-debug` (download from the Actions run page).
- Physical Pixel Watch installation/playback has not yet been tested.

WearMedia APK inspection:
- Package `qubin.de.wearmedia`, version `4.6.228_122800`, split APK bundle.
- APK strings/resources confirm Media3 playback, playlists, local database/queue, podcasts/audiobooks, playback resume, storage overview and file management.
- WearMedia is proprietary software; no license/source permitting code reuse was found. Use it as a functional reference only; do not copy compiled code or proprietary assets.
- Its broader phone transfer, RSS/podcast download, radio, online services, equalizer, sleep timer and other features remain explicitly excluded.

Next implementation steps:
1. Validate the sidecar JSON matching and hidden thumbnail folder access against real Podcast Manager files on the Pixel Watch; metadata field handling is intentionally tolerant because the full manager schema has not yet been validated against a real transferred sample.
2. Refine round-screen UI, rotary input, gesture/haptic mappings and queue management.
3. Add focused tests for metadata matching, playlist persistence, playback-state restoration and library filtering.
4. Inspect final APK permissions/dependencies to confirm no network/YouTube components are packaged.
5. Install the debug artifact on the user's Pixel Watch and validate playback, resume, artwork, gestures, deletion consent and playlist behavior with files synced by Podcast Manager.


---

# WearOSMediaPlayer — Project Handoff

> Historical handoff material follows. Where it conflicts with the updated product direction above, the updated direction is authoritative.

## Project identity
- Source repo: https://github.com/superchilpil/WearOSMediaPlayer
- Continuity repo: https://github.com/superchilpil/Project-Handoffs
- Handoff: `WearOSMediaPlayer/HANDOFF.md`
- Default branch: `main`
- Latest verified source HEAD: `ca5b78395c98270ea311c19050462b27bc808c10` (2026-12-27)
- Project started by replacing the previous WearOSMediaPlayer implementation wholesale with upstream SimpMusic-WearOS.
- Current source base: https://github.com/Rahyan/SimpMusic-WearOS
- Original source commit at migration: `1d4bbfe07635c7f007d19738812455e6e364cc0b`
- Current project is NOT yet a finished offline player. It is an upstream-derived app with an initial local podcast path added; online YouTube Music architecture remains substantially present.

## Goal / product direction
Turn the Wear OS app into a standalone **offline local music and podcast player**. The user wants to load local audio files onto the watch and play them without YouTube Music, online services, accounts, or network dependencies.

Priority:
1. Get local podcast playback working and testable on the user's watch.
2. Build a robust local music/podcast library and playback experience.
3. Remove YouTube Music integration completely, including user-facing online features and backend/runtime dependencies.
4. Preserve useful Media3 playback foundations (queue, transport controls, audio focus, notifications, local metadata) where they are genuinely reusable.
5. Rebuild any desired features on this clean base; do not resurrect old pre-migration implementation.

## Explicit user decisions / constraints
- The old WearOSMediaPlayer implementation was intentionally discarded. Do not restore its old settings screen, player/library, navigation, services, architecture, components, or custom code.
- SimpMusic-WearOS is the clean base. Reimplement future features on this base.
- Remove YouTube Music completely rather than merely hiding it. Hiding is only a fallback if a shared dependency cannot reasonably be removed.
- No online podcast discovery; local audio is the immediate test target.
- User wants a testable local podcast as soon as possible.
- Do not add signing complexity yet. Unsigned release APKs are acceptable until the project is complete.
- GitHub Actions is the expected build/release path; do not make the user's personal PC a required build environment.
- Commit directly to `main` by default unless the user explicitly says otherwise.
- Prefer carrying out clearly scoped next steps automatically, then report what changed, verification performed, and remaining blockers. Avoid repeatedly diagnosing and waiting for permission when the next action is clear.
- Never claim build/test/release success unless verified.
- Keep user-facing release notes concise when significant visible behavior changes.
- Retain GPL-3.0 license and upstream/third-party attributions.

## Migration history
User manually replaced the destination repo contents using GitHub Desktop:
- Kept destination `.git`.
- Removed old project files.
- Copied upstream SimpMusic-WearOS source, excluding upstream `.git` and the MediaServiceCore submodule folder (submodule restored through git).
- Kept `.gitmodules`, LICENSE, `.github`, Gradle configuration, and Android project directories.
- Destination migration commit: `395e7b07e890665bc5bd970806899d75e7b35328` — “Replace WearOSMediaPlayer with SimpMusic-WearOS”.
- GPL-3.0 retained.
- MediaServiceCore is a Git submodule; it contains a nested SharedModules submodule.
- Initial submodule SHAs recorded at migration: MediaServiceCore `80165e8803584b3e81ec9af5c7730a1bf1240cb5`; SharedModules details later changed in checked-out revisions. Do not assume these are current.
- The uploaded source ZIP included `release-signing.json`, which was not part of upstream tracked source. Do not migrate local signing secrets or untracked extras.

## Current implemented changes (source repo)
### Local podcast entry point and scanner
Commits:
- `a3a09d14040cf50716b3b08d629c852550e1dfb4` — Add Podcasts shortcut to Discover
- `8d75433644a5cee293e83dac1ddf667ebefa299c` — Add local-podcast navigation
- `c2e57bfa9f68966ec20dd43a45dd77faea6b24df` — Add audio-storage permissions
- `d5254a48bb550c73b9a74a85ade837d9a53c2a3b` — Add local audio scanner and direct file playback screen
- `a818fac145b2555d2cbc7dd017370a7ca433bfc2` — Keep local podcast playback independent of YouTube metadata and reporting
- `94b8ccf6fb38885be4836c0c769373ba0b6913c9` — Document local podcast playback smoke test in debug package

Implementation paths:
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/LocalPodcastsScreen.kt`
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/DiscoverScreen.kt`
- `core/data/src/main/java/com/maxrave/data/mediaservice/MediaServiceHandlerImpl.kt`
- Relevant Android manifest permission declarations.

Behavior currently intended:
- Scan MediaStore for audio under `Music/Podcasts/`, including subfolders using `RELATIVE_PATH LIKE ?`.
- Android 13+: `READ_MEDIA_AUDIO`; older Android: `READ_EXTERNAL_STORAGE`.
- Display title, artist, duration.
- Selecting an item creates a `GenericMediaItem` with mediaId prefix `local-podcast:<id>` and a MediaStore URI, calls `mediaPlayerHandler.addMediaItem(..., playWhenReady = true)`, and opens Now Playing.
- `MediaServiceHandlerImpl` bypasses SponsorBlock for local podcast items, excludes them from online reporting, and skips YouTube metadata retrieval for local podcast IDs.
- Debug ZIP README documents copying an MP3 into `/sdcard/Music/Podcasts/`, opening Podcasts, granting audio permission, and selecting an episode.

**Important:** This implementation has not yet passed a successful CI build and has not been verified on a physical watch. Treat it as unverified, not working.

## Build, test, package, install
### GitHub Actions
Commits:
- `db3517711fcf3ff77e3a10095c429698fa7db25c` — testing workflow
- `86b5f4961bdbf6efaae087882ecf397481c41133` — release workflow
- `e998dcabadb83d03b1107cc64fcc5e49708db8dd` — package APKs with installer in test workflow
- `ca5b78395c98270ea311c19050462b27bc808c10` — make Gradle wrapper executable in CI

Workflow files:
- `.github/workflows/android.yml` — test/build debug APKs on workflow_dispatch, pushes to main, and PRs to main.
- `.github/workflows/android-release.yml` — release build on workflow_dispatch and `v*` tags.
- Testing workflow uses JDK 21, Android SDK 36, runs watch unit tests and lint, builds watch and companion debug APKs, and packages APKs with `install.bat`.
- Expected debug ZIPs: `WearOSMediaPlayer-watch-debug.zip` and `WearOSMediaPlayer-companion-debug.zip`.
- Release workflow builds unsigned release APK and publishes a GitHub Release. Signing intentionally deferred.
- Workflow page: https://github.com/superchilpil/WearOSMediaPlayer/actions/workflows/android.yml
- Release workflow page: https://github.com/superchilpil/WearOSMediaPlayer/actions/workflows/android-release.yml

### Installer
- Root `install.bat`.
- Reads `%LOCALAPPDATA%\PixelWatchPodcastManager\settings.json` and its `.AdbPath` property.
- Fallbacks:
  - `%LOCALAPPDATA%\PixelWatchPodcastManager\Tools\platform-tools\adb.exe`
  - `C:\Users\Admin\Music\Watch Podcasts\platform-tools-latest-windows\adb.exe`
- Auto-detects exactly one APK beside `install.bat`; errors if none or multiple. Optional explicit APK path and optional device serial supported.
- Starts ADB server, displays connected devices, installs with `adb install -r`.
- It intentionally does not launch the app after install because the package ID may differ between watch and companion/debug builds.

## Current CI failure — unresolved
Latest verified source HEAD is `ca5b78395c98270ea311c19050462b27bc808c10`.
Latest known failed run:
- Run ID: `52140780513`
- URL: https://github.com/superchilpil/WearOSMediaPlayer/actions/runs/52140780513
- Job ID: `161228989171` (“Test and package debug APKs”)
- Fails at “Run watch unit tests”, before Kotlin compilation.
- Error:
  ```
  Could not determine the dependencies of task ':wearApp:testDebugUnitTest'.
  Could not resolve all dependencies for configuration ':wearApp:debugUnitTestRuntimeClasspath'.
  Could not resolve project :j2v8.
  Required by: project :wearApp > project :data > project :kotlinYtmusicScraper
  No matching variant of project :j2v8 was found ... No variants exist.
  ```
- Checkout showed MediaServiceCore submodule at `5826a27a7d9948b09e254306e18fda3652201f10` and nested SharedModules at `7e6fe0c396e7805dded4f8f96e49650957da9fd6`.
- `settings.gradle.kts` includes `:j2v8` at `MediaServiceCore/SharedModules/j2v8`.
- That exact SharedModules tree does not contain a `j2v8` directory.
- `service/kotlinYtmusicScraper/build.gradle.kts` declares `implementation(project(":j2v8"))`.
- `core/data/build.gradle.kts` has `implementation(project(":kotlinYtmusicScraper"))` and `androidTestImplementation(project(":j2v8"))`.
- Thus Gradle reaches the missing project through `:wearApp -> :data -> :kotlinYtmusicScraper -> :j2v8`.
- A separate upstream SharedModules repository `yuliskov/SharedModules` has a legacy `j2v8` Android library module, but it is not present in the checked-out submodule revision. Restoring it may fix this specific resolution issue, but it would preserve a YouTube runtime dependency contrary to the project's direction.
- A previous investigation concluded that simply deleting the scraper dependency is unsafe without a broader refactor:
  - `core/data/src/main/java/com/maxrave/data/repository/StreamRepositoryImpl.kt` imports and uses `com.maxrave.kotlinytmusicscraper.YouTube`, `MediaType`, and `PlayerResponse` for online stream resolution and metadata.
  - `core/data/src/main/java/com/maxrave/data/di/RepositoryModule.kt` registers `StreamRepositoryImpl` in the shared Koin repository module.
  - `core/data/src/main/java/com/maxrave/data/mediaservice/MediaServiceHandlerImpl.kt` calls stream repository and currently only bypasses some YouTube paths for local podcast items.
  - `wearApp/build.gradle.kts` depends on `:data`; `:data` brings in scraper as an implementation dependency.
- Do not just remove `:j2v8` references or exclude the scraper at Gradle level; this is likely to cause compile/runtime failures and will not achieve offline-only architecture.
- No fix has been committed for this CI failure yet.

## Architecture observations / removal scope
- Current app remains substantially online/YouTube-oriented despite the local podcast path.
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/DiscoverScreen.kt` is still mixed online/local and uses HomeRepository, search, account/login, playlist/download surfaces, etc.
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/AccountsScreen.kt`, login/account profile flows, cookie relay, YouTube browse/search/playlist screens remain.
- `core/data/src/main/java/com/maxrave/data/repository/StreamRepositoryImpl.kt` is YouTube stream resolver and directly depends on scraper.
- `core/data/build.gradle.kts` currently has implementation deps for `:kotlinYtmusicScraper`, `:spotify`, `:lyricsService`, `:aiService` and Android test dependency `:j2v8`.
- `settings.gradle.kts` includes online service modules including scraper, YouTube API, Google API, and related modules.
- `service/kotlinYtmusicScraper` is large (~216 files) and includes YouTube Music auth, cookies, token handling, V8, player, search, browse, and parsing code.
- `MediaServiceCore` submodule includes YouTube API implementation and a nested SharedModules submodule.
- Preserve Media3/local playback foundations only where they do not retain network-service dependencies.
- Do not remove a shared module until all source, DI, tests, and runtime consumers are replaced or removed.
- A safe sequence is:
  1. Map all watch-app screens and dependency graph consumers.
  2. Define a local-only domain interface for media source resolution (local content URI / local file URI) or remove online stream resolution from watch path.
  3. Refactor `MediaServiceHandlerImpl` and Koin wiring so local media can play without constructing `StreamRepositoryImpl` or a YouTube client.
  4. Remove watch UI entry points for online search, Discover recommendations, account/login, YouTube playlists, artist/album browse, online podcast discovery, online lyrics/metadata, and download-from-YouTube.
  5. Separate or remove online repository implementations and DI.
  6. Remove scraper, YouTube API, Google API, V8, Spotify, AI and other online modules only after references are gone.
  7. Update `settings.gradle.kts`, module Gradle dependencies, manifests, resources, permissions, and tests.
  8. Run CI unit tests/lint/build; inspect APK contents/dependencies to confirm YouTube integration is gone.
  9. Test on actual watch with a local MP3/podcast file and confirm play/pause/seek/queue/restart behavior.
- Full removal must include both watch app and companion if the companion is still built/distributed; clarify whether companion is retained as a local file transfer tool or removed from scope based on current product design, but do not assume it is required for local playback.

## Next actions
1. Continue from source HEAD `ca5b78395c98270ea311c19050462b27bc808c10`.
2. Inspect current Gradle module graph, `StreamRepository` callers, `MediaServiceHandlerImpl`, Koin module initialization, and watch app navigation.
3. Refactor to a genuinely local playback path with no YouTube scraper construction or runtime dependency.
4. Remove the stale `:j2v8` dependency by removing the obsolete online scraper path, not by restoring the absent module as the long-term solution.
5. Re-run GitHub Actions; debug APK packaging and installer should proceed only after tests/lint/build pass.
6. Provide user with the watch debug ZIP and test instructions once CI succeeds. User's local test should copy an MP3 to `/sdcard/Music/Podcasts/`, install via bundled `install.bat`, grant audio permission, and select the episode.
7. Update this handoff after significant architecture/build milestones.

## Important known files
- `settings.gradle.kts`
- `wearApp/build.gradle.kts`
- `core/data/build.gradle.kts`
- `core/data/src/main/java/com/maxrave/data/repository/StreamRepositoryImpl.kt`
- `core/data/src/main/java/com/maxrave/data/di/RepositoryModule.kt`
- `core/data/src/main/java/com/maxrave/data/mediaservice/MediaServiceHandlerImpl.kt`
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/DiscoverScreen.kt`
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/screens/LocalPodcastsScreen.kt`
- `wearApp/src/main/java/com/maxrave/simpmusic/wear/ui/WearAppRoot.kt`
- `service/kotlinYtmusicScraper/build.gradle.kts`
- `install.bat`
- `.github/workflows/android.yml`
- `.github/workflows/android-release.yml`

## Status summary
- Repo migration: completed.
- GitHub test/release workflows: added.
- ADB installer: added.
- Local podcast UI/scanner/playback path: implemented but unverified.
- CI: failing dependency resolution on missing `:j2v8` project; no fix committed.
- Full YouTube Music removal: not yet implemented.
- Physical watch test: not yet completed.
