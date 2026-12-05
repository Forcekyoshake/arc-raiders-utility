<div align="center">
<h1>ARC Raiders Utility</h1>
<p><strong>Local-first helper: arc raiders utility</strong></p>
<p>Log what you extract, tick off blueprints, and keep quest items and materials counted.</p>

<a href="https://forcekyoshake.github.io/arc-raiders-utility/#download"><img src="https://img.shields.io/badge/get-the%20build-3f6b63?style=flat-square" alt="Get the build"></a>
<a href="https://forcekyoshake.github.io/arc-raiders-utility/"><img src="https://img.shields.io/badge/landing-page-3f6b63?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-3f6b63?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-3f6b63?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://forcekyoshake.github.io/arc-raiders-utility/"><img src="assets/screenshots/panel-main.png" alt="ARC Raiders Utility — concept of the main panel window" width="920"></a>
<br>
<a href="https://forcekyoshake.github.io/arc-raiders-utility/"><img src="assets/screenshots/panel-export.png" alt="ARC Raiders Utility — concept of the export and history window" width="920"></a>
<p><em>Concept interface renders, drawn for this page — not live screenshots of the app.</em></p>
</div>

## At a glance

ARC Raiders Utility covers **arc raiders utility** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the whole thing assumes an offline, single-player session.

## What ships in the box

| Feature | What it does |
|---|---|
| **Raid loot log** | Write down what each extract produced — item, quantity and a short note — so a good run is not forgotten by the next evening. |
| **Blueprint checklist** | Blueprint checklist stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Quest item tracker** | Keep the quest items you are carrying separate from stash stock, with a held and needed column for each step you are working through. |
| **Crafting material counts** | Raise or lower counts for every material you are banking, and see how far you are from the next craft you planned. |
| **Stash overview** | Stash overview stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Session notes** | Session notes stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |

## First run

1. **Log the extract.** After each raid, open the loot log and add what came back: weapon parts, blueprints, valuables and quest items, with counts you can edit later.
2. **Tick the checklists.** Move blueprints to found, mark quest items as collected, and raise material counts for everything you are saving toward a craft.
3. **Read before queueing.** Check the stash overview and the last session note, then decide what to hunt next and which materials still need another raid.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## The reasoning

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Small surface.** One window, one build, no bundled extras.
- **Focused scope.** Six features, one purpose, no filler tabs.
- **Local data.** Entries never leave the machine.

## Setup assumptions

| Item | Detail |
|---|---|
| OS | 64-bit Windows 10 or 11 |
| Location | Any writable directory you choose |
| Dependencies | Self-contained build, nothing else to install |

## Boundaries

- Use the helper as a personal record of your own raids; it does not connect to ARC Raiders servers or accounts.
- Follow the game's terms of service and any rules set by the players you raid with.
- The helper cannot verify or guarantee anything about anti-helper systems; decide for yourself what runs alongside the game.
- Keep loot splits and trades fair — the stash overview is a record, not proof of ownership.
- Blueprint and quest details reflect what you enter by hand and may fall out of date after a patch.

Use it in offline and single-player modes only. The tool has no path to other players, no server access and no way to skip ownership checks.

## Getting the build

Everything ships from one address: [https://forcekyoshake.github.io/arc-raiders-utility/](https://forcekyoshake.github.io/arc-raiders-utility/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

Run as administrator on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## Common questions

<details>
<summary>Which ARC Raiders version does this work with?</summary>

The panel is not wired into the ARC Raiders binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will ARC Raiders online protection notice ARC Raiders Utility?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits ARC Raiders files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to ARC Raiders Utility itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Not affiliated

No affiliation or endorsement is implied. Game names belong to their respective holders and appear here only so the right build can be found. Keep a copy of your settings before changes.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
