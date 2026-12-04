# Device abuse, deception, SDKs, target API and malware

Sources (fetched 2026-12-04):
- Device and Network Abuse: https://support.google.com/googleplay/android-developer/answer/9888379
- Deceptive Behavior: https://support.google.com/googleplay/android-developer/answer/9888077
- Misrepresentation: https://support.google.com/googleplay/android-developer/answer/9888689
- Target API Level Policy: https://support.google.com/googleplay/android-developer/answer/11917020
- Target API level requirements for Google Play apps: https://support.google.com/googleplay/android-developer/answer/11926878
- SDK Requirements: https://support.google.com/googleplay/android-developer/answer/13323374
- Malware: https://support.google.com/googleplay/android-developer/answer/9888380
- Mobile Unwanted Software: https://support.google.com/googleplay/android-developer/answer/9970222
- Ad Fraud: https://support.google.com/googleplay/android-developer/answer/9969955
- Unauthorized Use or Imitation of System Functionality: https://support.google.com/googleplay/android-developer/answer/9969861
- Social Engineering: https://support.google.com/googleplay/android-developer/answer/10148323
- Hostile Downloaders: https://support.google.com/googleplay/android-developer/answer/11189134
- Cross-checks: Policy announcement Oct 29 2026 (https://support.google.com/googleplay/android-developer/answer/18100766), Policy Deadlines (https://support.google.com/googleplay/android-developer/answer/12253906), consolidated Developer Program Policy, effective Oct 29 2026 (https://support.google.com/googleplay/android-developer/answer/17190352)

How to use: every policy here also binds third-party SDKs bundled in the app. "Audit signals" are heuristics for finding candidate problems in source; a hit is a lead to verify, not a verdict. The "Key Considerations" tables and summaries on these pages are Google's overviews; the "Full Policy" text wins on conflict.

---

## Device and Network Abuse
https://support.google.com/googleplay/android-developer/answer/9888379

**Rules**
- No app (or bundled third-party SDK) may interfere with, disrupt, damage, or access without authorization: the user's device, other devices or computers, servers, networks, APIs, services, other apps on the device, any Google service, or an authorized carrier's network.
- Must comply with the default Android system optimization requirements in the Core App Quality guidelines for Google Play.
- **Self-update ban:** an app distributed via Play may not modify, replace, or update itself by any method other than Google Play's update mechanism.
- **Executable code download ban:** may not download executable code (such as dex, JAR, .so files) from any source other than Google Play. Exception: code that runs in a virtual machine or interpreter that gives only indirect access to Android APIs (such as JavaScript in a WebView or browser).
- Interpreted languages (JavaScript, Python, Lua, etc.) loaded at run time (not packaged with the app), by the app or an SDK, must not allow potential policy violations.
- No code that introduces or exploits security vulnerabilities (see the App Security Improvement Program for currently flagged issues).
- Proxy services for third parties are allowed only when that is the app's primary, user-facing core purpose.
- Do not bypass system power management unless eligible for allowlisting.
- Do not install other apps without the user's prior consent.
- Do not use the full-screen intent permission to force interaction with disruptive ads or notifications.
- Must comply with the Foreground Services policy (below).

**Foreground Services (FGS) sub-policy**
- Apps targeting Android 14+ must declare a valid foreground service type for every foreground service and declare the matching FGS permission (e.g. map geolocation needs `FOREGROUND_SERVICE_LOCATION`).
- An FGS permission may be declared only if the use is all of: beneficial to the user and relevant to core functionality; user-initiated or user-perceptible (audio playback, casting, accurate and clear notification, user request to upload a photo); stoppable by the user; cannot be interrupted or deferred by the system without breaking the experience (e.g. a phone call must start immediately); runs only as long as needed.
- Exempt from those criteria: FGS types `systemExempted` and `shortService`; type `dataSync` only when using Play Asset Delivery features.
- Targeting Android 14+: submit a Play Console declaration describing each FGS permission's use case (description, user impact, demo video), with the correct FGS type selected.
- Do not use an FGS where system scheduling would not break the experience; consider WorkManager.
- Deadline cross-check (12253906): geofencing is removed as an approved FGS use case on 2027-01-27; use the Geofence API.

**User-initiated data transfer jobs sub-policy**
- The API may be used only if the transfer is initiated by the user, is a network data transfer, and runs only as long as needed to complete it. No automatic starts, no non-network work.

**FLAG_SECURE sub-policy**
- All Play apps must respect other apps' `FLAG_SECURE`; must not facilitate or create workarounds that bypass it (it blocks screenshots and non-secure display of sensitive UI).
- Exemption: apps that qualify as an Accessibility Tool, as long as they do not transmit, save, or cache FLAG_SECURE-protected content for access outside the user's device.

**On-device Android containers sub-policy**
- `REQUIRE_SECURE_ENV` is a manifest flag an app can declare to say it must not run inside on-device Android container apps (environments that simulate all or part of Android).
- Container apps must: review manifests of apps they intend to load for this flag; not load apps that declare it; not act as a proxy by intercepting or calling device APIs so apps appear installed in the container; not facilitate or create workarounds (e.g. loading an older version of an app that lacks the flag).

**Examples of violations**
- Blocking or interfering with another app's ads.
- Game cheats that affect the gameplay of other apps.
- Facilitating or instructing how to hack services, software or hardware, or circumvent security protections.
- Using a service or API in violation of its terms of service.
- Bypassing power management without allowlist eligibility.
- Proxy services for third parties when proxying is not the primary user-facing purpose.
- App or SDK downloading dex or native code from outside Google Play.
- Installing other apps without prior consent.
- Linking to or facilitating distribution or installation of malicious software.
- App or SDK WebView with an added JavaScript interface that loads untrusted content (e.g. `http://` URL) or unverified URLs from untrusted sources (e.g. URLs from untrusted Intents).
- Full-screen intent used to force interaction with disruptive ads or notifications.
- Circumventing sandbox protections to derive user activity or identity from other apps.

**Audit signals (heuristic)**
- Dynamic code loading: `DexClassLoader`, `PathClassLoader`, `InMemoryDexClassLoader`, `BaseDexClassLoader`, `dalvik.system.DexFile`, `System.load(` with a path under `filesDir`/`cacheDir`/external storage, `System.loadLibrary` after a download, reflection over freshly written `.dex`/`.jar`/`.so`/`.apk` files. Check where the bytes come from; bundled assets and Play Feature Delivery (`SplitInstallManager`) are fine, network sources are not.
- Self-update outside Play: code that downloads an `.apk` and launches `ACTION_INSTALL_PACKAGE` / `ACTION_VIEW` with `application/vnd.android.package-archive`, `PackageInstaller.Session` usage, `REQUEST_INSTALL_PACKAGES` in the manifest, "update available, download" dialogs pointing at a private URL. Play In-App Updates (`com.google.android.play:app-update`) is the compliant path.
- Remote scripting: Lua/Python/JS engines (LuaJ, Chaquopy, Rhino, QuickJS, J2V8, Duktape, React Native CodePush-style OTA bundles) fetched at run time; check that downloaded scripts cannot add features beyond the reviewed app.
- WebView bridges: `addJavascriptInterface` on a WebView that loads `http://` URLs, URLs from `getIntent()` extras/deep links without allowlisting, or `setAllowUniversalAccessFromFileURLs(true)`; `usesCleartextTraffic="true"` or permissive `network_security_config`.
- Power management: `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` permission or `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` intent without a qualifying use case; wake-lock abuse.
- Proxy/traffic: residential-proxy or "bandwidth sharing" SDKs (names containing proxy, peer, bandwidth, monetize-traffic), `VpnService` subclasses. Note: VpnService rules sit in the Permissions policy (consolidated policy "VPN Service": VPN must be core functionality or an allowed exception, documented in the listing, encrypted to the tunnel endpoint, and never used to collect data without disclosure or to redirect/manipulate other apps' traffic for monetization).
- Full-screen intents: `USE_FULL_SCREEN_INTENT` + `setFullScreenIntent(` used for ads or promos rather than calls/alarms.
- FGS: every `<service>` with `android:foregroundServiceType`, matching `FOREGROUND_SERVICE_*` permissions, `startForeground(` calls; flag services that run indefinitely, start without user action, or use `dataSync` without Play Asset Delivery. Look for location-type FGS used for geofencing.
- User-initiated jobs: `JobInfo.Builder.setUserInitiated(true)` / `RUN_USER_INITIATED_JOBS` started from background triggers.
- FLAG_SECURE bypass: screen capture via `MediaProjection` or accessibility services that persist or upload captured frames of other apps.
- Interference: `KILL_BACKGROUND_PROCESSES` / `killBackgroundProcesses`, ad-blocking of other apps, accessibility services that click inside other apps, game-cheat or memory-editing code, `PACKAGE_USAGE_STATS` used to infer other apps' activity.
- Silent installs: `INSTALL_PACKAGES`, `PackageInstaller` without a user-visible confirm step.

---

## Deceptive Behavior
https://support.google.com/googleplay/android-developer/answer/9888077

**Rules (core)**
- No deceiving users or enabling dishonest behavior, including apps determined to be functionally impossible.
- Accurate disclosure, description, and images/video of functionality in all metadata.
- No mimicking functionality or warnings from the OS or other apps.
- Device settings changes only with user knowledge and consent, and reversible by the user.
- **Review manipulation:** attempts to manipulate Play review processes, including misleading reviewers about the purpose and functionality of the app, are strictly prohibited. The Oct 29 2026 announcement lists this as a clarification ("developers and apps cannot engage in behaviors that manipulate the app review process"); enforcement standards unchanged.

**1. Misleading claims**
- No false or misleading information or claims in description, title, icon, or screenshots.
- No claiming impossible functionality, even framed as prank, fake, or joke.
- Correct category and content rating.
- No demonstrably deceptive or false content that may interfere with voting processes or about election outcomes.
- No false claims of government affiliation or of providing/facilitating government services without authorization.
- No falsely claiming to be the official app of an established entity ("Official" in a title needs the necessary permissions or rights).

**2. Deceptive device settings changes**
- 2.1 No changes to device settings or features outside the app without user knowledge and consent. Settings and features include system and browser settings, bookmarks, shortcuts, icons, widgets, and the presentation of apps on the home screen.
- 2.2.1 Consented changes must be easily reversible.
- 2.2.2 No apps or ads modifying settings/features as a service to third parties or for advertising.
- 2.2.3 No misleading users into removing or disabling third-party apps or modifying settings/features.
- 2.2.4 No encouraging or incentivizing users to remove/disable third-party apps or modify settings/features unless part of a verifiable security service.

**3. Enabling dishonest behavior**
- 3.1 No apps that help users mislead others or are functionally deceptive, including generating or facilitating generation of ID cards, social security numbers, passports, diplomas, credit cards, bank accounts, driver's licenses. Must perform as reasonably and accurately expected.
- 3.2 Additional resources (e.g. game assets) may be downloaded only if necessary for use of the app; must comply with all Play policies; before the download starts, prompt the user and clearly disclose the download size.
- 3.3 Labelling an app a "prank" or "for entertainment purposes" (or synonym) does not exempt it.

**4. Manipulated media**
- 4.1 No apps that promote or help create false or misleading information via imagery, audio, video, or text; no demonstrably misleading media that may cause harm about sensitive events, politics, social issues, or matters of public concern.
- 4.2 Possible exceptions: public interest, clearly artificial images, manipulated media with user-facing disclaimers or watermarks, obvious satire or parody.
- 4.3 Manipulated media must still comply with all policies, including Restricted Content.

**5. Behavior transparency**
- Functionality must be reasonably clear; no hidden, dormant, or undocumented features.
- No techniques to evade app review. Google may require additional details.
- Key Considerations (overview): behave identically for a regular user and a Play reviewer; no features designed to activate remotely or after a time delay; no dynamically downloaded code that adds features not present at review; no detecting the review environment to hide non-compliant features; no obfuscation intended to conceal policy-violating behavior; all code including SDKs should relate to the app's stated purpose; be ready to explain features and code on request.

**Examples of violations**
- Racing-game listing that is really a block puzzle with a car picture; "antivirus" that is only a text guide; insect repellent or phone breathalyzer apps.
- Wrong category or rating.
- "Justin Bieber Official"-style titles without rights; false government affiliation.
- Apps mimicking other apps or websites to phish personal or authentication information.
- Showing unverified or real phone numbers, contacts, addresses, or PII of non-consenting individuals or entities.
- Different core functionality by geography, device parameters, or other user data that is not prominently advertised in the store listing.
- Significant changes between versions without alerting users (e.g. "What's new") and updating the listing.
- Apps that modify or obfuscate behavior during review.
- CDN downloads that do not prompt and disclose size first.
- Using public figures or sensitive-event media to advertise media-alteration features; altering clips to mimic a news broadcast with real outlet names/logos and no watermark/disclaimer; apps whose sole purpose is misleading media.
- Ads mimicking system notifications or warnings.

**Audit signals (heuristic)**
- Review evasion / cloaking: checks for emulator or test-lab environments (`Build.FINGERPRINT` contains "generic"/"robolectric", `ro.kernel.qemu`, `Settings.System "firebase.test.lab"`, Play pre-launch report device names), install-source checks (`getInstallSourceInfo`, `getInstallerPackageName`) or time/geo/IP gates that unlock features; remote-config keys like `review_mode`, `is_review`, `enable_hidden`, `unlock_after`. Any of these switching UI or features is high risk.
- Remote feature switches that turn on unlisted functionality (Firebase Remote Config / LaunchDarkly flags enabling betting, loans, VPN, webview "shell" to a different site).
- WebView "shell" apps whose start URL is server-driven and can point to a different product than the listing.
- Settings changes: `WRITE_SETTINGS`, `Settings.System.putString`, `INSTALL_SHORTCUT`, `ShortcutManager.requestPinShortcut`, `WallpaperManager`, `RoleManager` / default-launcher or default-browser requests, homepage/search-engine changes; check consent UI and an undo path.
- Asset downloads: large post-install downloads (OBB, CDN, asset packs outside Play Asset Delivery) without a size-disclosure prompt.
- Document generators: string resources or templates for IDs, passports, diplomas, licenses, credit/bank card numbers (Luhn generators).
- Prank/fake features: "scanner" features using camera/fingerprint for impossible functions (lie detector, breathalyzer, X-ray, repellent).
- Media tools: face-swap/voice-clone features without a watermark or disclaimer; templates using news-outlet logos.
- Compare listing text and screenshots (fastlane `metadata/android/**`, Play Console exports) against actual features, category, and region-specific code paths.

---

## Misrepresentation
https://support.google.com/googleplay/android-developer/answer/9888689

**Rules**
- No apps or developer accounts that impersonate any person or organization, or that misrepresent or conceal their ownership or primary purpose.
- No coordinated activity to mislead users, including misrepresenting or concealing country of origin while directing content at users in another country.
- No coordinating with other apps, sites, developers, or accounts to conceal or misrepresent developer or app identity or other material details where content relates to politics, social issues, or matters of public concern.
- Key Considerations: accurate developer name, organization, contact info, country/location; title, icon, description honestly represent purpose; extra transparency about identity and affiliations for political/social content.

**Examples of violations**
- None listed on the page beyond the rules above (impersonation; hidden ownership or purpose; false country of origin aimed at another country's users; coordinated identity concealment on political/social content).

**Audit signals (heuristic)**
- Mismatch between `applicationId`/package namespace, signing certificate owner, privacy-policy entity, and developer name in metadata.
- News/political content with no ownership or "about us" disclosure; hard-coded country spoofing in locale or content-targeting code.
- Brand names, logos, or "official" in app name (`strings.xml` `app_name`, launcher icon) not owned by the developer.

---

## Target API Level Policy
https://support.google.com/googleplay/android-developer/answer/11917020 (policy) and https://support.google.com/googleplay/android-developer/answer/11926878 (exact levels)

**Rules (policy)**
- New apps and app updates MUST target an API level within one year of the latest major Android release; otherwise Play Console blocks the submission.
- Existing apps not updated that do not target an API level within two years of the latest major release are not available to new users on devices running newer Android versions. Users who already installed from Play can still discover, re-install, and use them on any OS version the app supports.
- Start migration at least 3 months before the deadline. Request extensions through Play Console.

**Exact requirements (11926878), in force since August 31, 2026**

| Form factor | New apps and app updates must target | Existing apps must target to stay visible to new users on newer OS |
|---|---|---|
| Phone/tablet (mobile) and Android Auto | Android 16 (API 36) | Android 15 (API 35) |
| Wear OS | Android 15 (API 35) | Android 14 (API 34) |
| Android Automotive OS | Android 15 (API 35) | Android 12L (API 32) |
| Android TV | Android 14 (API 34) | Android 13 (API 33) |
| Android XR | Android 14 (API 34) | Android 14 (API 34) |

- Source conflict (TV): the page's intro says TV apps at API 33 or lower lose availability, but the TV detail section and the "App availability" paragraph say an existing TV app at API 33 is compliant and only API 31 or lower loses reach. The table follows the detail sections; flag TV apps at 33 as borderline.
- Prior step (Aug 31, 2025): mobile new apps/updates API 35; Wear OS API 34; Automotive OS API 34; TV API 34.
- Existing apps below the threshold are only available on devices running an OS version the same as or lower than the app's target API level.
- **Extension:** developers could request an extension to November 1, 2026. Only non-compliant apps get a policy warning/notification; the form is on the warning/issue details page on the Policy status page in Play Console (impacted apps receive the link via Notifications). As of this fetch (2026-12-04) that extension date has passed; the page still says forms come "later this year".
- **Exception:** permanently private apps restricted to users in a specific organization and intended for internal distribution only.
- Definitions: new app = not yet published on Play; existing app = published; app update = new version submitted to replace an existing app.
- User on a newer device opening a deep link to a non-compliant listing sees that the app "was made for an older version of Android" and cannot install. Options for a non-updated app: accept reduced reach, request extension (if updating), or unpublish.
- Related, from the Oct 29 2026 announcement (other policies, not this one): Local Network permission declaration applies to apps targeting Android 17 (API 37+), deadline 2027-08-25; location button mandatory for apps targeting API 37+ from 2027-01-27. Raising targetSdk to 37 pulls these in.

**Examples of violations**
- Submitting a phone app or update with `targetSdk` 35 or lower (blocked at upload).
- Wear OS or Automotive OS update below API 35; TV or XR update below API 34.
- Existing mobile app left at API 34: hidden from new users on newer OS versions.

**Audit signals (heuristic)**
- Read `targetSdk` / `targetSdkVersion` and `compileSdk` in every app module's `build.gradle(.kts)`, `defaultConfig`, product flavors, and `buildTypes`; also version catalogs (`gradle/libs.versions.toml`), `buildSrc`/convention plugins, `gradle.properties`, and `AndroidManifest.xml` `<uses-sdk>` (overridden by Gradle, but check). Flutter: `android/app/build.gradle` (`flutter.targetSdkVersion` resolves to the Flutter SDK default; check the installed Flutter version). React Native/Expo: `android/build.gradle` ext block, `app.json`/`app.config.*` `expo-build-properties` `android.targetSdkVersion`. Unity/Cordova/Capacitor: player settings, `config.xml`, `variables.gradle`.
- Determine form factor: `<uses-feature android:name="android.hardware.type.watch">` (Wear), `android.software.leanback` / `LEANBACK_LAUNCHER` (TV), `android.hardware.type.automotive` (Automotive OS), XR features; apply the matching row.
- `compileSdk` must be at least `targetSdk`; AGP version must support it.
- When bumping target to 34+: check FGS type declarations; to 35/36: edge-to-edge enforcement and other behavior changes (outside this policy, but they cause regressions).
- Internal-only app? Confirm it is a permanently private (managed Google Play) app before relying on the exception.

---

## SDK Requirements
https://support.google.com/googleplay/android-developer/answer/13323374

**Rules**
- If you include an SDK you are responsible for ensuring its code and practices do not cause your app to violate any Play policy. Know what permissions each SDK uses, what data it collects, and why; its data collection and handling must align with your app's policy-compliant use. Bad SDK code can violate policies beyond those listed.
- **User Data:** disclose access, collection, use, handling, and sharing (including device information); ensure SDK providers do not sell personal and sensitive user data from your app, whether transferred after sending to a server or by embedded third-party code.
  - Limit access/collection/use/sharing to app and service functionality and policy-conforming purposes reasonably expected by the user; ads use must follow the Ads policy.
  - Handle data securely, including transmitting with modern cryptography (e.g. HTTPS).
  - Request runtime permissions where available before accessing permission-gated data.
  - No sale of personal and sensitive data. "Sale" = transfer to a third party for monetary consideration; user-initiated transfers (user sends a file; user joins a dedicated research study app) are not sale.
  - Where access/collection/use/sharing may be outside user expectation, meet Prominent Disclosure and Consent requirements.
  - If an SDK is designed to collect personal and sensitive data by default, you must, within 2 weeks of a Google Play request (or a longer period if the request allows), provide sufficient evidence that the app meets Prominent Disclosure and Consent for that SDK's data handling.
- **Persistent device identifiers** (IMEI, IMSI, SIM serial, etc.) may not be linked to other personal and sensitive data or resettable identifiers except for telephony linked to a SIM identity (e.g. wifi calling tied to a carrier account) and enterprise device management apps in device owner mode; those uses must be prominently disclosed. See Ads policy for Advertising ID.
- **Apps targeting children** may only include SDKs self-certified for child-directed services (Families Self-Certified Ads SDK Program). Oct 29 2026 announcement: new applicants can now join; list of participating SDKs and certified versions is in the Help Center and SDK Index.
- **Data safety section:** must be clear, accurate, and current for every app, including data collected or handled via third-party libraries or SDKs; consistent with the privacy policy.
- **Permissions and sensitive APIs:** request only what is needed for current features promoted in the listing; no use for undisclosed, unimplemented, or disallowed purposes; data from such permissions/APIs may never be sold or shared to facilitate sale.
- **Malware, Spyware, Mobile Unwanted Software, Device and Network Abuse, Deceptive Behavior** all apply to SDK code (see those sections).

**Examples of SDK-caused violations**
- User data: SDK collects personal/sensitive data without treating it under User Data rules (handling, sale ban, disclosure/consent); SDK collects such data by default without prominent disclosure/consent; "anti-fraud only" SDK that also shares data with third parties for ads or analytics; SDK transmits installed-packages list without prominent disclosure and/or privacy-policy coverage.
- Identifiers: SDK linking IMEI and location; SDK connecting AAID to persistent device identifiers for ads or analytics; SDK connecting AAID and email for analytics.
- Permissions: SDK requests background location for an unallowed or undisclosed purpose; SDK transmits IMEI from `READ_PHONE_STATE` without consent.
- Malware: SDK from providers distributing malicious software; violating the permissions model or stealing credentials (e.g. OAuth tokens) from other apps; abusing features to prevent uninstall or stop; disabling SELinux; gaining elevated privileges by accessing device data for an undisclosed purpose; tricking users into subscribing or purchasing via phone bill. Rooting without permission = rooting app.
- Spyware: SDK transmitting audio or call-recording data unrelated to compliant functionality; SDK transmitting data off device unexpectedly or without notice/consent.
- MUwS: ad fraud, social engineering, data collection (cf. Spyware), restricted permissions abuse.
- Device and Network Abuse: proxy services when not the app's core purpose; SDK downloading dex/native code from outside Play; SDK WebView with JavaScript interface loading untrusted/unverified URLs; SDK with code that updates its own APK; SDK downloading files over an insecure connection; SDK that downloads or installs apps from unknown sources outside Play; SDK using foreground services without an appropriate use case; SDK using FGS for a compliant reason but not declared in the app's manifest.
- Deceptive Behavior: SDK using techniques to evade app review.

**Audit signals (heuristic)**
- Build the SDK inventory: `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`, version catalogs, `implementation`/`api` lines, local `.aar`/`.jar` in `libs/`, Flutter `pubspec.yaml`/`pubspec.lock`, React Native `package.json` + autolinked native modules, Unity `Plugins/Android`, Cordova/Capacitor plugins. Check each against Google Play SDK Index for policy flags and outdated versions.
- Merged manifest (`app/build/intermediates/merged_manifests/**/AndroidManifest.xml` or Android Studio "Merged Manifest") to see permissions, services, receivers, and providers SDKs inject: `READ_PHONE_STATE`, `ACCESS_BACKGROUND_LOCATION`, `QUERY_ALL_PACKAGES`, `REQUEST_INSTALL_PACKAGES`, `SYSTEM_ALERT_WINDOW`, `RECORD_AUDIO`, `BIND_ACCESSIBILITY_SERVICE`, FGS services. Use `tools:node="remove"` only when the feature is truly unused.
- Identifiers: calls to `getImei`, `getDeviceId`, `getSubscriberId`, `getSimSerialNumber`, `Build.getSerial`, `Settings.Secure.ANDROID_ID` alongside `AdvertisingIdClient`, email, or location in the same payload.
- Installed-apps harvesting: `getInstalledPackages`/`getInstalledApplications`/`queryIntentActivities` sent over the network.
- Child-directed apps (Families): every ads/analytics SDK must be on the self-certified list at a certified version.
- Data safety: compare SDK data collection (from SDK docs/Index) with the declared Data safety form and privacy policy.
- Consent: SDK initialization before consent UI (`MobileAds.initialize`, analytics `init` in `Application.onCreate` with no consent gate).
- Insecure transport: `http://` endpoints in SDK config, `TrustManager` that accepts all certs, `HostnameVerifier` returning true.

---

## Malware
https://support.google.com/googleplay/android-developer/answer/9888380

**Rules**
- Malware is any code that could put a user, the user's data, or a device at risk. Includes but is not limited to Potentially Harmful Applications (PHAs), binaries, or framework modifications (trojans, phishing, spyware, etc.); categories are continuously updated. Applies to bundled third-party code.
- Typical objectives: compromise device integrity; gain control of the device; enable remote-controlled operations for an attacker; transmit personal data or credentials off device without adequate disclosure and consent; spread spam or commands to other devices/networks; defraud the user.
- Code can be flagged even if not intended to be harmful, if it clearly poses a risk to some or all Android devices/users (risk varies by OS version, e.g. deprecated APIs).

**Categories**
- **Backdoors:** code allowing unwanted, potentially harmful, remote-controlled operations that would put the code in another malware category if executed automatically. A subset may be treated by Play Protect as a vulnerability. Classification depends on behavior: dynamic code loading that then extracts text messages = backdoor malware; arbitrary code execution with no evidence of malicious intent = vulnerability the developer must patch.
- **Billing fraud:** code that automatically charges the user in an intentionally deceptive way.
  - SMS fraud: premium SMS without consent, or disguising SMS activity by hiding disclosure agreements or operator messages about charges/subscriptions; also partial hiding, unreadable disclosures, conditional suppression of operator SMS.
  - Call fraud: calls to premium numbers without consent.
  - Toll fraud: tricking users into subscribing/purchasing via the phone bill (any billing except premium SMS and calls: direct carrier billing, WAP, mobile airtime transfer). WAP fraud includes clicks on a silently loaded, transparent WebView that start a recurring subscription, often with the confirmation SMS or email hijacked.
- **Stalkerware:** code that collects personal or sensitive data and transmits it to a third party (enterprise or another individual) for monitoring. Only apps exclusively designed and marketed for parents monitoring children or enterprise monitoring of individual employees are acceptable, and only if they: are not presented as spying/secret surveillance; do not hide or cloak tracking or mislead about it; show a persistent notification while running and a unique identifying icon; disclose monitoring/tracking in the Play description; provide no means (app or listing) to activate violating functionality, e.g. linking to a non-compliant APK outside Play; comply with applicable laws (developer solely responsible). Must declare the `IsMonitoringTool` metadata flag in the manifest. Cannot be used to track anyone else (e.g. a spouse) even with knowledge and permission and even with a persistent notification. Must meet User Data prominent disclosure and consent.
- **Denial of Service:** code that, without user knowledge, executes or participates in a (D)DoS attack, e.g. high volumes of HTTP requests to overload remote servers.
- **Hostile downloaders:** see the dedicated section. Note the Malware page phrases this with "PHAs" while the standalone page and its own summary use "MUwS".
- **Non-Android threat:** components harmful to other platforms even if harmless to Android.
- **Phishing:** code that pretends to come from a trustworthy source, requests authentication credentials or billing information, and sends them to a third party; also code intercepting credentials in transit. Common targets: banking credentials, card numbers, social and game account credentials.
- **Elevated privilege abuse:** breaking the app sandbox, gaining elevated privileges, or changing/disabling access to core security functions. Examples: violating the permissions model or stealing credentials (e.g. OAuth tokens) from other apps; abusing features to prevent uninstall or stop; disabling SELinux. Privilege escalation that roots without user permission = rooting app.
- **Ransomware:** taking partial or extensive control of the device or data and demanding payment or an action to release it: locking the user out, encrypting data for ransom, using device policy manager features to block removal. Possible exclusion: code distributed with the device whose primary purpose is subsidized device management, if it meets secure lock/management and disclosure/consent requirements.
- **Rooting:** non-malicious rooting apps tell the user in advance and do nothing else harmful; malicious ones root without telling, or tell but also perform other PHA behavior.
- **Spam:** sending unsolicited messages to the user's contacts or using the device as an email spam relay.
- **Spyware:** code or behavior that collects, exfiltrates, or shares user or device data not related to policy-compliant functionality; also spying or exfiltration without adequate notice or consent. Consent or disclosure does not cure collection unrelated to compliant functionality.
- **Trojan:** benign-looking code (e.g. a game) with a hidden harmful component, e.g. sending premium SMS in the background.
- **Uncommon apps:** new or rare apps Play Protect cannot yet clear as safe; not necessarily harmful but needs further review. Do not hide functionality, use obfuscated code, or unverified libraries.
- **Riskware:** apps using evasion techniques (obfuscation, dynamic code loading, cloaking) to serve different or fake functionality, masking as legitimate apps to appear innocuous to stores and users. Similar to Trojan; differs in the evasion technique.

**Examples of violations**
- Recording audio or calls; stealing app data; SDK transmitting data off device unexpectedly.
- Game sending premium SMS in background; hidden WebView WAP subscription with intercepted confirmation SMS.
- Stealing OAuth tokens from other apps; disabling SELinux; device-admin abuse to block uninstall.
- Encrypting user files and demanding payment.
- Rooting without telling the user.
- Dynamically loaded code that reads SMS (backdoor).
- Monitoring app marketed for tracking a partner, hidden icon, no persistent notification, or linking to an off-Play APK.

**Audit signals (heuristic)**
- Remote command handling: FCM/push or socket messages whose payload is executed (`Runtime.getRuntime().exec`, `ProcessBuilder`, reflection by class/method name from server data, `eval` in WebView), shell commands like `su`, `pm install`, `setenforce 0`.
- Obfuscated payloads: encrypted blobs in `assets/`/`res/raw` decrypted at runtime (AES/XOR then `DexClassLoader`), packers/protectors, string encryption around network or SMS code, native libs that `dlopen` downloaded files.
- Billing: `SEND_SMS`, `SmsManager.sendTextMessage` to short codes, `CALL_PHONE` with premium numbers, `RECEIVE_SMS`/`NotificationListenerService` that deletes or hides carrier messages, invisible WebViews (`alpha 0`, size 0, offscreen) that run `performClick` or JS `click()` on carrier pages, `TelephonyManager.getNetworkOperator` gating subscription flows.
- Stalkerware/spyware: `RECORD_AUDIO` + background recording, call recording, `READ_SMS`, `READ_CALL_LOG`, `READ_CONTACTS`, location, screenshots, keystroke capture via accessibility, uploaded to a server; hidden launcher icon (`setComponentEnabledSetting` disabling the launcher activity); missing persistent notification; missing `isMonitoringTool` meta-data for parental/enterprise monitors.
- Elevated privilege: `BIND_DEVICE_ADMIN` / `DevicePolicyManager` used to block uninstall or lock device, `lockNow`/`resetPassword`, accessibility service that blocks the uninstall screen or Settings, root checks followed by `su` commands, reading other apps' private data or `AccountManager` tokens.
- Ransomware: bulk file encryption of external storage, lock-screen overlays demanding payment.
- DoS/spam: loops issuing many HTTP requests to third-party hosts, remotely configured target lists; sending SMS or email to contacts without user action.
- Phishing: login screens styled as banks, Google, or social apps that post credentials to your own server; overlays drawn over other apps' login screens.
- Riskware: different UI or features when on emulator/reviewer devices, region or time-bombed feature unlocks, server-switched WebView content.

---

## Mobile Unwanted Software
https://support.google.com/googleplay/android-developer/answer/9970222

**Rules**
- Builds on Google's Unwanted Software policy. Common traits of unwanted software: deceptive value proposition; tricks users into installing or piggybacks on another program's installation; does not disclose principal and significant functions; affects the system unexpectedly; collects or transmits private information without the user's knowledge or without secure handling (e.g. HTTPS); bundled with other software whose presence is not disclosed.
- **Transparent behavior and clear disclosures:** deliver all promised functionality; be clear about functionality and objectives; explicitly explain system changes and let users review and approve significant installation options and changes; do not misrepresent device state (e.g. claiming a critical security state or virus infection); no invalid activity to increase ad traffic or conversions; no impersonating another developer, company, entity, or app, or implying relation/authorization that does not exist. Example violations: Ad Fraud, Social Engineering.
- **Protect user data and privacy:** be transparent about access, use, collection, sharing; comply with User Data, Permissions and APIs, Spyware, SDK Requirements. Do not request or deceive users into turning off device security protections such as Google Play Protect; e.g. no extra features or rewards in exchange for turning off Play Protect.
- **Do not harm the mobile experience:** no ads shown in unexpected ways, including impairing device functions or displaying outside the triggering app without being easily dismissable and having adequate consent and attribution; do not interfere with other apps or device usability; uninstall must be clear; do not mimic OS or other apps' prompts; do not suppress alerts from other apps or the OS, notably those informing the user of OS changes. Example violations: Disruptive ads, Unauthorized Use or Imitation of System Functionality.
- Disclose all bundled software.

**Examples of violations**
- Fake "your phone is infected" or "critical security" warnings to push a cleaner.
- Rewarding users for disabling Play Protect.
- Out-of-app ads that are not easily dismissable or lack consent/attribution.
- Suppressing OS update notifications; mimicking system dialogs.
- Bundled, undisclosed software; hard-to-find uninstall.

**Audit signals (heuristic)**
- Strings like "virus detected", "phone infected", "battery damaged", "memory full", "critical" in cleaner/booster/antivirus UIs; scare-style notifications.
- Any copy or flow mentioning Play Protect, "disable protection", "Verify apps" settings intents.
- Out-of-app ads: `SYSTEM_ALERT_WINDOW` (`TYPE_APPLICATION_OVERLAY`), ads triggered from `BroadcastReceiver`s for `USER_PRESENT`, `SCREEN_ON`, `ACTION_POWER_CONNECTED`, `PACKAGE_ADDED`, or from lock screen activities (`showWhenLocked`, `FLAG_SHOW_WHEN_LOCKED`).
- Notification suppression: `NotificationListenerService.cancelNotification` for other packages.
- Hidden launcher icon or disabled `MAIN/LAUNCHER` component after first run (hampers uninstall).
- Bundled APKs in `assets/` installed via `PackageInstaller`.
- Cleartext transmission of personal data (`http://`, `cleartextTrafficPermitted`).

---

## Ad Fraud
https://support.google.com/googleplay/android-developer/answer/9969955

**Rules**
- Ad fraud is strictly prohibited: ad interactions generated to trick an ad network into believing traffic reflects authentic user interest (a form of invalid traffic). May result from disallowed implementations: hidden ads, automatic clicks, altering or modifying information, non-human actions (spiders, bots), or human activity designed to produce invalid traffic.
- Key Considerations: ads visible and rendered within the app interface; clicks only from genuine intentional interactions; accurately represent app identity to ad networks (package name, device type, inventory); no implementations that trick or incentivize accidental clicks; no pop-ups when the user is not in the app.

**Examples of violations**
- Rendering ads not visible to the user.
- Automatically generating ad clicks, or equivalent network traffic, to obtain click credit.
- Sending fake install-attribution clicks for installs not from the sender's network.
- Popping up ads when the user is not in the app interface.
- Misrepresenting inventory: telling networks it runs on iOS when on Android; misrepresenting the monetized package name.

**Audit signals (heuristic)**
- Ad views with `visibility=GONE/INVISIBLE`, `alpha=0`, 0/1px size, offscreen positioning, stacked ads, or ads loaded in hidden WebViews or background services.
- Programmatic clicks on ad views: `performClick()`, `dispatchTouchEvent`/`MotionEvent.obtain` aimed at ad containers, JS `click()` in ad WebViews, accessibility-driven clicks; timers that refresh or click ads.
- Ad requests from `Service`/`WorkManager`/`BroadcastReceiver` while the app is backgrounded; interstitials launched on unlock, charging, or app-install broadcasts.
- Custom user-agent strings (iOS UA on Android), overridden `packageName`/bundle ID in ad SDK requests, spoofed install referrer or attribution SDK calls (`trackInstall`, click injection via `PACKAGE_ADDED` listeners).
- Mediation/adapter code that rewrites request parameters.

---

## Unauthorized Use or Imitation of System Functionality
https://support.google.com/googleplay/android-developer/answer/9969861

**Rules**
- No apps or ads that mimic or interfere with system functionality such as notifications or warnings.
- System-level notifications only for the app's integral features (e.g. airline app notifying of special deals; game notifying of in-game promotions).
- Key Considerations: clearly attribute notifications to your app; do not trigger notifications promoting a different app or third-party service; do not create notifications or alerts that look like they come from the OS. See Ads policy for ad-specific examples.

**Examples of violations**
- Apps or ads delivered through a system notification or alert (system notification used to serve an ad).

**Audit signals (heuristic)**
- Notifications whose content comes from an ad SDK or promotes other apps/third parties (push-ad SDKs, "notification ads").
- Notification channel names, small icons, or titles imitating Android/Google (e.g. "System", "Android Security", "Google", "Update required", settings-gear or shield icons).
- Activities/dialogs styled as system dialogs (permission prompts, update screens, battery warnings), `Theme.DeviceDefault.Dialog` with OS-like copy, overlays via `SYSTEM_ALERT_WINDOW`.

---

## Social Engineering
https://support.google.com/googleplay/android-developer/answer/10148323

**Rules**
- No apps that pretend to be another app with the intention of deceiving users into performing actions the user intended for the original trusted app.
- Related: listed as an example violation under Mobile Unwanted Software (impersonating another developer, company, entity, or app).

**Examples of violations**
- None listed on the page (it is a single sentence). Phishing under Malware covers the credential-theft variant.

**Audit signals (heuristic)**
- App name, icon, package name, or splash closely copying another brand; login flows for third-party services that do not use the official SDK/OAuth.
- Intent filters hijacking another app's deep links or custom schemes; `<activity>` labels matching other apps.

---

## Hostile Downloaders
https://support.google.com/googleplay/android-developer/answer/11189134

**Rules**
- Hostile downloader: code that is not itself unwanted software but downloads other mobile unwanted software (MUwS).
- Code may be a hostile downloader if: there is reason to believe it was created to spread MUwS and it has downloaded MUwS or contains code that could download and install apps; or at least 5% of apps it downloads are MUwS, with a minimum of 500 observed app downloads (25 observed MUwS downloads).
- Major browsers and file-sharing apps are not hostile downloaders as long as they do not drive downloads without user interaction and all software downloads are initiated by consenting users.
- The Malware page carries the same rule worded for PHAs ("downloads other PHAs", "at least 5% ... are PHAs", "All PHA downloads are initiated by consenting users").

**Examples of violations**
- None listed beyond the criteria. Key Considerations: no code that spreads MUwS; stay well below the 5% threshold (25 MUwS per 500 downloads); for browsers/file-sharing apps, no downloads without explicit user interaction.

**Audit signals (heuristic)**
- `REQUEST_INSTALL_PACKAGES`, `DownloadManager` or OkHttp downloads of `.apk`/`.xapk` files, `FileProvider` URIs passed to the package installer, `PackageInstaller.Session` code, server-controlled lists of package names/URLs to install.
- "Recommended apps" or "app wall" SDKs that install rather than link to Play listings (`market://` / `https://play.google.com/store/apps/details` links are fine).
- Browsers/file managers: confirm APK downloads only start on explicit user taps.

---

## Quick grep starter (heuristic, run from repo root)

```
rg -n "targetSdk|compileSdk|minSdk" --glob "*.gradle*" --glob "*.toml" --glob "*.properties" --glob "app.json" --glob "app.config.*"
rg -n "DexClassLoader|PathClassLoader|InMemoryDexClassLoader|DexFile|System\.load\(|loadLibrary"
rg -n "REQUEST_INSTALL_PACKAGES|PackageInstaller|vnd\.android\.package-archive|\.apk\"|ACTION_INSTALL_PACKAGE"
rg -n "addJavascriptInterface|setAllowUniversalAccessFromFileURLs|usesCleartextTraffic|cleartextTrafficPermitted"
rg -n "SYSTEM_ALERT_WINDOW|TYPE_APPLICATION_OVERLAY|USE_FULL_SCREEN_INTENT|setFullScreenIntent|showWhenLocked"
rg -n "foregroundServiceType|FOREGROUND_SERVICE_|startForeground\(|setUserInitiated"
rg -n "REQUEST_IGNORE_BATTERY_OPTIMIZATIONS|KILL_BACKGROUND_PROCESSES|BIND_DEVICE_ADMIN|BIND_ACCESSIBILITY_SERVICE|VpnService"
rg -n "SmsManager|sendTextMessage|CALL_PHONE|READ_SMS|RECORD_AUDIO|isMonitoringTool|setComponentEnabledSetting"
rg -n "performClick\(|dispatchTouchEvent|MotionEvent\.obtain" -g "*ad*"
rg -n -i "review_mode|is_review|isReviewer|firebase\.test\.lab|ro\.kernel\.qemu|getInstallerPackageName|getInstallSourceInfo"
rg -n -i "virus|infected|play protect|critical security"
rg -n "getImei|getDeviceId|getSubscriberId|getSimSerialNumber|getSerial\(|getInstalledPackages|getInstalledApplications"
```
