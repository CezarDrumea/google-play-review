---
name: google-play-review
description: >
  Google Play review audit for Android apps (Kotlin/Java, Jetpack Compose,
  React Native, Expo, Flutter). Checks the code, manifest, SDKs, store listing
  and Play Console declarations against Google Play's Developer Program
  Policies, then reports what would get the app rejected, removed or
  suspended. Use for /google-play-review, "will my app pass Google Play
  review", a Play rejection or policy email, an appeal, or any question about a
  Play policy, permission declaration, Data safety form, target API level,
  closed testing for new accounts, billing, ads, Families or store listing
  rules.
argument-hint: "[full|privacy|permissions|payments|ads|families|listing|content|security|process|rejection|<question>]"
---

# Google Play review

Built from Google's Developer Policy Center and Play Console Help, fetched 2026-12-04 (policy update of 2026-10-29 included). Paths are relative to this file.

| File | Holds |
| --- | --- |
| `references/review-process.md` | Account requirements, closed testing for new personal accounts, every App content declaration, tracks and review times, technical quality, enforcement and appeals, dated table of upcoming policy deadlines |
| `references/privacy-permissions.md` | User Data, prominent disclosure, Data safety, account deletion, each sensitive permission and API (current and upcoming rules) |
| `references/device-security.md` | Device and network abuse, deceptive behavior, misrepresentation, target API level, SDK requirements, malware, unwanted software |
| `references/monetization-listing.md` | Payments and Play Billing, subscriptions, ads, Families, metadata, store assets, ratings, spam and minimum functionality |
| `references/content-policies.md` | Restricted content (UGC, health, finance, gambling, AI-generated, blockchain…), impersonation, IP |

Policies change every few months. Each reference file lists its source URLs; when a verdict hinges on a date, number or exact rule, re-fetch that page. Check the deadlines table in `review-process.md` against today's date: a rule whose deadline has passed is current.

## Pick the mode from the argument

- **No argument or `full`**: full audit, below.
- **A scope** (`privacy`, `permissions`, `payments`, `ads`, `families`, `listing`, `content`, `security`, `process`): run steps 1–2, then only the matching reference file (`permissions` and `privacy` → `privacy-permissions.md`; `payments`, `ads`, `families`, `listing` → `monetization-listing.md`; `security` → `device-security.md`; `process` → `review-process.md`).
- **`rejection`**: the user pasted a rejection, removal or policy email. Name the policy each point cites, find the cause in code, listing or declarations, give the fix, then explain the resubmission or appeal path from `review-process.md` → Enforcement and appeals.
- **A question**: open the one section that answers it and answer with the policy's own wording and URL. No report.

## Full audit

1. **Map the app.** Find the Android project: native (`app/src/main/AndroidManifest.xml`, `build.gradle(.kts)`), React Native (`android/`), Expo (`app.json`/`app.config.*` → `android`, plus plugins), Flutter (`android/app/`, `pubspec.yaml`). Record `applicationId`, `targetSdk`, `minSdk`, every `<uses-permission>`, foreground service types, exported components, and every dependency (Gradle, `package.json`, `pubspec.yaml`) with its category: ads, analytics, billing, auth, crash, location, social, AI. Libraries add permissions through manifest merging; if a merged release manifest exists under `app/build/intermediates/`, read it, otherwise list library-sourced permissions as **Unverified**. Done when every permission and SDK is listed with the file that declares it.
2. **Gather what code can't show.** Ask once, in one message, for whatever is missing: account type (personal/organization) and creation date, track the app is headed to, store listing text (title, short and full description), screenshots and icon, privacy policy URL, Data safety answers, target audience and content rating answers, ads declaration, app access instructions or test credentials, monetization model, countries. Carry on with what you have; criteria that need missing input are **Unverified**.
3. **Apply every reference file.** For each policy section, decide whether it applies (from the app map and the user's answers). For each that applies, check every rule using its audit signals, and record evidence as file:line, listing field or declaration. Skip a section only when the app clearly has nothing it governs, and say so in one line.
4. **Cross-check declarations against code.** The common mismatches:
   - Data safety answers vs data actually collected or shared by the app and its SDKs.
   - Permission declarations vs permissions in the merged manifest, and each sensitive permission's permitted use case vs the feature that uses it.
   - Ads declaration vs ad SDKs present.
   - Target audience vs content, ads SDKs and Families rules (any audience under 13 pulls in Families).
   - Listing claims vs real features.
   - Privacy policy URL works, is not a PDF or geofenced page, and covers what the app collects.
   - Account creation in the app ↔ in-app and web account deletion path.
5. **Check process gates.** From `review-process.md`: target API level meets the current requirement; new personal accounts have run the required closed test before production; reviewers have working app access (credentials, no geo-block, no 2FA they can't pass); trader status and developer verification are done; any upcoming deadline within 90 days of today is flagged.
6. **Report.** Done when every applicable section has a verdict.

## Report format

Write `play-review.md` in the project root:

```
# Google Play review: <app name> (<applicationId>)
targetSdk <n> · Account <type> · Track <track> · Date <today>

## Blockers (will be rejected or removed)
- [ ] <Policy> — <rule> — <evidence: file:line / listing field / declaration> — <fix> — <policy URL>

## High risk
## Upcoming deadlines that affect this app
## Unverified (needs input from you)
## Passed
```

Order Blockers by severity: anything that risks account suspension (malware, deception, impersonation, child safety, repeated violations) first, then removal-level issues, then rejection-level ones. Name each policy as Google names it, so it can be matched to a Play Console email.
