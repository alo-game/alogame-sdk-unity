# Changelog

All notable changes to this package are documented here.

## [1.1.3] - 2026-12-23

Ships the native Android SDK **1.6.4** and iOS SDK **1.6.4**. No C# API changes.

### Changed
- **Android and iOS: a password change signs the player out of the game within about a minute**,
  when it was changed on account.alogame.vn, reset by email, or changed in the game on another
  device. The SDK opens its login screen over the game. `LoggedIn` is raised when the player signs
  in, and it may be another account; `SessionEnded` is raised when they close the screen. Subscribe
  to both.
- **Android and iOS: the "update info" popup waits until 7 days after the player's first sign-in to
  the game**, and then also asks guests. It is still turned on or off per game by your operator.

### Fixed
- **iOS:** when a session is refused, the login screen now opens. Before, the player was signed out
  with nothing on screen.
- **iOS:** closing that login screen raises `SessionEnded`, as on Android.

## [1.1.2] - 2026-12-23

Ships the native Android SDK **1.6.3** and iOS SDK **1.6.3**.

### Added
- **`AuthUser.IsNewUser`:** true once, in the result of the sign-in that created the account
  (`ShowLoginUI`, `PlayNow`, `Register`, `SocialLogin`, or the `LoggedIn` event), so the game can
  open character creation directly. When it is false, check the character list as usual: the player
  may have left before creating a character.
- **Android and iOS: guest sign-in on the first open, without the login form.** Off by default;
  your operator turns it on per game (`auto_guest_login`). `ShowLoginUI` then completes with a guest
  on a device where nobody has signed in yet. Nothing to do in Unity. On that first open,
  `ShowLoginUI` waits up to 3 s for the server configuration, also when this is off.

### Changed
- **iOS:** a failed `PlayNow` reports the SDK's error code and message, like the other sign-in calls.

### Fixed
- **iOS:** the login screen is no longer lost when it is due while a system dialog (tracking or push
  permission) is open. It opens under the dialog.

## [1.1.1] - 2026-12-23

Ships the native Android SDK **1.6.2** and iOS SDK **1.6.1**. No C# API changes.

### Fixed — Android purchase recovery
- **A paid purchase the SDK never got the result of is now delivered.** When the process died while
  the Google Play sheet was open, recovery ran at login, before the game had set a role, and the
  server refused it at every login until Google refunded the player after 3 days. Recovery now uses
  the server and role recorded with the purchase, else the role set by `AlogameAuth.SetGameRole`,
  and waits until there is one. It runs again when the role is set. **Call `SetGameRole` as soon as
  the player picks a character.**
- A purchase the server had already credited is now consumed, so the player can buy that item again.
- A purchase made by another Alo ID on the same device is left alone.

### Added
- **Android and iOS:** a game that uses the SDK for login only can have the automatic purchase
  recovery turned off by its operator (`purchase_auto_recovery` = `false`). On by default. Nothing
  to do in Unity.

### Changed
- **Android and iOS:** error messages shown to players are friendly and in the SDK's language. HTTP
  codes, server exceptions and raw responses go to the log only.

## [1.1.0] - 2026-12-08

Ships the native Android SDK **1.6.0** and iOS SDK **1.6.0**. No C# API changes.

### Changed — light screens
- **Android and iOS:** in the light look, the screens now sit on a translucent dark backdrop (the
  game shows through) with the white card on top, like the Alo web login. Dark is unchanged.
- **Android and iOS:** in the light look, the Google, Facebook and Apple sign-in buttons use their
  own brand-colour icons on a white tile instead of the dark disc. Nothing to do in Unity.

## [1.0.3] - 2026-12-08

Ships the native Android SDK **1.5.6** and iOS SDK **1.5.8**. No C# API changes.

### Added — light or dark screens
- **Android and iOS:** the SDK screens (login, register, OTP, profile, dashboard, popups, floating
  button, banners) have a light look next to the dark one. Your operator picks one per game and
  platform in the Console (`core.ui_theme` = `"light"` or `"dark"`). Dark stays the default, so no
  game changes until it is set. Nothing to do in Unity.

