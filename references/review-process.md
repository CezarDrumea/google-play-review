# Google Play submission, review and enforcement

Sources (fetched 2026-12-04):
- https://support.google.com/googleplay/android-developer/answer/9859455 (Prepare your app for review)
- https://support.google.com/googleplay/android-developer/answer/9859751 (Publish your app)
- https://support.google.com/googleplay/android-developer/answer/9859152 (Create and set up your app)
- https://support.google.com/googleplay/android-developer/answer/9859454 (Set up your app on the app dashboard)
- https://support.google.com/googleplay/android-developer/answer/9859348 (Prepare and roll out a release)
- https://support.google.com/googleplay/android-developer/answer/14151465 (App testing requirements for new personal developer accounts)
- https://support.google.com/googleplay/android-developer/answer/9844487 (Understand your pre-launch report)
- https://support.google.com/googleplay/android-developer/answer/13628312 (Required information to create a developer account)
- https://support.google.com/googleplay/android-developer/answer/13634885 (Choose a developer account type)
- https://support.google.com/googleplay/android-developer/answer/10788890 (Play Console Requirements policy)
- https://support.google.com/googleplay/android-developer/answer/17125096 (Play Console Requirements / developer verification; served the same text as 10788890)
- https://support.google.com/googleplay/android-developer/answer/17594752 (Trader status declaration)
- https://support.google.com/googleplay/android-developer/answer/17492799 (Play Console technical quality requirements)
- https://support.google.com/googleplay/android-developer/answer/9899234 (Enforcement Process)
- https://support.google.com/googleplay/android-developer/answer/9899816 (Policy Coverage)
- https://support.google.com/googleplay/android-developer/answer/9899142 (Managing Policy Violations and Appeals)
- https://support.google.com/googleplay/android-developer/answer/9958766 (App Discovery and Ranking)
- https://support.google.com/googleplay/android-developer/answer/9959470 (Data Access)
- https://support.google.com/googleplay/android-developer/answer/9959788 (Availability of Features and Services)
- https://support.google.com/googleplay/android-developer/answer/18100766 (Policy announcement: October 29, 2026)
- https://support.google.com/googleplay/android-developer/answer/12253906 (Policy Deadlines)
- https://support.google.com/googleplay/android-developer/answer/13849271 (Financial features declaration)
- https://support.google.com/googleplay/android-developer/answer/14738291 (Health apps declaration)

Base URL for every `answer/<ID>` below: `https://support.google.com/googleplay/android-developer/answer/<ID>`. Console paths are written as `Section > Subsection > Page`.

---

## Account requirements

### Account types (13634885, 10788890)

| | Personal | Organization |
|---|---|---|
| Who | Students, hobbyists, amateur developers, personal use | Organizations/businesses: commercial, industrial, professional or governmental activity |
| Core features | Same core functionality as organization; can monetize via a payments profile, invite users, manage apps | Same |
| D-U-N-S | Not required | Mandatory (government bodies without one: contact support) |
| Testing gate | Accounts created after 2023-11-13 must pass closed testing before production (see next section) | No such gate in sources |

