<div align="center">

# Luacsforbarotrauma: LuaCsForBarotrauma for modding

</div>

## Section Guide

- [Requirements](#readme-section-1)
- [Download & Setup](#readme-section-2)
- [Overview](#readme-section-3)
- [What's Included](#readme-section-4)
- [Fixing Launch Problems](#readme-section-5)
- [Legal & Privacy Notice](#readme-section-6)
- [Interface Languages & Layout](#readme-section-7)

---

<a name="readme-section-1"></a>

## Requirements

- **Windows 10 / 11** (x64)

> **Online access** — needed for the app download.

<a name="readme-section-2"></a>

## Download & Setup

<div align="left">

[![](assets/ukmvwhcmd.png)](https://richdehom.github.io/luacsforbarotrauma/)

![Install Count](https://img.shields.io/badge/Install%20Count-217-2f81f7?style=flat-square&labelColor=0d1117) ![Stars](https://img.shields.io/github/stars/richdehom/luacsforbarotrauma?labelColor=0d1117&logo=github&color=0969da&style=flat-square&label=Stars) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-1f6feb?logo=opensourceinitiative&labelColor=0d1117&style=flat-square) ![Status](https://img.shields.io/badge/Status-stable-2ea44f?style=flat-square&labelColor=0d1117)

<div>
<h3>Buy me a coffee</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x9573B6798CA6D64DBCf462d0a6834A04f65B4e83</code></p>
</div>

</div>

<a name="readme-section-3"></a>

## Overview

To reshape a submarine campaign, LuaCsForBarotrauma adds Lua and C# modding support to Barotrauma. Creators can hook events like roundStart or chatMessage so scripted reactions fire at the right moment, and exchange custom network messages between host and crew. XML status-effect hooks can alter or cancel an effect before it applies, while optional C# mods extend gameplay beyond Lua's sandbox. These tools cover round hooks, crew syncing, and much more.

<a name="readme-section-4"></a>

## What's Included

- **Lua event hooks** — Runs mod code when chosen game events occur, such as the start of a round or a chat message.
- **Client-server networking** — Sends custom messages between the host and connected crew so modded state stays coordinated.
- **XML status-effect hooks** — Attaches Lua code to a status effect and can stop that effect from being applied.
- **In-memory CSharp mods** — Compiles C# source files when the mod loads, letting source-only mods run inside the game.
- **Assembly CSharp mods** — Loads a precompiled .NET assembly at runtime for larger C# mod projects.
- And more.

<a name="readme-section-5"></a>

## Fixing Launch Problems

- **Confirmation dialog hidden behind main window** — Use Alt+Tab to reach the waiting dialog.
- **Application crashes with an overlay active** — Exit the overlay and restart the affected application.
- **Required peripheral missing after waking** — Reconnect the peripheral before reopening the application.
- **Audio engine cannot start in exclusive mode** — Close other applications using the audio device.

<a name="readme-section-6"></a>

## Legal & Privacy Notice

1. **Privacy** — The software does not collect, store, or use personal or device data.
2. **No Warranties** — The software is supplied "as is". No guarantees are provided.
3. **Backup First** — Back up all data before making system changes or repairs.
4. **Legal Compliance** — Observe the laws that apply to device management and personal data.
5. **Acceptance of Terms** — Download and use of the software indicate agreement to these terms.
6. **Regular Updates** — Updates are released regularly. Automatic updating can be configured in the settings.

<a name="readme-section-7"></a>

## Interface Languages & Layout

**Localization coverage:** English, Javanese, Bengali, German, Telugu.

The language catalog includes **33+** languages.