### Changed
- **Android and iOS:** a new Alo ID password is 6–40 characters, with no uppercase, digit or
  special-character rule. Signing in only checks that the username and password are not empty, so
  existing accounts with older usernames or passwords still sign in.
- **Android and iOS:** `af_login_success` is logged on every sign-in, whatever the source (it used
  to be manual sign-ins only), once per session.

### Fixed
- **Android:** refreshing the profile no longer turns a guest account into a regular one.
- **iOS:** binding a guest merges it in place instead of registering a new Alo ID.

## [1.0.2] - 2026-11-28

Ships the native Android SDK **1.5.5** and iOS SDK **1.5.7**. No C# API changes.

### Fixed — maintenance
- **Android:** when maintenance starts while a player is signing in, the game's own activity is no
  longer destroyed. The kick-out used to clear the whole task, so a game that exits its process
  when its main activity is destroyed vanished right after sign-in instead of showing the
  maintenance popup.
- **Android:** a kick-out that arrives while the SDK login screen is already open now shows the
  maintenance popup (it was ignored), and the SDK login screen follows the game's orientation
  instead of turning portrait over a landscape game.
- **Android and iOS:** the guest "link account" prompt no longer covers the maintenance popup.
  Maintenance takes priority, as it already did after a normal login.

## [1.0.1] - 2026-11-06

Ships the native Android SDK **1.5.4** and iOS SDK **1.5.6**. No C# API changes.

### Fixed — Android payment
- **A paid purchase could be lost when Google Play reported the item as already owned.** The SDK
  consumed the purchase even when server verification failed, so the player paid and got
  nothing. It now consumes only after the server credits it (or reports it already credited);
  otherwise the purchase is kept and verified again after the next login.
- "Already owned" now picks the purchase of the product being bought, not the first owned one.
- Purchases saved for a later retry (server or network error) now record the player and the
  game data, so they can actually be retried.
- Undelivered purchases are retried after every login, including the automatic login of a saved
  session (only the login screen did before, and only when billing was already connected).

### Fixed — crashes
- **Android:** logout no longer crashes when the game does not include Credential Manager
  (`androidx.credentials`).
- **iOS:** the SDK no longer asks for App Tracking Transparency when `Info.plist` has no
  `NSUserTrackingUsageDescription` (iOS terminates the app in that case). The Unity build hook
  already writes the key; this protects games that remove it.

### Fixed — iOS payment
- The player level from `SetGameRole` / purchase `GameData` reaches the server (it was always 1).

### Removed
- Stray `Runtime/.mnemos/` metadata files that 1.0.0 shipped by mistake.

## [1.0.0] - 2026-11-02

Ships the native Android SDK **1.5.3** and iOS SDK **1.5.5** (0.1.x shipped 1.4.x), and
initializes the way the native SDKs do.

### Changed — breaking
- **`AlogameSDK.Initialize(int gameId, bool debugEnv = false)`** replaces `Initialize()`. The game
  id is the only value the game passes; social credentials, feature flags and tracking come from
  the server per game. `debugEnv: true` selects the dev backend. A game still calling
  `Initialize()` gets compile error CS7036 naming `gameId`.
- **`oeg_config.json` is no longer read**, on either platform. Delete it from
  `Assets/StreamingAssets/`. The iOS build hook no longer copies it to the bundle root.
- `OEGBridge.setupHeadless` (Android `oeg-bridge.aar` and `Runtime/Plugins/iOS/OEGBridge.swift`)
  now takes `gameId` and `debugEnv` and initializes through `OegSdk.init(context, gameId, debugEnv)`
  / `OegSdkCore.Builder().setGameId(_:).setDebugEnv(_:).build()`. The Egret `setup(...)` path is
  unchanged.

### Fixed
- **iOS build: `Unable to resolve module dependency: 'AppsFlyerLib'`.** The 1.5.x xcframework
  imports AppsFlyer; the build hook now adds `AppsFlyerFramework-Static` 7.0.2
  (product `AppsFlyerLib-Static`), and GoogleSignIn moves to 7.1.0 to match the native SDK.