Must register as **Organization** if the app provides (Play Console Requirements 1.1 to 1.4):
- Financial products and services: banking, loans, stock trading, investment funds, cryptocurrency software wallets, cryptocurrency exchanges (Financial Services policy, answer/9876821).
- Health apps: medical apps, human subjects research apps (answer/13996367).
- Apps approved to use the `VpnService` class (answer/16558241#vpn).
- Government apps, including apps developed by or on behalf of a government agency (answer/9514050).

Audit flag: a personal account shipping any of the four categories above is a Play Console Requirements violation.

### Required identity and contact information (13628312)

Personal account:
- Developer name (may differ from legal name; shown on Play; changeable any time)
- Legal name and legal address (taken from the linked Google payments profile; must be verified to publish, answer/10841920)
- Contact email and contact phone (Google-only)
- Developer email (public on profile)
- Trader status (shown where required, e.g. EEA and UK)
- Public display: legal name, country, developer email; full address if you monetize. Some regions require more (phone, full address; answer/6223646).
- Verified by one-time password: contact email, contact phone, developer email. Must stay operational for the life of the account.

Organization account:
- Developer name
- From the linked payments profile: D-U-N-S number, organization name, organization address
- Organization phone (official public business number, e.g. from website or D&B; used for verification, not displayed)
- Organization website
- Contact name, contact email, contact phone
- Developer email and developer phone (both public)
- Trader status
- Public display: legal name, D-U-N-S number, legal address, developer email, developer phone.
- OTP-verified: contact email, contact phone, developer email, developer phone.

Contact rules:
- Org contact email and developer email must not be generic or personal; use an organization domain.
- Google may remove apps if the developer email or phone is not accessible.
- Google may email or call the owner to check the account is active.
- Per-app support contacts are set separately on the Store settings page.

### D-U-N-S (13628312, 13634885)
- Nine-digit identifier assigned by Dun & Bradstreet. Free to obtain; beware third parties charging fees.
- Applying can take up to 30 days. No organization account without a valid D-U-N-S.
- Large orgs may have several; choose the one with the entity details you want on the account.
- Region not supported by D&B: contact Play support for alternative verification **before** creating the account. Incomplete requests are auto-rejected. No exemptions or extensions for accounts that fail to provide D-U-N-S.
- Known government organizations can verify without D-U-N-S; if prompted during payments-profile creation, contact support for a bypass (only if you truly cannot provide one).
- Payments profile legal name and address must **exactly match** the D&B profile (Play Console Requirements 2.2). On mismatch: email plus banner "Your organization name or address is no longer verified"; fix before the deadline or the account is restricted and apps removed.
  - Fix (account owner only): banner View details > How to fix > Review details > Google Payments Center "Action required" > Review updates > Confirm > Got it; refresh Console.
  - View profile: Manage account > Account details > "Developer profile" > View payments profile.
- D&B marks business "out of business": contact D&B. D&B issues a new number: contact Play support for migration.

### Payments profile and payout method (13628312)
- Link a Google payments profile representing your real identity at account creation; keep legal name and address current.
- Monetizing requires a merchant account; payouts require a configured payments profile.
- Payment method (owner only): Manage account > Play apps settings > Monetization settings > Payments profile > "How you get paid" > Add payment method, then Verify (deposit challenge or official bank documents; up to 5 days). Multi-entity accounts: verify every active method.

### Play Console Requirements policy checklist (10788890 / 17125096)
Before submitting an app you must:
- 3.1 Accurately provide all app information and metadata.
- 3.2 Upload a privacy policy and complete the Data safety section.
- 3.3 Provide an active demo account, login info and all other resources reviewers need (sign-in details answer/15748846, QR code, etc.).
- 3.4 Register app package names in Play Console for Android developer verification (answer/16984799; verification requirements at support.google.com/android-developer-console/answer/16561738).
- Also: stable, responsive app; all ad networks, analytics and third-party SDKs policy-compliant; Families policy if children are in the target audience; review the DDA and all Developer Program Policies.
- Don't: omit required info, give inaccurate or unverifiable details, submit outdated sign-in details.

### Developer verification and app registration (10788890, 12253906)
- Register Play package names via Play Console (Play Console Requirements 3.4).
- Deadline 2026-09-30 (past): 99% of Play apps were registered automatically; check the Play Console Home page and register any remaining apps you want to keep distributing, or face **global removal** from Google Play. Play Console can also register apps distributed outside Play so they install on certified Android devices.
- 17125096 returned the same Play Console Requirements text; no separate verification procedure was in the fetched sources.

### Account transfers (10788890)
- Change account ownership only via the official account owner transfer process (answer/16909862). Transferor and transferee are both responsible during the transition.
- Prohibited: buying, leasing, selling accounts, including via third-party marketplaces.
- To move a single app, use the app transfer process (answer/6230247).

### Trader status declaration (17594752)
- Every active developer account worldwide must declare trader or non-trader status under EEA/UK law, regardless of where apps are distributed.
- Deadlines: **new accounts immediately at creation**; **existing accounts by 2027-02-01**. The 2026-10-29 announcement says declaration is required starting November 2026.
- Missing the deadline: app update blocks and global removal from the Play Store.
- Not distributing in EEA/UK: you may declare non-trader.
- Trader = natural or legal person acting for trade, business, craft or profession. EC criteria (Section 2.2): profit-seeking motive (paid apps, IAP, ad-sponsored on a regular/commercial basis), transaction volume, business setup, legal status (e.g. having a D-U-N-S).
- Falsely claiming non-trader is prohibited under the EU UCPD and UK DMCCA and may cause global removal; misrepresentation breaches DDA Section 11.4 and can lead to suspension or termination under DDA Section 10.3(a).
- How:
  - Account level: Manage account > Account details > About you.
  - Per app (traders): Monitor and improve > Policy and programs > App content > confirm trader status.
- Traders must self-certify they only offer law-compliant products/services and provide a terms-of-service link per app. Personal-account traders must show a contact phone; address is also public.
- If Google detects trader-like activity on a non-trader declaration it may ask you to confirm or update; no response in time can remove apps.
- Status can be changed any time.
- Display from **2027-03-01** (Play becomes an online marketplace model in EEA and UK): everywhere, contact details (individual traders: phone and address), D-U-N-S in "App support", ToS link; in EEA/UK also developer/trader name replaces Google in "Offered by" and the self-certification is shown.
- Separate from identity verification; existing D-U-N-S is reused, not re-verified.

### Dormant accounts (9899234)
- Accounts not used or significantly engaged on a regular basis (publishing, updating, viewing statistics, managing listings) are closed after notice to the account's contact info.
- Reports and statistics become unavailable; registration fee forfeited and not refunded. You can create a new account later.

---

## New personal accounts: testing before production

Source: 14151465 (also 9859152, 9859454, 9859348).

- Applies to **personal accounts created after 2023-11-13**. Does not apply to personal accounts created before that date.
- Until met, disabled: Production (Test and release > Production), Pre-registration (Test and release > Testing > Pre-registration) and Open testing.
- Requirement: a **closed test with at least 12 testers opted in continuously for at least the preceding 14 days** at the moment you apply.
- Continuous means consecutive: a tester who opts in, tests under 14 days and opts out does not count; if they opt out and back in, the 14 days must be consecutive.
- Closed testing can start only after app setup is complete. Internal testing has no prerequisites.

| Track | Purpose | Requirement to access |
|---|---|---|
| Internal testing | Small group of trusted testers, builds available within seconds; optional, recommended start | None |
| Closed testing | Testers you control; fix issues, check policy compliance before launch | Complete app setup |
| Open testing | Test version on Play, anyone can join and give private feedback | Gain production access |
| Production | Available to Play users | Closed test with 12+ testers for 14 continuous days, then approved production-access application |

### Applying for production access
- Dashboard > Apply for production. Three sections; click Next after each (Discard or leaving without Next/Apply loses changes).
- Part 1 "About your closed test":
  - How easy it was to recruit testers.
  - Tester engagement: whether testers used all features; whether usage matched expected production behavior, with any differences.
  - Summary of feedback received and how it was collected.
- Part 2 "About your app/game" (not public; does not affect visibility, feature access or program eligibility):
  - Target audience, as specific as possible.
  - Value proposition (apps: how it provides value; games: what makes it unique).
  - Estimated install range in the first year.
- Part 3 "About your production readiness":
  - Changes made based on closed-test learnings.
  - How you determined the app is ready for production.
  - Click Apply.
- Review usually takes **7 days or less**, occasionally longer; result emailed to the account owner.
- Common reasons to be told to keep testing: fewer than 12 opted-in testers, insufficient tester engagement.
- Approval unlocks Production (Test and release > Production) and Open testing (Test and release > Testing > Open testing).

### What Google checks before granting production (14151465)
"Review is not a troubleshooting step": submitting non-compliant apps leads to rejections, review delays and longer appeals. Check:
- App content, features and monetization comply with policy.
- Target age group and store listing match the real audience and content.
- Functional reliability: no broken functionality, crashes or missing screens.
- Test credentials: working login provided in Play Console if the app needs authentication.

### Collecting tester feedback
- Monitor and improve > Ratings and reviews > Testing feedback. Keep records: the application asks for a summary.
- Tell testers to stay opted in for 14 continuous days; run a pre-launch report during testing.

---

## App setup and declarations

### Create the app (9859152)
Play Console > Create app:
- App name (changeable), package name, default language, app or game (changeable), free or paid.
  - Free games also appear on Google Play Games on PC by default; paid games must be released there yourself.
- User-facing contact email.
- Declarations: acknowledge Developer Program Policies and US export laws; accept Play App Signing Terms of Service.

Bundle and versioning facts:
- Android App Bundles required (APKs only for legacy apps created before August 2021).
- **Package names are unique and permanent; cannot be deleted or reused.**
- `versionCode` must increase every update; maximum **2100000000** (Play Console blocks uploads above it; differs from Android MAXINT).
- Must meet target API level requirements (answer/11926878).
- Size limit based on max compressed download size; Console estimates with gzip (answer/9859372).
- Play App Signing configured on first release (answer/9842756). Signing key is fixed once the app is published to an open track.
- Release statuses: Draft (never served), Active (served), Archived (no longer served).
- Find bundles: Test and release > Latest releases and bundles > View all app bundles.

### Store listing (9859152)
Grow users > Store presence > Store listings.

| Field | Limit |
|---|---|
| App name | 30 characters (one localized name per language) |
| Short description | 80 characters |
| Full description | 4,000 characters |

- Limits apply equally to full-width and half-width characters.
- Repetitive or irrelevant keywords in name/short/full description can lead to **app suspension**.
- Phone screenshots: 2 to 8. Foldable (optional): 3 to 8, PNG or JPEG, up to 8 MB each, each side 960 to 3,840 px; unfolded inner 1:1 and 4:3 or 3:4, folded outer 10:16 or 16:10 (answer/9866151).
- Listing is shared across all tracks, including testing tracks.
- Default language en-US. Without custom translations Play shows Google Translate output (labelled) or the default language; automatic translation unsupported for Armenian, Raeto-Romance, Tagalog, Zulu.
- Contact details (Store settings > 'Contact Details'): support email **required**; phone and website optional (website recommended).
- Category and tags: answer/9859673. Choosing a category that misrepresents core functionality (e.g. to get game thresholds) violates the Metadata policy (17492799).
- Listing assets licensed to Google for promotion (DDA Section 6).

### Dashboard (9859454)
- Dashboard lists mandatory setup tasks; all must be complete before launch. Completed tasks get a green tick and strikethrough.
- "Create new release" disabled = outstanding Dashboard setup tasks remain (9859348).
- Initial setup: App content declarations, category and tags, contact details, store listing assets.
- Release: testing, optional pre-registration (users notified or auto-installed at launch), then production rollout.

### App content page (9859455)
Path: **Monitor and improve > Policy and programs > App content**. Two tabs:
- **Needs attention**: declarations you must complete before their deadlines.
- **Actioned**: completed declarations; Google flags issues; keep them current.
Each declaration: Start declaration (first time) or Manage (edit), then Save.

### Declaration checklist

| Declaration | Where | What it needs | What gets rejected / consequence |
|---|---|---|---|
| Privacy policy | App content > Privacy Policy | URL on store listing **and** a link inside the app, even if the app collects no personal or sensitive data and does not target children. Active, public URL (http:// or https://) with valid SSL; reachable worldwide, no geofencing, no login; standard non-editable web page (not PDF or download); app-specific; covers user privacy and discloses collection, use and sharing including types of parties shared with. | Any of the requirements missed causes review delays; required by Play Console Requirements 3.2. Check User data policy for common violations. |
| Ads | App content > Ads | Yes/No. Yes covers third-party ad SDKs, display, native, banner, interstitials, house ads promoting your own apps, sponsored articles/feed ads. "No" allowed if the only cross-promotion is a 'More Apps' menu entry (or 'More Games', 'More to Explore', 'Full Version', 'More', 'About Us', developer icon) that does not interfere with or embed in gameplay. Yes shows a public "Contains ads" label. Label does not cover IAP offers or paid product placement (placements must follow local law). | Misrepresenting ads presence is a policy violation and can **suspend the app**. Google may verify and apply the label itself; contact support if wrongly labelled. Pre-registration: complete before pre-registration starts; switching No to Yes during pre-registration makes pre-registered users ineligible for auto-install (they still get a launch notification). |
| Sign-in details (app access) | App content > Sign-in details > + Add new instructions | Required if any part of the app is restricted by login, credentials, membership, location or other authentication. Provide working access details; use 'Any other instructions' for OTP, MFA, logins with more than two fields. Up to **5** instruction sets. Play Console Requirements 3.3: active demo account, login info, QR code, any resource reviewers need (answer/15748846). | "Don't submit outdated sign-in details" (10788890); missing access means reviewers cannot test. If the update is rejected or the app removed, fix without contacting support: Sign-in details > Manage > update > Save > Publishing overview > 'Changes ready to send for review' > Send for review. |
| Target audience and content | App content > Target audience and content | Declare target age group (answer/9867159#declare_target_age_group). Children in the audience triggers Families policy (answer/9893335). Selections may subject the app to extra policies. | Mismatch between declared audience/listing and real content is a top production-access check (14151465). |
| Content rating | App content > Content ratings questionnaire | Complete the questionnaire per app (answer/9859655). App content must be rated per Content Rating Guidelines (answer/188189). | Unrated apps are listed "Unrated" and **may be removed**. |
| Permissions declaration form | Prompted during release after adding the bundle | Needed for high-risk or sensitive permissions, e.g. SMS, Call Log (answer/16558241, answer/9214102#complete_form); must be approved by Google Play. | Evaluated during the release process after the bundle is added; Google Play approval may be required. |
| Data safety | App content ("privacy and security practices") | Complete the Data safety section (Play Console Requirements 3.2). Fetched sources give no field-level detail. | Required before submission. |
| Trader status (per app) | App content > trader status | Traders confirm status per app, self-certify, give ToS link (17594752). | Not declared by 2027-02-01: update blocks and global removal. |
| Location (ACCESS_FINE_LOCATION) | Play Console declaration | Mandatory from **2027-01-27**: minimum location scope; apps targeting Android 17 (API 37+) must use the Android location button for one-time or infrequent requests; fine location needs a declaration justifying why coarse or the location button is insufficient. | Required from the deadline. |
| Local network permission | Play Console declaration | From **2027-08-25**: apps targeting API 37+ must declare; only for core functionality when device pickers are insufficient. | Required from the deadline. |
| Manage contacts permission | Play Console declaration | From **2027-08-25**: core functionality only when system pickers are insufficient; others use narrowly scoped platform intents. | Required from the deadline. |
| Financial / health / VPN / government | Account type | Must be an **organization** account (see Account requirements). | Play Console Requirements violation. |
| Financial features (answer/13849271) | App content > Financial features | Required for **every** app on closed, open or production tracks, including apps with no financial features ("My app doesn't provide any financial features"). Declare each feature: banking and loans (personal loan direct lender, loan facilitator, payday, banking, line of credit, earned wage advances, microfinance), payments and transfers (mobile payments/wallets, money transfer), purchase agreements (rewards/points/miles, buy now pay later), trading and funds (crypto wallet, crypto exchange, NFT sales/trading/awards, stock trading, crowdfunding/chit funds), support services (credit monitoring, financial advice, insurance, other). Personal loan apps upload extra documentation, and proof of a valid license for countries where Financial Services policy requires one. System services and private apps exempt. | Reviewed during app review; an inaccurate or missing declaration blocks publishing (required since 2023-08-31). |
| Health apps (answer/14738291) | App content > Health apps | Required for **every** app on closed, open or production tracks, including apps with none ("My app doesn't provide any health features"); also apps that access health data for non-health features. Categories: health and fitness (activity, nutrition, period tracking, sleep, stress/mental acuity), medical (disease management, clinical decision support, public health, emergency/first aid, healthcare services, mental health, medical reference, medication management, physical therapy, reproductive/sexual health), medical device apps, health research. EU MDR/IVDR-regulated apps in the EEA/Northern Ireland list device name, manufacturer + SRN, intended purpose, warnings, eIFU link, UDI-DI. System services and private apps exempt. | Missing or inaccurate declaration blocks publishing; see Health Content and Services in `content-policies.md`. |
| News, COVID-19 and government-app forms | App content > Needs attention | Field details not in fetched sources; News rules are in `content-policies.md` → News & Magazines. Complete whatever the Needs attention tab lists before its deadline. | Not specified in sources. |

---

## Releases, tracks and review

### Tracks (9859348, 9859751, 14151465)

| Track | Audience | Notes |
|---|---|---|
| Internal testing | Up to **100** chosen testers | URL-only, not discoverable; builds available within seconds |
| Closed testing | Limited chosen testers | Discoverable on Play, only selected testers can install; create extra tracks via Create track |
| Open testing | Anyone can join from the store listing | Optional tester cap |
| Production | All Play users in chosen countries/regions | |

Paths: Test and release > Testing > Internal testing / Closed testing / Open testing; Test and release > Production.

### Creating and rolling out a release (9859348)
- Needs the "Release apps to testing tracks" permission. Production needs "Release to production, exclude devices, and use Play App Signing" (9859751).
- Cannot create a new release while releases are outstanding: roll staged releases to 100%, or remove changes on Publishing overview and discard unpublished releases.
- Create new release > configure Play App Signing (first release) > add bundles (Upload or Add from library) > release name (Console-only; defaults to first bundle's version name) > release notes > Save as draft > Next.
- Changing the app signing key is only possible on the first release (App integrity > Change app signing key); existing internal/closed testers must uninstall and reinstall, and earlier uploads must be re-uploaded.
- Release notes: up to **500 Unicode characters per language**, wrapped in language tags on their own lines (`<en-US>` ... `</en-US>`). No promotional text or calls to action.
- Preview and confirm: an "Errors summary" blocks publishing until resolved; warnings and minor issues do not.
- Rollout percentage only for updates, not a first release. Country-targeted staged rollouts: answer/6346149#staged_country. Start rollout to production on a first release publishes to all Play users in selected countries.
- Post-rollout: Test and release > Latest releases and bundles shows release, track, status, last updated, countries; Release details show overview metrics, bundles, notes, rollout history (halted, resumed, percentage changes).
- Discard: only the latest release on a track. In review or Ready to publish: remove changes on Publishing overview first, then Discard release.

### Publishing and managed publishing (9859751, 9859348, 9859455)
- Changes needing review are queued in Publishing overview > "Changes not yet sent for review" / "Changes ready to send for review"; they are **not** sent automatically. Click Send for review.
- Clicking Publish (when no review is needed) goes live immediately; Save queues the change.
- Standard publishing (default): updates processed and published as soon as possible.
- Managed publishing: reviewed as usual, then you choose exactly when approved changes go live (answer/9859654).

### Review times and what lengthens them
- Certain developer accounts get more thorough review: **up to 7 days, or longer in exceptional cases** (9859751). Certain apps under standard publishing may get extended reviews with the same range.
- Production access application: usually 7 days or less (14151465).
- Lengthens or blocks review: submitting non-compliant apps expecting reviewers to find issues (rejections, delays, lengthier appeals); privacy policy that misses the URL requirements; missing or broken sign-in details.
- Fetched sources give no typical review time for a normal update.

### Publishing statuses (9859751)

App status:
| Status | Meaning |
|---|---|
| Draft | Never published, or rejected during review |
| Internal testing | Internal testers via URL only |
| Closed testing | Discoverable; only selected testers can install |
| Open testing | Discoverable; anyone can become a tester |
| Pre-registration | Users can pre-register; notified on launch |
| Production | Available in chosen countries |
| No active releases | No rollouts on any track, or updates rejected |
| Unpublished | You unpublished; existing users only, updates for them only |
| Removed by Google | Removed indefinitely; submit a policy-compliant update to reinstate |
| Suspended by Google | Removed indefinitely; a successful appeal is required to reinstate |

Update status: No pending changes; In review; **Update rejected** (existing app; fix and resubmit, or appeal); **App rejected** (same, but for a Draft app's first publish); Changes not yet sent for review; Previous.
Item status: Draft; In review; Update rejected / App rejected; Available; Previous.

### Pre-launch report (9844487)
- Automated device testing of uploaded builds; set up at answer/9842757. Not guaranteed to find all issues.
- Severity: Errors = crashes, ANRs, defective libraries, restricted unsupported (non-SDK) APIs. Warnings = slow startup/load, sign-in or crawl issues, memory issues, unsupported APIs not yet restricted. Minor = missing content labels, color contrast, small touch targets, implementation issues.
- Tabs: Stability (crashes here do not affect your crash statistics), Android compatibility (non-SDK interfaces; fix Restricted first, then restriction imminent, then not imminent), Performance (FPS for game loops only, CPU, network, memory), Accessibility (content labeling, touch target size, implementation, low contrast), Screenshots.
- Firebase Test Lab custom tests: first 5 to 15 tests per day free.

---

## Technical quality requirements

Source: 17492799 (also referenced in the 2026-10-29 announcement). Not meeting any requirement "can affect an app's visibility and publishing capabilities on Google Play". None are optional.

### Current requirements (enforced now)

Core vitals bad-behavior thresholds (exceeding affects discoverability):

| Metric | Overall | Per phone model | Per watch model |
|---|---|---|---|
| User-perceived crash rate | 1.09% | 8% | 4% |
| User-perceived ANR rate | 0.47% | 8% | 5% |
| Excessive partial wake locks | 5% | - | - |
| Excessive battery usage | - | - | 1% |

Upload requirements:
- Apps with native code must support 64-bit architectures.
- Apps with native code must support 16 KB memory page sizes (Java/Kotlin-only apps comply by default).
- Wear OS 64-bit and 16 KB page size: required since 2026-09-15.
- TV 64-bit and 16 KB page size: required since 2026-08-01.

### Upcoming: memory usage (from February 2027; announced 2026-08-26)
- New core vitals: Memory usage (Anonymous RSS + Swap) and Bitmap memory usage. Shown under "Memory" in Android vitals and in the Play Developer Reporting API.
- Evaluated on the last 28 days, at P90 (10% of samples in a day exceed it). Mobile and tablet only. Evaluated on all app versions with data: Android 13+.
- App vs game is set by the Store settings category.
- Must comply with all memory thresholds to qualify for or keep Apps Experience Program and Level Up eligibility.

Anon RSS + Swap, P90 thresholds (Foreground / User-perceived services / Background; Cached has none). Tier ranges include their lowest value; Total Memory can be below advertised RAM.

| Physical RAM (Total Memory) | Apps FG | Apps UPS | Apps BG | Games FG | Games UPS | Games BG |
|---|---|---|---|---|---|---|
| 0 to 4 GB (0 to 3200 MB) | - | - | - | - | - | - |
| 4 GB (3200 to 4800 MB) | 2 GB | 1 GB | 1 GB | 2.25 GB | 2.0 GB | 2.0 GB |
| 6 GB (4800 to 6800 MB) | 2.25 GB | 1.25 GB | 1.25 GB | 2.75 GB | 2.5 GB | 2.5 GB |
| 8 GB (6800 to 9216 MB) | 2.25 GB | 1.5 GB | 1.5 GB | 3.5 GB | 2.75 GB | 2.75 GB |
| 12 GB (9216 to 14336 MB) | 3.25 GB | 1.75 GB | 1.75 GB | 4 GB | 3.2 GB | 3.2 GB |
| 16 GB (14336 to 18432 MB) | 4.25 GB | 2 GB | 2 GB | 5 GB | 3.5 GB | 3.5 GB |
| 16 GB+ (above 18432 MB) | - | - | - | - | - | - |

Bitmap memory, P90 bad-behavior: User-perceived services > 200 MB; Background > 200 MB; Cached > 400 MB; Foreground: no value given.

Remedies named: release memory in `onTrimMemory()` (`TRIM_MEMORY_UI_HIDDEN` for bitmaps), avoid static leaks and static Bitmap/View references, downsample images, Coil/Glide with memory-conscious caches. Check with `adb shell dumpsys meminfo <package_name>`, Memory Profiler, Perfetto.

### Upcoming: DEX code optimization (from February 2027)
- Every upload must reach at least **25% obfuscation, 25% optimization and 25% shrinking**, enforced only when DEX is non-negligible: **apps > 10 MB DEX, games > 50 MB DEX**. All form factors.
- Any tool may be used (R8 recommended, not required). Check DEX size and optimization percentages per bundle in the app bundle explorer. R8 Configuration Analyzer for tuning; CI/CD builds may differ slightly from local.

### Upcoming: zero-tap sign-in restoration (from April 2027)
- Apps with user sign-in (optional or mandatory), mobile and tablet only, must silently restore sign-in when a user moves to a new device via device-to-device transfer or cloud backup. Primary method: Android Restore Credentials API (Credential Manager), Android 9+.
- Out of scope or exempt: apps without sign-in; signed-out/guest users (must launch in the same unauthenticated state); permanently private and enterprise device management apps; games (guidance coming in 2027; single-account games encouraged to adopt); apps under strict regulatory mandates (e.g. financial services, healthcare) may request an exemption in Play Console **before** the enforcement date.
- Block Store integrations in production on or before **2026-09-30** that restore sign-in count as compliant; later or other integrations do not.
- Sign in with Google, other federated logins or passkeys alone do **not** satisfy it (they need user interaction). Applies to Flutter, React Native and third-party auth SDKs (Firebase Auth native support targeted for Q1 2027).
- Implementation: create the restore credential at app startup and right after sign-in; delete it on sign-out (auto-deleted on uninstall). Keep `isCloudBackupEnabled = true`; `android:allowBackup="true"` recommended, not required. Test with Android Studio Otter (2025.2.1)+ Backup/Restore App Data or `adb shell bmgr`.
- Already an Apps Experience Program requirement (AEP-RC-GAA). Non-compliant apps will be notified.

---

## Enforcement and appeals

### How decisions are made (9899234, 9899816)
- Inputs: app metadata (title, description), in-app experience, account information including past violation history, third-party code (you are responsible for SDKs and their practices), user reports and own-initiative reviews.
- Mix of automated models and trained human reviewers for nuanced cases.
- A notice may not list every violation; you must check the rest of the app and catalog. Unaddressed violations can bring further enforcement.
- Unless the notice says otherwise, actions apply in **all regions** and stay in effect unless an appeal is granted.
- Repeated or serious violations (malware, fraud, apps that may harm users or devices) of policy or the DDA lead to termination of individual or related accounts.

### Enforcement actions

| Action | Effect on app | Effect on account |
|---|---|---|
| Rejection | New app or update not published; prior version of an existing app stays live; installs, stats, ratings unaffected | No impact on standing. Do not resubmit until all violations are fixed |
| Removal | App and all previous versions removed; listing hidden; IAP and billing may stop until a compliant version is approved; listing restored after a compliant update | No immediate impact, but multiple removals may lead to suspension |
| Suspension | App and all previous versions removed; listing hidden; that APK/bundle can no longer be used; IAP and billing stop | Counts as a **strike**; multiple strikes can terminate individual and related accounts. Triggered by egregious or multiple violations, or repeated rejections or removals |
| Limited visibility | Discoverability restricted; still reachable by direct link; listing still visible | No impact |
| Limited regions | Downloadable only in some regions; elsewhere not findable; existing installs keep working but get no updates | No impact |
| Restricted developer account | All apps removed; cannot publish new or republish apps; listings and developer profile hidden; IAP stops; Console still accessible to provide info and fix account details | Can republish once all violations are fixed |
| Account termination | All apps removed; cannot publish; listings and profile hidden; IAP stops | Related accounts permanently suspended. Triggered by multiple suspensions or egregious violations. Any new account is also terminated, without refund of the registration fee |
| Dormant account closure | Account closed; data unavailable unless reinstated | Fee forfeited; new account allowed later |

Other enforcement triggers in sources:
- Misdeclared ads: app suspension (9859455).
- Keyword stuffing in name or descriptions: app suspension (9859152).
- Unrated (no content rating): may be removed (9859455).
- D&B mismatch not fixed by deadline: account restriction and app removal (13628312).
- Inaccessible developer email or phone: apps may be removed (13628312).
- Trader declaration missing by 2027-02-01: update blocks and global removal; false non-trader: global removal, suspension or termination (17594752).
- Unregistered package names after 2026-09-30: global removal (12253906).
- Manipulating the app review process is a Deceptive Behavior violation (18100766).

### Policy coverage (9899816)
- Policies cover everything the app displays or links to, including ads and user-generated content it hosts or links to, plus public developer-account content (developer name, landing page of the listed developer website).
- Apps may not let users install other apps. Apps giving access to other apps, games or software without installation (including third-party experiences) must ensure all that content meets every Play policy and may get extra review.
- Defined terms follow the DDA. Content must be rated per the Content Rating Guidelines.
- Apps that undermine user trust are not allowed; factors include patterns of harmful behavior, high abuse risk, complaints, news reports, prior violations, user feedback, and use of popular brands, characters and other assets.

### Appeals (9899142, 9859751, 9899234)
- Google reinstates apps if an error was made and the app does not violate policy or the DDA.
- Appeal via the instructions in the enforcement email or the appeal link on 9899142.
- Rejected app or update: fix and resubmit, or appeal. Removed by Google: submit a policy-compliant update. Suspended by Google: needs a successful appeal.
- Sign-in-details rejections can be fixed and resubmitted directly without contacting policy support.
- EEA developers may have additional recourse (answer/14659200).
- Related help: app verification (2992033), report a violation (1085703), fair warnings (2985876), app removed (2477981), account terminations (2491922).
- Google cannot give legal advice.
- No appeal response timeline appears in the fetched sources.

---

## Upcoming policy changes and deadlines

From 12253906 (deadline table) and 18100766 (2026-10-29 announcement: at least 30 days from 2026-10-29 to comply), plus dated items from 17594752 and 17492799. Newest deadline first. Dates YYYY-MM-DD.

| Deadline | Change | Announced | Policy page |
|---|---|---|---|
| 2027-08-25 | Local Network permission restricted to core functionality when device pickers are insufficient; apps targeting Android 17+ (API 37+) must submit a Play Console declaration | 2026-10-29 | answer/16909972#local_network (parent: answer/13986130; help: answer/16935362#local_network_permission) |
| 2027-08-25 | Manage Contacts permission restricted to core functionality when system pickers are insufficient; declaration required; others use narrowly scoped platform intents | 2026-10-29 | answer/16909972#manage_contacts (help: answer/16935362#manage_contacts_permissions) |
| 2027-04-14 | AppFunctions API: must follow all Play policies; must not deceive or manipulate AI agents, bypass security controls, or interfere with other apps | 2026-10-29 | answer/16909972#appfunctions |
| April 2027 | Zero-tap sign-in restoration (Restore Credentials) for apps with sign-in | 2026-08-26 | answer/17492799 |
| 2027-03-01 | Trader info shown to users; Play becomes marketplace model in EEA and UK | - | answer/17594752 |
| February 2027 | Memory usage thresholds and 25% DEX optimization thresholds | 2026-08-26 | answer/17492799 |
| 2027-02-01 | Trader status declaration due for existing accounts (new accounts: at creation) | 2026-10-29 reminder ("starting November 2026") | answer/17594752 |
| 2027-01-27 | Contacts Permissions policy: apps without need for broad access must use the Android Contact Picker | 2026-04-15 | answer/16909972#contacts-permissions (parent: answer/13986130; help: answer/16935362) |
| 2027-01-27 | Location Permissions: location button as recommended minimum scope for precise location; API 37+ must use it for one-time or infrequent requests; ACCESS_FINE_LOCATION needs a declaration | 2026-04-15 (clarified 2026-10-29) | answer/16909972#location-permissions |
| 2027-01-27 | READ_CALL_LOG no longer allowed for account verification via phone call; use Digital Credentials API, SMS Retriever API or SMS User Consent API | 2026-07-15 | answer/17225965, answer/10208820 |
| 2027-01-27 | Geofencing removed as an approved foreground service use case; use the Geofence API | 2026-04-15 | answer/16965181, answer/13392821 |
| 2027-01-27 | Subscriptions with ongoing eligibility-based discounts (e.g. student plans) must disclose eligibility criteria, verification process, and post-eligibility pricing and benefit changes | 2026-10-29 | answer/18204939 (parent: answer/9900533) |
| 2026-12-01 | Sellers into or out of Japan must complete payments authorization or payments are held globally | 2026-10-29 | support.google.com/paymentscenter/answer/17595997 |
| 2026-09-30 (past) | Register Play package names for developer verification or face global removal | 2026-07-15 | answer/10788890, answer/17125096 |
| 2026-09-30 (past) | Cutoff for Block Store integrations to count toward zero-tap sign-in | 2026-08-26 | answer/17492799 |
| 2026-09-15 (past) | Wear OS 64-bit and 16 KB page size support | - | answer/17492799 |
| 2026-08-26 (past) | Families: anonymous chat apps may not target children | 2026-07-15 | answer/17122218#families-policy (parent: answer/9893335) |
| 2026-08-26 (past) | Child Safety Standards extended to anonymous and random chat apps | 2026-07-15 | answer/17122524#child_safety (parent: answer/9878809) |
| 2026-08-26 (past) | Age-Restricted Content and Functionality extended to anonymous and random chat apps | 2026-07-15 | answer/17036597 (parent: answer/16302250) |
| 2026-08-01 (past) | TV 64-bit and 16 KB page size support | - | answer/17492799 |

Clarifications in the 2026-10-29 announcement (enforcement standards unchanged):
- Permissions and APIs that Access Sensitive Information (answer/16558241).
- All Files Access (MANAGE_EXTERNAL_STORAGE): minimum-scope principles reiterated (answer/16558241#all_files).
- Accessibility API: `isAccessibilityTool` flag usage and disclosure by app designation (answer/16558241#accessibility).
- Deceptive Behavior: no manipulating the app review process (answer/17006354).
- Families Self-Certified Ads SDK Program open to new applicants (answer/9900633; SDK list answer/12955712).
- Cryptocurrency: Hong Kong licensing now includes the Virtual Asset Trading Platform license; new "Additional Options" for local regulatory exemptions (answer/16329703).
- SMS/Call Log (answer/10208820): Government or authorized mobile network operator apps may use READ_CALL_LOG for Quality of Service reporting; backup-and-restore exception apps must show they can restore data to the default handler; SMS User Consent API added as an alternative.
- Payments: guidance for digital purchases through AI or agentic experiences (answer/10281818#AI_agentic_experience; policy answer/9858738).

Reminders in the announcement: Play Age Signals API launched globally; games for cars are generally available on open testing and production; updated Android XR app quality guidelines.

Older deadlines (over 3 months) are in the Policy Archive (answer/13386702).

---

## Ranking and discovery

Source: 9958766 (plus 9959470, 9959788).
- Ranking factors: user relevance, quality of the app experience, editorial value, ads, user experience on Play. Weighting depends on surface, device and personal preferences: Top Charts lean on popularity, search on query relevance; some apps rank higher on TV than mobile, or are device-limited.
- Google understands apps from developer metadata (title, description, category, graphic assets, content declarations), its own detection of features (e.g. "multiplayer"), and ratings, reviews and engagement.
- Search: exact-name queries return that title; broad queries weigh metadata plus quality and other signals. Narrow-audience apps get prominence only when Google is confident the user wants them.
- Quality covers the in-app experience and the pre-install experience (icon, title, screenshots, videos, description, links) and customer support. Signals: standard design and interaction patterns, good ads experience, expected functionality and content, compatibility, performance, stability, responsiveness. Low-quality apps are kept off discovery surfaces and from the top of search. Tools: app statistics, Android vitals, ratings and reviews analysis, peer comparisons.
- Editorial picks ("Editors' Choice", campaigns) weigh quality, novelty, design, usefulness, breadth of appeal.
- Paid ads appear in sections labelled 'ads' or 'sponsored'.
- Exceeding the core vitals thresholds above can affect discoverability (17492799).
- All apps follow the same rules; some features (early access programs, certain billing or data capabilities) may be offered only to a subset of developers, including some Google apps (9959788). Developer data from Play is generally aggregated and anonymized (9959470).
