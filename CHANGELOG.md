# Changelog

## [0.10.0] - 2026-12-22

### ✨ Additions

- Added **Satellite** maps for the Commonwealth, Far Harbor and Nuka-World. NODE.LITE builds each map once in the background and shows the **Classic** map with a progress bar until it’s ready.
- Added notifications for lost settlements, very low happiness, settler deaths and settlers moving in from another settlement.
- Added a **Terminal screen** effect inspired by Fallout 4's terminals, with curved glass, a soft glow, darker edges and a slow refresh line. It can be turned off under **Settings → Interface**, where each effect also has its own switch.

### 🔄 Changes

- Rebuilt NODE.LITE’s entire interface in **RmlUi**, improving overall performance and responsiveness.
- Improved the seasonal animations.
- Settlement updates now start as soon as a save loads, instead of waiting for the first key press.
- Redesigned **Alerts** as **Notifications**. The new panel tags every entry with its settlement, and opening it marks everything as read.
- Redesigned the settlement tag guide on the map. Its tags now match the ones in the settlement info box.
- Supply lines managed by Logistics Station 2 now show just an **ILS2** tag.
- The buttons in the map's settlement info box are now all the same size.

### 🗑️ Removals

- NODE.LITE no longer uses **PrismaUI F4**. It can be uninstalled if no other mod needs it. NODE.LITE no longer appears in the PrismaUI dock.

### 🛠️ Fixes

- Fixed missing notifications for some attacks, including those added by the DLCs.
- Fixed settlers being reported as unassigned while changing jobs.

### 🌿 Quality of Life

- Long names in the **Population** list are no longer cut off.
- **Interface scale** can now be typed as a percentage, and a **Default** button resets it.

## [0.9.1] - 2026-12-13

### ✨ Additions

- Added tags to the map info box: **NODE.LITE Capital**, **Most Populated**, **Needs Food**, **Needs Water**, **Needs Power**, **Needs Defense**, **Needs Beds** and **Unhappy**. **Learn more about settlement tags** on the Network Map explains each one.
- Added **Location** beside the settlement name in **Settlement Overview**. It shows the region the settlement is in, such as the Commonwealth or Far Harbor, with the **NODE.LITE Capital** tag for the Capital Settlement.
- Added **Recent Events** to **Settlement Overview**, with the last three alerts for that settlement. **All alerts** opens the full list.
- Added the game time and the local time, each with its date, to the top-left corner.
- Added **Festive animations** to Settings. It turns NODE.LITE's holiday decorations and effects on or off, separately from **Reduce animations**.

### 🔄 Changes

- Added better detection and compatibility for settlements added by mods:
  - Settlements from mods installed on an existing save are now found, the same way Workshop Framework finds them.
  - Settlements whose author set no build limit are now listed.
  - Interior settlements and settlements in a mod's own worldspace now appear on the Network Map and in the Supply Lines Manager.

### 🛠️ Fixes

- Fixed renamed Minutemen settlers getting a new name every time a settlement updated. A settler named once now keeps that name.

## [0.9.0] - 2026-12-09

### ✨ Additions

- Added **Update speed** to **Settings → Scans & Performance**. **Fastest** (the default) checks every settlement every 5 seconds with NODE.LITE open and every 30 seconds while playing. **Fast**, **Balanced** and **Light** check less often.
- Added **Capital Settlement**, the settlement the network grows from. It's the player's chosen hub, or Logistics Station 2's master station. Any settlement can be chosen in **Plan network**, or with **Set as Capital Settlement** in a settlement's info box.
- Added **Plan network** options, each with a **?** that explains it: **Re-plan every line**, **Move spare provisioners where needed**, and **Link Far Harbor To The Network** and **Link Nuka-World To The Network**.
- Added **Current** and **Preview** buttons that show the network as it is now, or as it will be after the plan.
- Added **Keep here**, which keeps a provisioner where they live when the plan would move them, like **Keep job**.
- Added **Pin** to each provisioner's line in a settlement's info box. **Plan network**, **Clear lines** and **Check lines** leave pinned lines as they are.
- Added a confirmation before changes are applied, listing everything that will change. If something changes in the game while a preview is open, **Apply** becomes **Re-plan**.

### 🔄 Changes

