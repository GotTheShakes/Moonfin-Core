# Context for this fork (GotTheShakes/Moonfin-Core)

Personal fork of Moonfin-Core (Flutter media client). Work goes on the branch
`aether-fel`, which builds the owner's DMG directly (no PRs; the owner asked
for none). `aether-atmos-dv` is the older branch it grew from and is not kept
up to date. Do not touch the upstream release flow. The owner plays Plex
on a MacBook Pro (OLED) running macOS 27.3 beta, listens on AirPods Max with
Spatial Audio, and installs the DMG this fork builds over the official app
(same bundle id, `org.moonfin.app`). They are not a developer: explain in plain
words and give exact steps.

## How to build and ship (no local Xcode/Flutter needed)

The macOS job in `.github/workflows/build.yml` builds an ad-hoc signed DMG:

    gh workflow run build.yml -R GotTheShakes/Moonfin-Core --ref aether-fel \
      -f run_all=false -f macos=true

Then watch the run, and download the `macos-dmg` artifact from the run's page.
CI pins Xcode 26.3 and the Flutter version in the workflow. Aether itself
prefers Xcode 27, so a toolchain error is possible. A green build only proves it
compiles. Audio and picture quality can only be judged by the owner, by ear and
eye.

On a fresh clone of the fork, remote-tracking refs may be missing, so run
`git fetch origin +refs/heads/aether-fel:refs/remotes/origin/aether-fel`
after pushing if a hook complains about unpushed commits.

## Pulling in upstream Moonfin

1. The owner clicks **Sync fork** on the fork's `main` on GitHub (main carries
   no fork work).
2. Merge `origin/main` into the working branch, resolve conflicts, push, and
   run the macOS build.
3. **Engine bumps:** upstream pins AetherEngine as a remote package reference
   in `macos/Runner.xcodeproj/project.pbxproj` and in
   `macos/scripts/wire_macos_player.rb` (`aether_remote_url`,
   `aether_revision`). This fork removes that reference and links the engine
   only through `macos/AetherEngineTraits/Package.swift`. If a merge brings a
   new revision, put it in that Package.swift (and the script), and drop the
   re-added remote reference from the .pbxproj, or the build stays on the old
   engine or fails to resolve. Check that the traits still compile.

Last upstream sync: 2026-12-18, fork main at 37c44e8f0 (313 commits, owner
clicked Sync fork; upstream 3.2.0), merged into `aether-fel` as 932ddbca7
(rollback point before it: 23222f115), no engine change (still 22179bb).
One conflict: `lib/l10n/app_en.arb`, which upstream reformatted to 4-space
indentation; took upstream's and re-added the fork's nine macOS strings.
**Upstream added a native Mac player** (574cf6563: `macos/Runner/Playback/
MacPlayer*.swift`, driven by `NativeApplePlayerBackend` over
`moonfin/native_apple_player_control` and `NativeApplePlayerChannel.swift`)
and made it the default (`UserPreferences.applePlayerUi` = native). It wraps
the same `AetherPlayerWrapper`, but its `setSource` did not pass the fork's
settings, so they were silently off. Fixed in aa2759a43: the backend sends
`heightChannels`, `composeDolbyVision`, `dualLayerDolbyVision` and the
channel reads them; the E key (FEL A/B) is added to
`MacPlayerViewController.letterDown` with a toast, since that player handles
keys natively. Keep both paths in step on future merges. `flutter analyze
lib test` 0 errors (Flutter 3.47.9); test/playback + Seerr swap (1552) and
Plex (105) passed. DMG run 50394144831 passed (Swift compiled with the fix).

Previous sync: 2026-12-12, fork main fast-forwarded to 6d991284a (331
commits, by `git push` because the sync-fork API is blocked from Claude's
sandbox), merged into `aether-fel` as 15a14efab (rollback point before it:
eb3fbe8e9) with no conflicts and no engine change (still 22179bb). Upstream
rebuilt the details screens (4b36bb8be); the fork's Seerr-on-Plex swap
(`_swapIfInLibrary`, `ratingKey`) came through and is still not fixed
upstream. Upstream removed Audiobookshelf support. build.yml now gives
manual runs `environment: release` (GitHub creates it in the fork on first
use). The fork's macos-dmg upload keeps artifacts 14 days
(`retention-days`), to save Actions storage; re-add it if a merge drops it.
Not analyzed or tested locally (no Flutter in that sandbox).
DMG run 48987309553 passed (artifact expires 2026-12-26, so retention works).

