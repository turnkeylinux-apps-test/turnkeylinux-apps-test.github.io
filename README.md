# TurnKey Linux apps: test results

Personal test results for [TurnKey Linux](https://www.turnkeylinux.org) appliances by Daniele Lolli, aka [UncleDan](https://uncledan.it): does it build, does it log in, does it work after install.

## About

I am very honored to have been added to the GitHub organizations [turnkeylinux](https://github.com/turnkeylinux) and [Keel-Linux](https://github.com/Keel-Linux). That said, I want to be upfront about my role: what I do (and have mostly always done) is essentially **testing**, plus a few **small personal developments**. This repository is where I keep track of that work.

I recently **vibe coded** a script that generates **LXC container templates** as well as ISOs: `tkl-build-lxc`, with its companions `tkl-build-lxc-setup` and `tkl-build-clean`. It goes from a branch of an appliance repository to an archived ISO and LXC template, with hashes. It is a test tool written with AI help: use it, and read it, accordingly.

## Contents

- [Build guide: ISO and LXC templates](#build-guide-iso-and-lxc-templates)
- [TurnKey Linux 19.1.1](#turnkey-linux-1911): [moodle53-beta](#moodle53-beta), [moodle45-beta](#moodle45-beta), [moodle41-beta](#moodle41-beta), [moodle405-beta](#moodle405-beta), [moodle405up-beta](#moodle405up-beta)
- [TurnKey Linux 19.0](#turnkey-linux-190): ~~[moodle53-beta](#moodle53-beta-1)~~, ~~[moodle405up-beta](#moodle405up-beta-1)~~
- [TurnKey Linux 18.1](#turnkey-linux-181): [gitea](#gitea), [mattermost](#mattermost), [gitlab](#gitlab)
- [TurnKey Linux 18.0](#turnkey-linux-180): [lamp](#lamp), [odoo](#odoo), [phpbb](#phpbb), [suitecrm](#suitecrm), [drupal10](#drupal10), [concrete-cms](#concrete-cms), [e107](#e107), [espocrm](#espocrm)
- [TurnKey Linux 18.0 RC1](#turnkey-linux-180-rc1): [joomla4](#joomla4), [wordpress](#wordpress), [foswiki](#foswiki), [bookstack](#bookstack), [dokuwiki](#dokuwiki), [mediawiki](#mediawiki), [omeka](#omeka), [mahara](#mahara), [ghost](#ghost), [gnusocial](#gnusocial), [canvas](#canvas), [moinmoin](#moinmoin), [redmine](#redmine)
- [TurnKey release not recorded](#turnkey-release-not-recorded): [vtigercrm](#vtigercrm)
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

### moodle53-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Full build on TKLDev 19.1.1 OK (ISO and LXC template). First boot of the built images still to be tested.
- **Version:** Moodle 5.3.2, from the latest 5.3.x release tag
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle53-beta`
- **Notes:** Aligned with the official TurnKey Moodle 19.1.1. Installs from the release tag; install from branch is kept as a comment in `conf.d/main`. The same buildcode adapts to Moodle releases with or without the `public/` folder. In hardened mode (default) the admin cannot install plugins from the web interface, in semi-hardened mode they can: switch with `tkl-set-moodle-perms`. The `.git` folder is reserved to root for upgrades.
- **Date:** 24 Dec 2026

### moodle45-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.5.17 to 5.3.2 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). First boot of the built images still to be tested.
- **Version:** Moodle 4.5.17 (LTS), PHP 8.2
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle45-beta`
- **Notes:** Third step of the upgrade path 4.0.5, 4.1, 4.5, 5.3. Installs the latest 4.5.x release tag. PHP 8.2 is the highest TurnKey lamp plan supported by Moodle 4.5. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle45-beta/UPGRADE.md).
- **To do:** add `libapache2-mod-security2` and `libapache2-mod-evasive` to `plan/main` and rebuild: the TurnKey lamp plans for older PHP versions do not include them, so these Apache protections are missing.
- **Date:** 24 Dec 2026

### moodle41-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.1.22 to 4.5.17 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). First boot of the built images still to be tested.
- **Version:** Moodle 4.1.22 (LTS), PHP 8.1
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle41-beta`
- **Notes:** Second step of the upgrade path. Installs the latest 4.1.x release tag. Moodle 4.1 is no longer supported by Moodle: use it only as a step of the upgrade, not for a site open to the Internet. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle41-beta/UPGRADE.md).
- **To do:** add `libapache2-mod-security2` and `libapache2-mod-evasive` to `plan/main` and rebuild: the TurnKey lamp plans for older PHP versions do not include them, so these Apache protections are missing.
- **Date:** 24 Dec 2026

### moodle405-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Upgrade of a test site from 4.0.5 to 4.1.22 OK. Full build on TKLDev 19.1.1 OK (ISO and LXC template). First boot of the built images still to be tested.
- **Version:** Moodle 4.0.5, PHP 7.4
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle405-beta`
- **Notes:** First step of the upgrade path: installs exactly 4.0.5. Moodle 4.0 and PHP 7.4 are no longer supported: use it only as a step of the upgrade, not for a site open to the Internet. How to move to the next step: [UPGRADE.md](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle405-beta/UPGRADE.md).
- **To do:** add `libapache2-mod-security2` and `libapache2-mod-evasive` to `plan/main` and rebuild: the TurnKey lamp plans for older PHP versions do not include them, so these Apache protections are missing.
- **Date:** 24 Dec 2026

### moodle405up-beta

- **Status:** Install, login, cron and permissions OK in a Debian 13 test environment. Whole upgrade path of a test site from Moodle 4.0.5 to 5.3.2 OK, rollback of the first step included. Full build on TKLDev 19.1.1 OK (ISO and LXC template). First boot of the built images still to be tested.
- **Version:** Moodle 4.0.5, PHP 7.4, upgradable in place to Moodle 5.3 on Debian PHP 8.4
- **Pull request:** -
- **Command:** `tkl-build-lxc turnkey-moodle moodle405up-beta`
- **Notes:** One script for each Moodle and PHP upgrade (`tkl-upgrade-1-moodle41` to `tkl-upgrade-6-php-debian`), plus `tkl-upgrade-check` to run between the steps. Each Moodle release goes into a new directory and the Apache virtual host is moved to it; the last step disables sury.org. Exact order, checks and rollback: [UPGRADE-ROADMAP.txt](https://github.com/turnkeylinux-apps-test/turnkey-moodle/blob/moodle405up-beta/overlay/root/UPGRADE-ROADMAP.txt).
- **To do:** add `libapache2-mod-security2` and `libapache2-mod-evasive` to `plan/main` and rebuild: the TurnKey lamp plans for older PHP versions do not include them, so these Apache protections are missing.
- **Date:** 24 Dec 2026

## TurnKey Linux 19.0

### ~~moodle53-beta~~

- ~~**Status:** Builds OK. Login OK. Installing plugins OK (semi-hardened mode).~~
- ~~**Version:** Moodle 5.3 (Build: 20261005), from branch MOODLE_503_STABLE~~
- ~~**Test ISO:** [v53-beta](https://github.com/turnkeylinux-apps-test/turnkey-moodle/releases/tag/v53-beta) (ISO and LXC template)~~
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

### gitea

- **Status:** Builds OK. Login not working.
- **Version:** Gitea 1.25.4
- **Test ISO:** [v18.1-RC1](https://github.com/turnkeylinux-apps-test/turnkey-gitea/releases/tag/v18.1-RC1)
- **Pull request:** [turnkeylinux-apps/gitea#17](https://github.com/turnkeylinux-apps/gitea/pull/17)
- **Command:** `git clone --branch turnkey-gitea-18.1-RC1 https://github.com/turnkeylinux-apps-test/turnkey-gitea.git`
- **Notes:** Works out of the box, only updated versions in docs. Still can't login as "gitea" admin. A [hotfix for MySQL performance](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/349d972dac51ec75e1c726d862840e86caa37b6f/hotfix-mysqltuner-perl-link.sh) is needed on TKLDev 18.
- **Date:** 18 Feb 2026

### mattermost

- **Status:** Builds OK. Login OK.
- **Version:** Mattermost 11.3.1
- **Test ISO:** [turnkey-mattermost-18.1-RC1](https://github.com/turnkeylinux-apps-test/turnkey-mattermost/releases/tag/turnkey-mattermost-18.1-RC1)
- **Pull request:** [turnkeylinux-apps/mattermost#16](https://github.com/turnkeylinux-apps/mattermost/pull/16)
- **Command:** `git clone --branch turnkey-mattermost-18.1-RC1 https://github.com/turnkeylinux-apps-test/turnkey-mattermost.git`
- **Notes:** -
- **Date:** 13 Feb 2026

### gitlab

- **Status:** Builds OK. Login OK.
- **Version:** GitLab CE, latest at test date
- **Pull request:** -
- **Command:** `git clone https://github.com/turnkeylinux-apps/gitlab.git`
- **Notes:** Re-checked, still works.
- **Date:** 4 Jun 2025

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
- **Pull request:** [turnkeylinux-apps/odoo#23](https://github.com/turnkeylinux-apps/odoo/pull/23)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-odoo.git`
- **Notes:** Re-checked, still works.
- **Date:** 26 Sep 2023

### phpbb

- **Status:** Builds OK. Login OK.
- **Version:** phpBB 3.3.10
- **Pull request:** [turnkeylinux-apps/phpbb#16](https://github.com/turnkeylinux-apps/phpbb/pull/16)
- **Command:** `git clone --branch 18-update https://github.com/turnkeylinux-apps-test/turnkey-phpbb.git`
- **Notes:** -
- **Date:** 26 Sep 2023

### suitecrm

- **Status:** Builds OK. Login OK. Merged.
- **Version:** SuiteCRM 8.4
- **Pull request:** [turnkeylinux-apps/suitecrm#14](https://github.com/turnkeylinux-apps/suitecrm/pull/14), merged by @JedMeister
- **Command:** `git clone https://github.com/turnkeylinux-apps/suitecrm.git`
- **Notes:** -
- **Date:** 25 Sep 2023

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

### wordpress

- **Status:** Builds OK. Login OK. Merged.
- **Version:** WordPress 6.2.2
- **Pull request:** [OnGle/wordpress#1](https://github.com/OnGle/wordpress/pull/1)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-wordpress.git`
- **Notes:** Merged by way of @OnGle's repository.
- **Date:** -

### foswiki

- **Status:** Builds OK. Login OK.
- **Version:** Foswiki 2.1.8
- **Pull request:** [turnkeylinux-apps/foswiki#7](https://github.com/turnkeylinux-apps/foswiki/pull/7)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-foswiki.git`
- **Notes:** -
- **Date:** 7 Aug 2023

### bookstack

- **Status:** Builds OK. Login OK.
- **Version:** BookStack v23.06.2
- **Pull request:** [turnkeylinux-apps/bookstack#3](https://github.com/turnkeylinux-apps/bookstack/pull/3)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-bookstack.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### dokuwiki

- **Status:** Builds OK. Login OK.
- **Version:** DokuWiki 2023-04-04a "Jack Jackrum"
- **Pull request:** [turnkeylinux-apps/dokuwiki#21](https://github.com/turnkeylinux-apps/dokuwiki/pull/21)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-dokuwiki.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### mediawiki

- **Status:** Builds OK. Login OK.
- **Version:** MediaWiki 1.40.0
- **Pull request:** [turnkeylinux-apps/mediawiki#18](https://github.com/turnkeylinux-apps/mediawiki/pull/18)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/UncleDan/mediawiki.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### omeka

- **Status:** Builds OK. Login OK.
- **Version:** Omeka 3.1.1
- **Pull request:** [turnkeylinux-apps/omeka#20](https://github.com/turnkeylinux-apps/omeka/pull/20)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-omeka.git`
- **Notes:** -
- **Date:** 4 Aug 2023

### mahara

- **Status:** Builds OK. Login OK.
- **Version:** Mahara 22.10.0
- **Pull request:** [turnkeylinux-apps/mahara#17](https://github.com/turnkeylinux-apps/mahara/pull/17)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-mahara.git`
- **Notes:** Thanks @OnGle for the hint on the version. Still issues after installation.
- **Date:** 8 Aug 2023

### ghost

- **Status:** Builds OK. Runs OK. Login not verified.
- **Version:** Ghost 5.57.3
- **Pull request:** [turnkeylinux-apps/ghost#19](https://github.com/turnkeylinux-apps/ghost/pull/19)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-ghost.git`
- **Notes:** I couldn't figure out how to login.
- **Date:** 3 Aug 2023

### gnusocial

- **Status:** Broken. Builds OK, PHP error on boot.
- **Version:** GNU Social x.y.z, latest at test date
- **Pull request:** [turnkeylinux-apps/gnusocial#25](https://github.com/turnkeylinux-apps/gnusocial/pull/25)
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
- **Pull request:** [turnkeylinux-apps/moinmoin#13](https://github.com/turnkeylinux-apps/moinmoin/pull/13)
- **Command:** `git clone --branch 18-update-UncleDan https://github.com/turnkeylinux-apps-test/turnkey-moinmoin.git`
- **Notes:** Very old software. Seems that "libapache2-mod-wsgi python-flup python-moinmoin" are not recognized in Python 3.
- **Date:** 4 Aug 2023

### redmine

- **Status:** Broken. Does not build.
- **Version:** Redmine 5.0.5
- **Pull request:** [turnkeylinux-apps/redmine#26](https://github.com/turnkeylinux-apps/redmine/pull/26)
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

## TurnKey release not recorded

### vtigercrm

- **Status:** Abandoned. Alpha.
- **Version:** -
- **Pull request:** -
- **Command:** `git clone https://github.com/turnkeylinux-apps-test/turnkey-vtigercrm.git`
- **Notes:** -
- **Date:** 8 Aug 2023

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
