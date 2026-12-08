<div align="center">
  <img src="node-logo.png" alt="NODE.LITE" width="820">

  <h1>NODE.LITE — Settlement Network Dashboard</h1>

  <p>
    <strong>Your whole network of settlements, in one place.</strong><br>
    A lightweight in-game dashboard for vanilla Fallout 4 settlements.
  </p>

  <p>
    <a href="https://www.nexusmods.com/fallout4/mods/108926"><img alt="Download on Nexus Mods" src="https://img.shields.io/badge/NEXUS_MODS-DOWNLOAD_NODE.LITE-E7A83A?style=for-the-badge&labelColor=03090A&logo=nexusmods&logoColor=D8F5D5"></a>
    <a href="https://github.com/NOBOBYoO/NODE-LITE/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/NOBOBYoO/NODE-LITE?style=for-the-badge&label=LATEST_RELEASE&labelColor=103C38&color=6EE8B4"></a>
    <a href="https://github.com/NOBOBYoO/NODE-LITE/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/NOBOBYoO/NODE-LITE/total?style=for-the-badge&label=DOWNLOADS&labelColor=103C38&color=2C9A86"></a>
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#nodelite-or-original-node">NODE.LITE or NODE</a> ·
    <a href="#features">Features</a> ·
    <a href="#requirements">Requirements</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#support-and-troubleshooting">Support</a>
  </p>
</div>

---

## Overview

NODE.LITE is the lighter NODE dashboard for vanilla Fallout 4 settlements. Open it from anywhere to compare workshops, review local needs, inspect residents, and use supported settler controls — without travelling from settlement to settlement.

Settlement information stays ready while you play. Each save keeps its own last known settlements and settlers, so the dashboard opens right away after loading and refreshes them in the background.

> [!NOTE]
> NODE.LITE is in early development. Features will continue to grow, and community reports are an important part of improving compatibility and stability.

## NODE.LITE or original NODE?

| | **NODE.LITE** | **NODE** |
| --- | --- | --- |
| Best for | Vanilla settlements and lighter play | Sim Settlements 2 cities and the extra city detail NODE is built around |
| What you see | Workshop totals, residents, homes, jobs, caravan reach, and a settler profile | That picture plus SS2 city plans, leaders, services, a Plots tab with Plot Profiles, home/job/hobby plot assignments, and a settler Status section |
| Extra settlement mods | Workshop Framework optional but recommended | Sim Settlements 2 and Workshop Framework |

If you use Sim Settlements 2 and want the full city picture, use original NODE:

