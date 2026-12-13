# RelicPulse HUD V2.0 — Warframe Companion Utility

[![Browse & Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/relicpulse-hud)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/relicpulse-hud](https://yjynkiaw.itch.io/relicpulse-hud)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![RelicPulse HUD Banner](./banner.png)

> **V2.0 Zero-Overwolf Warframe HUD: EE.log fissure sensing, Windows native OCR 15s relic valuation, mastery/collection gap tracker & 3 req/s rate limiter.**

![Version 2.0](https://img.shields.io/badge/Release-V2.0%20Hardcore-7c3aed?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=for-the-badge)
![Zero Memory Read](https://img.shields.io/badge/Architecture-Zero%20Memory%20%7C%20Zero%20Hooks-2ea44f?style=for-the-badge)

---

## Official V2.0 Download — Free / Name Your Own Price on itch.io)

Get the standalone portable Windows `.exe` (9.46 MB, no installer, no subscription, no Overwolf) directly from the official itch.io store page at the **Free / Name Your Own Price on itch.io

**👉 [https://yjynkiaw.itch.io/relicpulse-hud](https://yjynkiaw.itch.io/relicpulse-hud)**

*(Note: This GitHub repository is the official English documentation & showcase hub. Official V2.0 builds and devlogs are distributed exclusively on itch.io.)*

---

## What's New in V2.0

- **`EE.log` Fissure Mission Sensing**: Passively detects Void Fissure mission state and reward windows straight from Warframe's local `EE.log`.
- **Windows Native OCR 15s Relic Valuation**: One-hotkey screenshot capture using built-in Windows OCR ranks all 4 fissure drops by live Platinum & Ducat value well inside the 15-second timer.
- **Mastery & Collection Gap Tracker**: Highlights unowned / unmastered Prime parts so you never skip a piece you still need for Mastery Rank.
- **3 req/s Token-Bucket Rate Limiter**: Built-in polite `warframe.market` API throttling prevents 429 lockouts during rapid fissure farming.

---

## Core Features

- **4-Slot Void Relic Evaluator**: Compare all 4 fissure reward drops side-by-side by live Platinum liquidity and Ducat ratio.
- **Prime Price DB & Instant Whisper Builder**: Search Prime sets/parts and copy formatted `/w` buy whispers in one click.
- **Open World Cycle Timers**: Real-time countdowns for Cetus, Orb Vallis, Cambion Drift, and Duviri Spirals.
- **Zero-Overwolf Portable Build**: Standalone ~9.5 MB native Win32 `.exe` with 4K 0-idle-redraw rendering.

---

## Quick Hotkeys

| Hotkey | Action |
| :--- | :--- |
| `F5` | Trigger native OCR relic scan or refresh live `warframe.market` prices |
| `F8` | Toggle Always-on-Top HUD visibility |

---

## Architecture & Anti-Cheat Compliance

Uses only local `EE.log` tailing, passive single-frame Windows OCR, and public `warframe.market` / Worldstate HTTP APIs (rate-limited at 3 req/s). Zero memory reading, zero game-process hooks, zero Overwolf.

- **4K 0-Idle-Redraw Engine**: Built with a native Win32/Tkinter dirty-flag loop (`4k_idle_redraws=0`) so your GPU and CPU stay dedicated to frame rates.
- **Portable Single-File Build**: Runs directly from any folder with zero registry pollution and zero background updater services.
- **100% Privacy-First**: No account registration, no analytics beacons, no adware.

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Display**: Borderless Windowed mode recommended for Always-on-Top click-through HUD overlays (1080p / 1440p / 4K DPI-aware)
- **Footprint**: ~9.46 MB portable executable, < 35 MB RAM

---

## Support & Releases

All official V2.0 releases, changelogs, and devlogs are published exclusively on itch.io:

- **Store Page & V2.0 Download (Free / Name Your Own Price on itch.io)**: [https://yjynkiaw.itch.io/relicpulse-hud](https://yjynkiaw.itch.io/relicpulse-hud)
- **Bug Reports / Feature Requests**: Open an issue in this repository.
