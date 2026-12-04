# App review criteria

Source: https://developers.google.com/workspace/marketplace/about-app-review (fetched 2026-12-04). "(Rec)" marks criteria Google labels Recommended; everything else is required.

## How review works

- Only **public** apps are reviewed. Private apps publish to the org immediately.
- Google reviews the app and its listing against design, content and style guidelines, then emails the developer email set in the Marketplace SDK.
  - Needs work → a review document listing what to improve. Fix and resubmit.
  - Approved → published automatically, plus a notification email.
- Review typically takes **several days**, depending on recent submission volume and how much work the app needs.
- OAuth verification is a separate process; the listing can't be approved until it is complete (see `publishing.md`).

## Common reasons an app fails review

OAuth verification
- Consent screen set up wrong, e.g. user type **Internal** or publishing status **Testing**.
- OAuth verification not completed.

Listing
- Google trademarks misused in name, logo or descriptions (see `policies.md` → Branding).
- Links broken or pointing to the wrong thing (e.g. privacy-policy link goes to a support page).
- Screenshots/images low quality or not representative of the app.

Readiness
- App still in testing, not publicly ready.
- Bugs, or not fully functional.

## Requirements for all apps

### App name
- No other listing has the same name.
- Doesn't impersonate another developer, entity or app.
- No version number.
- Matches the name on the OAuth consent screen.
- Not vague or too generic.
- 50 characters or fewer.
- (Rec) Title Case.
- (Rec) No punctuation, especially parentheses.
- (Rec) Matches the name shown inside Workspace apps (e.g. add-on manifest name ≈ listing name).

### Developer information
- Developer name and website accurately represent and lead to info about the developer.
- They don't misrepresent identity or affiliations.
- Trader / non-trader status declared (EEA consumer law). If unset, the listing shows "Trader status unspecified".

### App description
- Every link works and points to the right content.
- If a third-party service is involved, the description says what it does and how the app interacts with it (link optional).
- Short and detailed descriptions are understandable.
- Short and detailed descriptions are not identical.
- (Rec) Pricing info complete and accurate.
- (Rec) Each language has a full set (name, short, detailed) with no language mismatch.

### Functionality
- No obvious bugs; every action, edge cases included, works. Loading shows a loading indicator.
- Clear interaction with Google APIs.
- Adds new or extended functionality, not equivalent to what Google products already do.
- Not for advertising or spam.
- Fully functional, not a test or work in progress.
- If features need an account or payment, a **test account** on the developer's system is provided to reviewers.

### User experience
- No Google brand assets, trademarks or Google-branded content in the app or its name.
- Authorization and sign-in happen once; one-click SSO, ideally zero-click.
- After an admin grants scopes domain-wide, users aren't prompted for scopes again.
- No credential entry after signing into Google; at most a "Sign in with Google" click.
- Labels, menu items and titles are consistent and action-named (Delete / Cancel, not Yes / No).
- If sign-in exists, sign-out works: tokens revoked, sign-in restarts cleanly.
- Every action shows feedback (confirmation or error).
- No broken or fuzzy images.

### Graphics
- Icons correctly sized, square, transparent background (sizes in `publishing.md` → Graphic assets).
- Icon represents the app's name or function.
- Icon in color, not grayscale.
- Icon has no Google trademarks.
- Screenshots/images not blurry, hard to read or inappropriate; they represent the app accurately.
- Icons/screenshots don't mimic another brand's or app's visual identity.
- (Rec) Screenshots show how to use the app and what it does.

### OAuth
- OAuth verification passed, narrowest scopes possible, all scopes integrate correctly with Google APIs.

## Google Chat app

Name
- Buttons to talk to the app are available from the description.
- Name starts with A–Z (uppercase) or 0–9, not a symbol.

Functionality
- Has interactive features; can be added to DMs or spaces.

User experience
- Sends an unprompted **welcome message** every time a DM starts or it's added to a space; the welcome differs from Help.
- Supports a **"Help"** command that gets users started.
- Always responds when spoken to in a space or DM.
- Messages have correct spelling, capitalization, punctuation and grammar; nothing malicious, offensive or abusive.
- Text and card formatting clear, concise, consistent, per Google requirements.
- If a response takes **> 2 seconds**, sends a message explaining the delay.
- Notifications can be turned off by the user.
- Can be added to a space by @mention.
- Can be removed from a space via the View members menu.
- Tells the user everything needed to interact with it.
- Card format meets Google requirements.
- Available from **Find apps** in the Chat menu.
- External URLs it calls are not staging or dev environments.
- In spaces, @mention is required in every message to the app.
- Link previews of third-party domains: relevant, supplemental info (e.g. deal account, amount, stage), and the developer is affiliated with the previewed domain.
- (Rec) Can receive and send DMs, so admins can install it for their org.

Graphics
- Recognizable, clear avatar.

Console gate: the Chat API configuration **App status** must be **Live**; if Disabled the listing stays unpublished whatever the SDK says.

## Google Drive app

Functionality
- Doesn't use Chrome extensions to manipulate Drive's HTML.
- Sensitive or restricted scopes → OAuth verification.
- Restricted scopes → also a security assessment.

User experience
- Stores files in a user-picked folder or a created-and-reused app folder; config may go in the App Data folder. Never dumps files into the root of My Drive.
- Only stores files tied to its documented functionality.