- [NODE on Nexus Mods](https://www.nexusmods.com/fallout4/mods/107925)
- [NODE on GitHub](https://github.com/NOBOBYoO/NODE)

Do not run NODE and NODE.LITE together. Pick the dashboard that matches how you play.

## Features

### Network overview

- View every owned settlement in one place.
- Compare population, happiness, food, water, power, defense, and build budget.
- Quickly identify communities that need attention.

### Settlement overview

- Review workshop totals for the selected settlement, including population, resources, defense, beds, build budget, and caravan reach.
- Browse residents, including SPECIAL, type, beds, and job.
- Filter for residents with no bed, unemployed residents, and provisioners.

### Settler profile

- Select a resident to open a centered settler profile.
- **Info**: type, settlement, role (Provisioner or Settler), and bed, with an amber **No bed** for a settler without one.
- **S.P.E.C.I.A.L.** values, **Bed** and **Job** assignments, and **Flags** for Commandable, Allow Move, and Allow Caravan.
- **Actions**: Unassign bed, Unassign job, Move to Player, and Transfer to another settlement.
- Settler changes wait in a short queue and report a failure if they can't run, instead of being dropped.

### Network Map and supply lines

- Open the **Network Map** to see every owned settlement on the Commonwealth, Far Harbor and Nuka-World maps, with population, status and supply lines. Travel points switch between maps once those locations are unlocked.
- Assign, change and remove supply lines in the **Supply Line Manager**. Lines left behind when a provisioner dies or leaves are cleaned up automatically. Managing lines requires rank 1 of the **Local Leader** perk.
- The **Supply Lines Manager**, opened from the Network Map header, builds and keeps a clean supply network, with a preview and a confirmation before anything changes:
  - **Plan network** lays out the network from the **Capital Settlement** (your chosen hub, Logistics Station 2's master station, or any settlement you choose), linking each settlement to its nearest neighbour, then finds someone to run each line. **Current** and **Preview** show the network as it is now and as it will be.
  - **Re-plan every line** plans the whole network again; without it, only settlements with no line are connected. **Move spare provisioners where needed** sends unneeded provisioners to settlements that have nobody free. **Link Far Harbor To The Network** and **Link Nuka-World To The Network** choose whether those regions join or keep their own network.
  - A plan takes at most two new provisioners from any one settlement. **Keep job** and **Keep here** keep chosen settlers where they are. Companions, children and settlers kept off supply lines are left alone, and lines nobody can run are listed with the reason.
  - **Clear lines** takes provisioners off their lines so a network can be planned from scratch, keeping Logistics Station 2 lines, Nuka-World workshop lines and pinned lines.
  - **Check lines** fixes lines that run but aren't linked, duplicate lines, lines that close a loop, and leftover lines the Pip-Boy still shows.
  - **Pin** a line in a settlement's info box and the Supply Lines Manager leaves it as it is.
- **IDEK's Logistics Station 2** compatibility: its lines are shown read-only on the map and left untouched, and **Ask ILS2 to rebuild** lets it rebuild its own lines. NODE.LITE watches its lines, and when they change, sends home provisioners whose lines have become duplicates or close a loop.

### Notifications, export and bug reports

- Notifications on the Status Indicator, an **Alerts** drawer with the last 100 events, and an on-screen ticker while the dashboard is closed. Each type can be switched off in Settings.
- **Export Data** writes settlements, settlers and supply lines to JSON and CSV files, on demand or automatically on save.
- **Report a bug** (Console page and Settings) builds a report that can be copied or saved to a file.
- When a conversation starts while the dashboard is open, a notice hands control to the conversation and closes the dashboard.

### Settings and quality of life

- Press **Home** to open NODE.LITE, and **Esc** or **Home** again to close it.
- Rebind the open key from the in-game Settings page.
- Holding **N** for 3 seconds opens NODE.LITE even if the open key is taken by another mod. A notice appears when the open key appears to be taken.
- Choose the NODE.LITE theme or an alternate color theme.
- Scale the whole dashboard from Settings to fit your screen.
- Give generic settlers first names and surnames with the Settlers Renaming System. Unique named people are left alone, unnamed **Worker** settlers are included, and settlers named by other mods through quests keep their names. Each save keeps its own record of renamed settlers.
- With Nobody's Leaders 3 installed (it requires Sim Settlements 2), the **Nobody's Leaders 3 compatibility** setting (on by default) leaves the names it gives settlers alone.
- Follow background work with the **Status Indicator**, a compact pill at the top of the menu. It shows when scans are paused, when settlements are still being found, when settlements can't be updated, and when the dashboard is showing the save's last known data. Select it for details on settlement updates and caravan routes, a **Recent activity** list, and any wait on a settler change. Turn it on or off with the **Status Indicator** setting.
- A settlement updates within a second of a change, and every settlement is also checked in full on a steady rhythm. **Update speed** under **Settings → Scans & Performance** sets how often:

  | Update speed | NODE.LITE open | While playing |
  | --- | --- | --- |
  | **Fastest** (default) | every 5 s | every 30 s |
  | Fast | every 15 s | every minute |
  | Balanced | every 30 s | every 2 minutes |
  | Light | every minute | every 5 minutes |
- Reduce interface animation in Settings.
- Optionally enable the Console page in Debug settings for status and troubleshooting.

## Requirements

Install the dependency intended for your Fallout 4 runtime. Use the Old-Gen, Next-Gen, or Anniversary-compatible file offered by each dependency author where applicable.

### Fallout 4

[![Supported Fallout 4 versions](https://img.shields.io/badge/FALLOUT_4-1.10.163_%7C_1.10.984_%7C_1.11.191%2B-6EE8B4?style=for-the-badge&labelColor=103C38&logo=steam&logoColor=D8F5D5)](https://store.steampowered.com/app/377160/Fallout_4/)

Supported runtimes: **1.10.163** (Old-Gen), **1.10.984** (Next-Gen), and **1.11.191 or newer** (Anniversary Edition). One NODE.LITE DLL covers all three.

### Fallout 4 Script Extender

[![F4SE requirement](https://img.shields.io/badge/F4SE-MATCH_YOUR_GAME_VERSION-6EE8B4?style=for-the-badge&labelColor=103C38)](https://f4se.silverlock.org/)

Install the F4SE build made for your exact Fallout 4 runtime and always launch the game through F4SE.

### Address Library for F4SE Plugins

[![Address Library requirement](https://img.shields.io/badge/ADDRESS_LIBRARY-MATCH_YOUR_GAME_VERSION-6EE8B4?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/47327)

Choose the Address Library package that matches your Old-Gen, Next-Gen, or Anniversary runtime.

### PrismaUI F4

[![PrismaUI F4 version](https://img.shields.io/badge/PRISMAUI_F4-2.1.1-E7A83A?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/105454)

NODE.LITE requires **PrismaUI F4 2.1.1**.

### Workshop Framework

[![Workshop Framework optional](https://img.shields.io/badge/WORKSHOP_FRAMEWORK-OPTIONAL-6EE8B4?style=for-the-badge&labelColor=103C38)](https://www.nexusmods.com/fallout4/mods/35004)

Workshop Framework is **optional but recommended**. NODE.LITE works without it.

> [!IMPORTANT]
> **NODE.LITE requires PrismaUI F4 2.1.1.**
>
> **`NODE.LITE.esp` (ESL-flagged) is required and must be enabled.** Settler controls need it. Sim Settlements 2 is **not** required. Workshop Framework is optional but recommended.

## Installation

### Mod Organizer 2 or Vortex — recommended

1. Install the required dependencies listed above for your game version.
2. Download NODE.LITE from [Nexus Mods](https://www.nexusmods.com/fallout4/mods/108926) or the [GitHub Releases page](https://github.com/NOBOBYoO/NODE-LITE/releases).
3. Install the archive with Mod Organizer 2 or Vortex.
4. Confirm that **`NODE.LITE.esp`** is enabled in your load order.
5. Launch Fallout 4 through **F4SE**.
6. Load your game and press **Home** to open NODE.LITE.

### Manual installation

1. Install all requirements first.
2. Open the NODE.LITE archive and copy its **`Data`** folder into the Fallout 4 installation folder.
3. Allow the files to merge into the game's existing **`Data`** folder. Do not create a second `Data\Data` folder.
4. Enable **`NODE.LITE.esp`** with your preferred plugin manager.
5. Launch Fallout 4 through F4SE and press **Home** in-game.

### Updating NODE.LITE

Install the new version over the existing NODE.LITE installation and allow your mod manager to replace the older packaged files.

Your NODE.LITE settings are saved on first launch and stay in place when you update.

## Using NODE.LITE

1. Press **Home** while in-game to open the dashboard.
2. Use **Network Overview** to compare all owned settlements.
3. Use **Settlement Overview** to inspect one settlement and its residents, and select a resident to open their settler profile.
4. Use **Settings** to change the open key, theme, Interface scale, settler renaming, refresh timing, motion, Status Indicator, and Console.
5. Use **Network Map** to view and manage supply lines.
6. Press **Esc** or the open key again to close NODE.LITE.

NODE.LITE starts filling in settlement information after you load a save. Large saves can take longer at first.

## Support and troubleshooting

- **NODE.LITE does not open:** Confirm that Fallout 4 was launched through F4SE and that PrismaUI F4 **2.1.1** is installed.
- **Interface feels busy:** Enable **Reduce Animations**, or choose a slower **Update speed** under **Settings → Scans & Performance**.
- **Log location:** `Documents\My Games\Fallout4\F4SE\NODE.LITE.log`.

Please report issues through the [NODE.LITE Nexus Mods page](https://www.nexusmods.com/fallout4/mods/108926).

When reporting a problem, please include:

- Your exact Fallout 4 version.
- Your NODE.LITE version.
- `NODE.LITE.log`, `f4se.log`, and `PrismaUI_F4.log`.
- The affected settlement and clear reproduction steps, when applicable.

## AI usage disclosure

AI tools are used during NODE.LITE's development for automation, debugging, image generation, and implementation support. Design decisions, feature direction, review, testing, and release responsibility remain under the author's supervision.

## Support

Support for continued development is welcome on Ko-fi.

<a href='https://ko-fi.com/Z7Z028MXCC' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi3.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Credits

- **PrismaUI F4** — [StarkMP; Fallout 4 port by NomadsReach / Fallen World](https://www.nexusmods.com/fallout4/mods/105454)
- **Fallout 4 Script Extender (F4SE)** — [Ian Patterson, Stephen Abel, and Brendan Borthwick](https://f4se.silverlock.org/)
- **Address Library for F4SE Plugins** — [meh321](https://www.nexusmods.com/fallout4/mods/47327)
- **Workshop Framework** — [kinggath](https://www.nexusmods.com/fallout4/mods/35004)

## Repository notice

This public repository contains NODE.LITE release information and approved downloadable packages. NODE.LITE's source code is maintained privately and is not distributed from this repository.

See [LICENSE](LICENSE) for the terms that apply to NODE.LITE's public release files.

---

<div align="center">
  <strong>NODE.LITE</strong><br>
  <sub>Your whole network of settlements, in one place.</sub><br><br>
  <a href="https://www.nexusmods.com/fallout4/mods/108926">Nexus Mods</a> ·
  <a href="https://github.com/NOBOBYoO/NODE-LITE/releases">Releases</a> ·
  <a href="https://www.nexusmods.com/fallout4/mods/107925">Original NODE on Nexus</a> ·
  <a href="https://github.com/NOBOBYoO/NODE">Original NODE on GitHub</a>
</div>