- **Auto-Build Supply Lines** is now the **Supply Lines Manager**, opened from the Network Map header. It has three tools:
  - **Plan network** builds a new network, or improves the current one.
  - **Clear lines** removes supply lines so a network can be planned from scratch. Logistics Station 2 lines, Nuka-World workshop lines and pinned lines stay.
  - **Check lines** fixes lines that run but aren't linked, duplicate lines, lines that close a loop, and leftover lines the Pip-Boy still shows. It shows how many it found.
- **Plan network** now lays out the network first, linking each settlement to its nearest neighbour outward from the Capital Settlement, and then finds someone to run each line. The network no longer stretches into long lines across the map.
- A plan now takes at most two new provisioners from any one settlement. A line nobody can run is listed as **nobody free**, with the reason.
- With Logistics Station 2 installed, NODE.LITE now watches its lines. When they change, it sends home provisioners whose lines duplicate another line or close a loop. Pinned lines stay.
- Settlements now update as soon as something changes in them: building, settlers, power and supply lines. Loading a save is much faster.
- Fallout 4 1.10.163 now runs NODE.LITE exactly like newer versions of the game. Every feature works the same on all supported versions.
- Far Harbor and Nuka-World travel points now show on the Commonwealth map only once the region has been visited.
- The zoom buttons moved to the bottom-right corner of the map.
- The **Caravan Network** card's supply line warning is now a tint on the card with a tooltip, so it no longer pushes the card's content out of view on smaller screens.

### 🗑️ Removals

- Removed the **Totals refresh** and **Full settlement check** timing options. **Update speed** replaces them.

### 🛠️ Fixes

- Fixed large settlements not being fully read. There is no longer a cap on how many objects one settlement can have.
- Fixed the game freezing on some load orders that contain a broken object left behind by a removed mod. NODE.LITE now skips it.
- A background task that failed could run again every frame and freeze the game. It now pauses and is reported in the log.
- Fixed Auto-Build being able to put every settler of one settlement on supply lines.
- Fixed the Pip-Boy showing old supply lines NODE.LITE no longer listed. **Check lines** and **Clear lines** now remove them.
- Fixed the buttons at the bottom of a settlement's box on the Network Map cutting their names short.

## [0.8.0] - 2026-11-24

### ✨ Additions

- Added **Keep off supply lines** to the settler profile. Auto-Build never sends that settler on a supply line.
- Added **Set as hub** and **Connect** to a settlement's info box on the Network Map.
- Added **Network style**, **Use robots**, **Use named settlers**, **Use settlers with jobs** and **Auto-maintain** under **Settings > Network Map**.
- Added **Link Far Harbor** and **Link Nuka-World** to Auto-Build Supply Lines. Turn a region off to keep it as its own network.
- Added **Beds**, **Happiness**, **Food** and **Water** columns to the **Transfer** list.

### 🔄 Changes

- Reworked **Auto-Build Supply Lines**. The network grows from a hub like Logistics Station 2's, with one line from each settlement, and follows Logistics Station 2's settings when it is installed.
- **Rebuild all lines** is now **Optimize network**. Lines only move when the network gets clearly shorter.
- Auto-Build now repairs duplicate and unlinked lines before it builds. The preview lists them under **Line repairs**.
- Supply lines left behind when a provisioner dies or leaves are now removed automatically, instead of staying on the Network Map until dismissed.
- On Fallout 4 1.10.163, settler lists now include people who belong to a settlement but were missing from the list, while that settlement is loaded. Population stays closer to newer versions of the game.
- On Fallout 4 1.10.163, a settlement update that is still running is not started again.
- Settlement updates now follow the same steps on Fallout 4 1.10.163 and on newer versions, so a change to updates applies to both.
- The Network table now fills in each settlement as soon as that settlement has been checked. Settlements that are no longer owned are still removed when the check finishes.
- Confirming a transfer now closes the list straight away. The progress and the result show under the action buttons.

### 🌿 Quality of Life

- The Auto-Build preview now shows on the map which routes will be added and which will be removed.
- The Transfer list now has a title naming the settler and a search box.
- Settlement overview cards now center their numbers, with the card name kept at the top left.
- The Caravan Network card now says when supply lines could not be confirmed and the last known routes are still shown.

### 🛠️ Fixes

- Fixed notices about broken supply lines or unassigned provisioners firing when the lines were still on the map.
- Fixed the hold-N fallback sometimes opening NODE.LITE on a tap instead of after 3 seconds.
- Fixed the settlement list staying empty on some load orders after taking over the first settlement.
- Fixed supply lines on the Network Map that could not be removed because the settler had no supply line.
- Fixed the Network Map showing an old list of supply lines on some saves.
- Fixed supply lines on the Network Map vanishing and coming back.
- Fixed the Settlers Re-Naming System giving settlers new names when NODE.LITE was opened. Once a settler is renamed, they keep that name.