- **Android: AppsFlyer missing at runtime.** `com.appsflyer:af-android-sdk:7.0.1` is an
  `implementation` dependency of the native SDK and is now declared by the Gradle hook.
- Android sends the app's `versionName` as `game_version` (native 1.5.3), like iOS.

### Added
- `AlogameAnalytics.DeepLinkResolved` — AppsFlyer OneLink deep links (direct and deferred), as AppsFlyer's raw click-event payload (`deep_link_value`, `deep_link_sub1`…`10`, `is_deferred`, `media_source`, `campaign`, ...). Raised on the main thread; a link resolved before anything subscribes is delivered once to the first subscriber. Requires AppsFlyer as the game's attribution provider. Do not also register `OEGAnalytics.setAttributionListener` / `attributionDelegate` natively: the bridge owns the SDK's single listener.
- Incoming links are forwarded to the SDK automatically: `AlogameSDK.Initialize` subscribes to `Application.deepLinkActivated` and forwards the launch `Application.absoluteURL`. Before this, Unity's own app controller took every link, so on iOS a OneLink could not open an installed game with its data. `AlogameAnalytics.ProcessDeeplink(url)` is public for links received some other way.

### Fixed — login and payment did not work end to end
- **Every auth call reported failure.** Both native bridges resolve with the user object, while
  `AuthResult` read `{success, user}`: `Login`, `Register`, `PlayNow`, `SocialLogin`, `Merge`,
  `UpdateProfile`, `FetchUserInfo` and `ShowLoginUI` returned `Success = false, User = null`
  after a successful login. Both payload shapes are accepted now.
- **Android `ShowLoginUI` resolved before the player logged in** (`{launched: true}`), and skipped
  the maintenance check and update-info / link-account gates of a stored session. It now goes
  through `OegSdk.showLogin` and resolves with the user.
- **Android id/password login, register, merge sent the password unencoded.** The Android SDK
  takes it base64-encoded (its own UI encodes; iOS encodes internally); the bridge encodes now.
- **Android: omitted optional parameters were sent as the text `"null"`**, and `SetGameRole`
  without a level / `UpdateProfile` without a gender never completed. C# no longer sends
  nulls, and the bridge reads JSON null as "not provided"; a failing handler now answers
  its call instead of leaving it pending.