Previous sync: 2026-12-06, fork main at 485f6ec69 (330 commits), merged
into `aether-fel` as 508253a6e (rollback point before it: a04896c5a), no engine
change (still 22179bb). One conflict in `audio_preferences_screen.dart`: kept
the fork's macOS Height channels switch and upstream's new audio delay sliders.
Upstream added an Apple TV only "Atmos speaker layout" setting
(`atmosSpeakerLayout`, default off) passed as `objectAudioRendering` in the
LoadOptions init; the fork's macOS `heightChannels` override is set after it,
so it still wins on the Mac. `flutter analyze lib test` 0 errors; Plex (105)
and test/playback + test/data + detail + focus (3818) passed.
DMG run 47604209043 passed (Xcode 26.3).

Previous sync: 2026-12-03, fork main at 82ede7414 (101 commits), merged
into `aether-fel` as c787c94cb (rollback point before it: 8d90a8848), no engine change.
Upstream fixed the macOS back-key bug itself (e42c89616, #2621:
`runAfterBackKeyUp` waits only on Android), so the fork's workaround was
dropped: `back_key_release.dart` and its test now match upstream, and
`_exitPlayback`'s `waitForBackKeyUp`, the timeout and `_onBackButtonPressed`
are gone. `video_player_screen.dart` differs from upstream only by the FEL
A/B key. `flutter analyze lib test` 0 errors; Plex (91) and test/playback +
test/data + detail + focus (3536) passed.
DMG run 47009988934 passed (Xcode 26.3).

Previous sync: 2026-12-02, fork main at 59fa25540 (12 commits), merged
into `aether-fel` as a487ae7f2 (rollback point before it: 5ff3dedab) with no conflicts
and no engine change (still 22179bb). `flutter analyze lib test` 0 errors;
Plex (88) and test/playback + test/data + detail + focus (3491) passed.
DMG run 46804393898 passed (Xcode 26.3).

Previous sync: 2026-12-01, fork main at c9e1f48da (147 commits), merged
into `aether-fel` as 19ac43e14 (rollback point before it: bef5a30b6) with no conflicts
and no engine change (still 22179bb). `flutter analyze lib test` 0 errors;
Plex (88) and test/playback + test/data + detail + focus (3456) passed.
DMG run 46569025393 passed (Xcode 26.3).
The GitHub MCP server is retired here: trigger and watch builds with
`gh api` (REST), e.g. `gh api -X POST repos/GotTheShakes/Moonfin-Core/actions/workflows/build.yml/dispatches -f ref=aether-fel -f 'inputs[run_all]=false' -f 'inputs[macos]=true'`.

Previous sync: 2026-11-29, fork main at 99a749240 (48 commits), merged
into `aether-fel` (rollback point before it: 8c9639e0b). Engine moved to
**22179bb** (b0943d2 plus one cherry-pick keeping AV1 on dav1d on tvOS; no
macOS or API change), pinned in `macos/AetherEngineTraits/Package.swift`. The
only conflict was the re-added direct engine reference in the .pbxproj, dropped
again. `flutter analyze lib test` 0 errors; Plex (88) and test/playback +
test/data + detail + focus (3419) passed.
DMG run 46210861001 passed (Xcode 26.3).

