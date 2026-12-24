# Repository move: problems

On 24 Dec 2026 the appliance repositories were transferred from [UncleDan](https://github.com/UncleDan) to
[turnkeylinux-apps-test](https://github.com/turnkeylinux-apps-test) as `turnkey-<app>`: 28 repositories, all moved.
After each transfer branches, tags, releases, issues and settings were compared with the state before it.
Only the repositories that gave problems are listed here.

| Repository | Problem | State |
|---|---|---|
| [turnkey-espocrm](https://github.com/turnkeylinux-apps-test/turnkey-espocrm) | Right after the transfer Git access was refused: `Repository 'turnkeylinux-apps-test/turnkey-espocrm' is disabled. Please ask the owner to check their account.` (HTTP 403) | Solved by itself within minutes. Checked again: identical to the state before the move. |
| [turnkey-redmine](https://github.com/turnkeylinux-apps-test/turnkey-redmine) | Same as above | Solved by itself within minutes. Checked again: identical to the state before the move. |
| `UncleDan/mediawiki` | Not moved: the repository no longer exists. Its pull request [turnkeylinux-apps/mediawiki#18](https://github.com/turnkeylinux-apps/mediawiki/pull/18) was merged in December 2023. | Solved: the `git clone` command of [mediawiki](README.md#mediawiki) in the README now uses the original project, `turnkeylinux-apps/mediawiki`. |

Left out on purpose: `UncleDan/unifi-va`, a fork of `recklessop/unifi-va`, not a TurnKey appliance.
