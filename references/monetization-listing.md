# Monetization, ads, families, store listing and quality

Sources (fetched 2026-12-04):
- Payments: https://support.google.com/googleplay/android-developer/answer/9858738
- Understanding Google Play's Payments policy (FAQ, incl. AI/agentic purchases): https://support.google.com/googleplay/android-developer/answer/10281818
- Subscriptions (current): https://support.google.com/googleplay/android-developer/answer/9900533
- Preview: Subscriptions (eligibility-based discounts): https://support.google.com/googleplay/android-developer/answer/18204939
- Ads: https://support.google.com/googleplay/android-developer/answer/9857753
- Families Self-Certified Ads SDK Program: https://support.google.com/googleplay/android-developer/answer/9900633
- Families Self-Certified Ads SDK Policy: https://support.google.com/googleplay/android-developer/answer/12918983
- Google Play Families Policies: https://support.google.com/googleplay/android-developer/answer/9893335
- App Promotion: https://support.google.com/googleplay/android-developer/answer/9899004
- Metadata: https://support.google.com/googleplay/android-developer/answer/9898842
- User Ratings, Reviews, and Installs: https://support.google.com/googleplay/android-developer/answer/9898684
- Content Ratings: https://support.google.com/googleplay/android-developer/answer/9898843
- Spam: https://support.google.com/googleplay/android-developer/answer/9899034
- Functionality, Content, and User Experience: https://support.google.com/googleplay/android-developer/answer/9898783
- Add preview assets to showcase your app (store listing asset specs): https://support.google.com/googleplay/android-developer/answer/9866151
- Choose a category and tags: https://support.google.com/googleplay/android-developer/answer/9859673
- Android Instant Apps: https://support.google.com/googleplay/android-developer/answer/9900182
- Cross-checks: Policy Deadlines https://support.google.com/googleplay/android-developer/answer/12253906 ; Policy announcement Oct 29 2026 https://support.google.com/googleplay/android-developer/answer/18100766 ; consolidated Developer Program Policy https://support.google.com/googleplay/android-developer/answer/17190352

Conventions: "Rules" and "Examples" restate the source. "Audit signals" are heuristics written for this skill, not Google text; a hit is a lead to verify, not proof of a violation.

Upcoming changes touching this file (from 12253906 / 18100766):
- 2027-01-27: Subscriptions, eligibility-based discounts (student plans etc.) must disclose eligibility criteria, verification, and post-eligibility price/benefits. Announced 2026-10-29.
- Clarification 2026-10-29 (no enforcement change): Payments policy guidance added for AI/agentic experiences that facilitate digital purchases.
- Clarification 2026-10-29: Families Self-Certified Ads SDK Program reopened to new applicants.
- Past (2026-08-26): Families policy expanded to prohibit anonymous chat apps from targeting children (now part of current Families text).

---

## Payments
URL: https://support.google.com/googleplay/android-developer/answer/9858738 (FAQ: /answer/10281818)

The policy is nine numbered sections; the text references "Section 3, 8, or 9" as the exceptions. Numbering below follows the source order.

**Rules**
1. Paid app downloads from Google Play must use Google Play's billing system (GPB).
2. In-app purchases (any app functionality, digital content or goods, for access to in-app features or services) must use GPB unless Section 3, 8 or 9 applies. Covered, not limited to:
   - Items: virtual currencies, extra lives, additional playtime, add-on items, characters, avatars.
   - Subscription services: fitness, game, dating, education, music, video, service upgrades, other content subscriptions.
   - App functionality or content: ad-free version, features not in the free version.
   - Cloud software and services: data storage, business productivity software, financial management software.
3. GPB must NOT be used when:
   - Payment is primarily for physical goods purchase/rental (groceries, clothing, housewares, electronics); physical services (transportation, cleaning, airfare, gym memberships, food delivery, tickets for live events); or remittance of a credit card or utility bill (cable, telecom).
   - Payments are peer-to-peer, online auctions, tax-exempt donations.
   - Payment is for content/services facilitating online gambling (per Real-Money Gambling, Games, and Contests policy, Gambling Apps section).
   - Product category is unacceptable under Google Payments Center Content Policies.
   - Note: Google Pay is offered in some markets for apps selling physical goods/services.
4. Except under Sections 3, 8, 9, apps may not lead users to a payment method other than GPB, including via: the Play store listing; in-app promotions about purchasable content; in-app webviews, buttons, links, messaging, ads, other calls to action; in-app UI flows incl. account creation/sign-up flows that lead out to another payment method.
5. In-app virtual currencies may only be used within the app or game title for which they were purchased.
6. Clearly and accurately inform users of terms and pricing of the app, in-app features, subscriptions. In-app pricing must match the price shown in the user-facing Play billing UI. If the Play product description refers to features needing a specific or additional charge, the listing must clearly say payment is required.
7. Randomized virtual items from a purchase (e.g. "loot boxes") must clearly disclose the odds of receiving items in advance of, and in close and timely proximity to, the purchase.
8. Developers serving users in eligible countries/regions may offer an alternative in-app billing system if enrolled in the applicable program and agreeing to its terms.
9. Developers may lead users in eligible countries/regions outside the app subject to program requirements, if enrolled and agreeing to its terms.

