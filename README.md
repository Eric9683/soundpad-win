<h1 align="center">Soundpad - Virtual Soundboard and Audio Router for Windows 10/11</h1>

<p align="center"><i>A Windows application that maps hotkeys to audio clips and mixes them into microphone or playback streams. It exposes per-application routing and output capture so clips can be heard in voice chat or streaming software.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7c3aed?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Soundpad on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://eric9683.github.io/soundpad-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Soundpad is a Windows desktop program that plays audio files on demand through configurable hotkeys. The Windows build installs a virtual audio device alongside a system tray controller, and it can inject clip audio into the microphone path, the playback path, or both, depending on how the device is selected in Windows Sound settings. Clips are loaded from local storage and triggered from a keyboard, mouse, or MIDI controller.

The build integrates with the Windows audio stack through WASAPI and a signed virtual audio driver, and it registers per-app routing rules that Windows exposes in the Volume Mixer. The product pre-configures the virtual device, driver signing, and hotkey capture service. The user chooses the audio file formats they load, which physical or virtual devices each stream targets, and whether clips are mixed into the mic, the playback output, or a separate recording bus.

## Capabilities

* Installs a signed virtual audio device that appears under Playback and Recording in Windows Sound settings.
* Captures global hotkeys through a background service so clips fire while another window has focus.
* Mixes clip audio into the selected microphone device or into a playback device, selectable per clip.
* Routes individual applications to separate output devices via the Windows per-app audio routing interface.
* Records the mixed microphone and playback stream to a WAV file for later review.
* Sits in the notification area with a tray menu for loading lists, muting input, and toggling the virtual device.
* Supports MIDI input devices for clip triggering in addition to keyboard and mouse bindings.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 1.8 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| Audio | Any WASAPI-compatible output device | Dedicated audio interface with ASIO support |
| Storage | 200 MB for application and driver | 1 GB or more for clip libraries |
| Virtual device | Driver signing enabled (default) | Driver signing enabled with Secure Boot compatible driver |

## Mode Comparison

Soundpad offers four output modes that determine where clip audio is sent and how it interacts with the microphone stream.

| Mode | Output target | Mic mixing | Recorded output | Latency (typical) | Best for |
|---|---|---|---|---|---|
| Playback only | Default playback device | No | Playback only | 15 to 30 ms | Local listening and clip preview |
| Microphone only | Virtual mic device | Yes, clips replace mic | Mic plus clips | 20 to 40 ms | Voice chat where only clips should be heard |
| Mixed mic and playback | Both devices | Yes, clips layered over live mic | Mic plus clips plus system audio | 25 to 50 ms | Streaming with live commentary and clips |
| Recording bus | Dedicated capture device | Configurable | Full mix to WAV | 30 to 60 ms | Offline capture and post-production review |

Pick Playback only when testing clips without an audience. Choose Microphone only or Mixed mic and playback for live voice chat and streaming, and use the Recording bus when a clean mixed capture is needed for later editing.

## Configuration Reference

Configuration, logs, and clip data live under the standard Windows user profile directories.

| Path | Purpose |
|---|---|
| `%APPDATA%\Soundpad\config.ini` | Hotkey bindings, selected devices, and per-clip routing rules |
| `%APPDATA%\Soundpad\lists\` | Saved sound lists and category files |
| `%LOCALAPPDATA%\Soundpad\cache\` | Decoded audio cache and waveform previews |
| `%LOCALAPPDATA%\Soundpad\logs\` | Driver and playback session logs |
| `%PROGRAMDATA%\Soundpad\driver\` | Virtual audio driver installation files and device descriptors |

## Everyday Usage

* Open the tray icon and select the virtual microphone under the device menu before joining a voice channel.
* Right-click a sound list entry and assign a hotkey from the capture dialog to bind the clip.
* Toggle the microphone passthrough switch in the main window to layer live speech over clip playback.
* Open the recording panel and press Start to capture the mixed output to a WAV file in the documents folder.

## FAQ

### Does Soundpad work if the game or chat app runs as administrator?
Global hotkeys and audio injection require Soundpad to run at the same or higher integrity level as the target application. Launching Soundpad as administrator covers elevated games and chat clients.

### Can I send clip audio to one application without it appearing in another?
Yes. Use the per-app routing in Windows Volume Mixer to point each application at a different output device, then set Soundpad's clip output to the device that only the target application monitors.

### What audio formats can I load into a sound list?
Soundpad decodes WAV, MP3, FLAC, OGG, and AIFF files. Files are cached on first load, and the decoded cache is reused on subsequent triggers.

### Does the virtual audio device interfere with my existing audio interface?
The virtual device appears as a separate endpoint and does not replace the physical interface. Select the virtual device only in applications that should receive clips, and leave other applications on the physical interface.

## Notes

Soundpad is a commercial product of Leppsoft. Windows, WASAPI, and ASIO are referenced for compatibility description only. Driver signing and device behavior depend on the installed Windows build and the audio hardware in use.