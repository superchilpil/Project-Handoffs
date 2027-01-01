# JTG Podcast Manager — Project Handoff

updated=2027-01-01
source_repo=https://github.com/superchilpil/JTG-Podcast-Manager
handoff_repo=https://github.com/superchilpil/Project-Handoffs
source_branch=main
status=active; early Android port; CI/release workflow refactor committed; latest test run not yet verified successful

## Purpose
Native Android phone app intended to replace the user's Windows Pixel Watch Podcast Manager. Phone manages public YouTube playlists, downloads MP3 episodes, maintains local library, and syncs/reconciles files to Wear OS over Wireless ADB. Goal is Windows app feature parity without requiring a Windows PC. Primary watch target Pixel Watch 5; transport should remain Wear OS/device agnostic.

Source: https://github.com/superchilpil/JTG-Podcast-Manager
Windows behavioral reference: https://github.com/superchilpil/Pixel-Watch-Podcast-Manager

User preference: implement directly and commit to main by default unless otherwise specified. GitHub Actions is the primary build/test/release path; user does not want to depend on their PC for executable builds. Never claim build/test/release success without verification.

## Explicit scope and decisions
- Wireless ADB is the selected watch transport, not Bluetooth file transfer.
- Kadb is current implementation for TLS Wireless ADB; GeminiMan is only a workflow/reference inspiration. Do not assume its source or ADB implementation is reusable.
- Support public YouTube videos in public playlists ONLY. Private and unlisted videos/playlists are explicitly OUT OF SCOPE.
- No YouTube login, credentials, browser cookies, or authentication prompts. Anonymous yt-dlp-like retrieval only; inaccessible content is unavailable, no authenticated fallback.
- Multiple playlists, playlist polling, downloads, local library, watch sync, automatic reconciliation/deletions, settings, watch pairing/reconnect, notifications.
- MP3 output, 320 kbps default; selectable bitrates.
- Opt-in polling minimum interval 1 hour; current README says configurable 1–168 hours.
- Android phone should eventually replace Windows program as user's manager.

## Functional requirements

### Playlists/downloads
- Multiple public YouTube playlists; retrieve public videos anonymously.
- Download audio and convert to MP3; default 320 kbps.
- Store stable YouTube video IDs, metadata, playlist membership and local episode state.
- Show playlist videos and allow selection/multi-select for sync/delete; channel prefix where available.
- Avoid re-downloading manually deleted episodes during startup/reconnect.
- If video removed from every tracked playlist after a successful complete fetch, queue/delete local and watch copy. Keep it if still present in another tracked playlist.
- Failed, partial, blocked or incomplete fetch MUST NOT infer removals or cause deletions.

### Watch/sync
- Wireless ADB TLS pairing/connect using Android NSD discovery for _adb-tls-pairing._tcp and _adb-tls-connect._tcp.
- First-time watch-side approval is required; Android cannot silently authorize its own ADB host.
- Pair UI/code field only visible during active pairing.
- Persist ADB host identity and watch service; reconnect without re-entering IP/port/code when possible.
- Durable, idempotent transfers/deletions; verify remote size before marking transfer complete.
- Clear pending deletion only after remote delete verified or remote file confirmed absent.
- Correctly quote paths with spaces, Unicode and shell metacharacters.
- Persist work across process death/disconnection.
- Display watch model, storage and actual connection state.
- User requested watch library as readable file list, not log text; shorten paths to /Watch Podcasts/<filename>.mp3; connect control should say Connected when actually connected.
- Dashboard wording “your phone is the central podcast manager” was explicitly rejected.
- Existing watch files should be discoverable/listable.

## Prior user testing / bugs
- Pairing worked; app could discover/list pre-existing watch files.
- Adding playlist previously failed with:
  Cannot run program "/data/user/0/com.superchilpil.jtgpodcastmanager/files/runtime/arm64-v8a/qjs": error=13, Permission denied
- Current script later changed to produce QuickJS executable under app/src/main/jniLibs/<abi>/libqjs.so. This earlier Android runtime permission issue is NOT proven fixed. Inspect QuickJsRuntimeInstaller.kt and YtDlpService.kt path/extraction/permissions and validate on device.
- Windows app previously had path deletion problems involving spaces/special characters; preserve robust quoting and safe deletion.
- Android port remains early; physical Pixel Watch validation and full parity are outstanding.

