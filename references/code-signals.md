# Reading a repo for Marketplace review

These are search heuristics for mapping code to the criteria in `review-criteria.md`. The criteria are Google's; the greps are ours, so confirm each hit by reading the code around it.

## 1. Identify integrations

| Integration | Signals |
| --- | --- |
| Apps Script project | `appsscript.json`, `.clasp.json`, `*.gs` |
| Workspace add-on (Apps Script) | `appsscript.json` has `addOns` with `common` and host keys: `gmail`, `calendar`, `drive`, `docs`, `sheets`, `slides` |
| Workspace add-on (HTTP / other runtime) | Deployment JSON with `addOns` + `oauthScopes` (used with `gcloud workspace-add-ons deployments`); card JSON responses from a server |
| Meet add-on | `@googleworkspace/meet-addons` package, `createAddonSession`, side panel / main stage pages |
| Editor add-on | `createAddonMenu()`, `onInstall(e)`, `onOpen(e)`, `e.authMode`, `HtmlService` sidebars/dialogs, no `addOns` key |
| Chat app | Apps Script `onMessage` / `onAddToSpace` / `onRemoveFromSpace`, or `chat` in `appsscript.json`; HTTP handlers for event types `MESSAGE`, `ADDED_TO_SPACE`, `REMOVED_FROM_SPACE`, `CARD_CLICKED`, `APP_COMMAND`; Chat API client usage |
| Drive app | Drive API client, Drive UI integration (Open with / New), `drive.file` scope |
| Web app | `doGet` with a `webapp` block in `appsscript.json`, or a standalone web app reached by the universal nav URL |

A single listing can bundle several; check each one's section.

## 2. Code-checkable criteria

### All apps
- **Scopes**: collect every scope from `appsscript.json` `oauthScopes`, HTTP deployment files and client-library init code. Flag broad scopes when a narrower one would do (e.g. full `auth/drive` when only app-created files are touched → `drive.file`; read-write where only reads happen → `.readonly`). Classify sensitive/restricted against https://developers.google.com/identity/protocols/oauth2/scopes; any such scope means OAuth verification is required (restricted may add a security assessment). Unused scopes are a finding.
- **Scope parity**: the manifest list must match what the user reports for the consent screen and Marketplace SDK (union across integrations).
- **Name**: `addOns.common.name` / `calendar.name` vs the listing name.
- **Non-production URLs**: grep config and code for `localhost`, `127.0.0.1`, `ngrok`, `staging`, `-dev.`, `.dev.`, `test.`, `sandbox` in endpoints the shipped app calls.
- **Sign-out**: if the app signs into a third-party service, find sign-out and confirm it revokes tokens (Apps Script: `OAuth2` library `reset()` or a token-revoke call) and returns to the sign-in start.
- **Feedback and loading**: every action handler returns a notification, confirmation or error; long calls show a loading state.
- **Ads**: any ad SDK or ad markup is a policy blocker.
- **Obfuscation**: obfuscated (not merely minified) bundles or remotely fetched code are a policy blocker.
- **Credentials**: the user shouldn't type a password after Google sign-in; look for username/password forms in add-on UI.

### Editor add-on
- `appsscript.json` `runtimeVersion` is `"V8"`.
- `onInstall(e)` calls `onOpen(e)`; `onOpen` builds the menu with `createAddonMenu()` and respects `e.authMode` (in `AuthMode.NONE`, no calls that need authorization).
- `alert(` / `confirm(` inside HTML files → must be a dialog instead. Error text says what the user should do.
- One primary (blue `.action`) button per view; buttons disabled while a `google.script.run` call is pending.
- Destructive writes (`clear()`, `setValues` over existing data, `deleteSheet`) have a confirmation or write to a new sheet.
- External links use `target="_blank"`.
- `dependencies.libraries` count: many libraries is a performance finding.
- Sidebar width/content that would overflow 300px.

### Workspace add-on
- `addOns.common.homepageTrigger` exists (homepage required).
- Universal actions (`addOns.common.universalActions`) include working Sign out / About / Support for Gmail.
- Gmail: every `UrlFetchApp.fetch` and `OpenLink` URL is `https://`, has a full domain and a non-empty path; `urlFetchWhitelist` / `openLinkUrlPrefixes` entries have no wildcards.
- Calendar: `logoUrl` starts with `https://lh3.googleusercontent.com/` and equals the listing icon; `conferenceSolution` entries exist, names lack "Google Calendar" and are ≤ 30 chars; conference data goes in `ConferenceDataService` structured fields, not event notes; only conference fields are edited.
- Drive / Docs / Sheets / Slides storing files: `DriveApp.createFile(` or Drive API `files.create` without a parent folder lands in My Drive root → finding. App-data config should use `appDataFolder`.
- Link previews / smart chips: `linkPreviewTriggers` URL patterns are for domains the developer owns.
- Cards: widget choice matches the data (switch for booleans, etc.).

### Chat app
- Handler for added-to-space / DM start that sends a welcome message distinct from help.
- A help path (slash command or "help" text) that explains usage.
- Every `MESSAGE` path returns a response, including unknown input.
- Work that can exceed 2 seconds sends an interim "working on it" message (async reply via Chat API).
- Notifications the app pushes have an off switch.
- Link previews only for domains the developer owns.

### Meet add-on
- No dependence on third-party cookies for sign-in or main flows.
- One Tap + "Sign in with Google" fallback when signed out.
- Dark-mode logo URL in the manifest.
- Main stage used only for multiplayer; start-activity cancellation handled.
- No `location.reload()` or navigation that drops the user out of the meeting.

### Drive app
- No Chrome extension that manipulates Drive's DOM.
- File storage rules as above.
