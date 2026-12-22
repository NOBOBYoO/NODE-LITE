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
    <a href="#support-and-troubleshooting">Support</a> ·
    <a href="#credits">Credits</a>
  </p>
</div>

---

## Overview

NODE.LITE brings your settlements, settlers and supply lines together in one dashboard. Sort the network to find a settlement short on food, see who's out of work and transfer in a settler from elsewhere without traveling to the workbench.

It's NODE's lighter edition for vanilla and lightly modded settlements, so Sim Settlements 2 isn't needed. NODE.LITE stores the last known details with each save and refreshes them in the background as you play.

> [!NOTE]
> NODE.LITE is still in early development, so malfunctions, errors and bugs are to be expected. Your feedback is always appreciated.

## Key features

### 📡 Scans System

NODE.LITE spreads scans across frames. When you build, a settler moves or a supply line opens, NODE.LITE can refresh just the affected settlement. It also checks the entire network on a schedule.

- **Update speed** controls the interval between full checks.

  | Update speed | NODE.LITE open | While playing |
  | --- | --- | --- |
  | **Fastest** (default) | every 5 s | every 30 s |
  | Fast | every 15 s | every minute |
  | Balanced | every 30 s | every 2 minutes |
  | Light | every minute | every 5 minutes |

- **Ready on load.** The dashboard's data is stored with each save, so it opens with that save's settlements straight away and refreshes them in the background.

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

**Settler profile.** Select a resident to see their details and manage assignments.

- **Info** shows the settler's type, settlement, role and bed. A warning highlights a missing bed.
- **S.P.E.C.I.A.L.** shows each stat.
- **Bed** and **Job** show the current assignments.
- Under **Flags**, toggle **Commandable**, **Allow Move**, **Allow Caravan** or **Keep off supply lines**.
- Unassign a bed or job, bring the settler to you with **Move to Player**, or **Transfer** them to another settlement. A transfer requires **Allow Move**. Select a destination and confirm to start the move.

### 🗺️ Network Map

Your settlements on the world map, with their population, status and supply lines.

- Choose **Satellite** or **Classic** under **Settings → Network Map → Map style**. Satellite is the default.
- NODE.LITE starts building missing satellite maps as soon as Fallout 4 reaches the main menu, in the background and from the installed game files. The **Classic** map stays usable with a progress bar until each region is ready.
- Each Fallout 4 installation builds its own maps and reuses them across saves and game sessions. The terrain is fixed, so buildings you place in a save won't appear in the imagery. Settlement markers, population and supply lines still update as you play.
- Far Harbor and Nuka-World appear after you visit them with the corresponding DLC installed.
- Select a settlement to see its tags, resources and provisioners. Pin, change or remove a line, assign a provisioner, connect an isolated settlement or choose a capital.

**Supply Lines Manager.** Review the proposed changes before confirming.