**Clarifications from the FAQ (10281818)**
- Applies to all categories and to Google's own apps. No cross-platform parity required. Distribution outside Play (other stores, web, preloads) needs no GPB.
- Outside the app (email etc.) you may promote other purchase options and pricing. Inside the app: no direct link to a page that could lead to alternate payment, no language encouraging buying the digital item outside the app (unless Sections 3, 8, 9). Links to administrative pages (account management, privacy policy, help center) are fine if they never lead to prohibited payment.
- Consumption-only (reader) apps allowed: nothing, digital or physical, purchasable in-app; user accesses content bought elsewhere. They may mention purchase options WITHOUT direct links, e.g. "You can purchase this book directly on our website", "Need extra lives? Head to our website to purchase more".
- Developer may refund and support customers directly. Cloud game streaming apps allowed.
- GPB should not be used for: insurance, stock trades, investment consulting, tax preparation/filing; regulated clinical services by or for a licensed healthcare provider (doctor consults, prescriptions, treatment planning); digital COVID passport apps where a government agency provides the service and assesses fees.
- GPB not required: digital goods consumable only outside any Play-distributed app (ringtones not usable in-app, web-only content, cloud-management apps without in-app storage access); in-app gift cards (eGift or mailed); earned/awarded loyalty points, incl. redeeming them for digital goods. Points or virtual currency SOLD in-app require GPB.
- Telecom/broadband/satellite/cable/managed IPTV providers may bill certain digital goods to the physical service bill, only in apps that manage that service or limit IAP to its subscribers (eligibility form).
- Alternative billing programs: India and South Korea (alternative billing alongside GPB on phones/tablets; service fee reduced by 4%, e.g. 15% becomes 11%; articles 13306652, 11222040); user choice billing pilot (12570971); EEA under DMA, in-app alternative billing (12348241) and leading users out incl. promoting offers (14372887); U.S., while the District Court order is in effect (15582165), additional alternative billing or external links for enrolled developers.
- Tips: GPB not required only if 100% goes to the creator AND no digital content/services granted (no stickers, badges, special emojis).
- 1:1 online paid services: GPB not required if between two individuals AND not replayable afterwards in any Play-distributed app (e.g. music/art lessons, personal trainer, counseling, financial guidance excluding customer support).
- Mixed SKUs: GPB required for SKUs with more digital than physical content, and for SKUs marketed as digital.
- Countries where GPB is not launched (12201481): requirement does not apply until launch.
- Login-gated apps must supply access details in Play Console App Access, or updates may be blocked / app removed.
- NFTs used for in-app purchases of digital content require GPB.
- AI/agentic: if a Play-managed app facilitates purchase of digital goods, services, content, features or functionality, the Payments policy applies across all implementations, incl. transactions initiated in a chat agent or a third-party embedded app experience or plugin.

**Current vs upcoming**
- AI/agentic guidance added 2026-10-29 as a clarification; enforcement unchanged, no deadline.

**Examples of violations** (page lists none; derived)
- Premium unlock, coins or subscription sold via Stripe/PayPal/web checkout in-app without an enrolled program; in-app link or "cheaper on our website" copy; sign-up flow routing to external payment.
- Currency usable across titles; in-app price differs from Play billing sheet; loot box without odds; physical goods charged through GPB; tip that grants a badge outside GPB.

**Audit signals (heuristic)**
- Billing library: `com.android.billingclient:billing` / `billing-ktx`, `BillingClient`, `launchBillingFlow`, `queryProductDetailsAsync`. Wrappers that use GPB: RevenueCat (`com.revenuecat.purchases`), Adapty, Qonversion, Flutter `in_app_purchase`, `react-native-iap`.
- Alternative billing programs in code: `enableUserChoiceBilling`, `enableAlternativeBillingOnly`, `enableExternalOffer`, `UserChoiceBillingListener`, external offer/content-link APIs. If present, confirm Play Console enrollment and that the flow is limited to eligible regions.
- Third-party payment SDKs: `com.stripe:stripe-android`, `com.braintreepayments`, `com.paypal`, `com.razorpay`, `com.adyen`, `com.checkout`, `com.squareup.sdk`, Flutterwave, Paystack, Mollie. Classify what they sell: physical goods/services or exempt categories (fine, GPB must not be used) vs digital unlocks (violation unless program applies).
- Web checkout: `WebView.loadUrl`, `CustomTabsIntent`, `Intent.ACTION_VIEW` with URLs containing `checkout`, `pricing`, `upgrade`, `subscribe`, `buy`, `billing`, `pay`; strings.xml text like "buy on our website", "subscribe on web", "cheaper", "upgrade at".
- Mixed catalogs: list every SKU (Play Console products, `ProductDetails` IDs) and every non-GPB payment path; map each to digital vs physical.
- Virtual currency shared across titles via backend (same wallet API across package names).
- Loot boxes: strings `gacha`, `loot`, `chest`, `crate`, `summon`, `draw`, `pack`; check for odds/probability UI before purchase.
- Price display: hardcoded prices (`"$4.99"`, `"€"`) instead of `ProductDetails.oneTimePurchaseOfferDetails.formattedPrice` / pricing phases.
- Agentic/AI features (LLM chat, plugins, embedded third-party apps) that can initiate digital purchases outside GPB.
- Login wall: ensure demo credentials are provided in Play Console App Access.

---

## Subscriptions
URL (current): https://support.google.com/googleplay/android-developer/answer/9900533
URL (preview): https://support.google.com/googleplay/android-developer/answer/18204939

**Rules (current)**
- Do not mislead users about subscription services or content. Communicate clearly in in-app promotions, splash screens, and plan selection screens. No deceptive or manipulative purchase experiences (IAP or subscriptions). Subscription benefits must be truthful and accurate.
- Disclose clearly and explicitly: offer terms, subscription cost, billing cycle frequency, automatic renewal terms, whether a subscription is required to use the app, and other material information. Users must not have to perform any additional action to review the information.
- Subscriptions must provide sustained or recurring value for the life of the subscription; not effectively one-time benefits (e.g. lump-sum in-app credits/currency, single-use game boosters). Promotional bonuses allowed only as complements to recurring value. Non-recurring products must be in-app products, not subscription products.
- Do not disguise one-time benefits as subscriptions, including modifying a subscription after purchase (canceling, deprecating, minimizing recurring value) to turn it into a one-time offering.
- Free trials and introductory offers: before enrollment, clearly describe duration, pricing, accessible content/services; how and when the trial converts to paid; how much paid costs; how to cancel before converting.
- Management and cancellation: app must clearly disclose how to manage or cancel, and include in-app access to an easy-to-use online cancellation method. In account settings (or equivalent) satisfy via a link to Google Play's Subscription Center (for GPB subscriptions) and/or direct access to your cancellation process.
- Refunds (GPB): general policy is no refund for the current period on cancellation; user keeps access until period end; cancellation takes effect after the current period. Some countries allow immediate cancellation with prorated refund per law. Developers may offer more flexible refunds directly and must notify users of policy changes and comply with law.

**Current vs upcoming**
- Effective 2027-01-27 (announced 2026-10-29), added to the main rules: if a subscription has ongoing eligibility requirements (e.g. discounted student plan for verified college students), clearly disclose the offer terms, including how eligibility is determined and verified, the non-discounted price or alternative plan the user moves to on losing eligibility, and any change in benefits after that move. Must use clear and valid eligibility criteria. All other text in the preview is unchanged from current.