Previous sync: 2026-11-28, fork main at f9ef4f098 (87 commits), merged
into `aether-fel` (rollback point before it: 7e1400883). It brought **AetherEngine
b0943d2** (RadicalMuffinMan fork at 7.76.0; was 34f149b / 7.62.1), now pinned
in `macos/AetherEngineTraits/Package.swift` with traits TrueHDObjectAudio,
DualLayerDolbyVision and DolbyVisionFelCurves (the engine's new default trait;
naming traits replaces defaults, and the engine also `.define`s it). The
re-added direct engine reference in the .pbxproj was dropped again. The APIs
the fork uses (`felResidualEnabled` SPI, `preferDualLayerDolbyVision`,
`forceDolbyVisionOnNonDVDisplay`, `objectAudioRendering .render(.l916)`,
`OptionalComponent`) are all still there. Conflicts: upstream now keeps Plex
library visibility/order itself (`PlexUserConfigurationStore`, per server and
user in UserPreferences), so the fork's `PlexConfigStore` /
`_PlexPreferencesStore` was retired in favour of upstream's (owner's saved
Plex visibility may need setting once more); a "hiding Live TV survives a
reload" test was kept on upstream's store. The audio settings screen keeps the
fork's macOS Height channels switch next to upstream's iOS/tvOS Binaural
headphones switch. `flutter analyze lib test` 0 errors; Plex (88) and
test/playback + test/data + detail + focus (3318) passed.
DMG run 46105134481 passed (Xcode 26.3).
Owner confirmed (2026-11-28): Live TV had to be hidden once more after the
switch to upstream's store, and the choice now persists.