## Current architecture (last inspected)
- Kotlin + Jetpack Compose native Android UI.
- Room/SQLite persistence: entities, DAO, database, repository; transactional playlist reconciliation/deletion tracking.
- Chaquopy embedded Python 3.13; yt-dlp and yt-dlp-ejs pinned; bundled QuickJS-ng for YouTube challenge solving; FFmpegKit-compatible dependency for MP3 conversion. No Termux dependency.
- Kadb dependency com.flyfishxu:kadb:2.2.0 for Wireless ADB TLS pairing, shell and file transfer.
- Android NSD service discovery; WorkManager background jobs and notifications.
- Package/namespace: com.superchilpil.jtgpodcastmanager.
- compileSdk 36, targetSdk 36, minSdk 26; versionCode 1, versionName 0.1.0 at last inspection.
- ABI filters arm64-v8a and x86_64; Java/Kotlin target 17.
- CI uses Gradle 8.13, Android SDK 36, Build Tools 36.0.0, NDK 27.2.12479018, CMake 3.22.1.
- Dependencies observed: Compose BOM 2025.04.01, Room 2.7.1, WorkManager 2.10.1, Kadb 2.2.0, FFmpegKit maintained 8.1.9, Chaquopy Python 3.13, yt-dlp 2026.12.12, yt-dlp-ejs 0.9.0.
- Source paths:
  app/src/main/java/com/superchilpil/jtgpodcastmanager/MainActivity.kt
  PodcastApplication.kt
  data/PodcastDao.kt, PodcastDatabase.kt, PodcastEntities.kt, PodcastRepository.kt
  download/QuickJsRuntimeInstaller.kt, YtDlpService.kt
  watch/WatchAdbManager.kt, WatchMdnsDiscovery.kt
  work/PodcastNotifications.kt, PodcastWorkers.kt
  app/src/main/python/downloader.py
  scripts/build-quickjs-android.sh
- Root plugin versions in build.gradle.kts; inspect source before changes.

## Repository / workflow state (2027-01-01)
Current main tree at last inspection:
- .github/workflows/android-test.yml
- .github/workflows/android-release.yml
- app/build.gradle.kts
- scripts/build-quickjs-android.sh
- Kotlin/Python sources above.
Old .github/workflows/android-ci.yml deleted after replacement.

Recent commits newest first:
- 069127de3171d818c2c04a6cb7257bb296bd82d1 — README workflow docs + corrected QuickJS packaging path.
- 662ca836c2c0d04884887961b9f9a5fc35c5aad7 — removed old combined android-ci.yml.
- 7f4e5bfe53f150bc419afa59f49f4c5d395a406d — release workflow signing integration.
- fc575b4302413adec3fac6e030c6cc8d69458a6e — environment-driven Gradle release signing.
- ae68e05287f9107b54caff83d2deb830d4dc0bba — initial Android Release workflow.
- 7eeb838f23eaf9e6ebab161f492abd045607cada — initial Android Testing workflow.
- 1eb3b920120e5546a22b83733dfbc654950672e3 — QuickJS build script fix.

### Three failed builds / root cause
Three prior Android CI failures were runs #114, #115, #116, all failed at Build bundled QuickJS runtime with exit code 126. Logs showed Android-targeted QuickJS was built then script attempted to execute it on Linux x64:
  "$DEST/libqjs.so" --help >/dev/null 2>&1
An Android ELF cannot execute directly on Linux runner. Commit 1eb3b920120e5546a22b83733dfbc654950672e3 removed that host-side execution check. Plausible fix, NOT yet verified successful at last check.

### Android Testing workflow
Path: .github/workflows/android-test.yml
- push main, pull_request main, workflow_dispatch.
- JDK17, Python3.13, Android SDK 36/build tools36/NDK27.2.12479018/CMake3.22.1, Gradle8.13.
- builds QuickJS via bash scripts/build-quickjs-android.sh; runs gradle testDebugUnitTest and gradle assembleDebug.
- uploads reports always when present, artifact name jtg-podcast-manager-test-reports-${{ github.run_number }}.
- uploads debug APK on success, artifact name jtg-podcast-manager-debug-${{ github.run_number }}.
- concurrency group android-test-${{ github.ref }}, cancel-in-progress true.
- Run #6 was newest test run at last check.

### Android Release workflow
Path: .github/workflows/android-release.yml
- push tags v*; manual dispatch requires existing tag input.
- runs tests, assembles release APK, uploads artifact jtg-podcast-manager-release-${{ github.run_number }}, publishes GitHub Release with generated notes.
- Requires repository Actions secrets:
  ANDROID_KEYSTORE_BASE64, ANDROID_KEYSTORE_PASSWORD, ANDROID_KEY_ALIAS, ANDROID_KEY_PASSWORD.
- Decodes keystore to runner temp path, exports signing env vars, runs assembleRelease, then gh release create.
- app/build.gradle.kts contains optional env-driven release signing. Workflow intentionally fails if secrets missing.
- Same persistent keystore must be used for every release or app updates will not install over earlier signed versions.
- No release tag or successful release verified.

### CI status at last check
Newest Android Testing run #6, ID 53146198792, SHA 069127de3171d818c2c04a6cb7257bb296bd82d1, status pending (not yet started/finished).
URL: https://github.com/superchilpil/JTG-Podcast-Manager/actions/runs/53146198792
Earlier test runs #1/#2/#3/#5 were cancelled after rapid commits/concurrency; test run #4 was in progress at SHA 7f4e5bfe53f150bc419afa59f49f4c5d395a406d. Old Android CI runs #117–#121 still appeared queued/in progress after old workflow deletion, likely already-started runs. Recheck Actions before claiming status.

