# Multiplayer and performance

## Multiplayer audio

The 1.1.0 source documentation describes sending track information and audio playback state to players in multiplayer. A console's linked speaker systems share the same underlying audio track rather than each decoding a separate copy.

## Practical performance tips

- Start with a small number of arrays and test your stage before scaling up.
- Keep the audience area and sound systems within loaded chunks when diagnosing playback issues.
- Avoid excessive overlapping complex stage geometry.
- Reduce other graphics-heavy effects when diagnosing FPS drops.
- Compare results with and without CSC equipment to isolate the cause.

The Orvane preview describes a `max_streams` configuration setting for concurrent audible consoles (default **4**, up to **6** in that preview); this is not a cap on the number of arrays linked to one console.

## Known limits

The source documentation distinguishes automated processing tests from real-world listening and multiplayer latency tests. Performance and audio behavior can depend on the exact release, hardware, number of active consoles and modpack.
