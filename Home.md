<div align="center">

# 🛡️ JAT Shell Scanner

**Find out in two minutes whether your WordPress site is exposed to — or has already been broken into through — the October 2026 PHP2Shell attack on PHP, and the July 2026 wp2shell attack on WordPress.**

[![CI](https://github.com/CptNope/JAT-Shell-Scanner/actions/workflows/ci.yml/badge.svg)](https://github.com/CptNope/JAT-Shell-Scanner/actions/workflows/ci.yml)
[![WordPress.org](https://img.shields.io/wordpress/plugin/v/jat-shell-scanner?label=WordPress.org&cacheSeconds=3600)](https://wordpress.org/plugins/jat-shell-scanner/)
[![Latest release](https://img.shields.io/github/v/release/CptNope/JAT-Shell-Scanner?cacheSeconds=300)](https://github.com/CptNope/JAT-Shell-Scanner/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/CptNope/JAT-Shell-Scanner/total?cacheSeconds=3600)](https://github.com/CptNope/JAT-Shell-Scanner/releases)
![PHP 7.0–8.5](https://img.shields.io/badge/PHP-7.0%E2%80%938.5-777bb4)
![WordPress 6.2+](https://img.shields.io/badge/WordPress-6.2%2B-21759b)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/CptNope/JAT-Shell-Scanner/blob/main/LICENSE)

### [Install from WordPress.org](https://wordpress.org/plugins/jat-shell-scanner/) · [⬇️ Download the zip](https://github.com/CptNope/JAT-Shell-Scanner/releases/latest/download/jat-shell-scanner.zip)

**Current version: 1.8.1** (November 29, 2026) · [What's new](Home#whats-new) · [Full changelog](https://github.com/CptNope/JAT-Shell-Scanner/blob/main/CHANGELOG.md) · [Wiki](https://github.com/CptNope/JAT-Shell-Scanner/wiki)

Free · scans only read · optional one-click fixes you can undo · self-hosted fleet dashboard · no account · nothing sent to us

By [Jeremy Anderson](https://jeremyanderson.tech/) · [Plugin page and docs](https://jeremyanderson.tech/project/jat-shell-scanner/) · [Need hands-on help? Book a call](https://jeremyanderson.tech/book-a-call/)

<img src="https://raw.githubusercontent.com/CptNope/JAT-Shell-Scanner/main/docs/images/demo.gif" alt="A scan of a demo site finding a webshell, then quarantining it with one click" width="800">

</div>

> [!IMPORTANT]
> **PHP2Shell is a bug in PHP itself, not in WordPress.** Updating WordPress or your plugins does **not** fix it — the PHP on your server has to be updated, which on most hosting plans means **your host**. This plugin tells you whether you're affected and gives you a ready-made message to send them.

## What's new

| Version | Highlights |
|---|---|
| **1.8.1** | **JAT Site Shield's key file isn't flagged any more.** Its two-factor key file in wp-content is recognised by its exact contents and listed as expected; a file with that name and any other code is still reported. |
| **1.8.0** | **A summary to send your host.** **Copy summary** (next to **Download report**) gives a plain-language summary of the whole scan that you can paste into a support ticket as it is: the result in one sentence, each Critical and High finding with where it is and what to do, plus your site, PHP and WordPress versions, scan date and the CVE numbers. No file contents, passwords or personal data. Also `wp jat-shell scan --format=host`. And when your host has turned on every temporary protection but PHP is still unpatched, the result now says so plainly, so nobody mistakes the protections for the fix. Both suggested on Bluesky |
| **1.7.1** | **Spanish translation** of the whole interface, by Jean Berrios ([@jeanberrios](https://profiles.wordpress.org/jeanberrios/)) |
| **1.7.0** | **Far fewer false alarms**: files newly installed plugins keep in uploads or cache, half-unpacked updates in `wp-content/upgrade`, plugin-made must-use files and drop-ins, and security firewalls or host tools loaded before every page are recognised. Ordinary code (a method named `exec()`, saving custom CSS) no longer matches webshell signatures. New PHP2Shell honeypot indicators and wp2shell persistence indicators; a reminder for WordPress's October 28 security release |
| **1.6.0** | Renamed **JAT Shell Scanner** on WordPress.org (by Jeremy Anderson Tech). Quarantine moves into the plugin's own folder in uploads, blocked from the web; folders are found through WordPress's functions, so moved content, plugin and theme folders are scanned correctly |
| **1.5.1** | Latest PHP2Shell intel (October 22–24): the Potassium/Mirai botnet's second stage, servers and download names, exploit-kit webshell names (`wp2s.php`, `axiom_*.php`…) and markers (`P2S_OK`, `NxSP…`), poisoned session files, Apache worker aborts, 34 more attacker addresses, and advice for the unpatched **CVE-2026-115560** |
| **1.5.0** | Looks for backdoors in the **database** (code in settings, injected scripts and hidden links in posts, scheduled tasks that carry code), checks **plugin files against wordpress.org's checksums**, and flags unexplained **drop-ins** |
| **1.4.0** | **WordPress.org edition**, listed as *Anderson Shell Scanner* (WordPress.org allows no "wp" in plugin names) (updates through WordPress.org, self-check against WordPress.org checksums); links to docs, support and the author; the GitHub update check no longer sends the site address |
| **1.3.2** | Recognises the **Installatron Worker** (`it-api.php`, used by IONOS and other hosts for one-click installs) by its signature check, and hidden **data files** that can only answer "404 Not Found" (a plugin's stored key or settings) — no more false "backdoor" alarms for either |
| **1.3.1** | No false alarms for WordPress's own leftover `temp-write-test-…` files (dated from their names) or for WordPress 7.0 files left behind after updating (checked against official fingerprints) |
| **1.3.0** | Security fixes from an independent review (per-site fleet identities, safer quarantine), **fleet alerts** by email/Slack/Discord, **Scan again** for member sites, new PHP2Shell intel, screenshots and demo |
| **1.2.0** | **One-click fixes** with undo, the **fleet dashboard**, redesigned scanner page |

Coming next: see the [roadmap](https://github.com/CptNope/JAT-Shell-Scanner/blob/main/ROADMAP.md).

Update from **Dashboard → Updates** (the GitHub edition updates itself from GitHub; the WordPress.org edition through WordPress.org), or upload the new zip over the old one: **Plugins → Add New Plugin → Upload Plugin → Replace current with uploaded**.

## In this wiki


**For site owners**

- [PHP2Shell and wp2shell](PHP2Shell-and-wp2shell)
- [Install, scan and update](Install-and-Scan)
- [Understanding your results](Understanding-Your-Results)
- [What it checks](What-It-Checks)
- [Settings and alerts](Settings-and-Alerts)
- [If your site is compromised](If-Your-Site-Is-Compromised)
- [Troubleshooting, logs and hosting](Troubleshooting)
- [FAQ](FAQ)

**For agencies and developers**

- [WP-CLI](WP-CLI)
- [Scanning many sites](Fleet-Dashboard)
- [How it works, privacy and limits](How-It-Works)
- [Hooks, report format and development](For-Developers)
- [Sources and license](Sources-and-License)
