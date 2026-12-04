<div align="center">
<img src="assets/hero.svg" alt="Oxide Desk banner" width="860">
<h1>Oxide Desk</h1>
<p><strong>Offline toolkit - rust manager</strong></p>
<p>Edit configs, build launch parameters, organize plugins and schedule wipes — all offline.</p>

<a href="https://radiusnyudecoder.github.io/rust-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-4fe0a4?style=flat-square" alt="Get the build"></a>
<a href="https://radiusnyudecoder.github.io/rust-manager/"><img src="https://img.shields.io/badge/landing-page-4fe0a4?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-4fe0a4?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-4fe0a4?style=flat-square" alt="MIT license">
</div>

## Purpose

For **rust manager**, Oxide Desk keeps everything in one panel on Windows. No sign-up, no service running behind the game, no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Included, section by section

| Feature | What it does |
|---|---|
| **Config editor with context** | Open any setting and see a plain-language note about what it changes, its default, and the range that behaves well, so edits. |
| **Launch parameter builder** | Compose startup arguments from a searchable list, see the resulting command line as you go, and save combinations you reuse for different. |
| **Plugin list organizer** | Group entries, drag them into load order, add short notes about why each one is there, and spot duplicates before they cause. |
| **Wipe scheduler** | Plan recurring map and blueprint wipes on a calendar, preview the next dates, and keep a short description of each cycle alongside. |
| **Config snapshots** | Capture the current state of every file you manage, compare two snapshots side by side, and roll back a change that turned. |
| **Profiles for separate worlds** | Keep unrelated setups apart: each profile holds its own configs, parameters, plugin list and wipe plan, and switching between them takes a. |

## Using it

1. **Create a profile.** Start a profile for one world, point the workspace at the settings you already keep, and let it.
2. **Edit with notes beside you.** Work through each value with its explanation open, adjust parameters and plugin order in the same pass, then.
3. **Schedule and review.** Set wipe dates on the calendar, read back the plan for the coming month, and export a short.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## Short answers

<details>
<summary>Is Oxide Desk a rust manager for offline use?</summary>

Yes. It is a desktop workspace for reading, editing and organising local server settings.
</details>
<details>
<summary>Does it change my settings automatically?</summary>

No. You make each edit yourself and the editor shows the effect in plain language first.
</details>
<details>
<summary>Can I keep several worlds separate?</summary>

Yes. Profiles hold their own configuration, launch parameters, plugin order and wipe plan. Switching profiles swaps the whole set, so two unrelated worlds never share half-edited.
</details>
<details>
<summary>How does the wipe scheduler work?</summary>

You place recurring dates on a calendar and describe each cycle in a line or two.
</details>
<details>
<summary>Do I need to be online to use it?</summary>

No. Everything happens on your own machine with the files you already keep. There is no account, no sync and no remote service involved in editing.
</details>
<details>
<summary>Which settings can I edit?</summary>

The editor covers the configuration values the server exposes, along with launch parameters and your plugin order.
</details>

## The reasoning

Nothing here aims to replace a full modding suite. The point is the opposite: a narrow panel that does a handful of jobs and stays documented.

- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Local data.** Entries never leave the machine.
- **No accounts.** Nothing to register, verify or pay for.

## Setup assumptions

| Item | Detail |
|---|---|
| OS | 64-bit Windows 10 or 11 |
| Storage | A small local folder for the app and its settings |
| Runtime | No separate runtime, no account, no subscription |
| Windows 10 or 11 on a 64-bit desktop |
| A local copy of the server settings you. |
| Free space for your configuration and the snapshots. |
| No account, and no connection needed while you. |

## What it will not do

- Designed for offline, single-player use: the workspace reads and writes local settings and never joins a.
- No connection to other players, no background services, and nothing that alters a game client or.
- You stay responsible for your own server rules, hosting terms and the way your settings affect.
- Every change is made by you; the workspace previews and explains, it does not apply decisions.
- Keep backups of your own configuration; snapshots are a convenience, not a substitute for your own.

Single-player and offline only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

## Download

One place serves the build: the landing page at [https://radiusnyudecoder.github.io/rust-manager/](https://radiusnyudecoder.github.io/rust-manager/). Press download, accept the browser prompt, extract anywhere writable. Version 1.0.0 is what that button holds today.

Elevate on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## What the page answers

rust manager, rust server config editor, rust launch parameters builder, rust server wipe scheduler, rust plugin list organizer, rust server settings desktop app, rust server config profiles, rust-server, server-config, config-editor, launch-parameters, plugin-order, wipe-scheduler, config-snapshots, profiles, desktop-app, windows-tool

## Ownership note

Independent work, no sponsorship, no endorsement. Trademarks mentioned belong to whoever owns them. Use it in the modes the game permits and keep a copy of your settings.

<sub>Released under MIT · Oxide Desk 1.0.0 · 2026</sub>