- **Plan network** lays out the network from your **Capital Settlement** (any settlement you choose, Logistics Station 2's master station, or else your largest settlement), linking each settlement to its nearest neighbour, then finds someone to run each line. **Current** and **Preview** show the network as it is now and as it will be.
  - By default, NODE.LITE connects only settlements without a line. Select **Re-plan every line** to review the whole network.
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

- Press **Home** to open NODE.LITE and **Esc** to close it. Change the key or set a hold time under **Settings → General**. If another mod takes the key, hold **N** for 3 seconds. NODE.LITE also closes when a conversation starts.
- Under **Settings → Interface**, choose a color theme, drag the scale slider or enter a percentage, and adjust the **terminal screen effect**, background logo, scan lines and status indicator. **Festive animations** controls seasonal effects based on the PC's local date. **Reduce animations** limits motion across the dashboard.
- **Notifications**: messages on the status pill, a **Notifications** panel with recent events tagged by settlement, and an on-screen ticker while the dashboard is closed. They cover new and lost settlements, very low happiness, settler deaths, supply lines, scans, attacks, and settlers. Each group can be switched off.
- **Network Map** and **Settlers** options for supply lines and renaming.
- **Scans & Performance**: **Update speed**, **Pause scans**, and extra timing options.
- **Export Data**: **Export now** or **Auto-export on save** writes settlements, settlers and supply lines to JSON and CSV under `Documents/My Games/Fallout4/NODE.LITE/export`.
- **Debug**: an optional **Console** page with versions, scan health and a searchable log, and **Report a bug** (see below).

## NODE.LITE or NODE?

Playing with Sim Settlements 2? **NODE** is the full edition, built around it.

| | **NODE.LITE** | **NODE** |
| --- | --- | --- |
| Best for | Vanilla and lightly modded settlements | Sim Settlements 2 settlements |
| Workshop and SS2 requirements | Neither (Workshop Framework optional) | Sim Settlements 2 and Workshop Framework |
| Includes | Everything on this page | Everything NODE.LITE has, plus what Sim Settlements 2 brings: city plans, leaders, services, plots and Plot Profiles, and the Empire layer |

> [!IMPORTANT]
> Install only one of them: NODE.LITE or NODE.

[![NODE on Nexus Mods](https://img.shields.io/badge/NODE-NEXUS_MODS-6EE8B4?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/107925)
[![NODE on GitHub](https://img.shields.io/badge/NODE-GITHUB-2C9A86?style=for-the-badge&labelColor=03090A&logo=github&logoColor=D8F5D5)](https://github.com/NOBOBYoO/NODE)

## Requirements

Starting with **NODE.LITE 0.10.0**, the package includes **RmlUi** for the dashboard and **NODEAtlas** for satellite maps. Both run automatically. No separate interface mod or map download is needed.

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
5. Launch Fallout 4 through F4SE, load a save and press **Home** to open NODE.LITE.

### Manual installation

1. Install all requirements first.
2. Open the NODE.LITE archive and copy its **`Data`** folder into the Fallout 4 folder.
3. Let the NODE.LITE files merge into the game's existing **`Data`** folder. Don't create a second `Data\Data` folder.
4. Enable **`NODE.LITE.esp`** with a plugin manager.
5. Launch Fallout 4 through F4SE, load a save and press **Home**.

### Updating NODE.LITE

Install the new version over the old one and let your mod manager replace the older files.

`NODE.LITE.ini` is created on first launch and isn't included in the download, so updating keeps your settings. New settings are added when they're missing.

## Support and troubleshooting

Found a bug? A good report helps me fix it quickly. Please include:

- **NODE.LITE's bug report.** Press **Report a bug** (in Settings, or on the Console page), then **Save to file**. It's saved in `Documents\My Games\Fallout4\NODE.LITE\reports`, and it already contains your game, F4SE and NODE.LITE versions, loaded plugins and mods, save and scan status, your changed settings, recent Console lines and the end of `NODE.LITE.log`.
- Copy `NODE.LITE.log` and `f4se.log` from `Documents\My Games\Fallout4\F4SE` before starting the game again.
- **Your setup.** Your game version (Old-Gen, Next-Gen or Anniversary) and your load order.
- **What happened.** What you did, what you expected, the settlement involved, and the steps to make it happen again. A screenshot helps.

Please report it in the **Bugs** tab of the [NODE.LITE Nexus Mods page](https://www.nexusmods.com/fallout4/mods/108926).

Common issues:

- **NODE.LITE won't open?** Launch Fallout 4 through F4SE and check that F4SE and Address Library match the game version. Try holding **N** for 3 seconds. If the dashboard still won't open, check that `Data\F4SE\Plugins\NODE.LITE.dll` and `Data\F4SE\Plugins\NODE.LITE\ui\Node.rml` are both installed.
- **Satellite unavailable?** The Classic map still works. Check that the mod manager installed `Data\F4SE\Plugins\NODE.LITE\NODEAtlas.exe` and that Windows can write to `Data\F4SE\NODE.LITE\SatelliteMap`. The completed cache takes about 106 MiB per region, or 319 MiB for all three.
- **Settler actions don't work:** check that `NODE.LITE.esp` is enabled.
- **Hitching on a large save:** turn on **Reduce animations**, or choose a slower **Update speed** under **Settings → Scans & Performance**.

## AI usage disclosure

AI tools are used during NODE.LITE's development for automation, debugging, image generation, and implementation support. Design decisions, feature direction, review, testing, and release responsibility remain under the author's supervision.

## Support

Support for continued development is welcome on Ko-fi.

<a href='https://ko-fi.com/Z7Z028MXCC' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi3.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Credits

- **Workshop Framework** — [kinggath](https://www.nexusmods.com/fallout4/mods/35004)
- **Fallout 4 Script Extender (F4SE)** — [Ian Patterson, Stephen Abel, and Brendan Borthwick](https://f4se.silverlock.org/)
- **Address Library for F4SE Plugins** — [meh321](https://www.nexusmods.com/fallout4/mods/47327)
- [CommonLibF4 AV](https://github.com/LucaDotGit/CommonLibF4) — LucaDotGit, Ryan McKenzie, alandtse and contributors
- [RmlUi 6.3](https://github.com/mikke89/RmlUi) — the RmlUi Team and contributors, CodePoint Ltd and Shift Technology Ltd
- [FreeType](https://freetype.org/) — the FreeType Team
- [robin_hood](https://github.com/martinus/robin-hood-hashing) — Martin Ankerl
- [itlib](https://github.com/iboB/itlib) — Chobolabs Inc. and Borislav Stanimirov
- [JSON for Modern C++](https://github.com/nlohmann/json) — Niels Lohmann and contributors
- Satellite maps use [fo76utils](https://github.com/fo76utils/fo76utils), [bc7enc](https://github.com/richgel999/bc7enc) by Richard Geldreich, Jr., and detex by Harm Hanemaaijer.

NODE.LITE is based in part on the work of the FreeType Team. Select the NODE.LITE version in the bottom-left corner of the dashboard to open **About**, then expand a notice under **Third-party licenses**. The notices are also in `Data\F4SE\Plugins\NODE.LITE\licenses`.

## Repository notice

This public repository holds NODE.LITE's release information and the approved downloadable packages. The source code is kept privately and isn't distributed from here.

See [LICENSE](LICENSE) for the terms covering NODE.LITE's original work. Third-party components retain their own licenses.

---

<div align="center">
  <strong>NODE.LITE</strong><br>
  <sub>Your whole network of settlements, in one place.</sub><br><br>
  <a href="https://www.nexusmods.com/fallout4/mods/108926">Nexus Mods</a> ·
  <a href="https://github.com/NOBOBYoO/NODE-LITE/releases">Releases</a> ·
  <a href="https://www.nexusmods.com/fallout4/mods/107925">NODE on Nexus</a> ·
  <a href="https://github.com/NOBOBYoO/NODE">NODE on GitHub</a>
</div>
