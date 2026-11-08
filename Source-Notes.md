# Source notes and documentation scope

This wiki was drafted from the user-provided `CSC_1_1_0-source.zip` and its accompanying documentation. The archive contains a mix of **1.1.0-derived code**, **1.1.1 preview notes**, and **historical documentation labeled 1.4.x–1.6.x**. The latter do not establish which features are shipped in the released 1.1.0 JAR.

## Main source documents consulted

- `concert-stage/README.md` — project summary, build and historical notes.
- `concert-stage/tools/audio_v2/README_FR.md` — Orvane cabinets, frames, CSC Relay, Array Tool and audio behavior.
- `concert-stage/tools/aurex/README_FR.md` — AUREX cabinets, mounting and monitor routing.
- `concert-stage/docs/DELAY_PLANNER_FR.md` — **Forge preview** Delay Planner instructions and limits.
- `concert-stage/README_RIGGING.md` — historical rigging descriptions and limitations.
- `concert-stage/common/src/main/java/...` — source modules used to confirm equipment categories exist.

## Editorial conventions

- **Documented** means supported by the provided source documentation, not independently verified against the publicly released JAR.
- **Preview** means the source explicitly ties a feature to a development build.

Before publishing, verify screenshots, GUI labels, actual Forge/Fabric feature availability and compatibility against the release JAR used by players. Replace any generic instructions with version-specific screenshots when available.
