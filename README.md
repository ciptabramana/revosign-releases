# RevoSign Player releases

Player apps for **RevoSign**, a self-hosted digital signage platform: multi-zone layouts, schedules, offline caching and a local LAN trigger API. Pair each screen with your RevoSign CMS using the code it shows on first start.

This repository holds no source code. Download a player from **Releases** (the latest one is always at `releases/latest`).

## Which file

| File | Screen |
|---|---|
| `revosign-player-android.apk` | Android 8.0+ (TV boxes, signage sticks, tablets) |
| `revosign-player-linux.deb` | Debian / Ubuntu x86_64 (`sudo apt install ./revosign-player-linux.deb`, installs mpv too) |
| `revosign-player-linux.AppImage` | Other Linux x86_64 (`chmod +x`, then run; needs mpv installed) |
| `revosign-player-linux-arm64.deb` / `.AppImage` | Raspberry Pi 4/5 (Pi OS Bookworm, 64-bit) |
| `revosign-player-windows.exe` | Windows 10/11 x64 installer (includes mpv) |

`SHA256SUMS-*.txt` in each release list the files' checksums.

## Install

1. Install the player for your screen and start it. It shows an 8-character pairing code.
2. In the RevoSign CMS, open **Displays > Pair display** and enter the code.
3. Confirm on the screen. The player downloads its content and plays it, also while offline.

## License

RevoSign is proprietary software. Copyright (c) 2026 Cipta Bramana. All rights reserved.