## [0.7.0] - 2026-11-14

### ✨ Additions

- Added a fallback: holding N for 3 seconds opens the dashboard, even if the open key is taken by another mod.
- Added a notice when the open key appears to be taken by another mod.
- Added sorting to all Network table columns, with ascending and descending order.

### 🔄 Changes

- Replaced immediate settler transfer with a settlement list and a confirm step. After a transfer, the settler's profile closes and the destination list updates.
- The selected settlement now refreshes about every 20 seconds while the dashboard is open.
- The **Auto-Build Supply Lines** preview now shows each leaving settler's current job, with a **Keep job** option. **Keep job** leaves that settler in their current job instead of reassigning them as a provisioner.
- Shortened the conversation interruption notice from 10 seconds to 5 seconds.
- Renamed the Population table's Home column to Beds.

### 🌿 Quality of Life

- Reworked the Network table with icon headings, settlement status dots and colour-coded surplus or deficit values.
- Refreshed the sidebar with shorter labels and navigation icons.
- Added Workshop and Pip-Boy icons to Network summary cards.
- Improved table readability with alternating row shading.
- Highlighted missing beds in the Population table.

### 🛠️ Fixes

- Removed a stray dot on the **Network Map** tabs.
- Fixed scrolled rows showing through table headers.
- Fixed long **Auto-Build Supply Lines** lists pushing the Confirm and Back buttons out of view.
- Fixed **Auto-Build Supply Lines** listing settlers who were not leaving a job.
- Fixed corrupted characters in interface labels.
- Settlers with Allow Move turned off can no longer be transferred between settlements. Move to Player still works.

## [0.6.0] - 2026-11-04

### ✨ Additions

- Added **Report a bug** to the Console page and to Settings. It builds a report with NODE.LITE, game and F4SE versions, loaded F4SE plugins, key mods, the current save's settlement and supply line status, the last scans, settings, recent Console lines (debug lines optional) and the end of NODE.LITE.log. **Copy** puts the full report on the clipboard and **Save to file** writes a .txt file to Documents/My Games/Fallout4/NODE.LITE/reports.
- Added the **Network Map** page, showing every owned settlement on the world map (Commonwealth, Far Harbor and Nuka-World) with its population, status and supply lines. Selecting a settlement opens an info box with its key stats.
- Added travel points with Pip-Boy icons to the Network Map. Far Harbor and Nuka-World appear on the Commonwealth map once those locations are unlocked, and the Commonwealth appears on theirs, each linked to the closest settlement. Selecting one opens that map.
- Added the **Supply Line Manager** to the Network Map to assign, change and remove supply lines, with broken lines shown until dismissed. Leftover lines (shown on the Pip-Boy with no provisioner) are cleaned up automatically. Managing lines requires rank 1 of the **Local Leader** perk, as in the base game.
- Added **Auto-Build Supply Lines**, a panel that previews planned lines on the map and then builds them.
  - By default it connects settlements that have no line.
  - **Rebuild all lines** removes every line except Logistics Station 2 lines and builds a new network. Provisioners from the removed lines become free settlers again.
  - Provisioners are picked from settlers without a job first, then from settlers with base-game jobs. Companions, children, settlement leaders and current provisioners are left alone.
  - A summary lists each part on its own line: the new lines, where the provisioners come from (settlers without a job and settlers leaving a job), and how many settlements can't be connected. Collapsible **Can't be connected** and **Settlers leaving jobs** lists give the reason for each settlement and name each settler leaving a job.
- Added **IDEK's Logistics Station 2** compatibility, with or without Sim Settlements 2. Its lines are read shortly after a save loads, shown read-only on the map and left untouched. **Ask ILS2 to rebuild** has it rebuild its own lines while the map follows along. Supply line buttons stay locked until the check for Logistics Station 2 lines is done.
- Added notifications to the Status Indicator, with an **Alerts** drawer holding the last 100 events grouped by day, and an on-screen ticker while the dashboard is closed. They cover new settlements, new settlers, supply lines, scans and settlements under attack. Each type can be switched off under **Settings › Notifications**, and alerts follow the selected color theme.
- Added **Export Data** to Settings. **Export now** and an optional **Auto-export on save** write settlements, settlers and supply lines to one JSON file and three CSV files, in a new folder per character and time under Documents/My Games/Fallout4/NODE.LITE/export.
- Added start and finish lines for each settlement scan to the Console, with its duration and settlement count. Debug mode also lists each settlement as it is read.

