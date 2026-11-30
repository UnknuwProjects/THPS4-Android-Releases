# THPS4 — Unofficial Android Port

**English** · [Bahasa Indonesia](README.id.md) · [Español](README.es.md) · [Português](README.pt.md)

> [!IMPORTANT]
> **This project has moved.** Development and new releases now live at
> [THPS4-Port-Android](https://github.com/UnknuwProjects/THPS4-Port-Android).
> This repository is archived: the releases below stay downloadable,
> including 1.1.0, but nothing new will be published here.

An unofficial Android port of **Tony Hawk's Pro Skater 4** (Xbox), statically
recompiled to run natively on ARM64 phones.

> **This repository is the public release channel only.** Development happens
> in a private repository; what lives here is this README and the stable
> releases — no source code, and **no game data**.

## The game is not included

This port contains no game assets. To play, you supply **your own original
game data or ISO file** and place it in the `THPS4` folder on your phone's
shared storage:

```
/storage/emulated/0/THPS4/
```

The launcher checks the folder for you and shows what it found.

## Is your copy official?

This page is the only place this port is released. Every official build
is signed with the same certificate, SHA-256 fingerprint:

```
12474f52e9b6a461bceb2af6882a0543d8dc6e49fc8fcb06ac25de83489885bb
```

From 1.0.4 the game checks this itself at startup and stops if a copy
was re-signed. Copies from other sites may carry extra code that was
added inside them — they are not ours, and whatever such a copy does
is not part of this project.

## Features

- The full game: Career, Free Skate, Create-A-Skater, Park Editor, 2-Player split-screen
- English / **full Indonesian translation**, switchable in the launcher and in-game
- Port Settings inside the game's own Options menu (graphics, language, credits)
- Graphics options: render scale, FPS cap, VSync, anti-aliasing, screen filters, ultrawide, bloom, fog
- Performance meter overlay: FPS, GPU name, GPU load & temperature, CPU, RAM, battery
- Mod support: mod packs (textures, decks, sounds, models, levels), custom skaters, texture packs
- Your own music: the game's custom-soundtrack system (WMA) plus a My Music player (MP3/OGG/FLAC/…)
- System Link multiplayer over LAN, gamepad / keyboard / mouse / touch controls
- A pre-game launcher: game-folder status, mod manager, music manager, update checks

## Requirements

- Android 10 or newer (API 29+), ARM64 device
- Your own copy of the game (see above)

## Install

1. Download the newest APK from [Releases](../../releases).
2. Install it (every build is signed with the same key, so updates install over the previous version).
3. Put your game data or ISO in the `THPS4` folder.
4. Open **THPS4** and press **Launch Game**.

The launcher also checks this repository for updates and can download the
next version for you.

## Playing online

**Same Wi-Fi** — System Link (up to 8 players) and 2P Online (2 players)
work on your local network with nothing to set up: one phone hosts, the
other joins with the host code from the panel's Multiplayer page.

**Different networks** — phones behind carrier NAT cannot reach each other
directly. Two ways around that:

- **VPN app (works today):** install Tailscale (free for personal use) on
  both phones and sign both into the same account. Each phone gets a
  `100.x.x.x` address — use the host's as the join target in the panel,
  exactly like a LAN address. System Link over the VPN holds up to
  8 players, same as on a LAN.
- **Online rooms (coming in 1.0.4):** the panel gains Multiplayer Port —
  public rooms on a community server. Create a room or join one from the
  list; no extra app, no codes to trade. A room seats 2 players (it is
  the game's local 2-player mode, played over the internet), and many
  rooms can run at the same time. The same list also carries link
  rooms: System Link sessions over the internet for up to 8 players,
  marked LINK in the list.

Whichever route you use, both phones must run the **same version with the
same mods** and pick the **same level** — 2P Online exchanges controller
inputs only and each phone runs its own copy of the game, so different
game data cannot stay in sync. Rooms in the list are marked when their
mod set differs from yours, and the panel can download the host's packs
for you — after one restart your set matches the room's.

## Using mods

The port has a mod loader, and the launcher's **Mods** page manages it: packs can be switched on or off, put in priority order, imported from a `.zip`, and deleted again there. Everything below can also be done by hand with a file manager.

### File mods

Create a folder named `Mods` in the same folder as the game (usually `THPS4/` on the phone's storage). Inside it, mirror the game's own layout — every file sits under a `data` folder, at the same path it has inside the game:

```
THPS4/
  Mods/
    data/
      textures/...        <- the game's real paths
```

A mod can also live in its own subfolder — that is a pack. A subfolder counts as a pack when it holds a `data` folder, a `Textures` folder, a `skater.ini`, or a `mod.ini` (see below). Packs load in name order, and where two mods replace the same file, the one higher in the launcher's list wins. Textures, decks, sounds, models and levels can all be replaced this way, in the game's own format. Limits: 96 MB per file, 384 MB in total, empty files are skipped, and `data/pre/qb.prx` is never taken from Mods — that file belongs to the port itself. Changes apply on the next start, and everything the loader takes (and skips) is listed in `thps4.log`.

### Pack descriptions (mod.ini)

A pack can describe itself with a `mod.ini` in its root:

```ini
Name = My Deck Pack
Version = 1.0
Author = Someone
Description = Six new decks for the skateshop.
Image = cover.png
Url = https://example.com/mypack
```

Every line is optional. `Image` names a picture in the pack, and a file called `cover`, `preview`, `logo` or `icon` (.png/.jpg/.webp) is also found on its own — the launcher shows it on the pack's card.

### Texture packs

Textures can also be swapped as plain PNGs. In the in-game panel (About page), turn on **Dump textures as PNG** and play: every texture the game shows is written to `THPS4/Textures/Dump/`, named by a hash of its picture — `3f9a….png`, for example. Edit the ones you want (any size works; they are scaled to the texture's real size, and mipmaps are regenerated), put them into `Mods/Textures/` under the same file names, and restart with mods on. Your version then appears wherever that texture is used — character clothing, decks, level art, menus. The hash covers the picture only, so the same picture used in several places is replaced everywhere at once. A pack's own `Textures` folder takes part in the same priority order as its files, above the loose `Mods/Textures/` folder.

Two exceptions: cube maps and 3D textures are not swapped this way, and on the rare GPU with native BC/DXT texture support a compressed texture keeps its original (the log says so) — on Mali and most phone GPUs everything is covered. Turning the dump off again once you have the textures you need is a good idea; dumping costs a little speed.

### Character packs

A pack folder with a `skater.ini` in it adds a new skater to the select screen — a clone of an existing pro (same model and tricks, so it always renders) with your own name, stance and stats:

```ini
display_name = Raka Pradana
clone = mullen
stance = regular
speed = 8
rail_balance = 7
```

Everything but the name is optional, and up to 8 packs can be installed. A pack can also carry its own `data/` files, like a retextured look for the clone.

### Custom music

Put songs in the `Music` folder inside `THPS4/`. Loose songs form one soundtrack; each subfolder is its own soundtrack, named after the folder. For the game's own soundtrack source the songs must be **WMA** files, and they appear in the game under **Sound Options → Soundtrack**. The launcher's **My Music** source plays the same folder directly instead — MP3, M4A/AAC, OGG, Opus, FLAC and WAV, with no conversion. Limits for the WMA source: 64 MB per song, 500 songs per album, 100 albums. (The game's own songs are packed inside `data/streams/wma/music_wma.wad`, so they are not single files the Mods folder could replace.)

## Versions

Releases here use stable semantic versioning — `MAJOR.MINOR.PATCH`
(first public release: **1.0.0**). Each release's notes list what changed.
Development builds (the `beta` track) are tested privately and are not
published here; a build is published once it is considered stable.

## Bug reports

Found a bug? Please report it on the
[Issues page](https://github.com/UnknuwProjects/THPS4-Android-Releases/issues)
with your phone model, your Android version, and what happened. If you can,
attach the file `thps4.log` from the `THPS4/logs` folder on your storage —
that log makes most bugs fixable.

## Credits & support

Port by **UNKNUW** — [github.com/UnknuwProjects](https://github.com/UnknuwProjects)

Support the project:
[Sociabuzz](https://sociabuzz.com/unknuw/tribe) ·
[Saweria](https://saweria.co/Unknuw)

*Unofficial fan project. Not affiliated with Activision or Neversoft.
Tony Hawk's Pro Skater 4 is a trademark of its respective owners.*