## Editor add-on (Docs, Sheets, Slides, Forms)

Functionality
- Includes every action its workflow needs. Examples: styling the whole doc also offers selection-only; uploading sheet data to a feed links to that feed; requiring an account links to account creation.
- Has menu items under the Add-ons menu.
- Even custom-function-only add-ons include proper documentation.
- `onInstall()` and `onOpen()` populate the menu, both on first install and when another file is opened.
- Authorization modes set up correctly (`AuthMode` handling in the editor auth lifecycle).
- Runs on the Apps Script **V8** runtime.

User experience
- Provides the info needed to understand and use it.
- Doesn't overuse libraries (performance).
- Errors avoided, else handled: shown in a dialog (not a JS `alert` or the red bar), in plain language, saying what to do; where possible a button fixes it.
- External links open in new windows and are correct.
- Intuitive: always clear what to do; accessible, no jargon; workflows facilitated; user and content kept safe.
- Follows the Editor add-on UI style guide and uses the add-ons CSS package.
- One blue primary action per display.
- One dialog at a time, never overlapping.
- UI fits: no "…" truncation, little vertical scrolling, width ≤ 300px (no horizontal scrollbar).
- Confirmation or warning before every sensitive action (e.g. overwriting a sheet), or design the risk away (e.g. import into a new sheet by default).
- Actions can't be triggered twice while loading (buttons disabled or hidden).

## Google Workspace add-on

### Name
Calendar
- If `calendar.name` or `common.name` is used, it's identical to the listing name.
- `calendar.conferenceSolution` name doesn't contain "Google Calendar".
- (Rec) Conference solution name ≤ 30 characters.

### Functionality
- Uses the right UI element (card widgets, or iframed UI in Meet), e.g. a switch for a boolean.

Calendar
- Secondary calendars and delegation supported or handled gracefully (conference creation doesn't fail on another editable calendar).
- Recurring events work.
- With `calendar.conferenceSolution`, at least one solution is provided.
- Conference data uses structured fields (video link, phone, SIP, access codes), never the notes field.
- Only edits conference details, no other event fields.
- Conference creation takes **< 5 seconds**.

Gmail — if `UrlFetchApp` or `OpenLink` URLs are used:
- URL valid; HTTPS, not HTTP; full domain given; path not empty (`https://altostrat/` OK, `https://altostrat` not).
- No wildcards in `UrlFetchApp` URLs (`urlFetchWhitelist`).

Meet
- Login and user journeys work with third-party cookies disabled.
- Functionality relevant to running or joining a meeting.
- Nothing makes users leave the meeting (e.g. browser refresh).
- Multiplayer: all participants can collaborate without permissions set in advance; permissions adjustable in-session.
- Handles cancellation of the start-activity flow and allows restarting it from the app.
- Side panel provides sign-in and activity setup.
- No bot invitation and no reliance on a bot being in the meeting.

### User experience
- Has a homepage (converted Gmail add-ons get a default).
- UI elements work: no duplicated items; back, refresh, update buttons behave.
- After authorization, a welcome view (homepage card, or web page in Meet) with sign-in button if needed, logo and short description.
- Sign-in button opens the third party's own customized sign-in page that makes clear a non-Google service is involved.
- UI fits: no "…" truncation, little vertical scrolling, width ≤ 300px.
- Doesn't overuse libraries.

Calendar
- Conferences created are valid and display correctly on the third-party site.

Docs — link previews (smart chips) of third-party domains:
- Relevant, supplemental info; developer is affiliated with the previewed domain (the URL pattern that triggers the chip).

Drive
- Same file-storage rules as Drive apps: user-picked or reused app folder, App Data for config, nothing dumped in My Drive root; only files tied to documented functionality.

Gmail
- No mention of or link to Chrome extensions without justification.
- More actions (⋮) menu holds working universal actions (Sign out, About, Support…).

Meet
- License/subscription required → friendly message when the user lacks one, stating the reason and what to do.
- Listing states license/subscription requirements; with a paid tier, links to a pricing or contact-sales page.
- Not signed in → Google One Tap prompt with "Sign in with Google" fallback (other logins may be added).
- Responsive design.
- Works with third-party cookies disabled.
- No horizontal scrolling in the iframe.
- Main stage only for multiplayer experiences with simultaneous manipulation; single-player uses the side panel.
- (Rec) Shows who is signed in.
- (Rec) Language follows the browser's locale.
- (Rec) Content picked through a browser with recently accessed content.
- (Rec) Closes the side panel after launching to the main stage when it's no longer needed.

### Graphics
Calendar
- Conferencing-solution logo is a public URL.
- With `calendar.conferenceSolution`, its logo meets `calendar.logoUrl` requirements.
- `calendar.logoUrl` / `common.logoUrl` is identical to the listing icon.
- That logo URL starts with `https://lh3.googleusercontent.com/`.

Meet
- Brand logo sized and styled to be identifiable in the side panel.
- Dark-mode logo URLs set in the add-on manifest.

### OAuth
Drive
- (Rec) Include `drive.addons.metadata.readonly` to receive limited metadata.

## Web app

- The universal navigation URL points to a real web app; a plain page without functionality doesn't count.
- Must be in production and fully functional; listing needs extra 96×96 and 48×48 icons.
