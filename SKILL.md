---
name: google-play-review
description: >
  Google Workspace Marketplace review audit and publishing guide for Workspace
  add-ons (Gmail, Calendar, Drive, Docs, Sheets, Slides, Meet), Editor add-ons,
  Google Chat apps, Drive apps and web apps. Checks a project and its listing
  against Google's app review criteria, program policies and OAuth rules, then
  reports what would fail review. Use for /google-play-review, "will my add-on
  pass Marketplace review", a Marketplace rejection, or any question about
  publishing, OAuth verification, the Marketplace SDK or the store listing.
  Not for the Google Play Store (Android apps).
argument-hint: "[full|listing|oauth|code|publish|rejection|<question>]"
---

# Google Workspace Marketplace review

Everything here comes from Google's Marketplace docs, fetched 2026-12-04. Paths are relative to this file.

| File | Holds |
| --- | --- |
| `references/review-criteria.md` | Every review criterion: common rejection reasons, all-app checklist, per-integration checklists (Chat, Drive, Editor add-on, Workspace add-on per host, web app) |
| `references/publishing.md` | Publish flow, OAuth consent + verification, Marketplace SDK settings, store listing fields and asset sizes, drafts, re-review triggers, status messages |
| `references/policies.md` | Program policies and branding rules, condensed |
| `references/code-signals.md` | How to detect integration types in a repo and which criteria a code read can settle |

Google changes these pages. When a verdict hinges on an exact limit or a policy line, re-fetch the source URL listed at the top of that reference file.

## Pick the mode from the argument

- **No argument or `full`**: full audit, below.
- **`listing`**: listing and graphics rows of `review-criteria.md` + `policies.md`, against the listing text and assets the user supplies.
- **`oauth`**: scopes and verification, from the OAuth sections of `publishing.md` and the OAuth rows of `review-criteria.md`.
- **`code`**: steps 1–3 only.
- **`publish`**: walk the user through `publishing.md` in order, as a checklist for their app type.
- **`rejection`**: the user pasted a review document or email. Map each point to its criterion in `review-criteria.md`, find the cause in code or listing, give the fix, then remind them which edits trigger a fresh review (`publishing.md` → Re-review triggers).
- **A question**: open the one reference section that answers it and answer with the source line. No report.

## Full audit

1. **Identify integrations.** Use `references/code-signals.md` to find every integration in the repo (a listing can bundle several). Done when each integration is named with the file that proves it, or the user confirms there's no code to read.
2. **Gather what code can't show.** Ask once, in one message, for whatever is missing: listing text (name, short and detailed description, per language), icon/banner/screenshots, support-link URLs, developer info and trader status, visibility (public/private), installation setting, the scope list on the OAuth consent screen and in the Marketplace SDK, OAuth verification status, consent-screen user type and publishing status, and a test account if features sit behind sign-in or payment. Continue with what you have; mark criteria that depend on missing input as **Unverified**.
3. **Check code.** For each integration, apply every criterion in its `review-criteria.md` section plus the all-apps section, using the greps in `code-signals.md`. Record file:line evidence.
4. **Check listing and policy.** Apply the listing, graphics and developer-info criteria and `policies.md` to what the user gave. Open each support link (privacy policy, terms, support) and confirm it loads and points to the right kind of page.
5. **Check the hard gates.** These block approval outright, so verify each explicitly:
   - Consent screen user type is External and publishing status is In production (not Internal, not Testing).
   - OAuth verification is complete if any sensitive or restricted scope is used; restricted scopes may also need a security assessment.
   - Scopes are identical across consent screen, Marketplace SDK and manifest, and each is the narrowest that works.
   - App name matches the consent-screen name, is ≤ 50 characters, and has no Google trademark except "for <Product>™".
   - The app is production-ready: no staging/dev URLs, no work-in-progress features.
6. **Report.** Done when every criterion for the app's integrations has a verdict.

## Report format

Write `marketplace-review.md` in the project root (or reply inline if there's no project):

```
# Marketplace review: <app name>
Integrations: <list>   Visibility: <public/private>   Date: <today>

## Blockers (will fail review)
- [ ] <criterion> — <evidence file:line or listing field> — <fix>

## Likely failures
## Recommended (Google marks these "Recommended")
## Unverified (needs input from you)
## Passed
```

Rank Blockers by the common-rejection list in `review-criteria.md` first (OAuth setup and verification, trademark use, broken links, poor screenshots, unfinished app). Each line names the criterion as Google words it, so the user can match it to a review document.

Private apps skip Google's review, but the OAuth, listing and policy rules still apply; say so in the report header when visibility is private.
