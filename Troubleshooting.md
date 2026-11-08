# Troubleshooting

## The mod does not load

- Confirm Minecraft **1.20.1** and the correct Forge/Fabric JAR.
- Confirm the required loader, Java and Fabric API versions for your release.
- Remove duplicate/old CSC JARs.
- Check `latest.log` and the crash report for the first relevant error.

## I cannot hear the music

- Verify the console is playing a supported MP3/WAV.
- Check Minecraft and CSC audio volume, master, group faders and mute.
- Verify the speaker is linked to the intended console and group.
- Check speaker placement, orientation and listening distance.
- Test with one console and one nearby cabinet before expanding.

## I cannot add a speaker to an array

- Check frame family and cabinet compatibility.
- Do not mix Orvane LX12 and LX8 within one array.
- Use the **dedicated AUREX S218-F flying frame** for suspended S218-F subs.
- Make sure there is enough room and no blocking geometry.

## A tower or hoist will not move my structure

- Check whether the specific truss/cabinet type is supported by your installed version.
- Verify the correct connection point, orientation and unobstructed travel.
- Note that later rigging documentation in the source ZIP is not proof that the feature exists in the published 1.1.0 JAR.

## FPS drops or visual artifacts

- Test with fewer arrays and active consoles.
- Check whether another graphics or lighting mod changes the result.
- Save the game version, loader, graphics settings and reproduction steps for a bug report.

## Reporting a bug

Include Minecraft version, Forge/Fabric version, CSC JAR filename, logs, a short reproduction procedure and screenshots if relevant. Never publish private tokens or personal file paths from logs.