**Examples of violations**
- Monthly plan not saying it auto-renews and charges monthly; annual or six-month plan priced most prominently as a monthly breakdown; only the introductory price shown; post-trial price hard to read so the plan looks free.
- Pricing/terms incompletely localized (language and currency not localized while T&Cs are).
- No clear dismiss button / no indication content is accessible without subscribing (when it is).
- SKU names like "Free Trial" or "Try Premium membership - 3 days for free" on auto-recurring subscriptions.
- Multiple purchase screens or repeated taps in the same button area leading to an accidental subscribe on the final "continue".
- 1,000 gems first month then 1 gem per month; auto-renewing subscription for a one-time benefit, then canceled without user request.
- Trials: duration not stated; auto-enrollment in paid plan not explained; free trial emphasized over the charge; no explanation of how to cancel.
- No link to manage/cancel subscriptions in account settings or equivalent.
- (From 2027-01-27) Eligibility plan without disclosure of verification, post-eligibility price, or benefit changes.

**Audit signals (heuristic)**
- Paywalls (`Paywall`, `Subscribe`, `Premium`, `Upgrade`, `trial` in layouts/Compose): near the CTA check charged price per period, billing frequency, auto-renew statement, trial length and post-trial price, how to cancel, visible dismiss.
- Monthly-equivalent pricing (`price / 12`, `perMonth`) shown more prominently than the actual charge; hardcoded currency; paywall strings missing for supported locales.
- Settings: deep link to `https://play.google.com/store/account/subscriptions` (optionally `?sku=...&package=...`) or own cancel flow; missing = flag.
- `ProductType.SUBS` products granting lump-sum currency or decaying benefits; "free trial" in auto-renewing product names.
- Offer tags like `student`, `edu`, `verified`: check eligibility, verification and fallback-price copy before 2027-01-27.

---

## Ads
URL: https://support.google.com/googleplay/android-developer/answer/9857753

