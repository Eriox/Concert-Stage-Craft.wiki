# CSC Audio Console / CSC Relay 24/6

The console is the center of the documented CSC audio workflow.

## Opening and playback

1. Place the console with clear space around it.
2. **Right-click** to open its interface.
3. Import supported **MP3 or WAV** audio files.
4. Add tracks to the playlist and use playback controls.
5. Adjust the **master**, group faders, **mute**, and **three-band EQ**.
6. Connect cabinets through the [[Audio-Link-Tool]].

The source documentation describes VU meters and displays showing track, playback state, level, EQ and connected speaker groups.

## What “24/6” means

The documented CSC Relay has **24 physical faders mapped across six audio groups**, plus a separate master. These are **not 24 independent audio sources**. The same track is distributed to linked speaker systems.

## Monitor mixes (AUREX variant)

Use the console's **“Façade / FX — Retours >”** bank selector in the documented AUREX interface to access **Return 1, Return 2 and Return 3**, with level and mute controls. These are three circuits of the same audio source, not separate instrument inputs.

## Audio level and configuration

The Orvane/Relay preview documentation describes `config/concertstage-audio.properties` and an `output_gain` setting (documented range **1–8**, default **2.8** in that preview). Do not assume identical defaults in every release. Increase gain cautiously: the built-in limiter may constrain peaks.

## Troubleshooting

If music cannot be heard, check Minecraft sound settings, mod volume, master and group mutes, speaker links, range and whether the track is playing. See [[Troubleshooting]].
