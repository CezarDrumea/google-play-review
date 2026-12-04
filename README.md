# google-play-review

A [Claude Code](https://claude.com/claude-code) skill that audits an Android app against **Google Play's Developer Program Policies** before you submit it, and helps you deal with rejections and policy emails.

It reads your code, manifest and SDKs (native Kotlin/Java, Compose, React Native, Expo, Flutter), asks for what only Play Console knows (Data safety answers, target audience, app access, listing text), and reports what would get the app rejected, removed or suspended.

## Install

```bash
git clone https://github.com/CezarDrumea/google-play-review ~/.claude/skills/google-play-review
```

## Use

```
/google-play-review [full|privacy|permissions|payments|ads|families|listing|content|security|process|rejection|<question>]
```

| Mode | What it does |
| --- | --- |
| `full` (default) | Maps permissions and SDKs, checks every applicable policy, cross-checks declarations against code, writes `play-review.md` |
| `privacy`, `permissions` | User Data, prominent disclosure, Data safety, account deletion, sensitive permissions |
| `payments`, `ads`, `families`, `listing` | Play Billing, subscriptions, ads, Families, metadata and store assets |
| `content` | Restricted content, UGC, health, finance, gambling, AI-generated content, impersonation, IP |
| `security` | Device abuse, deception, target API level, SDK requirements, malware |
| `process` | Account requirements, closed testing for new accounts, declarations, review and enforcement |
| `rejection` | Maps a rejection or policy email to the policy, the cause and the fix, plus the appeal path |
| a question | Answers from the matching policy with its URL |

## Contents

| File | Holds |
| --- | --- |
| `SKILL.md` | Workflow and report format |
| `references/review-process.md` | Accounts, testing, declarations, releases, quality, enforcement, upcoming deadlines |
| `references/privacy-permissions.md` | User data, Data safety, account deletion, permissions and APIs |
| `references/device-security.md` | Device abuse, deception, target API, SDKs, malware |
| `references/monetization-listing.md` | Payments, subscriptions, ads, Families, store listing, spam, functionality |
| `references/content-policies.md` | Restricted content, impersonation, intellectual property |

## Sources

Condensed from the [Google Play Developer Policy Center](https://play.google.com/about/developer-content-policy/) and [Play Console Help](https://support.google.com/googleplay/android-developer/), fetched 2026-12-04, including the October 29, 2026 policy update. Each reference file lists the exact pages it draws on. Policies change often; check the source when a verdict depends on an exact rule or date.

## License

[MIT](LICENSE) for this skill's own text. The reference files are summaries of Google's policies, with links to the originals; Google's policy text remains Google's, and the linked pages are authoritative. This project isn't affiliated with or endorsed by Google. Google Play and Android are trademarks of Google LLC.
