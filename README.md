<div align="center">
  <img src="node-logo.png" alt="NODE.LITE" width="820">

  <h1>NODE.LITE — Settlement Network Dashboard</h1>

  <p>
    <strong>Your whole network of settlements, in one place.</strong><br>
    A lightweight in-game dashboard for your Fallout 4 settlements, no Sim Settlements 2 needed.
  </p>

  <p>
    <a href="https://www.nexusmods.com/fallout4/mods/108926"><img alt="Download on Nexus Mods" src="https://img.shields.io/badge/NEXUS_MODS-DOWNLOAD_NODE.LITE-E7A83A?style=for-the-badge&labelColor=03090A&logo=nexusmods&logoColor=D8F5D5"></a>
    <a href="https://github.com/NOBOBYoO/NODE-LITE/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/NOBOBYoO/NODE-LITE?style=for-the-badge&label=LATEST_RELEASE&labelColor=103C38&color=6EE8B4"></a>
    <a href="https://github.com/NOBOBYoO/NODE-LITE/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/NOBOBYoO/NODE-LITE/total?style=for-the-badge&label=DOWNLOADS&labelColor=103C38&color=2C9A86"></a>
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#key-features">Key features</a> ·
    <a href="#nodelite-or-node">NODE.LITE or NODE</a> ·
    <a href="#requirements">Requirements</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#support-and-troubleshooting">Support</a>
  </p>
</div>

---

## Overview

NODE.LITE is a lightweight in-game dashboard for your Fallout 4 settlements. Open it from anywhere and your whole network is in front of you: every settlement, every settler and every supply line across the Commonwealth, Far Harbor and Nuka-World, with what each one needs and the tools to look after it.

It's NODE's lighter edition, made for vanilla and lightly modded settlements, so it doesn't need Sim Settlements 2. It's a place to see how every settlement is doing, spot the ones that need you, and take care of them without walking from workbench to workbench.

NODE.LITE keeps itself up to date while you play and stores its data in your save, so it's ready the moment you load in.

> [!NOTE]
> NODE.LITE is still in early development, so malfunctions, errors and bugs are to be expected. Your feedback is always appreciated.

## Key features

### 📡 Scans System

The Scans System is what keeps NODE.LITE's information current, and it's built to stay out of your way.

- **Native.** NODE.LITE reads your settlements, settlers and supply lines in its own code, outside the game's script engine, so it adds almost nothing to the script load your other mods depend on.
- **Smooth.** Work is spread over many frames in small steps, so checking even a large network doesn't stall the game.
- **Event-driven.** Building, scrapping or moving objects, power changes, settlers being assigned, added, removed, transferred or killed, and supply lines starting or ending all update that settlement within a second.
- **Always current.** Every settlement is also checked in full on a steady rhythm. **Update speed** sets how often:

  | Update speed | NODE.LITE open | While playing |
  | --- | --- | --- |
  | **Fastest** (default) | every 5 s | every 30 s |
  | Fast | every 15 s | every minute |
  | Balanced | every 30 s | every 2 minutes |
  | Light | every minute | every 5 minutes |

- **Ready on load.** The dashboard's data is stored with each save, so it opens with that save's settlements straight away and refreshes them in the background.
- Works on Old-Gen, Next-Gen and Anniversary Edition.

### 🌐 Network

Every settlement you own, in one list.

- Population, happiness, food, water, power, defense and build budget, side by side.
- Sort any column in either direction to find the settlements that need attention.
- Network-wide totals at a glance.

### 🏘️ Settlement Overview

One settlement, in full.

- Workshop totals: population, happiness, food, water, power, defense, beds and build budget.
- Caravan reach.

**Population.** Every resident who counts toward the settlement's population, including robots, dogs and compatible modded actors, with SPECIAL, type, bed and job. Filters show residents with no bed, the unemployed and provisioners. Children are listed with everyone else, and are never sent on a supply line.

**Settler profile.** Select a resident to open it:

- **Info**: type, settlement, role and bed, with a warning when a settler has no bed.
- **S.P.E.C.I.A.L.**
- **Bed** and **Job** assignments.
- **Flags**: Commandable, Allow Move, Allow Caravan, and **Keep off supply lines**.
- **Actions**: unassign a bed or job, **Move to Player**, or **Transfer** to another settlement, with a confirm step and progress until the move is verified.

### 🗺️ Network Map

Your settlements on the world map, with their population, status and supply lines.

- The Commonwealth, Far Harbor and Nuka-World each have their own map, linked by travel points once you've visited the region.
- Select a settlement for its key numbers and supply lines: **Pin**, change or remove a line, **Assign provisioner**, **Connect**, or **Set as Capital Settlement**.

**Supply Lines Manager.** Everything for building and keeping a clean supply network, with a preview and a confirmation before anything changes:

