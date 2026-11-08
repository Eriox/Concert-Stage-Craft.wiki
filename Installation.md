# Installation

## Requirements

- **Minecraft Java Edition 1.20.1**.
- The **Forge or Fabric build that matches your loader**. Do not mix the two JAR types.
- **Java 17** when running/building the corresponding 1.20.1 environment.
- For Fabric, use the compatible **Fabric API** and loader required by the specific release.

## Steps

1. Back up existing worlds before updating.
2. Download the correct **compiled `.jar`** for your loader and Minecraft version from the project's release page.
3. Close Minecraft. Remove any older Concert Stage Craft JAR from `mods/` to avoid duplicate mod IDs.
4. Copy the new JAR into the instance's `mods/` folder.
5. Start the game with the matching loader and confirm CSC equipment appears in Creative inventory.

**Do not put the source ZIP into `mods/`.** The supplied source archive contains development files, not a drop-in mod installation.

Official mod page: https://www.curseforge.com/minecraft/mc-mods/concert-stage-craft

## Compatibility note

The supplied archive contains historical and preview documentation alongside 1.1.0 material. Forge and Fabric feature parity, particularly for preview tools, must be checked against the exact JAR you install.
