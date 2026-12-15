<h1 align="center">Native Instruments Traktor Le 3 - DJ Mixing Software for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7c3aed?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Native Instruments Traktor Le 3 - DJ mixing software, two-deck playback, beat sync, mixer effects</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Traktor Le 3 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://we1site40.github.io/native-instruments-traktor-le-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added native FLAC and AIFF playback to the browser track collection, rescan on folder drop.
* Fixed beat sync drift that occurred after loading a new track while a loop was active on the opposite deck.
* Improved waveform rendering performance on high-DPI displays by caching the overview lane between loads.
* Removed the legacy 32-bit audio driver fallback; WASAPI and ASIO drivers are now the only selectable options.
* Added a keyboard shortcut for doubling and halving loop length in the Loop panel (Ctrl+Shift+Up/Down).
​
## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.4.2 | 2026-02-11 | FLAC and AIFF support, sync drift fix, loop shortcuts |
| 3.4.1 | 2026-01-09 | Hotcue color persistence, mixer gain staging tweaks, crash fix on device hotplug |
| 3.4.0 | 2025-11-21 | New Loop panel layout, ASIO buffer presets, browser tag editing |
| 3.3.5 | 2025-09-30 | Fixed effect tail cutoff, reduced CPU use in overview waveform |
| 3.3.4 | 2025-08-12 | MIDI clock sync fixes, collection import speed improvement |

## Core features
​
* Two-deck playback with independent tempo and pitch controls.
* Beat sync that aligns the active deck to the master tempo grid.
* Loop section with beat-quantized in and out points and length halving or doubling.
* Mixer section with three-band EQ, channel gain, and crossfader curve selection.
* Built-in effects including delay, reverb, and filter per deck, with wet/dry control.
* Music browser with tag, BPM, and key columns, plus search across loaded folders.
* MIDI controller mapping editor for assigning knobs and buttons to application actions.
* Recording of the master output to WAV for session capture.

## Migration from previous versions

Version 3 moves the collection and settings from the old Documents location to `%APPDATA%\Native Instruments\Traktor LE 3`, and it drops the 32-bit audio driver option. Collections, hotcues, and MIDI mappings from 2.x import on first launch, but effect presets saved under the 2.x format are not carried over and must be rebuilt in the effects panel.

Before upgrading, copy your entire `Traktor LE 2` documents folder to a backup location. Install 3.4.2, launch once, and accept the collection import prompt. Then open Preferences > Audio Setup to reselect your ASIO driver and buffer size, since driver assignments are not migrated. If you keep both versions installed, do not let them share the same collection folder.

## FAQ

### Does Traktor LE 3 read collections exported from Traktor Pro 3?

Yes. The collection format is shared, so an exported Traktor Pro 3 collection file loads through the browser's import dialog with cues, loops, and BPM values intact. Tracks that rely on Pro-only features open and play, but the unavailable controls stay hidden.

### Can I map a controller that is not in the built-in device list?

Yes. Use the MIDI mapping editor in Preferences to assign any incoming note or CC to an action such as play, sync, or a loop move. Save the mapping as a file so it can be reloaded after a reinstall.

### Why does the master output record silently after a driver change?

Switching audio drivers resets the routing in the mixer panel. Reopen the Output Routing tab, confirm the master channel is assigned to the correct device output, and arm recording again.

### Are key analysis results limited to a specific tempo range?

Key and BPM detection runs on decoded audio and works across the full tempo range, but tracks under roughly 30 seconds are skipped. Re-run analysis from the track context menu if a short clip shows no BPM value.

## Notes

Traktor and Native Instruments are trademarks of Native Instruments GmbH. This page describes the Windows release of Traktor LE 3 and is not affiliated with or endorsed by Native Instruments. Feature availability can differ between the LE edition and other Traktor products.

<!-- m:e7914eb621 -->
