---
layout: default
title: "Cjam"
---
# Cjam
<a href="img/ss00.png"><img src="img/ss00.png" alt="Cjam Screenshot" width="700px"></a>

## Overview
**Cjam** is non-destructive MP3 editing software designed for Windows PCs. Files are imported by dragging and dropping them onto the interface, after which they can be processed and exported according to the specified settings. Operations can be defined using text input, allowing multiple independent actions to be executed sequentially. The software enables fast editing without the need for decoding and re-encoding the audio.

## Key Features
- Cut MP3 files
- Join MP3 files
- Add fade effects to MP3 files
- Add silent intervals to MP3 files
- Play MP3 files
- Operate using text commands
- Save settings

## Download

### [Download Cjam](https://github.com/cutandjoin/Cjam/releases/download/v2800/cjam_v2800.zip)

**Version**: 2.8.0.0  
**Release Date**: Dec 16, 2026  
**File Size**: 54.4 MB  
**SHA-256**: c33a35114a2722dff67745e493e0554d32fb650ff0e2f7f6deb13b9fd60cb79e

Includes the .NET 8 runtime. No additional software is required.

If the latest version cannot be downloaded, the previous version is available [here](https://github.com/cutandjoin/Cjam/releases/download/v2750/cjam_v2750.zip).

For more information, see the <a href="https://forum.cjmapp.net/index.php">forum</a>.

Resources for multiple languages are available <a href="https://forum.cjmapp.net/viewforum.php?f=10">here</a>.

## Alternative Downloads

### Framework-dependent (.NET 8)

Requires Microsoft .NET 8 Runtime.

[Download](https://github.com/cutandjoin/Cjam/releases/download/v2800/cjam_v2800_net8.zip)

**File Size**: 2.12 MB  
**SHA-256**: 3018fd786f4dbc1c976e4938d4060530bfa4640f83fd4cf9e17e50444a247ab2

### Framework-dependent (.NET 6)

Requires Microsoft .NET 6 Runtime.

[Download](https://github.com/cutandjoin/Cjam/releases/download/v2800/cjam_v2800_net6.zip)

**File Size**: 2.12 MB  
**SHA-256**: 63d24210c87becaced9a60778d4fb4e6e9a94591f733f3edb5808897724993fc

## Supported Devices

- Microsoft Windows 10 or later

## Supported File Formats

- MP3 (*.mp3)
- CUE (*.cue)
- M3U (*.m3u)
- CJAMC (*.cjc) - Cjam's custom format
- CJAMJ (*.cjj) - Cjam's custom format
- <a href="https://cjmapp.net/manual/manual.html#txt-cjm">CJAM</a> (*.cjm) - Cjam's custom format
- <a href="https://cjmapp.net/manual/manual.html#txt-cjt">CJAMT</a> (*.cjt) - Cjam's custom format
- TXT (*.txt)

## Installation and Execution

1. Extract the ZIP file.
2. Place the "Cjam" folder on a drive with read/write access.
3. Run "Cjam.exe".

## Changelog

### Version 1.0.0.0 - Dec 21, 2019

### Version 2.0.0.0 - Jun 28, 2025

### Version 2.8.0.0 - Dec 16, 2026
- Added new command parameters (qfv, qfg)
- Added new command aliases (mapfader, mapfadea)
- Added a new value to the command parameter (ct)
- Added support for new ID3 tag fields (e.g., ReplayGain Track Gain)
- Changed the definitions of command aliases (selectand, selector, filetovmp3, vmp3tofile, compb, decompb)
- Changed playback to pause when the audio output device changes
- Improved the efficiency and stability of file output
- Improved the security of Lua execution in .cjt/.txt files
- Improved error handling and overall stability
- Fixed a bug where MP3s exported with parallel reframing could be corrupted
- Fixed a bug where fades were not applied correctly during playback under certain conditions
- Fixed a bug where some command parameters (e.g., qio, qfl) were not reset after reading text on the main screen
- Added lang.txt entries (prn_c394, pli_c475–pli_c478, scr_d007)
- Updated lang.txt entries (prn_c223, gst_c024)
- Fixed several other minor bugs


For detailed update information, see the <a href="https://forum.cjmapp.net/viewforum.php?f=3">full changelog</a>.