### 🔄 Changes

- Redesigned the **Console** page. A status column shows NODE.LITE, game, F4SE and mod versions, scan health and this session's errors and warnings, with **Report a bug** and **Rescan settlements**. The log can be filtered by level and source, searched and paused, selecting a line shows its details, and repeated messages are folded into one line with a count.
- Reorganized the **Settings** page into collapsible grouped cards with jump buttons and shorter descriptions. Notification options are hidden while notifications are off.
- Renamed the settler naming options to the **Settlers Re-Naming System** card, with **Rename generic settlers** and **Rename faction and group members**.
- Changed the open key to also close the dashboard when it is pressed while the dashboard is open. With a hold time set, the key closes it after being held for that time and released.
- Changed the dashboard to hide the compass, crosshair and other on-screen elements behind it while it is open.
- Changed the log to record less routine detail.

### 🛠️ Fixes

- Fixed other mods' hotkeys (such as Place Everywhere) staying disabled on Fallout 4 1.10.163 after the dashboard was opened and closed.
- Fixed the cursor getting stuck in the middle of the screen when a conversation started while the dashboard was open. A centred notice now explains that the dashboard can't be used during a conversation, hands control to the conversation and closes the dashboard after a 10-second countdown or with its **Close** button. The dashboard can't be opened during a conversation.

## [0.5.0] - 2026-10-12

### ✨ Additions

- Added a **Nobody's Leaders 3 compatibility** setting under the Settlers Renaming System. It only appears when Nobody's Leaders 3 is installed, and is on by default. Settlers that Nobody's Leaders 3 names after their settlement, such as Caroline Tenpines, keep those names, and any of them NODE.LITE renamed before get their Nobody's Leaders 3 name back.

### 🔄 Changes

- Redesigned the settler profile. It now opens as a centered window instead of the side panel, so everything about a settler is visible at once.
  - SPECIAL, info, assignments, flags and actions now sit side by side instead of in one long column.
  - The header shows the settler's name. An info column lists their type, settlement, role and bed, and flags a settler with no bed.
  - Unassign bed, Unassign job, Move to Player and Transfer moved to an actions column on the right.
- Redesigned the **Scans Update Bar** as the **Status Indicator**, a compact pill at the top of the menu.
  - Selecting the pill opens details on settlement updates and caravan routes.
  - Shows when scans are paused, when settlements are still being found, when settlements can't be updated, and when the dashboard is showing the save's last known data.
  - A **Recent activity** list records finished full checks, settlements updated after a change, and the result of each settler change.
  - A settler change shows as waiting until every queued change has finished, not just the first one.
  - On Fallout 4 1.10.163, settlement updates show as a full check with progress.
  - It only redraws when something changes, so the menu does less work while it is open.
  - Renamed its Settings toggle to **Status Indicator**.
- Changed caravan routes to be counted natively during each settlement read instead of in a separate script pass, so route counts update together with the settlement numbers.
- Changed the **Full settlement check** default to **120 seconds**. Settings still on the old **30-second** default move to 120 once, and custom values are kept.
- Changed settlement updates so a changed settlement refreshes right away on its own, without restarting a settlement numbers refresh already in progress.
- Changed where dashboard data is stored: each save's F4SE co-save, instead of one file per character, written only when the game saves. After loading a save, the dashboard opens right away with that save's own last known settlements and settlers, then refreshes them in the background. Old files in **Data\F4SE\Plugins\NODE.LITE\cache** are removed on launch.
- Changed the Settlers Renaming System to keep its record of renamed settlers in each save instead of one file per character, so turning renaming off restores the right names for that save. Settlers who have died or left the game are dropped from the record, and an older save reads its character's old list once.

### 🛠️ Fixes

