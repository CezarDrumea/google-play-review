# Publishing to the Google Workspace Marketplace

Sources (fetched 2026-12-04):
- https://developers.google.com/workspace/marketplace/how-to-publish
- https://developers.google.com/workspace/marketplace/configure-oauth-consent-screen
- https://developers.google.com/workspace/marketplace/enable-configure-sdk
- https://developers.google.com/workspace/marketplace/create-listing
- https://developers.google.com/workspace/marketplace/manage-app-listing

## Before you start

- The app must extend at least one Google Workspace application.
- **Public vs private is permanent.** Once chosen and the App Configuration page is saved, it can't be changed.
  - Public: anyone can find and install it; needs Google review; must meet the program policies and review criteria.
  - Private: only for your Workspace org (needs a Workspace account, not @gmail.com); listed under Internal Apps; publishes immediately. Private + Unlisted hides it from browse/search, reachable only by URL.
  - A consumer (@gmail.com) account can only publish publicly.
- Orgs may allowlist Marketplace apps or restrict Chat apps; an admin there must add your app.

## Publish steps, in order

1. **Cloud project.** Create one (or reuse the app's existing project). Enable billing.
2. **Configure OAuth** (below). Public apps may need OAuth verification.
3. **Test the app** against the functionality and UX criteria in `review-criteria.md`. Have a website and logo ready.
4. **Enable and configure the Marketplace SDK** (below).
5. **Create the store listing** (below). Required even for private apps.
6. **Submit.** Store Listing → Submit For Review. Private → live now. Public → Google review.

Installation settings decide who can install (all users vs admins only) for both public and private apps.

## OAuth

Three tasks: fill out the consent screen, create the OAuth 2.0 credential, submit for OAuth verification (public apps with sensitive/restricted scopes).

### Scopes in three places — they must match
- **OAuth consent screen** (Data Access): used for OAuth verification.
- **Marketplace SDK** App Configuration → OAuth Scopes: used to authorize domain-wide and individual installs.
- **Manifest** (e.g. Apps Script `appsscript.json`): what the code needs to run. With several integrations (e.g. a Sheets and a Docs add-on) each manifest holds only its own scopes, while consent screen and SDK hold the union.

Always the narrowest scope (e.g. Drive read-only, not full Drive). Look for non-sensitive alternatives to anything in "Your sensitive scopes" / "Your restricted scopes" to avoid extra review. Internal-only apps don't list scopes on the consent screen and need no extra review for sensitive/restricted scopes.

### Consent screen (Google Auth platform → Branding / Audience / Data Access)
- App name (must equal the listing name), user support email.
- Audience: user type. Public Marketplace apps need **External** and publishing status **In production**; Internal or Testing is a top rejection reason.
- Contact email; accept the Google API Services User Data Policy.
- External apps: add test users while testing.
- Privacy policy link here and in the Marketplace SDK.

### Credential
- Apps Script: switch the script from its default Cloud project to your standard project; the credential is created automatically.
- Otherwise: create an OAuth client ID.

### OAuth verification (public apps)
- Required for sensitive or restricted scopes. Needs a **demo video** showing the flow that uses each scope. Restricted scopes may also need a **security assessment**.
- Submit: APIs & Services → OAuth consent screen → Edit app → Submit for verification → justifications → Submit.
- Some apps need a draft listing first (e.g. Classroom add-ons create a draft in the SDK, record the demo video from it, then submit for app review after verification).
- You can keep publishing while verification runs, but the listing **can't be approved until verification completes**.
- Changing to different sensitive/restricted scopes later → OAuth verification again, but not app review again.
- SDK error "OAuth verification is required for sensitive or restricted scopes": you can save a draft but not publish. Publishing still works if no *new* unverified sensitive/restricted scopes are added, or if you're only removing them. Fix: get verified.
- Adding scopes to a live listing before approval shows users the **unverified app** screen and applies quota limits until approved.

### OAuth verification vs app review
- OAuth verification: consent screen accurately represents identity and intent; no misuse of user data.
- App review: the Marketplace SDK info, plus the app's features and usability.

## Marketplace SDK (App Configuration)

Enable **Google Workspace Marketplace SDK** (`appsmarket-component.googleapis.com`), not the Marketplace API (that one is for licensing/billing).

- **App visibility**: Public / Private (/ Unlisted). Permanent.
- **Installation settings**:
  - Individual + Admin Install (default). The only option for Chat apps.
  - Admin Only Install: only admins install for domain/OU/group; shows in search only for admins and signed-out users. Use if the app needs domain install.
- **App integrations** (at least one; several can share a listing). Per-integration setup:
  - Workspace add-on: deployment ID (Apps Script: Deploy → Manage deployments → copy ID; HTTP: "HTTP or other deployments" → Select Deployment). Extends Chat → also configure the Chat API.
  - Editor add-on: script ID (Project settings → IDs) and version number (Manage deployments → Configuration).
  - Chat app: configure the Chat API; non-add-on Chat apps configure interaction events there; AppSheet apps follow AppSheet's publish steps.
  - Drive app: enable and configure the Drive API.
  - Web app: universal nav URL (Apps Script: Deploy → New deployment → Web app); must be in production; listing needs 96×96 and 48×48 icons.
  - Integration statuses: Unsaved, Draft, Under review, Published.
- **OAuth scopes**: full list, matching consent screen and manifest.
- **Developer information** (shown on the listing):
  - Trader status (EEA). Unset → "Trader status unspecified".
  - Developer name (traders: trading or legal name).
  - Mailing address (required for traders).
  - Developer website URL.
  - Developer email: not shown publicly; Google uses it during review and for Editor add-on feedback when no Report Issue URL is set. Keep it monitored and able to receive external mail.
  - Application website URL (optional).
- Save Draft. Optional: Analytics tab → Google Analytics ID.
- Permission error `workspacemarketplace.appconfiguration.view / .update`: grant `roles/appmetadata.workspaceMarketplaceAppConfigurationAdmin` (or a custom role). Editor/Owner also work but are over-broad.

## Store listing

Console: APIs & Services → Google Workspace Marketplace SDK → Store Listing.

### App details (required)
| Field | Rule |
| --- | --- |
| Language | One or more; users see their language, else the default |
| Application name | Equals consent-screen name; ≤ 50 chars; no "Google" or Google product names |
| Short description | ≤ 200 chars |
| Detailed description | < 16,000 chars; shown under screenshots |
| Category | Most fitting one |

Pricing (optional, recommended): Free of charge · Free of charge trial · Free of charge with paid features · Paid.

### Graphic assets
| Asset | Requirement |
| --- | --- |
| Application icons | 32×32 and 128×128 (web apps also 48×48 and 96×96); square, transparent, in color |
| Card banner | 220×140 |
| Screenshots | 1–10, at least one showing the Google integration; 1280×800 recommended (640×400 or 2560×1600 accepted); square corners, no padding (full bleed) |
| YouTube promo videos | Optional |

### Support links
Required: Terms of service, Privacy policy, Support. Optional: Setup, Admin config, Help (Editor add-ons; adds "Learn more"), Report issue (Editor add-ons; adds "Report an issue").

### Distribution
Optional region limit (clear All Regions). Outside those regions the listing isn't in search and direct links error. Include each region's language in App Details.

### After publishing
- Share listing access by adding people to the Cloud project (IAM). For Apps Script, keep the script on a shared drive so no single account owns it.
- Install on a test domain and confirm it works.
- Status: emails to the developer email; or the top of the Store Listing page. Chat apps: Chat API config App status must be **Live**.

## Updating a live listing

- App Configuration → Save; Store Listing → Publish.
- **Drafts**: Save Draft on both tabs → "You're viewing a draft". Add yourself (and up to 100 others) as **draft testers**; for public listings they must be Gmail accounts, for private ones the same domain; testers aren't notified automatically; an opt-out URL is required. Web, Drive and Chat app changes can't be previewed.
- **Re-review triggers** (public listings): adding an app integration type; adding host products to a Workspace add-on; editing anything in App Details (language, name, short or detailed description).
- While in review the draft can't be edited; Cancel Review returns it to draft (resubmitting right after may error, wait first). The live listing stays up throughout.
- Failed review: live listing unchanged; email explains; edit and resubmit, or Discard draft.

### Status messages
| Message | Meaning |
| --- | --- |
| You're viewing a draft | Unpublished changes saved; Discard draft to revert |
| …Changes made in this draft require a review before publishing | An App Details field changed |
| The draft is in review and can't be edited | Submitted; auto-publishes on approval |
| The draft didn't pass review and wasn't published | Review document sent; fix and resubmit |
| This app is published | Live |
| The app was unpublished from Google Workspace Marketplace | Google pulled it for a policy issue |

### Ownership, moves, unpublishing
- Always have more than one Cloud project owner; losing the sole owner loses the listing (recover via a Cloud support case).
- Moving a private app's project to another org leaves the app with the original org; replicate it in a new project in the new org.
- Unpublish: Store Listing → Unpublish. Hides it and blocks existing users, but doesn't reliably remove it from existing installs; to fully retire an app, delete the Cloud project.
