# google-play-review

A [Claude Code](https://claude.com/claude-code) skill that audits a **Google Workspace Marketplace** app against Google's review criteria before you submit it, and walks you through publishing.

It covers Google Workspace add-ons (Gmail, Calendar, Drive, Docs, Sheets, Slides, Meet), Editor add-ons, Google Chat apps, Drive apps and web apps. It's for the Workspace Marketplace, not the Google Play Store.

## Install

```bash
git clone https://github.com/CezarDrumea/google-play-review ~/.claude/skills/google-play-review
```

## Use

```
/google-play-review [full|listing|oauth|code|publish|rejection|<question>]
```

| Mode | What it does |
| --- | --- |
| `full` (default) | Detects the app's integrations, checks code, listing, OAuth and policy, writes `marketplace-review.md` with blockers, likely failures, recommendations and unverified items |
| `listing` | Checks name, descriptions, graphics and links against review criteria and policies |
| `oauth` | Checks scopes, scope parity and OAuth verification needs |
| `code` | Code-only checks |
| `publish` | Step-by-step publishing checklist for your app type |
| `rejection` | Maps each point of a Google review document to its criterion and fix |
| a question | Answers from the matching section with Google's wording |

## Contents

| File | Holds |
| --- | --- |
| `SKILL.md` | Workflow and report format |
| `references/review-criteria.md` | Every app review criterion, for all apps and per integration |
| `references/publishing.md` | Publish flow, OAuth, Marketplace SDK, store listing, drafts, re-review triggers, status messages |
| `references/policies.md` | Program policies and branding rules, condensed |
| `references/code-signals.md` | How to detect integrations in a repo and which criteria code can settle |

## Sources

Condensed from Google's documentation, fetched 2026-12-04:

- [Publish apps to the Google Workspace Marketplace](https://developers.google.com/workspace/marketplace/how-to-publish)
- [Configure OAuth](https://developers.google.com/workspace/marketplace/configure-oauth-consent-screen)
- [Configure your app in the Marketplace SDK](https://developers.google.com/workspace/marketplace/enable-configure-sdk)
- [Create a store listing](https://developers.google.com/workspace/marketplace/create-listing)
- [App review process and requirements](https://developers.google.com/workspace/marketplace/about-app-review)
- [Update or unpublish a listing](https://developers.google.com/workspace/marketplace/manage-app-listing)
- [Program policies](https://developers.google.com/workspace/marketplace/terms/policies)
- [Branding guidelines](https://developers.google.com/workspace/marketplace/terms/branding)

Google updates these pages; when a verdict depends on an exact rule, check the source.

## License

[CC BY 4.0](LICENSE). The reference material is adapted from Google Developers documentation, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by Google. This project isn't affiliated with or endorsed by Google. Google Workspace™ is a trademark of Google LLC.