Previous sync: 2026-11-26, fork main at 5cd92a194 (199 commits), merged
into `aether-fel` (rollback point before it: 0413e1640), no engine change. Two
conflicts, both kept: `ItemDetailViewModel._onSeerrChanged` (the fork's
`_swapIfInLibrary` check plus upstream's parental-rating refresh) and
`plex_apis.dart` (the fork's `_defaultConfiguration` store reader plus
upstream's new `getAccessWindow`). Same commit fixes the back arrow after an
episode finishes (see Open items). `flutter analyze lib test` 0 errors; Plex
(89) and test/playback + test/data + detail + focus (3206) passed.
DMG run 45728353006 passed (Xcode 26.3).

Previous sync: 2026-11-22, fork main at a359667eb (26 commits), merged
into `aether-fel` as 0aa57e11e (rollback point before it: 597bd4ba6) with no
conflicts and no engine or macOS change (build.yml changes are Linux only:
bundled libmpv, ARM64 on 24.04, snap launch check). `flutter analyze lib test`
0 errors; Plex tests (89), the Seerr swap test and test/playback (1364) passed.
DMG run 44980238322 passed (Xcode 26.3).

Previous sync: 2026-11-20, fork main at c39fc083b (10 commits), merged
into `aether-fel` as 2f84b7dcb (rollback point before it: 5166def3f) with no
conflicts and no engine or macOS change. It bumped pub packages (new majors of
device_info_plus, cupertino_icons, flutter_widget_from_html_core) and fixed the
OSD lock re-engaging. `flutter analyze lib test` 0 errors, Plex tests (89)
passed. DMG run 44668631904 passed (Xcode 26.3).

Previous sync: 2026-11-19, fork main at e506b7b1a (101 commits), merged
into `aether-fel` as 2663dc941 (rollback point before it: 69ec0f2eb), no
engine change. One conflict in `video_player_screen.dart`'s key handler:
upstream made the Space hold-for-speed call run on every platform; kept the
fork's E key block above it and dropped the `isTV` guard. DMG run 44454605241
passed (Xcode 26.3). Plex tests (89) passed; `flutter analyze lib` 0 errors.

Previous sync: 2026-11-14, fork main at 13091f3e9 (174 commits), merged
into `aether-fel` as 6f61835fe (rollback point before it: 13c894a00) with no
conflicts and no engine change; upstream's only macOS change was Firebase
package pins in Package.resolved. DMG run 43652846497 passed (Xcode 26.3).
Plex tests (86) and `flutter analyze` (0 errors) were clean.

Previous sync: 2026-11-12, fork main at 259905306 (25 commits), merged
into `aether-fel` as c2c5f1f13 (rollback point before it: 6a6a5bea2); DMG run
43134210198 passed (Xcode 26.3). It brought **AetherEngine 34f149b** (7.62.1
fork; was 93a024a), pinned in `macos/AetherEngineTraits/Package.swift` and
`wire_macos_player.rb`; the direct engine reference the merge re-added to the
.pbxproj was removed again. Conflicts: Plex client/factory (keep
`configStore:` and upstream's `gamesApi:`), `PlexUsersApi.getUserConfiguration`
(read the device store, fall back to upstream's `hidePlayedInLatest: false`;
test added), and the .pbxproj. Previous sync (2026-11-11, c7cb2587b): the
`_exitPlayback` conflict, keep both `waitForBackKeyUp` and `finished`.

Engine 34f149b notes: the `DolbyVisionFelCurves` curve fold is always compiled
in (the engine `.define`s it, because Xcode ignores traits) and runs on the
native Profile 7 -> 8.1 route (FEL setting off, VOD): it folds the enhancement
layer's luma residual into the 8.1 RPU's luma curve per scene, log line
`[FelCurves] FEL source: mapping kept in the Profile 8.1 RPU, ...`. The
dual-layer route (FEL setting on) is unchanged and takes precedence. TrueHD
Atmos heights are now built by `BedRegression` from the lossless 7.1 steered by
the objects (same trait and option). Trait names are unchanged. DTSXObjectAudio
should compile on Xcode 27.2 (engine CI builds all traits on Xcode 27) but is
left off by the owner's choice.

`flutter pub get` regenerates `lib/l10n/app_localizations*.dart` with the
fork's strings. Do not commit those: CI regenerates them, and committing them
would make every upstream localization update conflict. Flutter (the version in
build.yml's `FLUTTER_VERSION`) can be
cloned into the scratchpad to run `flutter analyze` and the package tests.
The fork's "Deploy Web To GitHub Pages" workflow is disabled (no Pages site).
Since 2026-12-19 every workflow except **Build All Platforms** is disabled in
the fork (Actions tab state, kept across Sync fork; done with
`gh api -X PUT .../actions/workflows/<file>/disable`, which the sandbox
allows). Upstream's hourly `release-watch.yml` fails in the fork because it
flags turned-off workflows, and Checks filled the storage with Android and
Windows caches. A new upstream workflow arrives active: disable it after a
sync unless the DMG build needs it.

## Done so far (see docs/macos-atmos-and-dolby-vision.md)

1. **Atmos / DTS:X heights on macOS.** With the setting on,
   `LoadOptions.objectAudioRendering` is `.render(.l916)`. The engine traits
   (`TrueHDObjectAudio`, `DualLayerDolbyVision`; `DTSXObjectAudio` is left out
   because it fails to compile under Xcode 26.3, run 42526273238) are set in
   the local package `macos/AetherEngineTraits`, which pins the engine revision
   and is the Runner target's ONLY link to the engine (it re-exports
   `AetherEngine`). Keeping a direct remote AetherEngine reference beside it
   made package resolution fail (run 42525399618, "binary target ... could not
   be mapped to an artifact"). `wire_macos_player.rb` removes a direct
   reference and adds the package; the revision now lives in its Package.swift. Builds before
   that package (up to run 42518227984) had NO traits: Xcode 26.3 ignores a
   `traits` list on a `.pbxproj` package reference, and LibTrueHD was absent
   from `Package.resolved`. The FEL log said `built without the
   DualLayerDolbyVision trait`. So heights were never actually on before it.
   Each macOS load logs `optional components built in: ...=true/false`.
2. **Dolby Vision composition.** Sets `forceDolbyVisionOnNonDVDisplay`, the same
   switch AetherPlayer uses. No Mac reports a Dolby Vision display, so Profile
   8.1 otherwise plays as its HDR10 base layer.
3. **Two settings (macOS only, shown only when `PlatformDetection.isMacOS`):**
   `UserPreferences.aetherHeightChannels` (default on, Settings, Playback,
   Audio) and `UserPreferences.aetherComposeDolbyVision` (default off,
   Settings, Playback, Player). Flutter passes them as `heightChannels` and
   `composeDolbyVision` in `lib/playback/aether_backend.dart`;
   `AetherVideoChannel.swift` parses them; `AetherPlayerWrapper.swift` applies
   them inside `#if os(macOS)` where `LoadOptions` is built. The explainer
   strings are English only (`lib/l10n/app_en.arb`).
4. **Plex library visibility bug** (Live TV toggle did not persist). Superseded
   on 2026-11-28 by upstream's own `PlexUserConfigurationStore`; the text below
   describes the retired fork version.
   `PlexUsersApi.updateUserConfiguration` was empty. It now keeps the
   configuration on the device through a `PlexConfigStore` (SharedPreferences
   backed, `_PlexPreferencesStore` in `lib/data/services/media_server_client_factory.dart`),
   keyed per server machine id and account. Unit tests are in
   `packages/server_plex/test/plex_items_api_test.dart`. Not yet confirmed by
   the owner on a real build; the run triggered after commit 4a60f06 is the first
   one that includes it.

## Open items

- **Seerr titles already in a Plex library** (fork fix, 2026-11-22, confirmed
  by the owner 2026-11-23). Opening a Seerr title swaps to the library item via
  `ItemDetailViewModel._libraryIdFromSeerr`, which upstream reads only from
  `jellyfinMediaId`. Seerr on Plex fills `ratingKey`/`ratingKey4k` instead
  (the Plex item id here), so Plex users got the Seerr-only page with just a
  trailer button. `SeerrMediaInfo` now carries `ratingKey`/`ratingKey4k`
  (`.g.dart` edited by hand) and Plex clients use them. Test in
  `test/data/viewmodels/seerr_only_library_swap_test.dart`. Worth reporting
  upstream. Seerr keeps that id after the server drops the item (a series
  monitored in Sonarr with no episodes on disk gave HTTP 404), so the id is
  now confirmed with `itemsApi.getItem` before the swap; a failing id stays
  on the Seerr page and is not asked for again (`_swapIfInLibrary`).
  DMG run 45059615763 hung on the loading skeleton for such a series: the
  check's `whenComplete` cleanup returned the removed future, so it waited on
  itself whenever the server answered after Seerr's load. Fixed; the tests now
  answer the library check after a delay. Fix built in DMG run 45073219903
  (passed).
  Owner confirmed on that build (2026-11-23): the stale series now opens its
  Seerr page, and a movie in the library opens its library page and plays.

- **FEL A/B key (macOS):** pressing **E** during playback flips
  `AetherEngine.felResidualEnabled` (SPI `Diagnostics`, via
  `toggleFelResidual` on the `moonfin/ios_aether_control` channel, handled
  synchronously in `AetherVideoChannel.swift`) and shows a snackbar with the
  new state. Off composes each frame without the enhancement layer's residual
  (what MEL decodes to). Process-wide; reset to on at every `setSource`. Only
  has an effect on the FEL dual-layer route. Needs the DualLayerDolbyVision
  trait, so an `AETHER_LOCAL=1` build without it will not compile.
- **Back arrow after Escape left fullscreen** (black screen, or a finished
  episode stuck at 0:00). Fixed upstream on 2026-12-02 (e42c89616, #2621);
  the fork's own workaround was removed on 2026-12-03 in favour of it.

- **Confirmed by the owner (run 42527709861, branch `aether-fel`):** the log
  showed `optional components built in: TrueHDObjectAudio=true
  DTSXObjectAudio=false DualLayerDolbyVision=true` and, on a Profile 7 FEL
  title, `DV P7 dual-layer route: taken (el_type=FEL, 3840x2160@23.976, budget
  80%)`. Picture, smoothness and audible heights not yet judged.
  **Runtime proof (2026-11-09, same build, TrueHD Atmos FEL title):**
  `FEL stream detected; engaging enhancement decoder`, `secondary decoder
  initialized for the enhancement layer`, `totals: composed=` rising ~25/s
  with every `bypass*` at 0 (no fallback frames). Audio: `[SpatialAudioBridge]
  init: layout=9.1.6 format=lpcm ... codecs=ipcm`, `TrueHD Atmos rendered into
  9.1.6 as PCM for the renderer`, `object configuration: LFE + 11 objects`,
  `bed levels` with `2 elevated` objects and Ltm/Rtm at about -33 dBFS RMS
  (peaks -6), so height content reaches the bed handed to macOS. Not provable
  from the app: macOS spatialising the 16-channel PCM on AirPods (the engine
  docs measured it on a MacBook Air, macOS 27). The owner does
  not care about DTS:X heights, so the Xcode 27 experiment to restore
  `DTSXObjectAudio` is dropped. The height setting is now titled for TrueHD
  Atmos only.
- **FEL / dual-layer Dolby Vision** (branch `aether-fel`, off `aether-atmos-dv`).
  Adds the `DualLayerDolbyVision` trait and a default-off macOS setting,
  `UserPreferences.aetherDualLayerDolbyVision` ("Play Dolby Vision FEL layers",
  below Compose), passed as `dualLayerDolbyVision` and applied as
  `LoadOptions.preferDualLayerDolbyVision`. Engine docs
  (`docs/dolby-vision-fel.md` at the pinned revision) say the composed picture is
  correct on macOS but that macOS applying the attached per-frame metadata is
  unmeasured (proven on tvOS only). The route runs on the software host; with
  `objectAudioRendering` set it keeps Atmos objects (verified on macOS). Confirm
  the route from the unified log (subsystem `de.superuser404.AetherEngine`, look
  for `DV P7 dual-layer route`). Needs the owner's judgement on a real file.
- The owner already confirmed (log) that Compose Dolby Vision engages on a
  Profile 7 file: `AE#455: serving HEVC DV Profile 7 (converted to 8.1) as
  Profile 5`. Plex direct played it. They saw no visible difference.
- **FEL landscape check (2026-11-25).** No fork or app documents two-layer FEL
  playing on a Mac. Moonfin upstream (3.1.x), Strimr and the RadicalMuffinMan
  README describe the 8.1 curve fold only; Silo issue #841 (Apple TV, Oct 19)
  asks for the dual-layer flags, unanswered. Upstream AetherEngine is at 7.75.0
  (this fork pins the 7.62.1 fork). Its `docs/dolby-vision-fel.md` recommends
  the curve fold for distributed apps (MMR patents to 2032; the fold recovers
  per-tone brightness, not local detail; dual-layer recovers everything) and
  says macOS presentation of the composed picture's metadata is unmeasured.
  `LoadOptions.dualLayerRoute = .avPlayerOutput` (since 7.56.0, present in the
  pinned engine, default `.softwareHost`) lets AVPlayer play the base layer and
  audio while the engine composes the EL onto its frames; run on macOS only;
  no PiP, a few base-layer frames after a seek, more memory. Not wired up here;
  a candidate experiment, only with the owner's go-ahead. FEL fixes after the
  pin: 7.63.0 per-load fold switch, 7.67.0/7.67.1 composer and fold crash fixes.
- **`DolbyVisionStillReshaping` trait.** AetherPlayer enables it, this fork does
  not. Find out what it changes before adding.
- Whether Plex direct plays TrueHD on macOS depends on Moonfin's Plex device
  profile (it advertises Dolby Vision and HDR only when `NSScreen` EDR headroom
  is above 1.0; see `AetherVideoChannel.swift`). A Plex transcode loses Dolby
  Vision and Atmos. Worth confirming from a playback log.
- Library order for Plex: upstream's `PlexUserViewsApi.getUserViews` now
  applies `orderedViews` (already in the 2026-12-06 sync). Not yet confirmed
  by the owner.
- Search-index entries for the two new settings
  (`lib/ui/screens/settings/panel/settings_search_index.dart`) and other
  languages' strings were not added.
- Heights have not been confirmed audible, and the picture with Compose on has
  not been judged, by the owner on a real file.

## Reference

- AetherPlayer (comparison app) sets, in `Sources/Shared/PlayerViewModel.swift`:
  `forceDolbyVisionOnNonDVDisplay`, `audioBridgeMode`, `objectAudioRendering`
  (`.render(.l916)`), and builds with traits
  `TrueHDObjectAudio, DTSXObjectAudio, DolbyVisionStillReshaping`.
- Object audio needs macOS 26 or later. Over AirPlay it is not lossless.
- Moonfin's macOS playback wrapper is shared with tvOS and iOS under
  `tvos/Runner/Playback/Aether/`; keep macOS-only changes inside `#if os(macOS)`.
- Flutter and Dart could not be run in the sandbox where the code was first
  written, so run `flutter analyze` and the package tests when possible.