- Fixed loading an older save briefly showing settlements and settlers from a later point of the same character.
- Fixed the Population list showing **Settler** for settlers that other mods name through quests. Their given names now show.
- Fixed a settler change being dropped without notice when settler options were opened, or another change was made, before it started. Changes now wait in a short queue and report a failure if they can't run.
- Fixed the Settlers Renaming System skipping unnamed settlers called **Worker**, such as the ghouls at The Slog. They are now renamed with **Worker** kept in brackets, like faction settlers.
- Fixed synth settlers' type reading **Human (Female (Synth))**. It now reads **Human (Female, Synth)**.
- Fixed **Export network data** always writing hasMapMarker as false. It now reports whether a settlement has a map marker, and the marker coordinates are read from that marker.
- Fixed settlements taken or lost on Fallout 4 1.10.163 never being added to or removed from the dashboard after the first list was read.
- Fixed **Pause Scans** on Fallout 4 1.10.163 never showing as paused, and settlement update problems never being shown.
- Fixed a shorter **Settlement totals** interval on Fallout 4 1.10.163 only taking effect after the update already waiting.

## [0.4.1] - 2026-09-27 (Hotfix)

### 🛠️ Fixes

- NODE.LITE.esp is now flagged as a light plugin (ESL). (Thanks to [@KuroshuKiji](https://www.nexusmods.com/profile/KuroshuKiji))

## [0.4.0] - 2026-09-26

### 🛠️ Fallout 4 1.10.163 Support Changes

> **Fallout 4 1.10.163** (Old-Gen) is now fully supported.
> Before this update, NODE.LITE froze that version of the game on the main menu when loading a save. The following notes cover what changed to support this game version.
>
> Old-Gen settlement updates follow their own path, separate from Next-Gen and Anniversary Edition, so they do not stall the game.

- Settlements update one at a time instead of freezing the game after a save loads. The update bar shows the pass, waits **15 seconds**, then reads them again.
- Settings → Scans System → **Advanced** shows only **Settlement totals** and **Pause Scans** on this game version. The other timing options do not apply to it.

> The following changes apply to every game version:

### 🔄 Changes

- **Settlements updated at once** now defaults to **1**, the smoothest setting. Existing settings are kept.
- A full settlement read now takes about **3 seconds** while the dashboard is open, and about **10 seconds** while it is closed.
- If caravan routes stop updating, NODE.LITE tries them again **30 seconds** later. They no longer stay off for the rest of the session.

### 🛠️ Fixes

- **Fallout 4 1.10.163** no longer freezes on the main menu when loading a save.

## [0.3.0] - 2026-09-21

### 🔄 Changes

- NODE.LITE now requires **PrismaUI F4 2.1.1**. Update Prisma before updating NODE.LITE; older Prisma UI builds are no longer supported.
- On a new game, the Network page now shows that no workshops are owned yet, and that settlement updates only start after a workshop is claimed.
- **Settlements Update Bar** is now **Scans Update Bar**.
- Settings → Systems now includes **Scans System**, with **Scans Update Bar** nested under it to show or hide the bar at the top of the menu.
- **Scans System** now includes an **Advanced** toggle for extra scan settings.
- Sub-settings now sit indented under their parent, including renaming, scans, and console.

### 🛠️ Fixes

- **Fixed:** Starting a new game no longer stutters every couple of seconds. NODE.LITE was still checking for settlements every 2 seconds even though no workshops were owned yet.

## [0.2.0] - 2026-09-14

### ✨ Additions

- Introducing the **Settlers Renaming System**: generic settlers named Settler now get a gender-specific first name, and a surname. People in the same settlement may share a surname, so a few of them can feel like family. Unique named people are left alone.
- Added a **Settlers Renaming System** setting, to toggle the system. Turning off the system restores all settlers names to Settler again.
- Minutemen, Nuka-World gangs, and similar workshop groups can also receive names, with the group kept in parentheses. That option can be turned off on its own.
- Settings now include **Interface scale**, so you can make the whole dashboard smaller or larger to fit your screen resolution.
- Settler profiles now include **Unassign bed** and **Unassign job**, so you can free a bed or workplace without moving that person out of the settlement.
- NODE.LITE now appears in the **Prisma Dock** on the ESC menu, with the NODE.LITE badge, a short description, and a link to the Nexus page.

### 🔄 Changes

- The Console page is now off by default. Turn on **Enable Console** in Debug settings to show it in the sidebar. **Console debug mode** is nested under that setting, for extra diagnostic lines in the in-game console and NODE.LITE.log.
- The **Settlement Updates** setting is now **Settlements Update Bar**, so it is clearer that it controls the bar at the top of the menu.

### 🌿 QoL Improvements

- Population table now sorts NPCs alphabetically.

## [0.1.0] - 2026-09-11

- Initial release.
