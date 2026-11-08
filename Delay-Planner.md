# CSC Delay Planner — documented Forge preview feature

> **Availability:** This feature is documented in `docs/DELAY_PLANNER_FR.md` for a **1.1.1-preview.7 Forge build** included in the source tree. It is **not confirmed as part of the published 1.1.0 release**.

## Setup

1. Open **Concert Stage – Sound → Delay Planner** in the console, or use the CSC Delay Planner tool if your build includes it.
2. With the tool, click two ground positions to mark the audience area.
3. **Shift-click** to mark the stage reference point.
4. Click speakers to select/deselect main sources, then click the console.

## Interface

- **Stage Setup:** select the main speaker sources.
- **Audience Area:** review area, terrain height, proposal model and resolution.
- **Coverage:** click **Analyze** to compare the current system with proposed delay towers.
- **Delay Configuration:** adjust tower placement, height, module count, orientation and target group.
- **Apply:** send the chosen delay to all speakers in the selected group.
- **Save plan:** store the audience zone and up to three proposals in the console.

The preview's heatmap is a **relative in-game estimate**, not a real SPL measurement or acoustic simulation. Ghost structures are previews only: **they do not place blocks**.

## Delay and limitations

The documented calculation is `(main distance − delay distance) / 343 × 1000` milliseconds. A negative result cannot be applied as a positive delay. The preview allows **0–1500 ms**, requires the user to remain **within 12 blocks of the console** for apply/save, and supports an audience area up to **512 × 512 blocks**. Its documentation explicitly says Fabric was not adapted.
