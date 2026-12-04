# Program policies and branding (condensed)

Sources (fetched 2026-12-04):
- https://developers.google.com/workspace/marketplace/terms/policies (last updated 2025-08-28)
- https://developers.google.com/workspace/marketplace/terms/branding (last updated 2022-06-15)

Violations can lead to rejection, unpublishing, removal, blocklisting or account deletion. Google can check these before or after publishing.

## Listing policy
- Listing and the page it links to follow these policies, the Google APIs branding guidelines and the Marketplace Developer Agreement.
- Business-related.
- Supports OAuth2 so Workspace users get accounts and sign in without another username/password, where feasible.
- Installable app that **never prompts end users for consent after an admin installs it** domain-wide.
- Uses one or more core Google Workspace Services APIs.
- Failing these → Google sets the listing to unpublished and emails the developer email.

## Spam and placement
- **Repetitive content**: no multiple apps (incl. related accounts) with duplicate functionality.
- **Keyword spam**: no misleading/irrelevant/excessive metadata in name, descriptions, icon, banner, screenshots, developer name. Examples: lists of brands or regions without added value; profanity; the same keyword **more than 5 times**; emojis or repeated special characters in the title; ALL CAPS words (unless part of the brand); unattributed or anonymous testimonials.
- No manipulating ratings, reviews or installs (incentivized or fraudulent).
- No app whose only purpose is to install or launch another app; no broken functionality.
- No notification abuse (spam, ads, phishing).
- No sending messages on the user's behalf without the user confirming content and recipients.

## User data
- Disclose collection, use and sharing; use data only as disclosed; follow the Google API Services User Data Policy.
- Personal or sensitive data → post a privacy policy and transmit with modern cryptography.
- Privacy policy linked in **both** the Marketplace SDK and the OAuth client configuration, and comprehensively covers collection, use, sharing and the types of parties shared with.
- Data use not closely tied to listed/visible features → prominent disclosure plus affirmative consent before collection.
- Never publicly disclose financial, payment or authentication info.
- **Limited use**: only for the single purpose; transfer to third parties only as needed for it, for law, abuse prevention, or a merger with prior consent; no human reading of user data except with explicit consent, aggregated/anonymized internal ops, security, or law. Restricted-scope data follows the User Data Policy.

## Content
No sexual content, CSAM or child endangerment, unauthorized images of minors, gratuitous violence, harassment, hate speech, violent organizations, IP infringement, illegal activity, regulated goods (alcohol, gambling, pharma, tobacco, weapons…), malware, crypto mining, paywall/login circumvention.

- **Impersonation**: don't claim endorsement by or affiliation with another company; don't mimic the Marketplace or OS/browser warnings; device-setting changes need consent and must be reversible.
- **Deceptive practices**: descriptions state the real functionality; no claims the app can't deliver; no ranking claims like "Number One App". **A blank description, missing icon or missing screenshots is rejected.**
- **Misleading marketing**: no false scarcity or urgency; claims about performance, security and data handling must be true.
- **Code**: no obfuscation or hidden functionality (incl. remotely fetched code). Minification (whitespace, short names, concatenation) is fine.

## Material information (listing must state clearly)
- Main characteristics: accurate description of core functionality and purpose.
- Developer identity: legal business name, physical business address, monitored support email.
- Pricing (below).
- Subscriptions: duration and renewal terms; UK 14-day cooling-off right with one-step cancellation; any required renewal reminders.

## Transparent pricing
- Headline price on the listing = **total** price incl. mandatory fees and taxes.
- No drip pricing (adding mandatory fees later in checkout).
- Usage-based pricing: state clearly how the total is calculated (a direct link is allowed if space is short).
- Optional add-ons must be clearly optional.
- Taking payment: secure handling per PCI and privacy law; clear terms of sale incl. refunds; say upfront if basic functionality costs money; make clear you, not Google, are the seller.

## Permissions
- Request only the minimum scopes for features that exist now; no "future-proofing".
- Request in context via incremental auth where possible.

## Ads
- **No ads inside apps integrating with Workspace products.** (AdSense can't be used in Products.) Where ads appear around the product, they must be attributed, removable, not impersonate system UI, and no ad walls.

## Other
- Deceptive install tactics (misleading CTAs, unclear disclosures before the listing, unrelated required actions) → removal.
- Security vulnerabilities → may be removed until fixed.
- Removal notices go by email to the developer account; make sure it receives external mail and doesn't spam-filter it.
- Repeat or circumvention → account termination.

## Branding
- No Google trademarks or confusingly similar marks as the app or company name.
- Exception: compatibility phrasing "for", "for use with", "compatible with" + trademark + ™, e.g. "for Gmail™", including in the title.
- Attribute: e.g. "Productivity tool for Google Chat™" … "Google Chat™ is a trademark of Google LLC".
- No Google logos or modified Google brand elements as the app logo.
- Standard, unaltered screenshots of Google services are allowed for illustration.
- A Marketplace HTML badge may be used to promote the app.
