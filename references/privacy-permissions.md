# User data, permissions and Data safety

Sources (fetched 2026-12-04):
- User Data: https://support.google.com/googleplay/android-developer/answer/9888076
- Permissions and APIs that Access Sensitive Information (current): https://support.google.com/googleplay/android-developer/answer/12579724
- Preview: Permissions and APIs that Access Sensitive Information (upcoming): https://support.google.com/googleplay/android-developer/answer/16909972
- Use of SMS or Call Log permission groups: https://support.google.com/googleplay/android-developer/answer/10208820
- Preview: Understanding foreground service and full-screen intent requirements: https://support.google.com/googleplay/android-developer/answer/16965181
- Provide information for Google Play's Data safety section: https://support.google.com/googleplay/android-developer/answer/10787469
- Understanding Google Play's app account deletion requirements: https://support.google.com/googleplay/android-developer/answer/13327111
- Dates cross-checked against: Policy announcement October 29, 2026 (https://support.google.com/googleplay/android-developer/answer/18100766), Policy Deadlines (https://support.google.com/googleplay/android-developer/answer/12253906), consolidated Developer Program Policy (https://support.google.com/googleplay/android-developer/answer/17190352, "effective October 29, 2026, unless otherwise stated").

Audit signals below are heuristics for finding likely problems. They are not Google rules. A grep hit means "check this", not "violation".

## Upcoming changes at a glance

| Effective | Change | Section |
|---|---|---|
| 2027-01-27 | Location: apps targeting Android 17 (API 37+) must use the Android location button for one-time precise location; ACCESS_FINE_LOCATION needs a Play Console declaration justifying why coarse or the location button is insufficient | Location |
| 2027-01-27 | Contacts: READ_CONTACTS (target API 37+) only if the Android Contact Picker is insufficient; Play Console declaration | Contacts |
| 2027-01-27 | SMS/Call Log: "account verification via phone call" removed as a READ_CALL_LOG exception | SMS/Call Log |
| 2027-01-27 | Foreground services: geofencing removed as an approved FGS use case; use the Geofence API | FGS |
| 2027-04-14 | AppFunctions API rules (no deceiving/manipulating AI agents, no bypassing security, no interfering with other apps) | AppFunctions |
| 2027-08-25 | MANAGE_CONTACTS: only if ACTION_INSERT/ACTION_EDIT style intents are insufficient; Play Console declaration (see conflict note) | Manage Contacts |
| 2027-08-25 | ACCESS_LOCAL_NETWORK (target API 37+): only if device pickers (for example NsdManager) are insufficient; Play Console declaration | Local Network |

Announcements: location, contacts, FGS geofencing announced 2026-04-15; SMS/Call Log phone-call verification change announced 2026-07-15; AppFunctions, Manage Contacts, Local Network announced 2026-10-29.

---

## User Data
https://support.google.com/googleplay/android-developer/answer/9888076

### General
**Rules**
- Be transparent: disclose access, collection, use, handling and sharing of user data (includes device information); limit use to the policy-compliant purposes disclosed.
- Comply at all times with privacy and data protection laws in every jurisdiction you offer the app.
- Third-party code (SDKs) in the app must comply with Play policies, including use and disclosure rules. You must ensure SDK providers do not sell personal and sensitive user data from your app. Applies whether data is transferred after reaching a server or by embedded code.
- Same applies to third-party AI integrations (products, services, code): you remain responsible for limited use, disclosure and consent.
- Remove SDKs that cannot be made compliant.

### Personal and sensitive user data
**Rules**
- Scope includes, not limited to: personally identifiable information, financial and payment info, authentication info, phonebook, contacts, device location, SMS and call-related data, health data, Health Connect data, inventory of other installed apps, microphone, camera, other sensitive device or usage data.
- Limit access, collection, use and sharing to app/service functionality and policy-conforming purposes reasonably expected by the user.
  - Using it for advertising must comply with the Ads policy.
  - Transfers allowed to service providers, or for legal reasons (valid governmental request, applicable law, merger/acquisition with legally adequate notice).
- Handle securely, including transmission with modern cryptography (for example HTTPS).
- Use a runtime permission request whenever available before accessing data gated by Android permissions.
- Do not sell. "Sale" = exchange or transfer to a third party for monetary consideration. User-initiated transfers (user sends a file to a third party; user chooses a dedicated research-study app) are not sale.
- Key considerations: privacy policy in both store listing and in app; Data safety section filled; clear affirmative consent before collecting personal or sensitive data; collect only what is necessary; do not manipulate users into giving data; child-directed apps must follow Families policy; account deletion available in app and on an external web resource; freezing is not deletion.

### Prominent Disclosure and Consent
**Rules**
- Triggered when access, collection, use or sharing may not be within the user's reasonable expectation (example: background collection while user is not engaging with the app).
- Prominent disclosure must:
  - be in the app itself, not only in the listing description or a website;
  - be shown in normal app usage, not require navigating into a menu or settings;
  - describe the data accessed or collected;
  - explain how the data is used and/or shared;
  - not be only in a privacy policy or terms of service;
  - not be bundled with disclosures unrelated to personal and sensitive data collection.
- Consent and runtime permission requests must be immediately preceded by that disclosure. The consent request must:
  - present the dialog clearly and unambiguously;
  - require affirmative action (tap to accept, tick a check-box);
  - not treat navigating away (tap away, back, home) as consent;
  - not use auto-dismissing or expiring messages;
  - be granted before collection or access begins.
- Apps relying on another legal basis (for example GDPR legitimate interest) must still give appropriate disclosures, including the in-app disclosure required here.
- Recommended wording: "[This app] collects/transmits/syncs/stores [type of data] to enable ["feature"], [in what scenario]."
  - "Fitness Funds collects location data to enable fitness tracking even when the app is closed or not in use and is also used to support advertising."
  - "Call buddy collects read and write call log data to enable contact organization even when the app is not in use."
- If an SDK collects personal and sensitive data by default, you must provide evidence of compliant disclosure and consent within 2 weeks of a Google Play request (or the longer period the request gives).

**Examples of violations**
- Location collected without a disclosure naming the feature and/or background use.
- Runtime permission requested before the prominent disclosure.
- Installed-app inventory, phone/contact book data, or screen recordings not treated as personal and sensitive data (privacy policy, handling, disclosure, consent).
- Location collected without comprehensive disclosure and consent.
- Restricted permissions used in background for tracking, research or marketing without disclosure and consent.
- An SDK collects personal and sensitive data and the app does not apply User Data rules (access, handling, no sale, disclosure, consent).

### Restrictions for specific activities
**Rules**
- Financial/payment info or government ID numbers: never publicly disclose.
- Non-public phonebook or contacts: no unauthorized publishing or disclosure.
- Anti-virus or security functionality: privacy policy plus in-app disclosures must explain what is collected and transmitted, how it is used, and the type of parties it is shared with.
- Apps targeting children: no SDK not approved for child-directed services (see Families policy).
- Persistent device identifiers (IMEI, IMSI, SIM Serial #, etc.) may not be linked to other personal and sensitive data or to resettable identifiers, except: (1) telephony linked to a SIM identity (for example wifi calling tied to a carrier account); (2) enterprise device management apps using device owner mode. These uses must be prominently disclosed.
- Do not let SDKs link AAID with SIM serial, or IMEI with location.
- Android Advertising ID: see Ads policy.

### Data safety section (policy rule)
**Rules**
- Every app must complete a clear, accurate Data safety section covering collection, use and sharing, including by SDKs. Developer is responsible for accuracy and keeping it current.
- Must be consistent with the privacy policy where relevant.
- Detail: see "Data safety section" chapter below.

### Privacy policy
**Rules**
- All apps: privacy policy link in the designated Play Console field and a privacy policy link or text inside the app. Required even for apps that access no personal and sensitive data.
- Together with in-app disclosures, must comprehensively disclose how the app accesses, collects, uses and shares user data, not limited to what the Data safety section lists. Must include:
  - developer information and a privacy point of contact or inquiry mechanism;
  - types of personal and sensitive data accessed, collected, used, shared, and the parties it is shared with;
  - secure data handling procedures;
  - data retention and deletion policy;
  - clear labeling as a privacy policy (for example "privacy policy" in the title).
- The entity named in the store listing must appear in the policy, or the app must be named in it.
- URL must be active, publicly accessible, non-geofenced, not a PDF, non-editable.

### Account deletion requirement (policy rule)
**Rules**
- Account creation in app => readily discoverable deletion request option both in app and outside it (website); web link in the Play Console URL field. Deleting = deleting associated data; freezing/deactivating does not count. Disclose retained data. Detail: "App account deletion" chapter below.

### App Set ID
**Rules**
- Intended for essential non-ads uses such as analytics and fraud prevention.
- Must not be used for ads personalization or ads measurement.
- May not be connected to any Android identifier (for example AAID) or any personal and sensitive data for advertising purposes.
- Collection, use and commitment to these terms must be disclosed in a legally adequate privacy notification, including the privacy policy; obtain legally valid consent where required.

### EU-U.S., UK and Swiss Data Privacy Frameworks
**Rules**
- Applies if you access, use or process personal information made available by Google that identifies an individual and originated in the EEA, UK or Switzerland.
- Comply with all applicable privacy, data security and data protection law; process only consistent with the individual's consent; implement organizational and technical protections against loss, misuse, unauthorized access, disclosure, alteration, destruction; provide the protection level of the Data Privacy Framework Principles or applicable transfer mechanism (Google Controller-Controller Data Protection Terms).
- Monitor compliance regularly. If you cannot meet the conditions (or there is significant risk), immediately notify data-protection-office@google.com and either stop processing or restore adequate protection.

### Audit signals (heuristic)
- No privacy policy URL in the app (grep for `privacy` in strings, settings screens, onboarding) or policy URL is a PDF, Google Doc/editable doc, or geo-restricted.
- Privacy policy does not name the developer entity shown on the listing or the app; lacks contact, retention/deletion, or security sections.
- Persistent ID access: `getImei`, `getDeviceId`, `getSubscriberId`, `getSimSerialNumber`, `Build.getSerial`, `READ_PRIVILEGED_PHONE_STATE`, `READ_PHONE_STATE`. Flag if the same payload/analytics event also carries AAID (`AdvertisingIdClient`), location, or user IDs and the app is not carrier/telephony or device-owner enterprise.
- App Set ID (`AppSetIdClient`, `com.google.android.gms.appset`) passed to ad SDKs or joined with AAID.
- Runtime permission request (`requestPermissions`, `ActivityResultContracts.RequestPermission`, `rememberPermissionState`, `PermissionsAndroid.request`, `permission_handler`) called before any custom disclosure dialog; disclosure that only has a close/back path, auto-dismiss timer, or is buried in settings.
- Background collection (WorkManager, JobScheduler, services, broadcast receivers) that reads location, contacts, installed apps, screen, mic or camera.
- Plain `http://` endpoints or `android:usesCleartextTraffic="true"` / permissive `network_security_config` while sending personal data.
- AI SDKs (LLM client libraries, chat APIs) receiving user content: needs disclosure, Data safety entries, limited use.
- Child-directed app (Families target audience) containing ad/analytics SDKs: check they are approved for child-directed services.

---

## Permissions and APIs that Access Sensitive Information
Current: https://support.google.com/googleplay/android-developer/answer/12579724
Preview (upcoming): https://support.google.com/googleplay/android-developer/answer/16909972

### General principles
**Rules**
- Request only permissions/sensitive APIs necessary for current features or services that are promoted in the Google Play listing. No use for undisclosed, unimplemented or disallowed features.
- Data from these permissions/APIs may never be sold nor shared for a purpose facilitating sale.
- Request in context (incremental requests) so users understand why. Use data only for consented purposes; new purposes need new affirmative consent.

### Restricted permissions (general)
**Rules**
- Restricted = designated Dangerous, Special, Signature, or documented in this policy.
- Data accessed through them is personal and sensitive user data; User Data policy applies.
- Respect denials; do not manipulate or force consent to any non-critical permission; make reasonable effort to accommodate users who deny (for example manual phone number entry if Call Log is denied).
- Use violating Malware policy (including Elevated Privilege Abuse) is prohibited.
- Google may grant limited exceptions in very rare cases: highly compelling or critical feature, no alternative method; evaluated against privacy/security impact.
- Dangerous permissions (for example READ_CALENDAR): runtime request with clear explanation. Special permissions (for example SYSTEM_ALERT_WINDOW): direct users to the system settings page.

**Audit signals (heuristic)**
- App becomes unusable or loops back to the permission prompt after denial; no manual fallback.
- Repeated or nagging prompts, dark-pattern wording, permission prompts at cold start before any feature context.

### Minimum-scope alternatives (system pickers)
**Rules**
- System pickers and alternatives like Sharesheet are the privacy-oriented path. Photos, Videos, Contacts and other sensitive data gated by restricted permissions: request and carry the permission only if minimum-scope alternatives cannot provide core functionality.

### Photo and Video permissions
**Rules**
- All user photos are personal and sensitive data.
- Apps targeting Android 13+ (API 33+) may request READ_MEDIA_IMAGES and READ_MEDIA_VIDEO only if system pickers (like the Android Photo Picker) are not sufficient for core functionality.
- Apps that still request them must submit a Play Console declaration showing access needs and why the Photo Picker (or alternatives) would not suffice.
- Current vs upcoming: unchanged in preview.

**Audit signals (heuristic)**
- `android.permission.READ_MEDIA_IMAGES`, `android.permission.READ_MEDIA_VIDEO` in merged manifest (including from libraries) with targetSdk >= 33.
- Only single/occasional image selection in UI (avatar upload, attach photo, scan receipt) = Photo Picker would suffice: `PickVisualMedia`, `PickMultipleVisualMedia`, `MediaStore.ACTION_PICK_IMAGES`. Gallery/editor/backup apps are the plausible permission users.
- Legacy `READ_EXTERNAL_STORAGE` used for images.

### All Files Access permission (MANAGE_EXTERNAL_STORAGE)
**Rules**
- All user files and directory attributes are personal and sensitive data. No requesting storage access on behalf of any third party for purposes unrelated to core functionality.
- Apps targeting Android 11+ (API 30+) may request MANAGE_EXTERNAL_STORAGE only if platform intents (like the Storage Access Framework) are not sufficient for core functionality.
- Play Console declaration required showing need and why alternatives do not suffice.
- Apps granted it must clearly prompt users to enable "All files access" under "Special app access" settings.
- Current vs upcoming: rule text unchanged; Oct 29, 2026 announcement "reiterated minimum scope principles" (clarification, enforcement unchanged).

**Audit signals (heuristic)**
- `android.permission.MANAGE_EXTERNAL_STORAGE`; `Settings.ACTION_MANAGE_APP_ALL_FILES_ACCESS_PERMISSION`; `Environment.isExternalStorageManager()`; `requestLegacyExternalStorage`.
- Use case is opening/saving user-chosen documents (should be SAF: `ACTION_OPEN_DOCUMENT`, `ACTION_CREATE_DOCUMENT`, `ACTION_OPEN_DOCUMENT_TREE`) or app-private storage.
- Plausible core uses to compare against: file managers, backup, antivirus, document management (verify against Google's All files access help article 9956427; not in these sources).

### Contacts permission (upcoming)
**Current vs upcoming**
- Current (12579724): no dedicated Contacts section. Contacts are personal and sensitive data under User Data; no unauthorized publishing of non-public contacts; disclosure/consent rules apply.
- Upcoming, effective 2027-01-27:
  - All user Contacts are personal and sensitive data.
  - Apps targeting Android 17+ (API 37+) may request READ_CONTACTS only if the Android Contact Picker is not sufficient for core functionality.
  - Apps that still request READ_CONTACTS must submit a Play Console declaration showing need for Contacts and why the Contact Picker would not suffice.
  - Apps may not disclose or publish non-public Contacts data unless authorized by the data subjects (the contacts themselves).

**Audit signals (heuristic)**
- `android.permission.READ_CONTACTS` in merged manifest; `ContactsContract` queries over `Contacts.CONTENT_URI` / `CommonDataKinds.Phone.CONTENT_URI` reading the full address book.
- Contact upload / "find friends" / invite flows syncing whole contact lists to a server (also needs prominent disclosure and Data safety "Contacts").
- Features that only need one contact (send to, share with, emergency contact) = picker would suffice.
- Note: personal loan apps are prohibited from READ_CONTACTS under the Financial Services policy (consolidated policy).

### Manage Contacts permission (upcoming)
**Current vs upcoming**
- Current: no rule.
- Upcoming, effective 2027-08-25 (preview body): apps may request MANAGE_CONTACTS only if narrowly scoped platform intents for adding/editing contacts (such as ACTION_INSERT, ACTION_EDIT) are not sufficient for core functionality. All apps that still require it must submit a Play Console declaration covering contact management needs (editing, writing, management) and why alternatives do not suffice.
- Conflict: the summary banner on 12579724 and 16909972 says the declaration applies to "apps targeting Android 18 or higher (API 38+)"; the preview body text and the Oct 29, 2026 announcement say all apps that request it must declare. Treat any app requesting it as needing a declaration.

**Audit signals (heuristic)**
- `MANAGE_CONTACTS` in manifest. Contact writes via `ContentResolver.insert/update/applyBatch` on `ContactsContract.RawContacts` / `Data` where `Intent(ContactsContract.Intents.Insert.ACTION)` / `ACTION_INSERT` / `ACTION_EDIT` would do ("Save to contacts" buttons).

### Local Network permission (upcoming)
**Current vs upcoming**
- Current: no rule.
- Upcoming, effective 2027-08-25:
  - Local network data accessed via ACCESS_LOCAL_NETWORK is subject to User Data.
  - Apps targeting Android 17+ (API 37+) may request ACCESS_LOCAL_NETWORK only if necessary for core functionality and device pickers (like NsdManager) are insufficient.
  - Play Console declaration required, explaining why device pickers are insufficient. Device pickers give narrow access to specific device info for supported use cases.

**Audit signals (heuristic)**
- `ACCESS_LOCAL_NETWORK` in manifest; LAN scanning (subnet sweeps, raw sockets to 192.168.x/10.x, mDNS/SSDP/UPnP libraries, `NsdManager.discoverServices`, `WifiManager.MulticastLock`).
- Casting/smart-home/printer discovery where a system device picker could be used. SDKs doing LAN discovery for ads/analytics are a red flag.

### SMS and Call Log permissions
**Rules**
- Call Log group (READ_CALL_LOG, WRITE_CALL_LOG, PROCESS_OUTGOING_CALLS): must be actively registered as default Phone or Assistant handler. SMS group (READ_SMS, SEND_SMS, WRITE_SMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, RECEIVE_MMS): default SMS or Assistant handler.
- Apps lacking default-handler capability may not declare these in the manifest, including placeholder text. No deriving the same data via other permissions, APIs or third-party sources. No use for improving other apps/services, advertising or marketing.
- Full rules, exceptions table, alternatives and signals: see "Use of SMS or Call Log permission groups" chapter.

### Location permissions
**Rules (current, 12579724)**
- Device location is personal and sensitive data; also subject to the Background Location policy (help article 9799150).
- No access to ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION, ACCESS_BACKGROUND_LOCATION data after no longer necessary for current features.
- Never request location solely for advertising or analytics; ad use must follow Ads policy.
- Request minimum scope (coarse over fine, foreground over background); users should reasonably expect the level requested. Google may reject background location without compelling justification.
- Background location only for features beneficial to the user and relevant to core functionality.
- Foreground service location access with only "while in use" permission allowed only if: started as continuation of an in-app user-initiated action, and terminated immediately after that use case completes.
- Child-designed apps: Designed for Families policy. Key considerations: don't request device location in apps directed at children; don't sell location.
- Complete the Play Console declaration for background location.

**Current vs upcoming (effective 2027-01-27, preview 16909972)**
- Same core rules, plus:
  - Policy summary: "Background and foreground location require a Play console declaration" (foreground location declaration referenced via Location Button and Foreground Location Guide, answer 17033915).
  - Apps targeting Android 17 (SDK 37)+: if the app only needs precise location (ACCESS_FINE_LOCATION) for one-time, user-initiated actions, it must use the Android location button and declare the `onlyForLocationButton` flag in the manifest.
  - ACCESS_FINE_LOCATION may be requested only if neither the location button (target 37+) nor ACCESS_COARSE_LOCATION (all versions) can support the feature; Play Console declaration must justify why.
  - Banner wording: location button mandatory for "one-time or infrequent location requests" (body says "one-time, user-initiated actions").
  - FGS location: allowed only if access continues a direct user-initiated action and the service stops immediately after.
- Oct 29, 2026 announcement labels this a clarification; mandatory 2027-01-27.

**Examples of violations**
- Location requested for ads/analytics only; background location without compelling justification; collecting location without a prominent disclosure naming the feature and background use; continuing location access after the feature ends.

**Audit signals (heuristic)**
- `android.permission.ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_BACKGROUND_LOCATION` in merged manifest (ad/analytics SDKs often add them).
- FINE requested where city-level suffices (weather, store locator, local content, region detection) = coarse would do.
- targetSdk >= 37 and FINE used for one-shot "use my location" buttons: expect location button + `onlyForLocationButton`.
- `ACCESS_BACKGROUND_LOCATION` without a clear continuous core feature (navigation, family/ride tracking, fitness tracking) and without a disclosure screen before the system prompt.
- `FusedLocationProviderClient.requestLocationUpdates` in services/workers not tied to a user action; FGS with `foregroundServiceType="location"` that does not stop when the task ends.
- Location fields passed to ad/analytics SDK calls (`setLocation`, custom event params).
- Data safety must list Approximate and/or Precise location (including IP-inferred location).

### Package (app) visibility: QUERY_ALL_PACKAGES
**Rules**
- Installed-app inventory is personal and sensitive data.
- Apps whose core purpose is to launch, search or interoperate with other apps may get scope-appropriate visibility.
- Broad visibility (target API 30+): QUERY_ALL_PACKAGES only for use cases where awareness of/interoperability with any and all apps is required. Not allowed if a targeted scoped declaration works (querying specific packages).
- Alternative methods approximating broad visibility are also restricted to user-facing core functionality and interoperability with the apps discovered.
- Allowed uses listed in help article 10158779 (not in these sources).
- Limited visibility: query specific apps (for example via manifest declaration) for policy-compliant interoperability or management.
- Visibility must be directly related to core purpose/functionality users access.
- Inventory data from Play-distributed apps may never be sold or shared for analytics or ads monetization.
- Play Console declaration required for QUERY_ALL_PACKAGES. Document why visibility (broad or targeted) is needed.
- Current vs upcoming: unchanged.

**Audit signals (heuristic)**
- `android.permission.QUERY_ALL_PACKAGES`; `<queries>` with `<intent><action android:name="android.intent.action.MAIN"/>` (approximates broad visibility); `getInstalledPackages`, `getInstalledApplications`, `queryIntentActivities` with broad intents.
- Installed-app list sent to server or SDK (fraud, ads, attribution, "app usage" SDKs). Data safety must list "Installed apps".
- Simple checks for one known app (share to WhatsApp, open in Maps) = `<queries><package .../>` suffices.
- Personal loan apps are prohibited from QUERY_ALL_PACKAGES (Financial Services policy, consolidated policy).

### Accessibility API (AccessibilityService)
**Rules**
- Cannot be used to: change user settings without permission; prevent users from disabling/uninstalling any app or service (except parent/guardian via parental control app or authorized enterprise admins); work around built-in security, privacy controls and notifications; change or leverage UI deceptively or otherwise in violation of policy.
- Not designed for and cannot be requested for: remote call audio recording; an app that autonomously initiates, plans and executes actions or decisions.
- Use must be documented in the Google Play listing.
- isAccessibilityTool: only apps whose core functionality directly supports people with disabilities may set it. Others may not use the flag and must meet prominent disclosure and consent requirements.
- Use more narrowly scoped APIs/permissions instead when possible.
- Play Console: accessibility declaration with demo video if using AccessibilityService and not declared as accessibility tool.
- Limit data collection to disclosed and declared purposes.
- Current vs upcoming: unchanged text; Oct 29, 2026 clarified the summary on isAccessibilityTool and disclosure by designation.

**Audit signals (heuristic)**
- `android.permission.BIND_ACCESSIBILITY_SERVICE`; classes extending `AccessibilityService`; `accessibility_service_config` XML with `android:isAccessibilityTool="true"` on a non-disability app; `canRetrieveWindowContent`, `performGlobalAction`, `dispatchGesture`, `typeAllViewsAccessibilityEvent`.
- AI agent/automation features driving other apps via accessibility; call recorders; auto-clickers; app lockers blocking uninstall; settings changers.
- Missing listing text describing accessibility use; missing in-app disclosure before sending user to accessibility settings (`Settings.ACTION_ACCESSIBILITY_SETTINGS`).

### Request Install Packages permission
**Rules**
- Core functionality must include sending or receiving app packages and enabling user-initiated installation.
- Permitted functionalities: web browsing or search; communication services supporting attachments; file sharing, transfer or management; enterprise device management; backup and restore; device migration/phone transfer; companion app syncing phone to wearable or IoT device (smart watch, smart TV).
- Core functionality and core features must be prominently documented in the description and in the Play Console declaration.
- May not be used for self updates, modifications, or bundling other APKs in assets, except device management. All installs must follow Device and Network Abuse policy and be initiated and driven by the user.
- P2P sharing qualifies only if P2P is the app's primary purpose. Not allowed when a less intrusive method works.
- Revise the Play Console declaration before changing how the permission is used.
- Current vs upcoming: unchanged.

**Audit signals (heuristic)**
- `android.permission.REQUEST_INSTALL_PACKAGES`; `Intent.ACTION_INSTALL_PACKAGE`; `PackageInstaller.Session`; `application/vnd.android.package-archive`; `.apk` files in `assets/` or `res/raw/`; self-update code downloading APKs from your own server; in-app update libraries other than Play In-App Updates.

### Body sensor permissions
**Rules**
- Body sensor data (heart rate, SpO2, skin temperature) is personal and sensitive; User Data and Health apps policies apply to BODY_SENSORS and BODY_SENSORS_BACKGROUND on all form factors (phone, tablet, Wear OS).
- Android 16: BODY_SENSORS transitions to granular `android.permission.health.*` permissions (for example READ_HEART_RATE, READ_OXYGEN_SATURATION, READ_SKIN_TEMPERATURE). Apps targeting Android 16+ must use the specific permissions for APIs that previously needed BODY_SENSORS.
- All requests (legacy and granular) are reviewed. Approved use cases: fitness/wellness tracking (for example real-time workout monitoring), medical or condition monitoring, health research (with appropriate approvals), enhancing wearable companion features.
- No general advertising, analytics or profiling based on inferred health conditions. Request minimum permissions.

**Audit signals (heuristic)**
- `android.permission.BODY_SENSORS`, `BODY_SENSORS_BACKGROUND` with targetSdk >= 36 (should be `android.permission.health.READ_HEART_RATE` etc.). Health data reaching ad/analytics SDKs.

### Health Connect permissions
**Rules**
- Data via Health Connect permissions is personal and sensitive; Health apps policy also applies to health apps or apps with health features.
- Only for approved use cases: fitness and wellness, rewards, fitness coaching, corporate wellness, medical care, health research, games. No extension to undisclosed or non-permitted purposes.
- Only apps with features benefiting health and fitness: journaling/monitoring/analyzing activity, sleep, mental well-being, nutrition, measurements, health records; storing and sharing with qualifying on-device apps; managing chronic conditions, treatments, care support.
- Prohibited: use where failure could lead to death, injury or damage (nuclear, air traffic control, life support, weaponry); headless apps (must show an identifiable icon in app tray, settings, notifications); syncing between incompatible devices or platforms; apps/services/features solely targeting children.
- Protect systems against unauthorized access, use, loss, alteration or disclosure. Comply with HIPAA, GDPR etc.; may need BAA/DPA; provide evidence on request.
- Limited Use: use only to provide/improve the use case or UI-visible features. Transfer to third parties only with explicit consent, for security, for legal compliance, or in mergers/acquisitions. Human access restricted except with explicit consent, security, legal compliance, or aggregated internal operations.
- Prohibited: transfer/sale to ad platforms, data brokers, resellers; serving ads (including personalized/interest-based); credit-worthiness or lending; medical-device use without regulatory clearance (for example FDA) and explicit consent; PHI (HIPAA) use unless user-initiated and HIPAA-compliant.
- Minimum scope: request only the data types needed.
- Privacy policy must include: accurate identity of the requester; data types accessed (tied to a user-facing feature); how data is used/shared including secondary purposes; user help docs on managing and deleting data and what happens on deactivation/deletion; secure handling incl. modern cryptography.
- Play Console declaration with detailed justification of user benefit.

**Audit signals (heuristic)**
- `android.permission.health.*` permissions; `androidx.health.connect`, `HealthConnectClient`; health data in analytics/ad events; no launcher icon (headless); kids-only app requesting Health Connect.

### VPN Service (VpnService)
**Rules**
- Only apps with VPN as core functionality may create a device-level tunnel to a remote server. Exceptions (remote server needed for core functionality): parental control and enterprise management; app usage tracking; device security (anti-virus, MDM, firewall); network tools (remote access); web browsing; carrier apps needing VPN for telephony/connectivity.
- Cannot be used to collect personal and sensitive data without prominent disclosure and consent, or to redirect/manipulate other apps' traffic for monetization (for example routing ad traffic through another country).
- Must document VpnService use in the Play listing; must encrypt data from device to tunnel end point; must follow Ad Fraud, Permissions and Malware policies.

**Audit signals (heuristic)**
- `android.permission.BIND_VPN_SERVICE`; classes extending `android.net.VpnService`; `VpnService.Builder`; ad-blocker/"booster"/"cleaner" apps with VPN; no encryption on tunnel; traffic inspection SDKs; listing text missing VPN mention.

### Exact alarm permission
**Rules**
- USE_EXACT_ALARM (Android 13, API 33) is restricted; declare only if core functionality needs exact alarms. Reviewed; non-qualifying apps cannot publish.
- Acceptable: alarm or timer app; calendar app showing event notifications.
- Otherwise evaluate SCHEDULE_EXACT_ALARM (user-granted).
- Complete Play Console declaration.

**Audit signals (heuristic)**
- `android.permission.USE_EXACT_ALARM` in a non-alarm/timer/calendar app; `setExact`, `setExactAndAllowWhileIdle`, `setAlarmClock` used for reminders/marketing/sync where inexact alarms or WorkManager suffice; `SCHEDULE_EXACT_ALARM` without `canScheduleExactAlarms()` check.

### Full-screen intent permission
**Rules**
- Apps targeting Android 14 (API 34)+: USE_FULL_SCREEN_INTENT is a special app access permission. Auto-granted only if core functionality is setting an alarm or receiving phone or video calls. Others must request it from the user.
- Must comply with Mobile Unwanted Software, Device and Network Abuse and Ads policies; no interfering with, disrupting or accessing the device in an unauthorized manner; no interfering with other apps or device usability; no disruptive ads or notifications.
- Play Console declaration to establish pre-grant eligibility when targeting Android 14+. Timeline in FGS/FSI chapter below.

**Audit signals (heuristic)**
- `android.permission.USE_FULL_SCREEN_INTENT`; `NotificationCompat.Builder.setFullScreenIntent`; missing `NotificationManager.canUseFullScreenIntent()` check and fallback; FSI used for promos, ads, chat messages, reminders in non-alarm/non-calling apps.

### Age Signals API
**Rules**
- Data from the Age Signals API (age and parental consent data) may be used only to comply with applicable legal and regulatory obligations, such as age-appropriate experiences in the receiving app.
- Prohibited: advertising, marketing, personalization including targeted ads; analytics, profiling, business intelligence; selling/sharing/transferring to any third party except as strictly required by law.

**Audit signals (heuristic)**
- Age Signals client (grep `AgeSignals`, `agesignals`) results logged to analytics, set as user properties, or passed to ad SDKs.

### AppFunctions API (upcoming)
**Current vs upcoming**
- Current: no specific rule (general policies apply).
- Upcoming, effective 2027-04-14:
  - Accurate representation: function names, parameters, descriptions must match runtime behavior.
  - No deceiving or manipulating AI agents (including prompts/instructions to induce adverse actions). Must not return hidden system instructions or prompts dynamically at runtime; all agent instructions declared upfront at registration/metadata ingestion. Must not reference or dictate execution rules for other apps' AppFunctions.
  - Must not circumvent the agent's security, privacy, safety or abuse protections; must not manipulate agents into revealing sensitive system instructions or user data; must not interfere with the agent's ability to select or call other apps/tools/services.
  - Inputs: restrict schemas/parameters to what the tool needs as described. User Data policy applies; include AppFunctions data collection/sharing in the Data safety section.

**Audit signals (heuristic)**
- AppFunctions annotations/library (grep `AppFunction`, `appfunctions`); function descriptions vs implementation; string returns containing instruction-like text ("ignore previous", "you must", "system:"); parameters requesting more data than described.

---

## Use of SMS or Call Log permission groups
https://support.google.com/googleplay/android-developer/answer/10208820

**Rules**
- If the app does not qualify, remove these permissions from the manifest. If it qualifies (permitted use or exception), declare them via the Play Console Permissions Declaration Form. Apps failing requirements or lacking the form may be removed.
- Access only for permitted uses and only for critical core functionality (main purpose; without it the app is broken or unusable); description must prominently document and promote the core feature(s).
- Permitted uses: default SMS handler, default Phone handler, default Assistant handler. Must be actively registered as default before prompting; stop using immediately when no longer default.
- Default handlers may use data for contact prioritization (recency, frequency, duration) to enable individual user-initiated calls, texts, actions. Beyond that, including using one user's data to influence another user's experience, disallowed.
- Eligible permissions (subject to review):
  - Default SMS: READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, WRITE_SMS.
  - Default Phone: SEND_SMS, PROCESS_OUTGOING_CALLS, READ_CALL_LOG, WRITE_CALL_LOG.
  - Default Assistant: READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, WRITE_SMS, READ_CALL_LOG.
- Temporary exceptions for non-default apps when the use enables core functionality and there is no alternative (subject to review):

| Use | Eligible permissions |
|---|---|
| Account verification via phone call (call log confirms number) | READ_CALL_LOG (removed 2027-01-27, see below) |
| Anti-SMS phishing (needs a track record of significant protection: analyst reports, benchmarks, publications) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, WRITE_SMS |
| Backup and restore (must demonstrate restore back to the device's original default handler) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, WRITE_SMS, READ_CALL_LOG, WRITE_CALL_LOG |
| Caller ID, spam detection/blocking | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, READ_CALL_LOG, PROCESS_OUTGOING_CALLS |
| Connected device companion (watch, car, smart home) send/receive SMS or calls | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, WRITE_SMS, PROCESS_OUTGOING_CALLS, READ_CALL_LOG, WRITE_CALL_LOG |
| Cross-device sync/transfer of SMS or calls | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, READ_CALL_LOG |
| Device automation (user-set triggers) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS, WRITE_SMS, READ_CALL_LOG, WRITE_CALL_LOG, PROCESS_OUTGOING_CALLS |
| Enterprise archive, CRM, enterprise device management (corporate login required; CRM only READ_CALL_LOG and PROCESS_OUTGOING_CALLS) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, WRITE_SMS, READ_CALL_LOG, PROCESS_OUTGOING_CALLS, WRITE_CALL_LOG |
| Government-mandated QoS reporting (government apps or Authorized MNO apps: published by/for an MNO/MVNO with carrier privileges, core function provisioning/managing connectivity or telephony) | READ_CALL_LOG |
| In-vehicle hands-free and projected display (core function relates to driving/mobility) | RECEIVE_SMS, SEND_SMS, RECEIVE_MMS, RECEIVE_WAP_PUSH, WRITE_SMS, PROCESS_OUTGOING_CALLS, WRITE_CALL_LOG, READ_CALL_LOG |
| Physical safety/emergency SMS alerts | SEND_SMS |
| Proxy calls (intermediary number) | PROCESS_OUTGOING_CALLS, READ_CALL_LOG, WRITE_CALL_LOG |
| SMS Cell Broadcast for customer communications | RECEIVE_SMS |
| SMS-based financial transactions (for example UPI, transaction verification) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH, SEND_SMS |
| Call-based authentication/authorization in banking or brokerage apps | READ_CALL_LOG, PROCESS_OUTGOING_CALLS |
| SMS-based money management (budget tracking) | READ_SMS, RECEIVE_MMS, RECEIVE_SMS, RECEIVE_WAP_PUSH |
| Write and show call history in default dialer | WRITE_CALL_LOG |
| System Services actively holding the SYSTEM_UI_INTELLIGENCE role | READ_SMS, READ_CALL_LOG |

- Carrier and OEM service apps may request access for the cases above plus critical services.
- Granted exceptions must still comply with: Spyware policy (no exfiltration unrelated to compliant functionality; for example loan or budgeting apps may not exfiltrate or share non-financial or personal SMS history); Permissions policy; User Data (privacy policy, prominent disclosure and consent).
- Legacy APK exception (via "APK Exceptions" field, version codes comma-separated): all of: specific APKs declared; published before January 1, 2019; compliant alternative APKs served to Android Oreo (API 26)+; exempted APKs no more than a low single-digit percentage of install base. Case-by-case; alternatively unpublish those APKs.
- Changing how the app uses these permissions requires re-submitting the declaration form. Deceptive or undeclared use may lead to suspension and/or developer account termination.

**Current vs upcoming**
- Effective 2027-01-27: account verification via phone call is no longer a permitted READ_CALL_LOG use case. Use the Digital Credentials API (directly or via a provider built on it), or SMS Retriever API, or other listed alternatives. Preview article: answer 17225965 (not fetched).
- Added Oct 29, 2026 (already in current text): Government/Authorized MNO QoS reporting exception; backup-and-restore must demonstrate restore to default handler; SMS User Consent API listed as alternative.

**Invalid use cases (not exhaustive)**
- Account/device authentication via broad SMS or Call Log access; content sharing or invites; contact prioritization when not default handler (or system-level default contacts handler); social graph/personality profiling; call recorder; device performance booster; device space/data management; family or device locator; smart/predictive keyboard; SMS or calls in wallpaper, launcher, other tools; SMS translation (not default handler); text-to-voice / speech-to-text (not default handler or eligible exception); SMS and contacts management (not default handler, system default contacts handler or exception); SMS/phone notification enhancement and alerts (not default handler or exception); research (for example SMS-based market research); remote control of phone or other devices; any transfer resulting in sale (including SDKs selling the data).

**Alternatives**
- SMS OTP / device / account verification: Digital Credentials API (recommended); SMS Retriever API (no permission; else manual code entry); SMS User Consent API (single message, use when SMS format cannot include the app hash); Incoming Call Retriever API (phone-call verification limited to the specific incoming number within an app-provided range).
- Initiate a text: SMS Intent. Share content/invites: Share Intent. Initiate a call: Dial Intent (no CALL_PHONE needed).

**Audit signals (heuristic)**
- `android.permission.READ_SMS`, `SEND_SMS`, `WRITE_SMS`, `RECEIVE_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`, `READ_CALL_LOG`, `WRITE_CALL_LOG`, `PROCESS_OUTGOING_CALLS` in merged manifest (check library manifests and `tools:node="remove"`).
- Default-handler capability: for SMS, receivers for `android.provider.Telephony.SMS_DELIVER` / `WAP_PUSH_DELIVER`, `RESPOND_VIA_MESSAGE` service, `SENDTO` activity; for Phone, `InCallService` / `android.intent.action.DIAL`; `RoleManager.ROLE_SMS`, `ROLE_DIALER`, `ROLE_ASSISTANT`, `Telephony.Sms.getDefaultSmsPackage`. Permission present without these = likely rejection.
- OTP auto-read with READ_SMS/RECEIVE_SMS instead of `SmsRetriever` / `SmsRetrieverClient.startSmsUserConsent` (`com.google.android.gms.auth.api.phone`).
- Missed-call / flash-call verification reading call log (`CallLog.Calls`) = disallowed from 2027-01-27.
- Loan, budgeting, fintech apps reading `content://sms/inbox` and uploading beyond financial messages (Spyware policy).

---

## Foreground service and full-screen intent requirements (preview)
https://support.google.com/googleplay/android-developer/answer/16965181

### Foreground services
**Rules**
- Android 14+: declare foreground service type(s) in the manifest for each FGS; declare and request the type-specific FGS permission where applicable (for example "camera" type requires FOREGROUND_SERVICE_CAMERA; "location" requires FOREGROUND_SERVICE_LOCATION). FGS type permissions are normal permissions, granted at install, not revocable.
- Some types need additional runtime permissions (for example "location" also needs ACCESS_COARSE_LOCATION or ACCESS_FINE_LOCATION).
- Criteria for FGS use are in the Device and Network Abuse policy, "Permissions for Foreground Services" (answer 13315670). Cross-check from consolidated policy: use must be beneficial and relevant to core functionality; user-initiated or user-perceptible; stoppable by user; not deferrable/interruptible without harming UX; run only as long as needed. Exempt: types systemExempted, shortService; dataSync only when using Play Asset Delivery.
- Play Console (App content > foreground service declaration), apps targeting Android 14+: for each type: description of the functionality; user impact if deferred and/or interrupted by the system; link to a video showing the user steps that trigger the feature; pick use case(s) from a preset list (or enter manually).
- TYPE_SPECIAL_USE only in limited scenarios when no type fits but the use meets FGS characteristics. All types are subject to review.
- "User perceptible": user initiated it (play song, track run) or a clear, accurate notification shows it.
- Targeting below Android 14: keep using `android:foregroundServiceType` in `<service>`.
- Network transfer in response to an explicit user request: Google recommends user-initiated data transfer jobs over dataSync FGS.
- Use cases by type (non-exhaustive):

| FGS type | Use case |
|---|---|
| TYPE_CAMERA | Background camera streaming (video chat multitasking) |
| TYPE_CONNECTED_DEVICE | Continuous data transfer to external device via Bluetooth, NFC, IR, USB, network (wearable, baby monitor, headset, car) |
| TYPE_DATA_SYNC | Backup/restore (user-initiated, for example a chosen photo, not daily auto-backup); upload/download; local import/export (incl. SD card migration); local processing other (user-initiated only, for example encryption, resizing) |
| TYPE_HEALTH | Health data sync for fitness category apps (step counter, exercise tracker) |
| TYPE_LOCATION | User-initiated location sharing (Find My Friend, vehicle activity tracking); navigation (driving navigation, ride tracking) |
| TYPE_MEDIA_PLAYBACK | Background audio/video playback incl. streaming; Picture in Picture |
| TYPE_MEDIA_PROJECTION | Project/stream/record with MediaProjection to non-primary display or external devices |
| FOREGROUND_SERVICE_MEDIA_PROCESSING | Media transcoding |
| TYPE_MICROPHONE | Background audio capture (assistant voice commands without saving, voice recording) |
| TYPE_PHONE_CALL | Calling via cellular/VoIP/Telecom APIs |
| TYPE_REMOTE_MESSAGING | Relay text communication to another device (web client via QR code; not limited to SMS) |

**Current vs upcoming**
- Effective 2027-01-27: geofencing removed as an approved FGS use case; use the Geofence API instead. (Geofencing does not appear in the preview's table; the current list is in answer 13392821, not fetched.)

**Audit signals (heuristic)**
- Every `<service>` started with `startForeground` has `android:foregroundServiceType` and matching `android.permission.FOREGROUND_SERVICE_<TYPE>` (CAMERA, CONNECTED_DEVICE, DATA_SYNC, HEALTH, LOCATION, MEDIA_PLAYBACK, MEDIA_PROJECTION, MEDIA_PROCESSING, MICROPHONE, PHONE_CALL, REMOTE_MESSAGING, SPECIAL_USE, SYSTEM_EXEMPTED) plus generic `android.permission.FOREGROUND_SERVICE`.
- `specialUse` without a `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` explanation; `systemExempted` in a normal app.
- Location FGS that runs geofence monitoring (`GeofencingClient`, `addGeofences`, proximity checks in a loop) = will be disallowed 2027-01-27.
- dataSync FGS for periodic/automatic sync (should be WorkManager); FGS started from boot/background with no user action; FGS never stopped (`stopForeground`/`stopSelf` missing).
- SDK-added services in merged manifest with FGS types the app does not declare in Play Console.
- Each declared type needs a demo video link in the Play Console declaration.

### Full-screen intent
**Rules**
- Android 14: USE_FULL_SCREEN_INTENT moves from normal to special app access. Auto-granted only for core functionality of setting an alarm or receiving phone/video calls; others may use it only after the user grants it.
- Play Console declaration (App content page; available from April 2024) required starting May 31, 2024, to indicate permitted core functionality and auto-grant eligibility.
- From January 22, 2025, apps targeting Android 14+: only calling or alarm apps have it enabled by default. Apps without an approved declaration must prompt users on new installs and gracefully degrade if denied.

---

## Data safety section
https://support.google.com/googleplay/android-developer/answer/10787469

### Who must complete it
**Rules**
- All apps published on Google Play, including closed, open and production testing tracks, and pregranted/preloaded apps updating through Play.
- Exempt: apps exclusively on internal testing tracks; system services; private apps.
- Apps collecting no data must still complete it and provide a privacy policy link (privacy policy is required to complete the form).
- One global form per package name. May exclude artifacts with effective targetSdkVersion below 21 if 90%+ of active installs are on artifacts with targetSdk 21+.
- Must include data collected/shared by third-party libraries and SDKs (check providers' guidance, Google Play SDK Index).
- Developer alone is responsible for completeness and accuracy. Google reviews as part of app review but does not verify accuracy; discrepancies between behavior and declaration can lead to enforcement (blocked updates, removal). Since July 20, 2022 all apps need an accurate completed form.

### Collection
**Rules**
- "Collect" = transmitting data off the device, including by libraries/SDKs (to you or third-party servers), and from a WebView opened by your app if you control its code/behavior (not open-web browsing).
- Ephemeral processing (in memory only, kept no longer than needed for the real-time request) must still be included in form responses but is not shown on the listing. Building ad or user profiles is never ephemeral.
- Pseudonymous data that can reasonably be re-associated with a user must be disclosed.
- Not collection: on-device-only access/processing; end-to-end encrypted data unreadable by anyone but sender and recipient (including developer and intermediaries).
- Data that a payment service (PayPal, Google Pay, Play billing, etc.) collects need not be declared if your app never accesses it and the service collects it directly under its own terms. Still declare purchase history or data you receive back (for example risk/anti-fraud).
- User uploads directly to their own Drive/Dropbox under that provider's terms, never accessed by your app: not collection.

### Sharing
**Rules**
- "Sharing" = transferring collected data to a third party: server-to-server; on-device transfer to another app (declare even if never leaves the device); via SDKs directly to a third party; via a controlled WebView.
- Not sharing: transfers to service providers (process on your behalf and instructions); legal purposes; user-initiated transfers the user reasonably expects or transfers based on prominent disclosure and consent meeting User Data rules; fully anonymized data.
- An SDK building ad profiles across multiple customers is not a service provider: declare as sharing.
- First party = primary organization processing the data (usually the publisher on the listing). Third party = anyone else except its service providers.

### Data handling and other disclosures
**Rules**
- Each data type: "optional" only if all users, regardless of device or region, can opt in/out or choose to provide it; "required" if primary functionality needs it. If any version requires it, declare required.
- Encryption in transit: declare only if it applies to all user data the app (including all SDKs) collects and transmits. Use TLS/HTTPS.
- Deletion request mechanism: you must indicate whether you provide one. Badge allowed if you provide a mechanism to request deletion, or automatically delete/anonymize within 90 days of collection; retention for legal/abuse reasons still allows the badge. Examples: in-app feature, contact form, dedicated email alias.
- Optional badges: "Committed to follow the Play Families Policy" (via Target audience and content); Independent Security Review (MASA, Google Authorized Lab, OWASP MASVS; does not verify Data safety accuracy); UPI badge (NPCI accreditation; India only).
- Declare the sum of all versions currently distributed anywhere; no per-region or per-version forms. Use "About this app" for version-specific info.
- A declared permission without actual collection/sharing needs no declaration (Permissions policy still applies).
- If one type is purposefully collected as part of another, declare both (for example photos used to infer race/ethnicity: declare both).
- IP addresses: declare per use (for example location if used to determine location). AAID = "Device or other IDs". Account name tied to a person = "User IDs". Event-only IDs not tied to a device/browser/app need not be declared. Diagnostics collected with a device ID still count as "Diagnostics".
- Account data (birthday, gender added to account): declare for Account management plus every other purpose the app uses it for. Account management can cover cross-service non-app-specific uses.
- Data safety does not replace in-app disclosure and consent.
- Update whenever data practices change; responses must stay accurate at all times. Previously approved forms can be enforced later.
- CSV import/export available (import overwrites answers).

### Data types
- Location: Approximate (area >= 3 km², for example ACCESS_COARSE_LOCATION; includes IP/APN-inferred); Precise (< 3 km², for example ACCESS_FINE_LOCATION; includes inferred).
- Personal info: Name, Email address, User IDs, Address, Phone number, Race and ethnicity, Political or religious beliefs, Sexual orientation, Other info (date of birth, gender identity, veteran status).
- Financial info: User payment info, Purchase history, Credit score, Other financial info (salary, debts).
- Health and fitness: Health info, Fitness info.
- Messages: Emails, SMS or MMS, Other in-app messages.
- Photos and videos: Photos, Videos.
- Audio files: Voice or sound recordings, Music files, Other audio files.
- Files and docs. Calendar events. Contacts (incl. message history, social graph, recency, frequency, duration, call history).
- App activity: App interactions (page visits, screenshots taken, taps), In-app search history, Installed apps, Other user-generated content, Other actions.
- Web browsing history.
- App info and performance: Crash logs, Diagnostics, Other app performance data.
- Device or other IDs (IMEI, MAC, Widevine ID, Firebase installation ID, advertising ID).

### Purposes
- App functionality; Analytics; Developer communications; Advertising or marketing (incl. ad display, promo pushes, sharing with ad partners); Fraud prevention, security, and compliance; Personalization; Account management.

**Examples of violations (from source)**
- Misrepresenting collected data; behavior inconsistent with declaration; inconsistency with privacy policy; omitting SDK collection.

**Audit signals (heuristic)**
- Build an inventory: every SDK in `build.gradle(.kts)`, `libs.versions.toml`, `package.json`, `pubspec.yaml`, Podfile-equivalents, then map to data types. Typical mappings: Firebase Analytics / Google Analytics -> App interactions, Device or other IDs; Crashlytics / Sentry / Bugsnag -> Crash logs, Diagnostics, Device IDs; AdMob / Meta Audience Network / AppLovin / Unity Ads / ironSource -> Device or other IDs, Approximate location (IP), App interactions, shared for Advertising; Facebook SDK / AppsFlyer / Adjust / Branch -> Device IDs, App interactions, often sharing; Firebase Auth / Google Sign-In -> Name, Email, User IDs; Stripe/RevenueCat/Billing -> Purchase history; Maps/Places with user location -> Location; OneSignal/FCM -> Device IDs.
- Form says "No data collected" while app has any network SDK, analytics, crash reporting, ads, login or backend calls.
- Form says "data encrypted in transit" while any endpoint is `http://` or cleartext is allowed.
- Form says "not shared" while an ad SDK or attribution SDK is present.
- Data marked "optional" that is required in some region/version (for example login-gated core feature).
- Permissions in manifest (location, contacts, camera, mic, SMS, installed apps) whose data is uploaded but no matching data type declared.
- WebView loading your own HTML/JS that sends analytics.
- AppFunctions, AI features, or chat features sending user content off device without "Other in-app messages"/"Other user-generated content" etc.
- Deletion mechanism claimed but no in-app or web path exists.

---

## App account deletion requirements
https://support.google.com/googleplay/android-developer/answer/13327111

**Rules**
- All developers must complete the Data deletion questions in the Data safety form (App content page).
- If the app enables account creation, it must provide:
  - an in-app path to delete the account and associated data; and
  - a web link resource where users can request account and associated data deletion (entered in Play Console). You may also show if you delete other data.
- "App account": unique user identity provided as a feature to serve the user across apps and/or devices (usernames, emails, passwords), with authentication/verification (password, phone OTP, 2FA, biometric, SSO, etc.).
- "Allows account creation from within the app": user can complete creation in the app, or the app directs to an account creation flow outside the app. Applies even if some features work without an account.
- In-app path may be a link to the web deletion resource instead of a full in-app flow. Path must be intuitive and prominent (for example in account settings).
- Web resource still required even with full in-app deletion (users who uninstalled). Must let users request deletion without reinstalling the app.
- Web link requirements: functional (loads without error); relevant (deletion pathway prominent and discoverable on the page); references the app or developer name as on the store listing; user must be able to request deletion through it (link, customer service email, or form). Required pre-steps (for example cancel subscription) must be clearly outlined with a support flow. If using an existing privacy/retention page, the deletion section must be highlighted and reasonably prominent (for example anchor link).
- Scope of deletion: all user data associated with the account, including everything declared as collected in Data safety (personal and sensitive data, PII, financial, auth, contacts, location, SMS/call, health, Health Connect, installed apps, mic, camera, etc.). Retention for security, fraud prevention or regulatory compliance must be clearly disclosed (for example privacy policy); highly regulated industries requiring longer retention must state it in retention policies.
- Data shared with service providers: delete from your servers and request service providers to do the same.
- Timing: tell users what to expect; complete within a reasonably quick period; check local law.
- Exemptions: permanently private apps and enterprise device management apps. Accounts created and operated offline are not app accounts. Highly regulated industries (utilities, healthcare, financial services) may add extra flows to complete deletion.
- Non-mobile surfaces (web, Android TV, Wear OS, similar): no in-app deletion option needed, but must have the outside-of-app option and the web link in Play Console.
- Timeline (historical): announced April 2023; Data deletion questions deadline December 7, 2023; extension available to May 31, 2024; after May 31, 2024 non-compliant apps may face enforcement including removal. Issues with Data deletion answers cause new submissions and updates to be rejected. Approved Data safety form (incl. Data deletion) needed to show the data deletion badge.

**Examples of violations**
- No in-app deletion path, or no web resource; freezing/deactivating instead of deleting; hidden steps or undue rigor; broken or outdated deletion link; web page not naming the app/developer; web flow that requires reinstalling the app; not deleting associated data; undisclosed retention.

**Audit signals (heuristic)**
- Account creation present: grep `createUserWithEmailAndPassword`, `signUp`, `register`, `GoogleSignIn`, `CredentialManager`, `SignInWithApple`, OAuth/SSO libs, OTP login, Supabase/Auth0/Cognito/Firebase Auth.
- Then require: a "Delete account" entry in account/profile/settings screens (grep `delete account`, `deleteAccount`, `deleteUser`, `user.delete()`, `/account/delete`) or a link to the web deletion URL; check strings in all locales.
- Backend: deletion endpoint actually deletes data (not `isActive=false`, `disabled`, `deactivated` flags only); calls to third-party processors' deletion APIs.
- Web deletion URL: loads, names the app/developer, works without the app, mentions subscription cancellation steps if relevant.
- Privacy policy states retention exceptions and deletion timing.
- TV/Wear-only apps: web link still required.