- Android floating-button calls run on the UI thread (they came from Unity's thread).
- Android account errors use the same codes as iOS (409 / 404 / 403 / 401) instead of 500.
- `GetCurrentUser` returns null when logged out (was an empty `AuthUser`).
- iOS purchase goes through `OEGManager.inAppPurchase`, like native iOS games: a guest is
  offered to link the account first, the loading overlay shows, and a second purchase while
  one runs is refused (`409`) instead of never completing.
- iOS `Info.plist`: URL schemes and query schemes are appended, not replaced; Facebook gets
  `FacebookAppID`, `FacebookClientToken` and the `fb<id>` scheme (the bare id before);
  `NSAllowsArbitraryLoads` is no longer set.

### Added
- `AlogameAuth.SessionEnded` / `LoggedIn` events: the SDK dashboard's logout and account
  deletion end the session, and its login screen starts a new one — the game was never told.
- `AlogamePush.MessageReceived` / `TokenRefreshed` events.
- `AlogameSDK.ShowDashboard()`, `AlogameAuth.ShowChangePassword()`, `ShowUpdateProfile()`,
  `LinkAloId(username, pass)`, `GetGameRole()`.
- **iOS push works**: `AlogameAppDelegateListener.mm` forwards the APNs token, and the new
  *Enable iOS Push Notifications* setting adds the capability, background mode and
  `UNITY_USES_REMOTE_NOTIFICATIONS`. `GetDeviceToken` returns the token on iOS.
- **iOS Facebook / TikTok / Google login**: their Swift packages are added when enabled, both
  SDKs are started at launch, callback URLs reach the SDK, and `GoogleService-Info.plist`
  under `Assets` is copied with its `REVERSED_CLIENT_ID` scheme.
- **Android Firebase without Gradle edits**: `google-services.json` under `Assets` becomes the
  Firebase resources (skipped when the Firebase Unity SDK is present).
- The build fails early on Android when the minimum API level is below 24.
- `Samples~/BasicIntegration/LoginSample`: every call and event on one IMGUI screen.

### Re-vendored
- `oeg-sdk.aar` (1.5.3), `OegSdkV2.xcframework` (1.5.5, dSYMs and `DebugSymbolsPath` stripped)
  and `oeg-bridge.aar` (rebuilt against 1.5.3 with the bridge fixes above) all include OneLink delivery.

## [0.1.2] - 2026-08-24

First release since 0.1.0 to change the native binaries. 0.1.0 and 0.1.1 both shipped the
**1.3.17** natives; this ships Android **1.4.3** and iOS **1.4.1**.

The two platform versions differ on purpose. Everything between 1.4.1 and 1.4.3 is Android-only —
a layout fix and ProGuard rules — so the iOS `.xcframework` has no corresponding build. Android
1.4.2 is skipped here: it exists as a published release but predates the ProGuard rules below,
and a minified game cannot use it.

### Fixed — minified (R8) builds could not use the SDK at all

Four separate faults, none visible in a non-minified build, each hiding the next. Found by
building the sample with `minifyRelease` on and running it on a device; the first two also hit
plain native games, and were reported from production.

- **Retrofit's generic return type was stripped.** R8 full mode — the default since AGP 8.0 —
  drops a generic signature when the referenced type is not itself kept, so `Call<T>` reached
  Retrofit as a raw `Class` and the first API call died:
  `ClassCastException: java.lang.Class cannot be cast to java.lang.reflect.ParameterizedType`,
  through `java.lang.reflect.Proxy.invoke`. Retrofit 2.9.0 ships its own rules but predates full
  mode and lacks the three keeps upstream added afterwards. They now ship in the SDK's `.aar`, so
  no game has to know the SDK uses Retrofit. Confirmed by removing only those three lines and
  reproducing the exact stack.
- **The SDK's own response envelopes lost their generics too.** `ConfigApiResponse<T>` and
  `AuthApiResponse<T>` are in `…data.response`, which the existing rules did not cover (they
  covered `…data.dto`). Gson then parsed the payload into a `LinkedTreeMap` and the call site
  threw a bare, message-less `ClassCastException`. This one only surfaced *after* the Retrofit
  fix — it is the very next failure on the same request.
- **`AlogameUnityBridge` was removed outright.** It is reached only by name, from C#
  (`new AndroidJavaClass("com.alogame.unity.AlogameUnityBridge")`), so R8 sees no caller.
  `Initialize()` threw `ClassNotFoundException` and every later SDK call was a silent no-op. The
  Android build post-processor now emits `alogame-proguard.txt` and registers it on
  `consumerProguardFiles`, handling both the Groovy and Kotlin-DSL forms.
- **Keeping `OEGBridge` then broke the build itself.** It carries the Egret entry point, and
  Egret is a `compileOnly` dependency, so a Cocos or Unity game has no such class — R8 treats a
  missing class as a hard error, not a warning. The bridge now ships `-dontwarn org.egret.**`.

Also: `bridge/build.gradle.kts` had declared `consumerProguardFiles("consumer-rules.pro")` for a
file that never existed. Gradle does not fail on that, it just ships an `.aar` with no rules — so
the engine bridge had never contributed a single keep rule. The file now exists.

### Fixed — Android auth screen

- **The Login/Sign Up tab row no longer moves between tabs.** Native 1.4.2 anchored both screens
  to `top|center_horizontal`, but Register's root was the `ScrollView`, and `fillViewport="true"`
  stretches a ScrollView's direct child to the full viewport — which made that `layout_gravity`
  inert and let the shared stage style re-centre the taller card. Register's nesting now mirrors
  Login's. Measured on a 1080x2400 screen: the selected-tab pill starts at y=318 on both tabs,
  where it previously jumped by roughly 340px. iOS never had this.

### Known — `ShowLoginUI()` differs by platform

On iOS the returned `Task` completes when the login flow finishes and carries the signed-in user.
On Android it completes as soon as the screen is *launched*, with no user attached, so
`result.Success` is `false` while the login screen is still open. The Android bridge is
fire-and-forget (`OEGHelper.showLogin` takes a callback parameter it never invokes), and unifying
it needs `onActivityResult` plumbing that Unity's `GameActivity` makes awkward. Until then, do not
read an Android `ShowLoginUI()` result as the outcome of the login — poll `GetCurrentUser()` or
`IsLoggedIn()`.

### Verified

- Android, minified release build (`minifyRelease`, R8 full mode), Unity 6000.5.6f1, IL2CPP
  arm64, on an Android 16 (API 36) arm64 emulator with `game_id 52`: SDK init, remote config
  fetch, Adjust event with a token from that config, and `OEGLoginActivity` on screen — zero
  `ClassCastException`, `ClassNotFoundException` or `FATAL EXCEPTION` in logcat.
- Android, non-minified: same path, plus both auth tabs measured for the layout fix.
- iOS was not rebuilt for this release; its binary is unchanged from 0.1.1's 1.4.1.

### Still to verify

- iOS against these changes — nothing here touches it, but it has not been re-run.
- Android on physical hardware (emulator only so far).
- Purchase and floating-button flows end to end, on either platform.
- Landscape orientation for the auth screen fix.

## [0.1.1] - 2026-08-22

Packaging only — no runtime, C#, or native change. The package contents are byte-identical
to 0.1.0 apart from this file and `package.json`'s two rewritten fields.

- **`changelogUrl` now points at the published copy.** It pointed at the source repo,
  `gitlab.oeg.vn/alogame-tech/sdk/oeg-sdk`, which is not publicly readable — it 302s to the
  sign-in page. (The `gitlab.oeg.vn/release/*` projects *are* public; the source repo is the
  exception.) Unity renders this URL as the **Changelog** link in Package Manager, where every
  reader is a game developer outside the org, so it now points at
  `github.com/alo-game/alogame-sdk-unity/blob/main/CHANGELOG.md`. `deploy_unity_upm.sh` rewrites
  it at release time, the same way it already rewrote the README's install URL, and refuses to
  publish if any `gitlab.oeg.vn` reference survives in `package.json`.
- 0.1.0 shipped with its heading still marked `Unreleased`; it is now dated.
- **Fixed `deploy_unity_upm.sh --retag`.** It pushed the tag alone, leaving the default branch
  on the previous commit — so a retag moved `0.1.0` to the new package while anyone browsing
  the repo, or installing from `main` rather than a tag, still got the old one. Both modes now
  push `HEAD` with the tag.

## [0.1.0] - 2026-08-21

Initial Unity port of the Alogame native SDK — mirrors `alogame-sdk` (Egret/Cocos) 1:1:
`AlogameSDK`, `AlogameAuth`, `AlogamePayment`, `AlogameAnalytics`, `AlogamePush`,
`AlogameAccount`, over the same `OEGBridge` JSON dispatch table.

### Self-contained install

- Vendored `oeg-sdk.aar`, `oeg-bridge.aar` and `OegSdkV2.xcframework` into `Runtime/Plugins/`.
  Integrators no longer copy binaries by hand; the previous instructions also pointed at
  `oeg-sdk/native/android/oeg-sdk.aar`, which was a stale build.
- Added `AlogameAndroidPostprocessBuild`: declares the native SDK's Maven coordinates in the
  generated Gradle project. A vendored `.aar` carries no POM, so without this the APK builds
  and then throws `NoClassDefFoundError` on the first SDK call. The list is transcribed from
  `android/sdk/build.gradle.kts` rather than the POM generated by `release/build.gradle`,
  which is missing `androidx.credentials`, `googleid` and both Firebase artifacts.
- Added `AlogameIosPostprocessBuild`: sets `SWIFT_VERSION`, adds GoogleSignIn / AdjustSdk /
  FirebaseAnalytics as Swift Package references, embeds the dynamic frameworks, and sets
  `LD_RUNPATH_SEARCH_PATHS`. The device/simulator slice is selected explicitly so the
  simulator slice never reaches App Store validation.
- Facebook and TikTok Gradle coordinates are now gated on the same `AlogameSDKSettings` flags
  that gate their manifest/plist entries, so a manifest can no longer reference a class that
  is absent from the classpath.

### Fixed

- **Rebuilt `oeg-bridge.aar`.** The previously vendored build predated the headless entry
  points and exposed only `setup(Activity, EgretNativeAndroid)`, while
  `AlogameUnityBridge.java` calls `setupHeadless`/`sendToNative`. Because `AndroidJavaClass`
  resolves by name at runtime, this could not fail at build time — it shipped as a working
  APK that died on the first SDK call. `deploy_unity_upm.sh` now inspects the class bytes and
  refuses to publish a stale AAR.
- **Replaced `AlogameUnityShim.mm` with `AlogameUnityBridge.swift`.** The `.mm` had to
  `#import` the *generated* Swift interop header, whose name varies by Unity version and
  export layout (`UnityFramework-Swift.h` vs `Unity-iPhone-Swift.h`); the package README
  called this its single biggest unverified risk. A `.swift` file in the same module needs no
  header at all. The two `@_cdecl` symbol names are unchanged, so no C# changed.
- **Made `OEGBridge.swift` compile outside Egret.** It referenced `EgretNativeIOS`, a type
  that reaches it through the Egret sample's Objective-C bridging header and therefore does
  not exist in a Unity Xcode project. Those references are now behind `#if OEG_EGRET_HOST`;
  everything outside the guards is engine-agnostic and shared verbatim.
- Flattened `AlogameUnityBridge.androidlib` to a plain `AlogameUnityBridge.java`, matching the
  layout already device-verified in `alogame-kyc-sdk`. The `.androidlib` module depended on
  Unity adding sibling `.aar` files as dependencies of every generated module, which is not
  how package-vendored plugins resolve.

### Packaging

- Generated `.meta` files (38) so every consuming project sees the same GUIDs.
- Raised the minimum Unity version to **2022.3** — the SPM APIs the iOS hook uses do not
  exist before 2022.2.
- Added `v2/scripts/deploy_unity_upm.sh` + `github_common.sh` to publish the package as a
  git-URL UPM release.
- Wired the package into `unity/SampleGame` (`AlogameSDKDemo.cs`) so API drift breaks that
  project's compile.
- `dSYMs` are excluded from the package (~49 MB); take them from `v2/release-ios/` when
  symbolicating.

### Found by running on a physical device

- **`NSUserTrackingUsageDescription` is now written unconditionally.** The SDK requests App
  Tracking Transparency during analytics init (OegSdkV2 calls
  `requestTrackingAuthorizationWithCompletionHandler:`, driven by Adjust). With no usage string
  in Info.plist that is a TCC privacy violation, and iOS terminates the process rather than
  just denying it — an immediate `SIGABRT` right after "Analytics initialized from remote
  config", with `__TCC_CRASHING_DUE_TO_PRIVACY_VIOLATION__` on the aborting thread. It is
  written before the social-login check, because a game using neither Facebook nor TikTok still
  runs Adjust. Overridable via `AlogameSDKSettings.userTrackingUsageDescription`.

  This stayed hidden until the config fix below landed: with `game_id = 0` the remote-config
  fetch failed, so Adjust never initialised and ATT was never called.

- **`oeg_config.json` is copied to the app bundle root.** The iOS SDK reads it from
  `Bundle.main` (`SdkConfig.swift`), but Unity places StreamingAssets under `Data/Raw/`, which
  that lookup does not search. A game following the Android instructions therefore booted with
  the default config — observed on device as `OEGPayment initialized for gameId: 0` and a
  remote-config failure ("Bundle ID không khớp với game đã đăng ký").

### Known issue — duplicate Objective-C classes (upstream)

On device the runtime logs ~179 distinct classes "implemented in both" the app binary and
`OegSdkV2.framework` — Adjust (48), Firebase (31), GoogleSignIn (20), GTM (12).

This is not fixable from the Unity package. `OegSdkV2.xcframework` links those dependencies
**statically** while its `.swiftinterface` still imports them, so anything doing
`import OegSdkV2` must also supply the modules, which links a second copy. Dropping the Swift
packages instead fails the build with `Unable to resolve module dependency: 'FirebaseAnalytics'`.
The fix belongs upstream: build the xcframework without absorbing its dependencies (or stop
exposing them in the module interface). No misbehaviour has been traced to it so far — the
crash that first drew attention to it turned out to be the ATT issue above — but ObjC class
duplication is a genuine hazard.

### Found by the first real Xcode export

Both only surface during an actual export, not an in-Editor compile:

- **`DebugSymbolsPath` vs stripped dSYMs.** An `.xcframework` `Info.plist` names a `dSYMs`
  folder per slice. Deleting the folders to shrink the package left the key behind, and Xcode
  failed the consuming build with `Missing path (…/ios-arm64/dSYMs)`. The key is now removed
  from both slices, and `deploy_unity_upm.sh` refuses to publish a package where the two
  disagree.
- **`AdjustSigSdk.xcframework` is no longer vendored.** The Adjust SPM package (ios_sdk v5)
  already ships it, so having both produced
  `error: Multiple commands produce .../AdjustSigSdk.framework` — the collision
  `v2/ios/Package.swift` warns about. `v2/release-ios/Package.swift` still vendors it
  correctly, because that distribution declares no SPM dependencies at all.

### Verified

Built in the same Unity project the KYC package is tested in (Unity 6000.5.6f1), with both
Alogame packages installed side by side.

- **iOS: Xcode export + `xcodebuild -scheme UnityFramework` → BUILD SUCCEEDED.**
  `_AlogameUnity_Setup` and `_AlogameUnity_SendToNative` are exported from the built
  `UnityFramework` binary (`nm -gU`) — the exact symbols `IosBridgeTransport.cs` binds — and
  the build contains zero Egret references, confirming the `#if OEG_EGRET_HOST` split.
  `SWIFT_VERSION`, `LD_RUNPATH_SEARCH_PATHS`, all three SPM package references and the embed
  phase are present in the generated `project.pbxproj`. Device and simulator exports each
  select their own slice.
- **Android: full IL2CPP `.apk` builds (48.6 MB).** `vn/oeg/sdk/bridge/OEGBridge`,
  `com/alogame/unity/AlogameUnityBridge`, Retrofit, Credential Manager, Adjust and Billing are
  all present in the dex — so the injected coordinates really do resolve and dex, not just
  appear in `build.gradle`.
- Coexists with `com.alogame.kycsdk`: its Gradle hook correctly detects `kotlin-stdlib` is
  already declared and skips, and both frameworks embed without collision.

### Verified on device

iPhone 13 Pro, iOS 26, ad-hoc signed, `game_id 53` / `debug_env: true`:

```
[IAP]      OEGPayment initialized for gameId: 53
[NETWORK]  POST https://api-sdk.dev.alogame.vn/v2/config → 201 success
[GENERAL]  Remote config fetched successfully
[TRACKING] OEGAnalytics initialized (Adjust sandbox)
[GENERAL]  Analytics initialized from remote config (Adjust + Firebase)
```

So the full path — C# → `AlogameUnityBridge.swift` (`@_cdecl`) → `OEGBridge.setupHeadless` →
`OegSdkCore` → network — runs on real hardware, and the app stays up. `com.alogame.kycsdk` is
installed in the same project and initialises alongside it.

### Still to verify

- Android on a physical device (builds and dexes; no device was available).
- The interactive flows — login, playNow, purchase, floating button. Only SDK bootstrap has
  been exercised end-to-end so far.
- Firebase features need a `GoogleService-Info.plist`; without one the tracker self-no-ops
  ("Firebase Analytics disabled — no GoogleService-Info.plist; tracker is no-op").
