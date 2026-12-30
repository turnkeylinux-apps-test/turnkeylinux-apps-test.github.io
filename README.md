# TurnKey Linux apps: test results

Personal test results for [TurnKey Linux](https://www.turnkeylinux.org) appliances by Daniele Lolli, aka [UncleDan](https://uncledan.it): does it build, does it log in, does it work after install.

## About

I am very honored to have been added to the GitHub organizations [turnkeylinux](https://github.com/turnkeylinux) and [Keel-Linux](https://github.com/Keel-Linux). That said, I want to be upfront about my role: what I do (and have mostly always done) is essentially **testing**, plus a few **small personal developments**. This repository is where I keep track of that work.

I recently **vibe coded** a script that generates **LXC container templates** as well as ISOs: `tkl-build-lxc`, with its companions `tkl-build-lxc-setup` and `tkl-build-clean`. It goes from a branch of an appliance repository to an archived ISO and LXC template, with hashes. It is a test tool written with AI help: use it, and read it, accordingly.

## Contents

- [Build guide: ISO and LXC templates](#build-guide-iso-and-lxc-templates)
- [TurnKey Linux 19.1.1](#turnkey-linux-1911): [moodle](#moodle), [proxyserver](#proxyserver), [ejabberd](#ejabberd), [forgejo](#forgejo), [rustdesk](#rustdesk), [vtigercrm](#vtigercrm), [suitecrm](#suitecrm), [openstamanager](#openstamanager), [wordpress](#wordpress), [gitlab](#gitlab), [gitea](#gitea), [plone](#plone), ~~[moodle53-beta](#moodle53-beta)~~, [moodle45-beta](#moodle45-beta), [moodle41-beta](#moodle41-beta), [moodle405-beta](#moodle405-beta), [moodle405up-beta](#moodle405up-beta)
- [Alpha projects](#alpha-projects): [mailserver](#mailserver), [pbx](#pbx), [zuluru](#zuluru)
- [TurnKey Linux 19.0](#turnkey-linux-190): ~~[moodle53-beta](#moodle53-beta-1)~~, ~~[moodle405up-beta](#moodle405up-beta-1)~~
- [TurnKey Linux 18.1](#turnkey-linux-181): ~~[gitea](#gitea-1)~~, [mattermost](#mattermost), ~~[gitlab](#gitlab-1)~~
- [TurnKey Linux 18.0](#turnkey-linux-180): [lamp](#lamp), [odoo](#odoo), [phpbb](#phpbb), ~~[suitecrm](#suitecrm-1)~~, [drupal10](#drupal10), [concrete-cms](#concrete-cms), [e107](#e107), [espocrm](#espocrm)
- [TurnKey Linux 18.0 RC1](#turnkey-linux-180-rc1): [joomla4](#joomla4), ~~[wordpress](#wordpress-1)~~, [foswiki](#foswiki), [bookstack](#bookstack), [dokuwiki](#dokuwiki), [mediawiki](#mediawiki), [omeka](#omeka), [mahara](#mahara), [ghost](#ghost), [gnusocial](#gnusocial), [canvas](#canvas), [moinmoin](#moinmoin), [redmine](#redmine)
- [Memo](#memo)

## Build guide: ISO and LXC templates

Step-by-step guide to build an appliance ISO and convert it to a Proxmox-ready LXC template, using `tkl-build-lxc` on TKLDev 19.1.1:

- [Italiano](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/main/Operazioni_ISO_LXC.md)
- [English](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/main/Operations_ISO_LXC.md)

Quick start (as root on TKLDev, see the guide for details):

```
tkl-build-lxc-setup                              # one-time setup of buildtasks
tkl-build-lxc turnkey-moodle moodle53-beta       # ISO + LXC template, archived with hashes
tkl-build-clean -l                               # list the builds on disk (without -l: delete them, after confirmation)
```

## TurnKey Linux 19.1.1

Summary of 29 December 2026. All the images are unofficial pre-releases, not for production use.

| Appliance | Version | Container test | ISO test | Proposed to TurnKey |
|---|---|---|---|---|
| [moodle](#moodle) | 5.3.2 | OK | OK | [PR #38](https://github.com/turnkeylinux-apps/moodle/pull/38) |
| [proxyserver](#proxyserver) | nginx 1.26 | OK | OK | [#2154](https://github.com/turnkeylinux/tracker/issues/2154) |
| [ejabberd](#ejabberd) | 26.07 | OK | OK | [#1669](https://github.com/turnkeylinux/tracker/issues/1669#issuecomment-8094363306) |
| [forgejo](#forgejo) | 15.0.15 LTS | OK | OK | [#2155](https://github.com/turnkeylinux/tracker/issues/2155) |
| [rustdesk](#rustdesk) | 1.1.16 | OK | OK | [#2157](https://github.com/turnkeylinux/tracker/issues/2157) |
| [vtigercrm](#vtigercrm) | 8.4.0 | OK | OK | [#2156](https://github.com/turnkeylinux/tracker/issues/2156) |
| [suitecrm](#suitecrm) | 8.10.4 | OK | OK | [PR #16](https://github.com/turnkeylinux-apps/suitecrm/pull/16) |
| [openstamanager](#openstamanager) | 2.11.4 | OK | OK | [#2158](https://github.com/turnkeylinux/tracker/issues/2158) |
| [wordpress](#wordpress) | 7.2 | OK | OK | [PR #42](https://github.com/turnkeylinux-apps/wordpress/pull/42) |
| [gitlab](#gitlab) | 19.7.0 | OK | to do | after the ISO test |
| [gitea](#gitea) | 28.5.0 | OK | to do | after the ISO test |
| [plone](#plone) | 6.2.4 | OK | to do | after the ISO test |

### moodle

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK. In use on a test site, moved there from an earlier Moodle 5.3.2.
- **Version:** Moodle 5.3.2, from its release tag
- **Release:** [v19.1.2](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v19.1.2) (ISO and LXC template)
- **Proposal:** [turnkeylinux-apps/moodle#38](https://github.com/turnkeylinux-apps/moodle/pull/38), open
- **Command:** `git clone --branch moodle-5.3.2 https://github.com/turnkeylinux-apps-test/turnkey-moodle.git`
- **Notes:** Update of the official TurnKey Moodle. It replaces the earlier [moodle53-beta](#moodle53-beta).
- **Date:** 26 Dec 2026

### proxyserver

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK. A Moodle site is published on the Internet through it, with a Let's Encrypt wildcard certificate and dynamic DNS.
- **Version:** nginx 1.26 from Debian
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-proxyserver/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [tracker#2154](https://github.com/turnkeylinux/tracker/issues/2154), open
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-proxyserver.git`
- **Notes:** New appliance: reverse proxy for the web applications of a local network, managed from Confconsole or with `turnkey-proxy`. Not tested yet: first renewal of the certificate, a real change of the public address.
- **Date:** 26 Dec 2026

### ejabberd

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK. Messages and a file exchanged between Conversations on a phone outside the network and Gajim on a computer.
- **Version:** ejabberd 26.07, from the Debian 13 backports
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-ejabberd/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [comment on tracker#1669](https://github.com/turnkeylinux/tracker/issues/1669#issuecomment-8094363306), open
- **Command:** `git clone --branch ejabberd-26.07 https://github.com/turnkeylinux-apps-test/turnkey-ejabberd.git`
- **Notes:** XMPP chat server. Not tested yet: calls, OMEMO encryption, connection to other XMPP servers.
- **Date:** 26 Dec 2026

### forgejo

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK. Published on the Internet through the reverse proxy.
- **Version:** Forgejo 15.0.15 LTS
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-forgejo/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [tracker#2155](https://github.com/turnkeylinux/tracker/issues/2155), open
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-forgejo.git`
- **Notes:** New appliance: self-hosted Git service. `turnkey-forgejo-update` updates within the installed series and goes back if the new version does not start. Not tested yet: Forgejo Actions, migration from Gitea, sending of email.
- **Date:** 26 Dec 2026

### rustdesk

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK. Remote session between a computer in the office and one outside OK, through the relay.
- **Version:** RustDesk Server 1.1.16
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-rustdesk/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [tracker#2157](https://github.com/turnkeylinux/tracker/issues/2157), open
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-rustdesk.git`
- **Notes:** New appliance: server for remote assistance. The relay is limited to 4 Mbit/s, and can be changed. Not tested yet: a direct session between two computers outside, clients over WebSocket.
- **Date:** 26 Dec 2026

### vtigercrm

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK.
- **Version:** vtiger CRM 8.4.0 plus the fixes published after it
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-vtigercrm/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [tracker#2156](https://github.com/turnkeylinux/tracker/issues/2156), open
- **Command:** `git clone --branch vtigercrm-8.4.0 https://github.com/turnkeylinux-apps-test/turnkey-vtigercrm.git`
- **Notes:** Revival of the TurnKey 15 appliance, with no upgrade path from it. Not tested yet: email with a real mail server, installing extensions.
- **Date:** 26 Dec 2026

### suitecrm

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK.
- **Version:** SuiteCRM 8.10.4
- **Release:** [v19.1.2](https://github.com/turnkeylinux-apps-test/turnkey-suitecrm/releases/tag/v19.1.2) (ISO and LXC template)
- **Proposal:** [turnkeylinux-apps/suitecrm#16](https://github.com/turnkeylinux-apps/suitecrm/pull/16), open
- **Command:** `git clone --branch suitecrm-8.10.4 https://github.com/turnkeylinux-apps-test/turnkey-suitecrm.git`
- **Notes:** Update of the official TurnKey SuiteCRM.
- **Date:** 26 Dec 2026

### openstamanager

- **Status:** ISO installed on a VMware virtual machine: acceptance test and restart OK. Container: first boot and acceptance test OK.
- **Version:** OpenSTAManager 2.11.4
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-openstamanager/releases/tag/v19.1.1) (ISO and LXC template)
- **Proposal:** [tracker#2158](https://github.com/turnkeylinux/tracker/issues/2158), open
- **Command:** `git clone --branch openstamanager-2.11.4 https://github.com/turnkeylinux-apps-test/turnkey-openstamanager.git`
- **Notes:** New appliance: technical service and invoicing. OpenSTAManager asks for PHP 8.5, Debian 13 has PHP 8.4: the tests passed with 8.4.
- **Date:** 26 Dec 2026

### wordpress

- **Status:** ISO installed on a VMware virtual machine: acceptance test, plugins and themes from the dashboard, and restart OK. Container: first boot, acceptance test and restart OK. Published on the Internet through the reverse proxy for a test, then withdrawn.
- **Version:** WordPress 7.2
- **Release:** [v19.1.2](https://github.com/turnkeylinux-apps-test/turnkey-wordpress/releases/tag/v19.1.2) (ISO and LXC template)
- **Proposal:** [turnkeylinux-apps/wordpress#42](https://github.com/turnkeylinux-apps/wordpress/pull/42), open
- **Command:** `git clone --branch wordpress-7.2 https://github.com/turnkeylinux-apps-test/turnkey-wordpress.git`
- **Notes:** Update of the official TurnKey WordPress 19.1.1. Updates of plugins and themes work from the dashboard, security releases of the core are installed every night, `turnkey-wordpress-update` goes back if a step fails. Email needs an authenticated SMTP server: a message sent directly was refused by the receiving server.
- **Date:** 29 Dec 2026

### gitlab

- **Status:** Container: first boot and acceptance test OK. ISO not installed yet.
- **Version:** GitLab CE 19.7.0
- **Release:** [v197-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-gitlab/releases/tag/v197-beta-19.1.1) (ISO and LXC template)
- **Proposal:** -, after the ISO test
- **Command:** `git clone --branch gitlab-19.7.0 https://github.com/turnkeylinux-apps-test/turnkey-gitlab.git`
- **Notes:** At least 4 GB of RAM. The release is the earlier beta build; the branch is the one prepared for the pull request.
- **Date:** 26 Dec 2026

### gitea

- **Status:** Container: first boot and acceptance test OK. ISO not installed yet.
- **Version:** Gitea 28.5.0
- **Release:** -
- **Proposal:** -, after the ISO test
- **Command:** `git clone --branch gitea-28.5.0 https://github.com/turnkeylinux-apps-test/turnkey-gitea.git`
- **Notes:** Update of the official TurnKey Gitea. No images to download yet.
- **Date:** 26 Dec 2026

### plone

- **Status:** Container: first boot and acceptance test OK. ISO not installed yet.
- **Version:** Plone 6.2.4, classic interface
- **Release:** [v62-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-plone/releases/tag/v62-beta-19.1.1) (ISO and LXC template)
- **Proposal:** -, after the ISO test
- **Command:** `git clone --branch plone-6.2.4 https://github.com/turnkeylinux-apps-test/turnkey-plone.git`
- **Notes:** Rewritten: the old installer stopped at Plone 5.2. No upgrade path from the old appliance. The release is the earlier beta build.
- **Date:** 26 Dec 2026

### ~~moodle53-beta~~

- ~~**Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Full build on TKLDev 19.1.1 OK (ISO and LXC template). An earlier build with the same contents was installed on a VMware virtual machine: OK. Container of the published build: first boot OK.~~
- ~~**Version:** Moodle 5.3.2, from the latest 5.3.x release tag~~
- ~~**Release:** removed, replaced by v19.1.2 of [moodle](#moodle)~~
- ~~**Pull request:** -~~
- ~~**Command:** `tkl-build-lxc turnkey-moodle moodle53-beta`~~
- ~~**Notes:** Superseded by [moodle](#moodle) above. Aligned with the official TurnKey Moodle 19.1.1. Installs from the release tag; install from branch is kept as a comment in `conf.d/main`. The same buildcode adapts to Moodle releases with or without the `public/` folder. In hardened mode (default) the admin cannot install plugins from the web interface, in semi-hardened mode they can: switch with `tkl-set-moodle-perms`. The `.git` folder is reserved to root for upgrades.~~
- ~~**Date:** 25 Dec 2026~~

### moodle45-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.5.17 to 5.3.2 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). Images rebuilt with the Apache protections and the system locales; not installed yet.
- **Version:** Moodle 4.5.17 (LTS), PHP 8.2
- **Release:** [v45-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v45-beta-19.1.1) (ISO and LXC template)
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle45-beta`
- **Notes:** Third step of the upgrade path 4.0.5, 4.1, 4.5, 5.3. Installs the latest 4.5.x release tag. PHP 8.2 is the highest TurnKey lamp plan supported by Moodle 4.5. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle45-beta/UPGRADE.md).
- **Date:** 24 Dec 2026

### moodle41-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.1.22 to 4.5.17 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). Images rebuilt with the Apache protections and the system locales; not installed yet.
- **Version:** Moodle 4.1.22 (LTS), PHP 8.1
- **Release:** [v41-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v41-beta-19.1.1) (ISO and LXC template)
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle41-beta`
- **Notes:** Second step of the upgrade path. Installs the latest 4.1.x release tag. Moodle 4.1 is no longer supported by Moodle: use it only as a step of the upgrade, not for a site open to the Internet. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle41-beta/UPGRADE.md).
- **Date:** 24 Dec 2026

### moodle405-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.0.5 to 4.1.22 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). Images rebuilt with the Apache protections and the system locales; not installed yet.
- **Version:** Moodle 4.0.5, PHP 7.4
- **Release:** [v405-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v405-beta-19.1.1) (ISO and LXC template)
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle405-beta`
- **Notes:** First step of the upgrade path: installs exactly 4.0.5. Moodle 4.0 and PHP 7.4 are no longer supported: use it only as a step of the upgrade, not for a site open to the Internet. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle405-beta/UPGRADE.md).
- **Date:** 24 Dec 2026

### moodle405up-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Whole upgrade path of a test site from Moodle 4.0.5 to 5.3.2 OK, rollback of the first step included. Full build on TKLDev 19.1.1 OK (ISO and LXC template). Images rebuilt with the Apache protections and the system locales; not installed yet.
- **Version:** Moodle 4.0.5, PHP 7.4, upgradable in place to Moodle 5.3 on Debian PHP 8.4
- **Release:** [v405up-beta-19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v405up-beta-19.1.1) (ISO and LXC template)
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle405up-beta`
- **Notes:** One script for each Moodle and PHP upgrade (`tkl-upgrade-1-moodle41` to `tkl-upgrade-6-php-debian`), plus `tkl-upgrade-check` to run between the steps. Each Moodle release goes into a new directory and the Apache virtual host is moved to it; the last step disables sury.org. Exact order, checks and rollback: [UPGRADE-ROADMAP.txt](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle405up-beta/overlay/root/UPGRADE-ROADMAP.txt).
- **Date:** 24 Dec 2026

## Alpha projects

New appliances at an early stage, summary of 30 December 2026. They are unofficial pre-releases, to be tried on a test machine only: something may not work, and a later version may not update from this one.

| Appliance | Version | Container test | ISO test |
|---|---|---|---|
| [mailserver](#mailserver) | Postfix, Dovecot, Rspamd, Roundcube | OK | to do |
| [pbx](#pbx) | Asterisk® 22 LTS, FreePBX® 17 | OK | to do |
| [zuluru](#zuluru) | Zuluru 3.5 | OK | to do |

### mailserver

- **Status:** Container: first boot, acceptance test and restart OK. ISO not installed yet.
- **Version:** Postfix, Dovecot, Rspamd, PostfixAdmin and Roundcube from Debian 13
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-mailserver/releases/tag/v19.1.1) (ISO and LXC template)
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-mailserver.git`
- **Notes:** New appliance: mail server with webmail and spam filter. Known fault: the rules of the Webmin firewall do not include the mail ports; the firewall is off by default, add the ports before turning it on. Not tested yet: mail exchanged with the Internet, a real external SMTP server, the antivirus.
- **Date:** 30 Dec 2026

### pbx

- **Status:** Container: first boot, acceptance test, backup and restore, update with a way back, and restart OK. ISO not installed yet.
- **Version:** Asterisk 22.12.0, open source modules of FreePBX 17
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-pbx/releases/tag/v19.1.1) (ISO and LXC template)
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-pbx.git`
- **Notes:** New appliance: telephone system for the local network, with extensions, voicemail, menus, queues and recordings. Sangoma supports FreePBX 17 on Debian 12 only, not on Debian 13. Not tested yet: real telephones, an outside line, calls from the Internet. FreePBX and Asterisk are registered trademarks of Sangoma, which does not provide, sponsor or endorse this appliance.
- **Date:** 30 Dec 2026

### zuluru

- **Status:** Container: first boot, acceptance test with a whole basketball league, and restart OK. ISO not installed yet.
- **Version:** Zuluru 3.5 (commit 0f3584b), CakePHP 4.6, PHP 8.3 from packages.sury.org
- **Release:** [v19.1.1](https://github.com/turnkeylinux-apps-test/turnkey-zuluru/releases/tag/v19.1.1) (ISO and LXC template)
- **Command:** `git clone --branch main https://github.com/turnkeylinux-apps-test/turnkey-zuluru.git`
- **Notes:** New appliance: management of sports leagues, with teams, schedules, results and standings. Scores up to 299 instead of 99. No Italian translation, prices only in Canadian or United States dollars; two libraries keep known faults, medium and low. Not tested yet: online payments, mail delivered to the Internet.
- **Date:** 30 Dec 2026

## TurnKey Linux 19.0

### ~~moodle53-beta~~

- ~~**Status:** Builds OK. Login OK. Installing plugins OK (semi-hardened mode).~~
- ~~**Version:** Moodle 5.3 (Build: 20261005), from branch MOODLE_503_STABLE~~
- ~~**Test ISO:** v53-beta, removed~~
- ~~**Pull request:** -~~
- ~~**Command:** -~~
- ~~**Notes:** Superseded by the 19.1.1 build above: the branch now builds that one. In hardened mode (default) the admin cannot install plugins from the web interface, in semi-hardened mode they can: switch with `tkl-set-moodle-perms`. The `.git` folder is reserved to root for upgrades.~~
- ~~**Date:** 12 Oct 2026~~

<details markdown="1">
<summary><del>Message shown after login: missing locales</del></summary>

<pre><del>Your server does not seem to fully support the following languages:

    English (en)
    Français (fr)
    Italiano (it)

Instead, the global locale (en_AU.UTF-8) will be used to format certain strings such as dates or numbers.</del></pre>

</details>

### ~~moodle405up-beta~~

- ~~**Status:** Builds OK. Login OK. Installing plugins OK (semi-hardened mode).~~
- ~~**Version:** Moodle 4.0.5 from tag, upgradable~~
- ~~**Pull request:** -~~
- ~~**Command:** -~~
- ~~**Notes:** Superseded by the 19.1.1 build above: the branch now builds that one. In hardened mode (default) the admin cannot install plugins from the web interface, in semi-hardened mode they can: switch with `tkl-set-moodle-perms`. The `.git` folder is reserved to root for upgrades.~~
- ~~**Date:** 10 Nov 2026~~

<details markdown="1">
<summary><del>Message shown after login: missing locales</del></summary>

<pre><del>Your server does not seem to fully support the following languages:

    English (en)
    Français (fr)
    Italiano (it)

Instead, the global locale (en_AU.UTF-8) will be used to format certain strings such as dates or numbers.</del></pre>

</details>

## TurnKey Linux 18.1

### ~~gitea~~

- ~~**Status:** Builds OK. Login not working.~~
- ~~**Version:** Gitea 1.25.4~~
- ~~**Test ISO:** [v18.1-RC1](https://github.com/turnkeylinux-apps-test/turnkey-gitea/releases/tag/v18.1-RC1), image removed~~
- ~~**Pull request:** [turnkeylinux-apps/gitea#17](https://github.com/turnkeylinux-apps/gitea/pull/17), closed~~
- ~~**Command:** `git clone --branch turnkey-gitea-18.1-RC1 https://github.com/turnkeylinux-apps-test/turnkey-gitea.git`~~
- ~~**Notes:** Superseded by the 19.1.1 version, [gitea](#gitea). Works out of the box, only updated versions in docs. Still can't login as "gitea" admin. A [hotfix for MySQL performance](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/349d972dac51ec75e1c726d862840e86caa37b6f/hotfix-mysqltuner-perl-link.sh) is needed on TKLDev 18.~~
- ~~**Date:** 18 Feb 2026~~

### mattermost

- **Status:** Builds OK. Login OK.
- **Version:** Mattermost 11.3.1
- **Test ISO:** [turnkey-mattermost-18.1-RC1](https://github.com/turnkeylinux-apps-test/turnkey-mattermost/releases/tag/turnkey-mattermost-18.1-RC1)
- **Pull request:** [turnkeylinux-apps/mattermost#16](https://github.com/turnkeylinux-apps/mattermost/pull/16), merged
- **Command:** `git clone --branch turnkey-mattermost-18.1-RC1 https://github.com/turnkeylinux-apps-test/turnkey-mattermost.git`
- **Notes:** -
- **Date:** 13 Feb 2026

### ~~gitlab~~

- ~~**Status:** Builds OK. Login OK.~~
- ~~**Version:** GitLab CE, latest at test date~~
- ~~**Pull request:** -~~
- ~~**Command:** `git clone https://github.com/turnkeylinux-apps/gitlab.git`~~
- ~~**Notes:** Superseded by the 19.1.1 version, [gitlab](#gitlab). Re-checked, still works.~~
- ~~**Date:** 4 Jun 2025~~

## TurnKey Linux 18.0

### lamp

- **Status:** Builds OK. Login OK.
- **Version:** LAMP stack
- **Pull request:** -
- **Command:** `git clone --branch master https://github.com/turnkeylinux-apps-test/turnkey-lamp.git`
- **Notes:** Re-checked, still works.
- **Date:** 21 Nov 2024

### odoo

- **Status:** Builds OK. Login OK. Install CRM module OK.
- **Version:** Odoo 16 (from Odoo apt repository)
- **Pull request:** [turnkeylinux-apps/odoo#23](https://github.com/turnkeylinux-apps/odoo/pull/23), merged
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-odoo.git`
- **Notes:** Re-checked, still works.
- **Date:** 26 Sep 2023

### phpbb

- **Status:** Builds OK. Login OK.
- **Version:** phpBB 3.3.10
- **Pull request:** [turnkeylinux-apps/phpbb#16](https://github.com/turnkeylinux-apps/phpbb/pull/16), merged
- **Command:** `git clone --branch 18-update https://github.com/turnkeylinux-apps-test/turnkey-phpbb.git`
- **Notes:** -
- **Date:** 26 Sep 2023

### ~~suitecrm~~

- ~~**Status:** Builds OK. Login OK. Merged.~~
- ~~**Version:** SuiteCRM 8.4~~
- ~~**Pull request:** [turnkeylinux-apps/suitecrm#14](https://github.com/turnkeylinux-apps/suitecrm/pull/14), merged by @JedMeister~~
- ~~**Command:** `git clone https://github.com/turnkeylinux-apps/suitecrm.git`~~
- ~~**Notes:** Superseded by the 19.1.1 version, [suitecrm](#suitecrm).~~
- ~~**Date:** 25 Sep 2023~~

### drupal10

- **Status:** Builds OK. Login OK. Merged.
- **Version:** Drupal 10.x.y, latest at test date
- **Pull request:** [turnkeylinux-apps/drupal10#9](https://github.com/turnkeylinux-apps/drupal10/pull/9), fixed and merged by @JedMeister
- **Command:** `git clone https://github.com/turnkeylinux-apps/drupal10.git`
- **Notes:** -
- **Date:** 22 Sep 2023

### concrete-cms

- **Status:** Builds OK. Login OK. Merged.
- **Version:** Concrete CMS 9.2.1
- **Pull request:** [turnkeylinux-apps/concrete-cms#24](https://github.com/turnkeylinux-apps/concrete-cms/pull/24)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-concrete-cms.git`
- **Notes:** -
- **Date:** -

### e107

- **Status:** Builds OK. Login OK. Merged.
- **Version:** e107 2.3.2
- **Pull request:** [turnkeylinux-apps/e107#19](https://github.com/turnkeylinux-apps/e107/pull/19)
- **Command:** `git clone --branch 18.0-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-e107.git`
- **Notes:** -
- **Date:** -

### espocrm

- **Status:** Builds OK. Login OK. Merged.
- **Version:** EspoCRM 8.0.2
- **Pull request:** [turnkeylinux-apps/espocrm#22](https://github.com/turnkeylinux-apps/espocrm/pull/22)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-espocrm.git`
- **Notes:** Version bump, re-checked, still works.
- **Date:** -

## TurnKey Linux 18.0 RC1

Except for the merged ones, these are buggy or still to be checked against TurnKey 18.0.

### joomla4

- **Status:** Builds OK. Login OK. Merged.
- **Version:** Joomla 4.2.9
- **Pull request:** [turnkeylinux-apps/joomla4#2](https://github.com/turnkeylinux-apps/joomla4/pull/2)
- **Command:** `git clone https://github.com/turnkeylinux-apps/joomla4.git`
- **Notes:** -
- **Date:** 27 Sep 2023

### ~~wordpress~~

- ~~**Status:** Builds OK. Login OK. Merged.~~
- ~~**Version:** WordPress 6.2.2~~
- ~~**Pull request:** [OnGle/wordpress#1](https://github.com/OnGle/wordpress/pull/1)~~
- ~~**Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-wordpress.git`~~
- ~~**Notes:** Superseded by the 19.1.1 version, [wordpress](#wordpress). Merged by way of @OnGle's repository.~~
- ~~**Date:** -~~

### foswiki

- **Status:** Builds OK. Login OK.
- **Version:** Foswiki 2.1.8
- **Pull request:** [turnkeylinux-apps/foswiki#7](https://github.com/turnkeylinux-apps/foswiki/pull/7), closed
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-foswiki.git`
- **Notes:** -
- **Date:** 7 Aug 2023

### bookstack

- **Status:** Builds OK. Login OK.
- **Version:** BookStack v23.06.2
- **Pull request:** [turnkeylinux-apps/bookstack#3](https://github.com/turnkeylinux-apps/bookstack/pull/3), merged
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-bookstack.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### dokuwiki

- **Status:** Builds OK. Login OK.
- **Version:** DokuWiki 2023-04-04a "Jack Jackrum"
- **Pull request:** [turnkeylinux-apps/dokuwiki#21](https://github.com/turnkeylinux-apps/dokuwiki/pull/21), merged
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-dokuwiki.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### mediawiki

- **Status:** Builds OK. Login OK.
- **Version:** MediaWiki 1.40.0
- **Pull request:** [turnkeylinux-apps/mediawiki#18](https://github.com/turnkeylinux-apps/mediawiki/pull/18), merged
- **Command:** `git clone https://github.com/turnkeylinux-apps/mediawiki.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### omeka

- **Status:** Builds OK. Login OK.
- **Version:** Omeka 3.1.1
- **Pull request:** [turnkeylinux-apps/omeka#20](https://github.com/turnkeylinux-apps/omeka/pull/20), merged
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-omeka.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### mahara

- **Status:** Builds OK. Login OK.
- **Version:** Mahara 22.10.0
- **Pull request:** [turnkeylinux-apps/mahara#17](https://github.com/turnkeylinux-apps/mahara/pull/17), closed
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-mahara.git`
- **Notes:** Thanks @OnGle for the hint on the version. Still issues after installation.
- **Date:** 8 Aug 2023

### ghost

- **Status:** Builds OK. Runs OK. Login not verified.
- **Version:** Ghost 5.57.3
- **Pull request:** [turnkeylinux-apps/ghost#19](https://github.com/turnkeylinux-apps/ghost/pull/19), closed
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-ghost.git`
- **Notes:** I couldn't figure out how to login.
- **Date:** 3 Aug 2023

### gnusocial

- **Status:** Broken. Builds OK, PHP error on boot.
- **Version:** GNU Social x.y.z, latest at test date
- **Pull request:** [turnkeylinux-apps/gnusocial#25](https://github.com/turnkeylinux-apps/gnusocial/pull/25), closed
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-gnusocial.git`
- **Notes:** `mysqli_num_rows(): Argument #1 ($result) must be of type mysqli_result, bool given` on start page. Maybe a PHP version issue? Code is quite old.
- **Date:** 3 Aug 2023

### canvas

- **Status:** Broken. Does not build.
- **Version:** Canvas x.y.z, latest at test date
- **Pull request:** -
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-canvas.git`
- **Notes:** "Unable to locate package libssl1.1". Maybe it depends on Ruby, but I think it is not updated yet.
- **Date:** 3 Aug 2023

<details markdown="1">
<summary>Build error</summary>

```
update-initramfs: Generating /boot/initrd.img-6.1.0-10-amd64
W: No zstd in /usr/bin:/sbin:/bin, using gzip
Setting up linux-image-amd64 (6.1.38-2) ...
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
E: Unable to locate package libssl1.1
E: Couldn't find any package by glob 'libssl1.1'
E: Couldn't find any package by regex 'libssl1.1'
Traceback (most recent call last):
  File "/usr/bin/fab-install", line 608, in <module>
    cmd_install(
  File "/usr/bin/fab-install", line 247, in cmd_install
    installer.install(packages, ignore_errors)
  File "/usr/lib/python3.11/dist-packages/fablib/installer.py", line 334, in install
    self._install(packages, ignore_errors)
  File "/usr/lib/python3.11/dist-packages/fablib/installer.py", line 185, in _install
    raise Error(
fablib.installer.Error: Errors encountered installing packages
make: *** [/usr/share/fab/product.mk:569: build/stamps/root.build] Error 1
```

</details>

### moinmoin

- **Status:** Broken. Does not build.
- **Version:** MoinMoin 2.6.11 (stale from 2014)
- **Pull request:** [turnkeylinux-apps/moinmoin#13](https://github.com/turnkeylinux-apps/moinmoin/pull/13), closed
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-moinmoin.git`
- **Notes:** Very old software. Seems that "libapache2-mod-wsgi python-flup python-moinmoin" are not recognized in Python 3.
- **Date:** 4 Aug 2023

### redmine

- **Status:** Broken. Does not build.
- **Version:** Redmine 5.0.5
- **Pull request:** [turnkeylinux-apps/redmine#26](https://github.com/turnkeylinux-apps/redmine/pull/26), merged
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-redmine.git`
- **Notes:** See the error below.
- **Date:** 8 Aug 2023

<details markdown="1">
<summary>Build error</summary>

```
+ echo 'RBY_VER not set - falling back to latest stable Ruby'
RBY_VER not set - falling back to latest stable Ruby
+ RBY_VER=-l
++ nproc
+ MAKE_OPTS=-j2
+ RUBY_CONFIGURE_OPTS=--disable-install-doc
+ rbenv install -l
+ local command
+ command=install
+ '[' 2 -gt 0 ']'
+ shift
+ case "$command" in
+ command rbenv install -l
3.0.6
3.1.4
3.2.2
jruby-9.4.3.0
mruby-3.2.0
picoruby-3.0.0
truffleruby-23.0.0
truffleruby+graalvm-23.0.0

Only latest stable releases for each Ruby implementation are shown.
Use 'rbenv install --list-all / -L' to show all local versions.
+ rbenv global -l
+ local command
+ command=global
+ '[' 2 -gt 0 ']'
+ shift
+ case "$command" in
+ command rbenv global -l
rbenv: version `-l' not installed
make: *** [/usr/share/fab/product.mk:569: build/stamps/root.patched] Error 1
```

</details>

## Memo

### Once, just after installing TKLDev

```
cd /turnkey
git clone https://github.com/turnkeylinux/bootstrap.git
cd bootstrap
RELEASE=debian/trixie make clean install
```

### For each app to test

```
git clone https://github.com/turnkeylinux-apps/myappname
cd myappname
make

mkdir -p ../mybuilds ; mv build/product.iso ../mybuilds/$(basename $(pwd))-19.0-trixie-amd64_beta_$(date -r build/product.iso +%Y-%m-%d_%H-%MUTC).iso
for f in ../mybuilds/*.iso; do [ -f "$f" ] && [ ! -f "$f.hash" ] && sha256sum "$f" > "$f.hash"; done
```

### Set the host name

```
hostnamectl set-hostname moodle4.testdl.it
nano /etc/hosts
```

```
127.0.0.1 localhost
192.168.24.74 moodle4.testdl.it moodle4
```

### Source of this page

[turnkeylinux-apps-test/turnkeylinux-apps-test.github.io](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io)