- **Plan network** lays out the network from your **Capital Settlement** (any settlement you choose, Logistics Station 2's master station, or else your largest settlement), linking each settlement to its nearest neighbour, then finds someone to run each line. **Current** and **Preview** show the network as it is now and as it will be.
  - **Re-plan every line** plans the whole network again; without it, only settlements with no line are connected.
  - **Move spare provisioners where needed** sends unneeded provisioners to settlements that have nobody free.
  - **Link Far Harbor To The Network** and **Link Nuka-World To The Network** choose whether those regions join or keep their own network.
  - A plan takes at most two new provisioners from any one settlement. **Keep job** and **Keep here** keep chosen settlers where they are. Companions, children and settlers kept off supply lines are left alone. Lines nobody can run are listed with the reason.
- **Clear lines** takes provisioners off their lines so a network can be planned from scratch, keeping Logistics Station 2 lines, Nuka-World workshop lines and pinned lines.
- **Check lines** fixes lines that run but aren't linked, duplicate lines, lines that close a loop, and leftover lines the Pip-Boy still shows.
- **IDEK's Logistics Station 2**: its lines are shown and never touched, and **Ask ILS2 to rebuild** has it rebuild its own. NODE.LITE watches its lines, and when they change, sends home provisioners whose lines have become duplicates or close a loop.
- **Settings → Network Map** sets the network style, which settlers may run lines (robots, named settlers, settlers with jobs) and **Auto-maintain**, which connects settlements that lose their line.
- Managing lines needs rank 1 of the **Local Leader** perk, as in the game.

### 🏷️ Settlers Re-Naming System

- Generic settlers get real first and last names. Unnamed **Worker** settlers are included, and **Rename faction and group members** extends it to groups such as the Minutemen and the Nuka-World gangs.
- Named characters, and settlers other mods name through their quests, keep their names.
- With **Nobody's Leaders 3** installed (it needs Sim Settlements 2), the names it gives settlers are left alone.
- Each save keeps its own record of names, so turning renaming off restores the right names for that save.

### ⚙️ Settings

- **Open key**: press **Home** to open NODE.LITE, and **Esc** or **Home** again to close it. The key can be rebound, and holding **N** for 3 seconds opens NODE.LITE even if another mod has taken the key. NODE.LITE is also in the Prisma Dock on the Esc menu, and it closes when a conversation starts.
- **Interface**: color themes, interface scale, reduced animations, background logo and scan lines, and the **Status Indicator**, a small pill showing NODE.LITE's background work.
- **Notifications**: alerts on the status pill, an **Alerts** drawer with recent events, and an on-screen ticker while the dashboard is closed. They cover new settlements, supply lines, scans, attacks and lost settlements, and settlers. Each type can be switched off.
- **Network Map** and **Settlers** options for supply lines and renaming.
- **Scans & Performance**: **Update speed**, **Pause scans**, and extra timing options.
- **Export Data**: **Export now** or **Auto-export on save** writes settlements, settlers and supply lines to JSON and CSV under `Documents/My Games/Fallout4/NODE.LITE/export`.
- **Debug**: an optional **Console** page with versions, scan health and a searchable log, and **Report a bug** (see below).

## NODE.LITE or NODE?

Playing with Sim Settlements 2? **NODE** is the full edition, built around it.

| | **NODE.LITE** | **NODE** |
| --- | --- | --- |
| Best for | Vanilla and lightly modded settlements | Sim Settlements 2 settlements |
| Needs | Neither (Workshop Framework optional) | Sim Settlements 2 and Workshop Framework |
| Includes | Everything on this page | Everything NODE.LITE has, plus what Sim Settlements 2 brings: city plans, leaders, services, plots and Plot Profiles, and the Empire layer |

> [!IMPORTANT]
> Install only one of them: NODE.LITE or NODE.

[![NODE on Nexus Mods](https://img.shields.io/badge/NODE-NEXUS_MODS-6EE8B4?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/107925)
[![NODE on GitHub](https://img.shields.io/badge/NODE-GITHUB-2C9A86?style=for-the-badge&labelColor=03090A&logo=github&logoColor=D8F5D5)](https://github.com/NOBOBYoO/NODE)

## Requirements

Install each dependency in the version made for your game. Use the Old-Gen, Next-Gen or Anniversary file offered by each dependency's author where it applies.

### 🎮 Fallout 4

[![Supported Fallout 4 versions](https://img.shields.io/badge/FALLOUT_4-1.10.163_%7C_1.10.984_%7C_1.11.191%2B-6EE8B4?style=for-the-badge&labelColor=103C38&logo=steam&logoColor=D8F5D5)](https://store.steampowered.com/app/377160/Fallout_4/)

Supported versions: **1.10.163** (Old-Gen), **1.10.984** (Next-Gen), and **1.11.191 or newer** (Anniversary Edition).

### 🧩 Fallout 4 Script Extender

[![F4SE requirement](https://img.shields.io/badge/F4SE-MATCH_YOUR_GAME_VERSION-6EE8B4?style=for-the-badge&labelColor=103C38)](https://f4se.silverlock.org/)

Install the F4SE build made for your exact Fallout 4 version.

### 📚 Address Library for F4SE Plugins

[![Address Library requirement](https://img.shields.io/badge/ADDRESS_LIBRARY-MATCH_YOUR_GAME_VERSION-6EE8B4?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/47327)

Choose the Address Library package for your Old-Gen, Next-Gen or Anniversary game.

### 🖥️ PrismaUI F4

[![PrismaUI F4 version](https://img.shields.io/badge/PRISMAUI_F4-2.1.1%2B-E7A83A?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/105454)

NODE.LITE needs **PrismaUI F4 2.1.1 or newer**.

### 🛠️ Workshop Framework

[![Workshop Framework optional](https://img.shields.io/badge/WORKSHOP_FRAMEWORK-OPTIONAL-2C9A86?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/35004)

Workshop Framework is **optional but recommended**. NODE.LITE works without it.

> [!IMPORTANT]
> **`NODE.LITE.esp` (ESL-flagged) is required and must be enabled.** NODE.LITE uses it for settler actions. Sim Settlements 2 is **not** needed.

Optional: **IDEK's Logistics Station 2** and **Nobody's Leaders 3** are detected automatically when installed.

## Installation

### Mod Organizer 2 or Vortex (recommended)

1. Install the requirements above for your game version.
2. Download NODE.LITE from [Nexus Mods](https://www.nexusmods.com/fallout4/mods/108926) or the [GitHub Releases page](https://github.com/NOBOBYoO/NODE-LITE/releases).
3. Install the archive with Mod Organizer 2 or Vortex.
4. Make sure **`NODE.LITE.esp`** is enabled.
5. Load a save and press **Home** to open NODE.LITE.

### Manual installation

1. Install all requirements first.
2. Open the NODE.LITE archive and copy its **`Data`** folder into the Fallout 4 folder.
3. Let the NODE.LITE files merge into the game's existing **`Data`** folder. Don't create a second `Data\Data` folder.
4. Enable **`NODE.LITE.esp`** with a plugin manager.
5. Load a save and press **Home**.

### Updating NODE.LITE

Install the new version over the old one and let your mod manager replace the older files.

`NODE.LITE.ini` is created on first launch and isn't included in the download, so updating keeps your settings. New settings are added when they're missing.

## Support and troubleshooting

Found a bug? A good report helps me fix it quickly. Please include:

- **NODE.LITE's bug report.** Press **Report a bug** (in Settings, or on the Console page), then **Save to file**. It's saved in `Documents\My Games\Fallout4\NODE.LITE\reports`, and it already contains your game, F4SE and NODE.LITE versions, loaded plugins and mods, save and scan status, your changed settings, recent Console lines and the end of `NODE.LITE.log`.
- **The logs.** `NODE.LITE.log`, `f4se.log` and `PrismaUI_F4.log` from `Documents\My Games\Fallout4\F4SE`. They're replaced each time the game starts, so copy them before launching again.
- **Your setup.** Your game version (Old-Gen, Next-Gen or Anniversary) and your load order.
- **What happened.** What you did, what you expected, the settlement involved, and the steps to make it happen again. A screenshot helps.

Please report it in the **Bugs** tab of the [NODE.LITE Nexus Mods page](https://www.nexusmods.com/fallout4/mods/108926).

Common issues:

- **NODE.LITE doesn't open:** check that PrismaUI F4 2.1.1 or newer is installed for your game version.
- **Settler actions don't work:** check that `NODE.LITE.esp` is enabled.
- **Hitching on a large save:** turn on **Reduce animations**, or choose a slower **Update speed** under **Settings → Scans & Performance**.

## AI usage disclosure

AI tools are used during NODE.LITE's development for automation, debugging, image generation, and implementation support. Design decisions, feature direction, review, testing, and release responsibility remain under the author's supervision.

## Support

Support for continued development is welcome on Ko-fi.

<a href='https://ko-fi.com/Z7Z028MXCC' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi3.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Credits

- **Workshop Framework** — [kinggath](https://www.nexusmods.com/fallout4/mods/35004)
- **PrismaUI F4** — [StarkMP; Fallout 4 port by NomadsReach / Fallen World](https://www.nexusmods.com/fallout4/mods/105454)
- **Fallout 4 Script Extender (F4SE)** — [Ian Patterson, Stephen Abel, and Brendan Borthwick](https://f4se.silverlock.org/)
- **Address Library for F4SE Plugins** — [meh321](https://www.nexusmods.com/fallout4/mods/47327)

## Repository notice

This public repository holds NODE.LITE's release information and the approved downloadable packages. The source code is kept privately and isn't distributed from here.

See [LICENSE](LICENSE) for the terms that apply to NODE.LITE's public release files.

---

<div align="center">
  <strong>NODE.LITE</strong><br>
  <sub>Your whole network of settlements, in one place.</sub><br><br>
  <a href="https://www.nexusmods.com/fallout4/mods/108926">Nexus Mods</a> ·
  <a href="https://github.com/NOBOBYoO/NODE-LITE/releases">Releases</a> ·
  <a href="https://www.nexusmods.com/fallout4/mods/107925">NODE on Nexus</a> ·
  <a href="https://github.com/NOBOBYoO/NODE">NODE on GitHub</a>
</div>