**Rules**
- Ads and associated offers are part of the app and must follow all Play policies, incl. Restricted Content; extra requirements for gambling apps and for apps targeting children (Families Ads and Monetization).
- Inappropriate ads: ads and their offers (e.g. promoting another app's download) must be appropriate for the app's content rating.
- Deceptive ads: must not simulate or impersonate app UI or OS elements (notifications, warnings). It must be clear which app serves each ad.
- Disruptive ads: cannot force a click or submission of personal info for advertising before full use of the app. Ads only inside the serving app; must not interfere with other apps, ads, device operation, system/device buttons and ports (includes overlays, companion functionality, widgetized ad units). Interfering ads must be easily dismissible without penalty.
- Better Ads Experiences (not allowed):
  - Full-screen interstitials of any format (video, GIF, static) shown unexpectedly, typically when the user chose to do something else.
  - Ads during gameplay at the beginning of a level or the beginning of a content segment.
  - Full-screen video interstitials before the app's loading (splash) screen.
  - Full-screen interstitials of any format not closeable after 15 seconds. Exception: opt-in interstitials, or interstitials that don't interrupt user actions (e.g. after a game score screen), may exceed 15 seconds.
  - Not applicable to explicitly opted-in rewarded ads, or to monetization that does not interfere with normal use (video content with integrated ads, non-full-screen banners).
- Made for Ads: no apps that display interstitials repeatedly to distract from interacting with the app and performing tasks.
- Lockscreen monetization: unless the app's exclusive purpose is a lockscreen, no ads or features that monetize the locked display.
- Ad fraud strictly prohibited (separate Ad Fraud policy 9969955).
- Location for ads: subject to Personal and Sensitive Information policy; use of permission-based location for ads must be clear to users and documented in the mandatory privacy policy, linking relevant ad network privacy policies; location permission may only be requested for current app features, never solely for ads.
- Android Advertising ID (AAID):
  - Use only for advertising and user analytics. Verify "Opt out of Interest-based Advertising" / "Opt out of Ads Personalization" on each access.
  - Advertising: no connection to persistent device identifiers (SSAID, MAC, IMEI, etc.); connection to PII only with explicit user consent.
  - Analytics: no connection to PII or persistent device identifiers.
  - After reset, no linking new ID to old ID or derived data without explicit consent. If opted out: no profiles or personalized ads; allowed: contextual ads, frequency capping, conversion tracking, reporting, security and fraud detection. Deleted ID returns zeros; do not connect to data from a previous ID.
  - Disclose collection/use and commitment to these terms in a legally adequate privacy notice.
  - Must use the advertising ID (when available) instead of any other device identifier for any advertising purpose; parties you share it with are bound too.

**Examples of violations**
- Teen ad in an Everyone app; Mature ad in a Teen app; ad promoting a Mature app inside an Everyone game.
- A question-mark icon in the app UI that is actually an ad to an external page; ads mimicking system notifications; a feature section that only leads to ads.
- Full-screen ad with no dismiss button; false dismiss button; ad appearing suddenly where users tap for app functions.
- Ad appearing on the home screen after leaving the app; ad triggered by home button or exit features.
- Static ad at level start; video ad at start of content segment (after a button click, before its action takes effect).
- Interstitial during gameplay with no skip within 15 seconds.
- Interstitial after "Start app", then another after "Service"; interstitial after the only "Play" button, then another after "Launch".

**Audit signals (heuristic)**
- Ad SDKs (Gradle/manifest): `play-services-ads`, `com.applovin`, `com.unity3d.ads`, `com.ironsource`, `com.facebook.android:audience-network-sdk`, `com.vungle`, `com.mbridge`, `com.pangle`/`com.bytedance`, `com.inmobi`, `com.chartboost`, `com.fyber`, `com.yandex.mobile.ads`, `com.startapp`, plus mediation adapters.
- Launch placement: `InterstitialAd.show`, `AppOpenAd.show`, `MaxInterstitialAd.showAd` in `SplashActivity`/`Application.onCreate` or before the first screen (video before splash is banned).
- Exit/home triggers: ad `show()` in `onBackPressed`, `OnBackPressedCallback`, `onUserLeaveHint`, `onStop`, `onPause`, exit dialogs.
- Outside-app ads: `SYSTEM_ALERT_WINDOW`/`TYPE_APPLICATION_OVERLAY`; receivers for `ACTION_USER_PRESENT`, `ACTION_SCREEN_ON`, `ACTION_POWER_CONNECTED` that launch ad activities; ads in `AppWidgetProvider` or notifications.
- Lockscreen: `setShowWhenLocked(true)`/`FLAG_SHOW_WHEN_LOCKED` with ad views in a non-lockscreen app.
- Frequency: interstitial `show()` in click handlers on consecutive steps without cooldown; `show()` at level start or before content plays; no close within 15 s on non-opt-in full-screen formats.
- Deceptive UI: custom native-ad layouts styled as app buttons or system notifications; fake close buttons.
- AAID: `AdvertisingIdClient` combined with `ANDROID_ID`, IMEI, MAC or serial in one payload; no `isLimitAdTrackingEnabled` check.
- Location requested with no feature besides ad targeting (`AdRequest` location/keywords).
- `setMaxAdContentRating` vs the app's IARC rating.

---

## Families policies
URL: https://support.google.com/googleplay/android-developer/answer/9893335

**Rules: Play Console**
- Declare target audience in Target Audience and Content (Play Console) before publishing, choosing from listed age groups. Imagery/terminology that could be considered targeting children may override the declaration; Google may review independently.
- Select multiple age groups only if the app is designed for and appropriate for each. Apps for babies, toddlers, preschool: only "Ages 5 & Under". School-level apps: the age group best representing that level. Select groups including adults and children only if truly designed for all ages.
- Changes to the section need an app update to show on the store, but may be policy-reviewed before an update. Strongly recommended: tell existing users (What's New or in-app) when changing target age or starting ads/IAP.
- Misrepresentation in Play Console (incl. this section) may cause removal or suspension.
- Teacher Approved: any app complying with Families policies can opt in to be rated; inclusion not guaranteed.

**Rules: Families Policy Requirements (if any target audience is children)**
- App content accessible to children must be appropriate for children. Region-appropriate-only content may be limited to those regions.
- Functionality: not merely a webview of a website, and not primarily driving affiliate traffic to a website without the owner's permission.
- Accurate Play Console answers kept current: Target Audience and Content, Data safety, IARC questionnaire.
- Data practices: disclose collection of personal and sensitive info from children, incl. via APIs/SDKs (authentication info, mic and camera sensor data, device data, Android ID, ad usage data).
  - Apps solely targeting children must not transmit AAID, SIM Serial, Build Serial, BSSID, MAC, SSID, IMEI, IMSI.
  - Apps solely targeting children should not request the AD_ID permission when targeting API 33+.
  - Mixed-audience apps must not transmit those identifiers from children or users of unknown age.
  - Device phone number must not be requested from TelephonyManager.
  - Apps solely targeting children may not request location permission or collect, use, transmit precise location.
  - Bluetooth: must use Companion Device Manager (CDM) unless only targeting OS versions incompatible with CDM.
- APIs and SDKs: implement properly. Child-only apps must not contain APIs/SDKs not approved for primarily child-directed services (e.g. an OAuth auth API whose ToS excludes child-directed use). Mixed-audience apps may use them only behind a neutral age screen or without collecting children's data, and must not require users to access content through such APIs/SDKs.
- AR: safety warning immediately on launch of the AR section: message on importance of parental supervision; reminder to be aware of physical hazards. Must not require a device advised against for children (e.g. Daydream, Oculus).
- Social: disclose user sharing/exchange features in the content rating questionnaire.
  - Social apps (main focus is sharing freeform content or communicating with large groups) with children in audience: in-app reminder to be safe online and aware of real-world risk before children exchange freeform media/info; require adult action before children exchange personal info.
  - Social features in such apps: same reminder; a method for adults to manage social features (enable/disable, functionality levels); adult action before enabling exchange of personal info.
  - Adult action = mechanism verifying the user is not a child without encouraging age falsification (adult PIN, password, birthdate, email verification, photo ID, credit card, SSN).
  - Apps mainly for chatting with strangers or anonymously must not target children (chat roulette, dating, kids-focused open chat rooms, anonymous user apps, "blindfold" apps).
- Legal: app and its APIs/SDKs must comply with COPPA, GDPR, and other applicable laws.

**Rules: Ads and Monetization (apps targeting children)**
- Applies to all monetization: ads, cross-promotions (own and third-party), IAP offers, other commercial content (paid product placement). Must comply with laws and self-regulatory/industry guidelines. Google may act against overly aggressive commercial tactics.
- If ads are shown to children or users of unknown age: only Families Self-Certified Ads SDKs; no interest-based advertising or remarketing; child-appropriate content; Families ad format requirements; legal/industry compliance.
- Ad format: no deceptive content or design causing inadvertent clicks by children. Prohibited for child-only apps, and for mixed apps when serving children or unknown-age users:
  - Disruptive ads taking the full screen or interfering with normal use without a clear dismiss (e.g. ad walls).
  - Ads interfering with normal use or gameplay, incl. rewarded or opt-in ads, not closeable after 5 seconds. (Non-interfering ads, e.g. video content with integrated ads, may persist beyond 5 seconds.)
  - Interstitials displayed immediately upon app launch.
  - Multiple ad placements on a page (banner with multiple offers in one placement; more than one banner or video ad).
  - Ads not clearly distinguishable from app content (offerwalls, immersive ad experiences).
  - Shocking or emotionally manipulative tactics to encourage ad viewing or IAP.
  - Dismiss button that triggers another ad; ads appearing suddenly where users tap for other functions.
  - No distinction between virtual game coins and real money for IAP.
- Inappropriate ad content for children: unsuitable media (TV, movies, albums); unsuitable games/software; alcohol, tobacco, controlled or harmful substances; simulated gambling, contests or sweepstakes even if free to enter; sexual or suggestive content; dating/adult relationship sites; violent or graphic content.
- Ads SDKs: child-only audience → only Families self-certified ads SDK versions. Mixed audience → age screening (e.g. neutral age screen) and ads to children only from self-certified SDK versions. List of versions: answer/9283445. AdMob users see AdMob Help 6223431.

**Examples of violations**
- Listing promotes play for children but content is adult-only.
- APIs whose ToS prohibit child-directed use.
- Glamorizing alcohol, tobacco, controlled substances; real or simulated gambling; violence/gore/shocking content; dating services or sexual/marital advice.
- Links to websites with policy-violating content.
- Mature ads (violent, sexual, gambling) shown to children.
- Ads that move away from the finger; no exit after 5 seconds; ads taking most of the screen without clear dismiss; banners with multiple offers; ads mistakable for app content; buttons promoting your other Play listings indistinguishable from content.

**Audit signals (heuristic)**
- Audience: kid imagery/terms in strings, listing and assets ("kids", "toddler", "preschool", "learn to count") vs declared target audience.
- Manifest: `com.google.android.gms.permission.AD_ID` in a child-only app targeting API 33+ (remove via `tools:node="remove"`); location permissions in child-only apps; Bluetooth permissions without `CompanionDeviceManager`; `READ_PHONE_NUMBERS`.
- Identifiers: `AdvertisingIdClient`, `getLine1Number`, `getImei`, `getSubscriberId`, `getSimSerialNumber`, `Build.getSerial`, `getMacAddress`/`getBSSID`/`getSSID`, `NetworkInterface.getHardwareAddress`.
- Ad config: AdMob `setTagForChildDirectedTreatment(TAG_FOR_CHILD_DIRECTED_TREATMENT_TRUE)`, `setMaxAdContentRating(MAX_AD_CONTENT_RATING_G)`; AppLovin `setIsAgeRestrictedUser`; equivalents in other SDKs. Compare every ad SDK version with the certified list (9283445).
- Placement: interstitial/app-open on launch; no close within 5 s; more than one `AdView` per screen; offerwalls.
- Mixed audience: neutral age screen present and gating personalized ads and non-certified SDKs.
- Non-child-approved SDKs (social login, attribution/analytics such as Facebook SDK, AppsFlyer, Adjust, Branch): check each SDK's ToS position.
- Chat/UGC without online-safety reminder or adult gate; ARCore without supervision/surroundings warning; webview-only kids apps.

---

## Families Self-Certified Ads SDK Program
URL: https://support.google.com/googleplay/android-developer/answer/9900633

**Rules (app developer side)**
- If the target audience only includes children and the app serves ads: use only ads SDK versions that self-certified compliance with Play policies incl. Families requirements.
- Mixed audience: ads shown to children must come exclusively from self-certified ads SDK versions (e.g. via neutral age screening).
- Developer remains responsible for compliance of all SDK versions, incl. certified ones; Google gives no guarantee about SDK self-certification accuracy.
- Self-certified SDKs required only when using ads SDKs to serve ads to children. Permitted without SDK self-certification (still subject to User Data and Families policies): in-house advertising via SDKs for cross-promotion of your apps or owned media/merchandising; direct deals with advertisers using SDKs for inventory management.
- Mediation when serving ads to children: only Families Self-Certified Ads SDKs or safeguards ensuring all mediated ads comply; pass ad content rating and child-directed treatment info to mediation platforms.
- List of self-certified SDKs and versions: answer/9283445 (also SDK Index).

**Rules (SDK side, summarized)**
- Registered in Play SDK Console; objectionable content defined and prohibited; creatives rated in at least Everyone and Mature groups; per-request or per-app child-directed treatment (COPPA, GDPR) disabling personalized ads, IBA and remarketing; Families-compliant formats selectable; RTB creatives reviewed and privacy indicators propagated; test app provided; each version self-certified; integration docs published.

**Current vs upcoming**
- 2026-10-29 clarification: program reopened to new applicants (SDKs apply via interest form in Play SDK Console). No compliance deadline.

**Audit signals (heuristic)**
- Extract exact versions of every ad SDK and mediation adapter (`./gradlew :app:dependencies`, version catalogs `libs.versions.toml`, Unity `Assets/Plugins/Android`, Flutter/React Native plugin lockfiles) and compare to the certified-version list.
- House-ads/cross-promo SDKs are exempt from certification but still bound by Families ad format and data rules.
- Mediation config (AdMob mediation groups, MAX networks) can pull in uncertified networks; inspect adapters list.

---

## Families Self-Certified Ads SDK Policy
URL: https://support.google.com/googleplay/android-developer/answer/12918983

Binds SDKs and mediation platforms serving Families apps. Its ad-format, IBA/remarketing, data, identifier and mediation rules mirror the Families Ads and Monetization rules above (5-second close, one placement per page, no offerwalls, no AAID/SIM Serial/Build Serial/BSSID/MAC/SSID/IMEI/IMSI from children or unknown-age users). SDK-only additions:
- Mechanism to visually identify creatives from its inventory (e.g. watermark logo).
- Must disclose its own data access, collection, use, sharing and limit use to disclosed purposes.
- Self-certification: English ToS, Privacy Policy, Publisher Integration Guide; sample test app (fully built executable phone APK, latest or soon-to-release compliant version, all SDK features incl. retrieving/displaying ads, full live inventory, not geo-restricted, distinguishes full vs kids inventory if mixed, not limited to specific ads unless via neutral age screen); self-certify every new version.
- Misrepresentation (incl. interest form) can remove/suspend the SDK from the program.

**Audit signals (heuristic)**
- Verify the app sets the SDK's child-directed flag on every request path (incl. mediation and app-open ads), not only in one initializer.

---

## App Promotion
URL: https://support.google.com/googleplay/android-developer/answer/9899004

**Rules**
- No apps that directly or indirectly engage in, or benefit from, promotion practices (e.g. ads) that are deceptive or harmful to users or the ecosystem, i.e. whose behavior or content violates Developer Program Policies.
- Developer is responsible for ad networks, affiliates, and ads associated with the app.

**Examples of violations**
- Deceptive ads on websites, apps or other properties, incl. notifications similar to system notifications and alerts.
- Sexually explicit ads directing users to the Play listing.
- Promotion/installation tactics that redirect to Google Play or download apps without informed user action.
- Unsolicited promotion via SMS.
- Text or image in title, icon or developer name indicating store performance or ranking, price or promotional info, or relation to existing Google Play programs.

**Audit signals (heuristic)**
- Code that auto-opens `market://details` or `https://play.google.com/store/apps/details` without a user tap (on launch, in timers, from push without interaction).
- Install-referral or affiliate SDKs that auto-redirect.
- `SmsManager.sendTextMessage`/`sendMultipartTextMessage` for invites or promotion.
- Marketing creatives in repo (`marketing/`, `ads/`, `creatives/`) that mimic system dialogs.
- Title/icon/developer name with "#1", "Free", "Sale", "Editor's Choice", "New" (see Metadata).

---

## Metadata
URL: https://support.google.com/googleplay/android-developer/answer/9898842

**Rules**
- No misleading, improperly formatted, non-descriptive, irrelevant, excessive, or inappropriate metadata, including description, developer name, title, icon, screenshots, promotional images. Provide a clear, well-written description.
- No unattributed or anonymous user testimonials in the description.
- Title, icon, developer name: no emojis, emoticons (incl. kaomojis), or repeated special characters. Avoid ALL CAPS unless part of the brand name.
- No misleading icon symbols (e.g. new-message dot with no new messages; download/install symbol when the app isn't about downloading).
- App title: 30 characters or less.
- No text or image in title, icon or developer name indicating store performance or ranking, price or promotional info, or relation to existing Google Play programs.
- Other policies may require additional metadata.
- Listing must suit a general audience: no sexually suggestive imagery/video (breasts, buttocks, genitalia, fetishized anatomy, illustrated or real); no profane or vulgar language; no graphic violence prominent in icon, promo images or video; no depiction of illicit drug use (EDSA content must still suit all audiences in the listing).
- Best practices (excessive length, detail, improper formatting or repetition can be a violation): accurate title and description; avoid repetitive or unrelated keywords; keep the description succinct.
- Key Considerations (summary table): no deceptive claims like "best game ever"; no special characters or caps to manipulate search; screenshots and videos reflect actual experience; no celebrity name or brand logo without permission.

**Examples of violations**
- Unattributed or anonymous testimonials; data comparisons of apps or brands; word blocks and vertical/horizontal keyword lists.
- ALL CAPS not part of brand; irrelevant special character sequences; emojis/emoticons/special characters; misleading symbol; misleading text.
- Ranking/performance: "App of the year", "#1", "Best of Play 20XX", "Popular", award icons.
- Price/promotion: "10% off", "$50 cash back", "free for limited time only".
- Play programs: "Editor's choice", "New".

**Audit signals (heuristic)**
- Locate listing text: fastlane `fastlane/metadata/android/<locale>/{title,short_description,full_description}.txt`; Gradle Play Publisher `app/src/main/play/listings/<locale>/`; `store/`, `metadata/`, `listing/` dirs.
- Title: `wc -m` > 30 per locale; emoji regex (`[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]`); kaomoji/brackets; repeated punctuation (`!!`, `**`, `~~`, `--`); words in ALL CAPS not matching brand.
- Banned claim words across title, short/full description, icon text, screenshots: `#1`, `best`, `top`, `No. 1`, `number one`, `app of the year`, `award`, `popular`, `free` (in title/icon), `sale`, `discount`, `% off`, `cash back`, `limited time`, `editor's choice`, `new`, `million downloads`.
- Testimonials: quoted lines or star strings ("★★★★★ Amazing!") without attribution in the full description.
- Keyword stuffing: same keyword repeated many times, comma-separated term lists, competitor brand names, "vs" comparisons.
- Icon: red badge dot, download arrow, play-store-like badges, ribbon/award icons.
- Description mentions paid features but no notice that payment is required (Payments rule 6).

---

## User Ratings, Reviews, and Installs
URL: https://support.google.com/googleplay/android-developer/answer/9898684

**Rules**
- Do not manipulate placement of apps on Google Play, including inflating ratings, reviews, or install counts by illegitimate means (fraudulent or incentivized reviews/ratings) or incentivizing users to install other apps as the app's main functionality.
- Review replies (best practice): focus on the user's issue, don't ask for a higher rating, reference support address or FAQ.
- Key Considerations: prompt for ratings in a clear, non-deceptive way; no deceptive pop-ups or forcing users to rate; no automated services to inflate installs or ratings.

**Examples of violations**
- Asking for a rating while offering an incentive (e.g. notification offering a discount for a high rating).
- Repeatedly submitting ratings posing as users.
- Submitting or encouraging reviews with inappropriate content: affiliates, coupons, game codes, email addresses, links to websites or apps (e.g. review promoting an app via a coupon offer).

**Audit signals (heuristic)**
- Rating prompt code (`ReviewManagerFactory`, `requestReviewFlow`, custom "Rate us" dialogs): look for rewards granted on review (coins, unlocks, discounts) and copy like "rate 5 stars", "give us 5 stars to unlock", "review for reward".
- Pre-filter dialogs that only route happy users to Play ("Do you love the app?" → Play, else feedback) combined with incentives; flag if deceptive or forcing.
- Rating prompt that blocks the app until rated.
- Offerwall or "install app X to earn" as the main functionality.
- Strings asking users to include codes or links in reviews.

---

## Content Ratings
URL: https://support.google.com/googleplay/android-developer/answer/9898843

**Rules**
- Content ratings come from IARC. Apps without a content rating are not allowed and will be removed.
- Complete the content rating questionnaire in Play Console for each new app and for all existing active apps; answer accurately (misrepresentation may cause removal or suspension).
- Submit a new questionnaire when app content or features change in a way that affects the answers.
- Ads must not be significantly more mature than the app's primary content (see Ads, Inappropriate Ads).
- The rating covers app content only, not consumer agreements or ads; developer must inform users of other age-based considerations (e.g. age-specific privacy practices).
- Ratings inform consumers/parents, filter or block content by territory or user where legally required, and determine eligibility for special developer programs.
- Appeals go directly to the IARC rating authority via the link in the certificate email.

**Examples of violations** (derived from rules; page lists none)
- No rating; inaccurate answers (e.g. undeclared violence, gambling, user interaction, location sharing); content changed without re-submitting; ads more mature than the app.

**Audit signals (heuristic)**
- Not in repo; ask for the IARC certificate/rating. Infer expected answers from code: UGC/chat (user interaction), location sharing, digital purchases, gambling/simulated gambling (casino, slots, poker, loot boxes), violence, alcohol/tobacco, profanity in assets, unrestricted web access (WebView browsers).
- Recent features (chat added, gambling mini-game) newer than the last questionnaire = flag for re-submission.
- Ad SDK max content rating vs IARC rating.

---

## Spam
URL: https://support.google.com/googleplay/android-developer/answer/9899034

**Rules**
- No apps that spam users or Google Play (unsolicited messages, repetitive or low-quality apps).
- Message spam: no sending SMS, email or other messages on the user's behalf without letting the user confirm content and recipients.
- Webviews and affiliate spam: no apps whose primary purpose is to drive affiliate traffic to a website, or to provide a webview of a website, without permission from the website owner or administrator.
- Repetitive content: no apps that merely provide the same experience as apps already on Play; provide value via unique content or services.

**Examples of violations**
- "Share" button sends messages without letting the user confirm content and recipients.
- App whose primary purpose is referral traffic for credit on sign-ups/purchases.
- "Ted's Shopping Deals" simply a webview of Google Shopping.
- Copying content from other apps without original content or value.
- Multiple apps with highly similar functionality, content and UX; if each is small, aggregate into one app.

**Audit signals (heuristic)**
- WebView-only: one `Activity` whose main content is a `WebView.loadUrl("https://<site>")`, few native screens, little local logic; Cordova/Capacitor/WebViewGold templates; TWA (`com.google.androidbrowserhelper`, `LauncherActivity` with `DEFAULT_URL`). Check that the developer owns or has permission for the site (Digital Asset Links `/.well-known/assetlinks.json`, domain matches developer website).
- Affiliate: URLs with `ref=`, `aff`, `tag=`, `utm_source` + affiliate network domains as the core flow.
- Messaging: `SmsManager.send*`, `JavaMailSender`/SMTP, contact-wide invite loops; prefer `Intent.ACTION_SENDTO`/`ACTION_SEND` with user confirmation.
- Repetitive: same codebase shipped under several package names (white-label flavors in `productFlavors` differing only in strings/assets); template apps (wallpaper, quotes, ringtone) with minimal unique content.

---

## Functionality, Content, and User Experience
URL: https://support.google.com/googleplay/android-developer/answer/9898783

**Rules**
- Apps should be stable, responsive, engaging. Not allowed: apps that crash, lack basic adequate utility as mobile apps, lack engaging content, or otherwise behave inconsistently with a functional, engaging experience.
- Limited functionality and content not allowed.
- Broken functionality not allowed: crash, force close, freeze, or abnormal behavior.

**Examples of violations**
- Static apps without app-specific functionality (text-only or PDF file apps).
- Very little content, no engaging experience (single wallpaper apps).
- Apps designed to do nothing or with no function.
- Apps that don't install; install but don't load; load but are not responsive.

**Audit signals (heuristic)**
- Content-only apps: `assets/` holding a single PDF/HTML/text plus a viewer; single wallpaper; no interaction beyond scrolling.
- Stability: run a minified release build on a device; check cold-start crashes (missing R8 keep rules, targetSdk runtime changes), ANRs from main-thread I/O.
- Placeholder screens, "Coming soon", lorem ipsum, dead buttons; app unusable when its backend is down or geo-blocked; login wall without reviewer credentials.

---

## Store listing preview assets
URL: https://support.google.com/googleplay/android-developer/answer/9866151

"Requirements" are mandatory (failure may cause removal or suspension). "Highly recommended" affects eligibility for promotion/recommendation formats, not the listing itself. Assets show across all test tracks once added; "External marketing" (Store settings) can restrict promotion on Google properties; publishing licenses Google to use icon, screenshots, video for promotion (DDA section 6).

**Requirements**
- App icon (required to publish): 32-bit PNG with alpha; 512 x 512 px; max 1024 KB; meets Play icon design specs; no badges or text suggesting ranking, price, Play categories, or otherwise misleading. Higher-fidelity version of, not a replacement for, the launcher icon.
- Short description (required): 80 character limit.
- Feature graphic (required): JPEG or 24-bit PNG (no alpha); 1024 x 500 px. Used as video cover (not Spatial XR) and in large-format collections.
- Screenshots: minimum 2 across device types to publish; JPEG or 24-bit PNG (no alpha); min dimension 320 px, max 3840 px; for standard phone and tablet screenshots the long side at most 2.3x the short side. Up to 8 per device type.
  - Phones: 2 to 8; PNG or JPEG; up to 8 MB each; each side 320 to 3,840 px; 9:16 portrait and/or 16:9 landscape.
  - Large screens (Chromebook, tablets): minimum 4; 1,080 to 7,680 px; 16:9 / 9:16; no extra text outside core app experience.
  - Foldables: 3 to 8; PNG or JPEG; up to 8 MB; each side 960 to 3,840 px; at least one 1:1 unfolded inner. Apps: plus one 4:3 landscape unfolded inner and one 10:16 portrait folded outer (1:1 foldables use phone shots for the outer screen). Games: one 4:3 or 3:4 inner and one 16:10 or 10:16 outer, matching primary orientation. Optional up to 5 more (4:3, 3:4, 16:10, 10:16, 1:1, 16:9, 9:16).
  - Wear OS apps and watch faces: at least one screenshot of the current version; interface only, no device frames, extra text, graphics or backgrounds; 1:1, min 384 x 384 px; no transparency or masking. Watch faces: show more than one permutation if customizable.
  - Android TV: at least one TV screenshot to publish, plus TV banner (JPEG or 24-bit PNG, no alpha, 1280 x 720 px).
  - Android Automotive OS: required unless in a parked app category; generic system UI (no OEM/vehicle-specific); accurate; if provided, at least 2 portrait 800 x 1,280 px and 2 landscape 1,024 x 768 px.
  - Android XR: 4 to 8; PNG or JPEG; up to 8 MB; 8:5 (recommended 3840 x 2400, min 1920 x 1200).
- Preview video (optional): one YouTube video URL (not playlist/channel, no timecode parameters); ads disabled (monetization off, or a different video if copyright claims still monetize it); public or unlisted; not age-restricted; embeddable. Android XR may add a Spatial video (360°, 180° or 3D) and a Non-spatial video, each public/unlisted, ads off, not age-restricted; Non-spatial overrides the regular video on XR headsets.

**Highly recommended (promotion eligibility)**
- Screenshot formats (stated as required for recommendation formats): apps at least 4 screenshots, min 1080 px, 16:9 (min 1920 x 1080) or 9:16 (min 1080 x 1920); games at least 3 of 16:9 (min 1920 x 1080) or 9:16 (min 1080 x 1920) showing gameplay.
- Short description, feature graphic, screenshots, video text: no ranking/accolade/testimonial/price/promo words ("Best", "#1", "Top", "New", "Free" (feature graphic), "Discount", "Sale", "Million Downloads"); no CTAs ("Download now", "Install now", "Play now", "Try now"); no keyword stuffing; avoid time-sensitive copy and swap time-bound content promptly; localize.
- Short description formatting: no special characters, line breaks, emojis, emoticons, repeated punctuation (e.g. `!!`, `?!`, `--`, `***`, `~~~`) or symbols (★ ☆); standard language characters OK (¿, æ, Ø, ¡); ©, ® and ™ allowed; no caps for emphasis (acronyms OK; app name in caps only if the Play name is).
- Feature graphic: convey the experience; don't duplicate icon branding; key elements (logo, name, slogan, main UI) centered and out of cutoff zones (else ineligible for some formats); avoid pure white, black, dark gray; no unlicensed third-party trademarks, device imagery, or store badges.
- Screenshots: actual in-app/in-game experience; no fingers on device unless usage is off-device; UI first in the first three; taglines at most 20% of the image; clean status bar (no carrier or notifications; battery, WiFi, cell full); not blurry, stretched, or mis-rotated; no unlicensed trademarks, device imagery, store badges.
- Alt text for graphics and screenshots, 140 characters or less, without "photo of"/"image of".
- Video: real experience within the first 10 seconds; at least 80% representative; only the first 30 seconds autoplay (muted); no black bars on portrait video; captions; text overlays without promo words or CTAs, except Google Play awards such as "Best Of" are allowed.

**Examples of violations** (page lists none; derived)
- Icon with "#1", price tag, award badge, or misleading notification dot; icon not 512 x 512 PNG or over 1024 KB; feature graphic with alpha or not 1024 x 500.
- Short description over 80 characters or "#1 Best Free App!!".
- Private, age-restricted or monetized video.

**Audit signals (heuristic)**
- Image checks: `sips -g pixelWidth -g pixelHeight -g hasAlpha -g format <file>` (macOS) or ImageMagick `identify`; file size via `stat -f%z` (icon <= 1048576 bytes; phone screenshots <= 8 MB). Check alpha on feature graphic, screenshots, TV banner; long/short ratio <= 2.3 on phone/tablet shots.
- Fastlane layout: `images/icon.png`, `featureGraphic.png`, `tvBanner.png`, `phoneScreenshots/`, `sevenInchScreenshots/`, `tenInchScreenshots/`, `tvScreenshots/`, `wearScreenshots/`; count files per folder.
- Manifest form factors without matching assets: `android.software.leanback` (TV shots + banner), `android.hardware.type.watch` (1:1 >= 384), `android.hardware.type.automotive` (AAOS shots).
- Short description: `wc -m` <= 80; regex for emoji, ★, repeated punctuation, CTAs, ALL CAPS.
- Visual/OCR review of screenshots and feature graphic for "#1", "Best", "Free", "Sale", "% off", store badges.
- Video URL: `youtube.com/watch?v=` or `youtu.be/` with no `&t=` or `list=`.

---

## Category and tags
URL: https://support.google.com/googleplay/android-developer/answer/9859673

**Rules / guidance**
- Set at Grow users > Store presence > Store settings > App category (application type + category) and Manage tags.
- Maximum five tags. Choose the most obviously relevant; it must be clear to an unfamiliar user why a tag applies, based on the listing or initial in-app experience. Don't add tags for features that don't define the app or for adjacent genres (example: vintage multiplayer racing game: "Racing", "Car racing"; not "Stunt driving", "Motorcycle racing", "Truck racing").
- Change tags only after significant content/functionality changes; then re-evaluate the five most relevant.
- Accessibility tags available: Screen reader-friendly, Visual assistance, Hearing assistance, Learning disability, Motor assistance, Accessible communication.
- Changes may take up to 24 hours to show. Free-to-install games appear on Google Play and Google Play Games on PC by default.
- News and Magazines category: you must declare a News app via the News apps declaration if applicable.
- App categories: Art and Design; Auto and Vehicles; Beauty; Books and Reference; Business; Comics; Communications; Dating; Education; Entertainment; Events; Finance; Food and Drink; Health and Fitness; House and Home; Libraries and Demo; Lifestyle; Maps and Navigation; Medical; Music and Audio; News and Magazines; Parenting; Personalization; Photography; Productivity; Shopping; Social; Sports; Tools; Travel and Local; Video Players and Editors; Weather.
- Game categories: Action, Adventure, Arcade, Board, Card, Casino, Casual, Educational, Music, Puzzle, Racing, Role Playing, Simulation, Sports, Strategy, Trivia, Word.

**Examples of mismatches** (derived from guidance; page lists none)
- Tags for adjacent genres to attract similar users; tags unrelated to the listing or first-run experience.
- News app in News and Magazines without the News declaration.

**Audit signals (heuristic)**
- Compare chosen category and tags with what the listing and first-run experience show; news-like content (feeds, articles) means checking the News declaration.
- Check accessibility tags only if the app actually supports TalkBack (`contentDescription` coverage, semantics in Compose).

---

## Android Instant Apps
URL: https://support.google.com/googleplay/android-developer/answer/9900182

**Rules**
- All Developer Program Policies apply, plus:
- Identity: instant apps with login must integrate Smart Lock for Passwords.
- Link support: properly support links for other apps; if the instant or installed app contains links that could resolve to an instant app, send users to that instant app rather than e.g. capturing the link in a WebView.
- Comply with Android Instant Apps technical specifications and requirements.
- Install offers: allowed but must not be the instant app's primary purpose. Use the Material Design "get app" icon and the label "install"; no more than 2-3 implicit installation prompts; no banner or other ad-like technique for install prompts.
- Device state: no changes persisting beyond the instant app session (e.g. no wallpaper changes, no homescreen widget).
- Visibility: user must always be aware the instant app is running.
- Device identifiers: no access to identifiers that both persist after the instant app stops and are not user-resettable (e.g. Build Serial, MAC addresses of any networking chips, IMEI, IMSI). Phone number allowed via runtime permission. No fingerprinting by any means.
- Network traffic must be encrypted with TLS (e.g. HTTPS).

**Examples of violations** (derived from rules; page lists none)
- Instant app whose main purpose is pushing installation; banner-style "Install" prompts; more than 2-3 implicit prompts.
- Setting wallpaper or adding widgets; reading IMEI/serial; HTTP traffic.

**Audit signals (heuristic)**
- Instant module markers: `<dist:module dist:instant="true">`, `android:targetSandboxVersion="2"`, `com.google.android.gms:play-services-instantapps`, `InstantApps.getPackageManagerCompat`, `isInstantApp()`.
- In instant modules: cleartext (`usesCleartextTraffic="true"`, `http://` URLs, permissive `network_security_config`), `WallpaperManager`, `AppWidgetManager.requestPinAppWidget`, identifier APIs (`getImei`, `getSerial`, MAC), WebView capturing app links, install prompts styled as banners.
- Login in instant module without the Smart Lock for Passwords / credentials integration named by the policy.