## Build/release
Primary expected build path is GitHub Actions; local commands are optional developer convenience only:
  bash scripts/build-quickjs-android.sh
  gradle testDebugUnitTest assembleDebug

QuickJS script pins QuickJS-ng v0.19.0, clones https://github.com/quickjs-ng/quickjs.git, uses NDK 27.2.12479018, builds qjs_exe for arm64-v8a and x86_64, installs output as app/src/main/jniLibs/<ABI>/libqjs.so. Never execute Android target binary on CI host.
IMPORTANT: verify Android runtime packaging/execution permissions. jniLibs may be extracted with library semantics; earlier runtime reported error 13. Validate actual path and executable permission on phone.

Release:
1. Configure four signing secrets above using stable persistent keystore.
2. Advance versionCode/versionName as appropriate (no automated version bump verified).
3. Push vX.Y.Z tag or manually dispatch against existing tag.
4. Verify tests, signed APK, artifact and published GitHub Release.
5. Preserve same keystore for future releases.

## License / third party
- LICENSE and THIRD_PARTY_NOTICES.md exist.
- README warns Windows reference is GPL-3.0; review obligations before copying/adapting source.
- Kadb identified Apache-2.0.
- Review FFmpegKit package/build and other dependency licensing; do not assume compatibility or remove notices.

## UI / branding preferences
- Remove redundant dashboard tagline (“your phone is the central podcast manager”).
- Pairing-code UI only during pairing.
- Watch connect state should say Connected only when connected.
- Watch library should be readable file list; concise paths /Watch Podcasts/<filename>.mp3.
- User supplied neon smartwatch/podcast artwork and requested crop to actual icon, remove black background, transparent edges, preserve neon design. Revised icon was approved. Integration into repository not verified; inspect app/src/main/res and AndroidManifest before claiming it is integrated.
- Do not resurrect canceled Mitsuri-inspired watchface project; unrelated.

## Correctness invariants
- No auth/cookies/private/unlisted support.
- No destructive reconciliation on failed/partial playlist fetch.
- Don't lose pending deletions on disconnect/process death.
- Don't clear pending delete until remote state confirms.
- Don't mark upload complete without remote verification.
- Never re-download manually deleted item unless user explicitly re-adds/re-enables it.
- Don't delete episode still present in another tracked playlist.
- Handle Unicode/spaces/shell metacharacters safely.
- Pin tool versions; preserve working behavior for targeted fixes.
- Never claim fix/build/test/release success without Actions or device verification.

## Immediate next steps
1. Recheck latest Android Testing run #6 and inspect complete logs; confirm QuickJS cross-compile no longer exits 126.
2. Fix any further build/test failures based on actual logs.
3. Verify QuickJS runtime path and permissions on Android; earlier playlist-add error 13 remains unresolved until proven otherwise.
4. Inspect launcher resources and integrate approved transparent neon icon across mipmap/adaptive icon densities if asset is available.
5. Test on phone + Pixel Watch 5: playlist add/check, anonymous download, MP3 conversion, ADB pairing/reconnect, read watch library, transfer, remote deletion, reconnect reconciliation, background polling/notifications.
6. Continue remaining Windows feature parity.
7. Check release signing secrets presence via workflow behavior only (never read secret values); tag release only after successful tests/signing.
8. Update this handoff after significant verified changes.

## Unknowns
- Latest Android Testing run result after snapshot.
- Whether old Actions runs have completed.
- Whether release signing secrets are configured.
- Whether approved icon asset exists in repository or only conversation.
- Whether QuickJS Android permission issue is resolved.
- Physical-device test coverage and exact feature parity gaps.
- Whether version automation is desired (not specified).


## Release versioning update (2027-01-01)
The Android Release workflow now supports:
- Manual dispatch with an optional `version` field. Blank means auto-version: first release is 1.0.0 if no matching version tags exist; subsequent releases increment the latest vMAJOR.MINOR.PATCH tag's PATCH by one.
- A manually entered semantic version such as 1.2.3 is normalized to tag v1.2.3.
- Pushes to an existing v* tag continue to build that tag.
- The workflow computes Android versionCode as MAJOR*1,000,000 + MINOR*1,000 + PATCH and passes versionName/versionCode into Gradle.
- Gradle app/build.gradle.kts reads appVersionName and appVersionCode project properties, with old defaults retained for non-release builds.
- For manual runs, a new tag is pushed after a successful signed APK build, then a GitHub Release is published.
- Workflow commit: c3b31a53a1f0b440003a9dd7b1d411a0c1bacdea; Gradle commit: a6a93c7baf7a89306f854fd0d556c77790386df0; README commit follows.
- Release signing secrets remain required: ANDROID_KEYSTORE_BASE64, ANDROID_KEYSTORE_PASSWORD, ANDROID_KEY_ALIAS, ANDROID_KEY_PASSWORD.
