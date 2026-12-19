# Compass for Path of Building 2

**[Download Compass for Windows](https://github.com/Deluzii/Compass-PoB2/releases/latest/download/Compass-PoB2-Windows.zip)** · [All releases](https://github.com/Deluzii/Compass-PoB2/releases)

Compass adds **Optimizer** and **Atlas** tabs to [Path of Building Community for PoE 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2). It is an unofficial mod for the Windows desktop app. Tested with PoB 2 version 0.26.0.

## Install once

1. Save your work and close PoB 2.
2. Download **Compass-PoB2-Windows.zip** above. Right-click it and choose **Extract All**.
3. Open the extracted folder and run **Install.cmd**. For a portable setup, drag the folder containing the PoB 2 executable onto **Install.cmd**.
4. Reopen PoB 2 and open a build. Look for **Optimizer** and **Atlas** beside **Compare**.

If your existing copy has no **Auto-update Compass** option, install the current ZIP once to enable signed updates. Keep the extracted installer for removal or recovery.

## What you can do

- Compare gear, passive paths and gems with the open build. Inspect Combo, charge generation and skill costs in **Rotation**.
- Generate custom rare gear and jewels. Preview individual items or test several replacements together before applying changes.
- Plan Atlas passives around your farming goals. Optional local game log import can recover allocations from the available history. Check the totals in game.

The included README explains the controls, assumptions and limitations. Gear targets are estimates. Check availability and crafting costs before spending currency.

## Updates and privacy

**Optimizer → Options** shows your installed Compass version and two independent settings, enabled by default.

| Setting | What it does |
| --- | --- |
| **Auto-update Compass** | Checks this repository when PoB starts. Verifies signed Compass releases locally, installs them when you close PoB and loads them next time you open it. Use **Check now** to check manually. |
| **Auto-restore after updates** | Reapplies Compass after compatible PoB updates. PoB continues to check for its own updates. |

Compass sends no character, account, settings or game log data in the release requests. GitHub receives normal download requests. No GitHub account, Python installation or separate background service is needed. The JSON release assets are for the updater.

## Remove or recover

Save your build, close PoB and run **Uninstall.cmd** from the extracted folder to remove Compass. Use **Install.cmd** to reinstall after an external PoB reinstall. If the editor layout is incompatible, use a matching release. The installer preserves locally edited mod files.

Only install software from a source you trust. The package includes readable Lua modules, Windows setup scripts and the upstream license notice.
