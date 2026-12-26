# 🎵 LomsOS Music 🎵

The **music player app for [LomsOS](https://github.com/737max6/LomsOS)** — pick songs, play/stop, volume, auto-next, and it keeps playing when minimized or in the background.

> ⚠️ **Requires LomsOS v1.2 or newer**
> This is not a standalone player: it uses the app hooks added in LomsOS v1.2
> (`tick()` / `event()`), and will not play properly on older LomsOS versions.
>
> For a standalone background music player, see [cc-music-player](https://github.com/737max6/cc-music-player).

*[中文](README.md) · **English***

## How do I install it?

  1. Install **LomsOS v1.2+** on the computer ([download / install here](https://github.com/737max6/LomsOS))
  2. Put `music.lua` from this repo into the computer's `apps/` folder
     (`computercraft/computer/<id>/apps/music.lua` in the save)
  3. Press `F5` in LomsOS to rescan apps (or reboot); **音乐 (Music)** appears in the start menu and on the desktop

Or, from the CraftOS shell (press `Ctrl+T` in-game):

```
wget https://raw.githubusercontent.com/737max6/LomsOS-Music/main/music.lua /apps/music.lua
```

then type `/os/main.lua` to return to the desktop.

## What do I need?

  * **LomsOS v1.2 or newer** (required)
  * CC: Tweaked 1.100+ (tested on 1.121)
  * A speaker (attached directly, or a remote speaker reachable through a wired modem)
  * Music files: `.dfpwm` in `/music`
  * [CC UTF-8 Compat](https://github.com/Kondrashka177/CC-UTF8-Compat) for the Chinese UI

## How do I add songs?

  1. Put `.dfpwm` files into the computer's `/music` folder
     (LomsOS reads `/music` by default; falls back to `/home/user/music` if `/music` is missing)
  2. Optional: create `/music/names.txt` with `filename=display name` lines, e.g.
     ```
     song_01=I'm so crazy for youuu
     ```
     Keep file names ASCII — Chinese file names become `?` in CC
  3. mp3 / ogg / flac files must be converted to `.dfpwm` first with the **music converter**
     (see `tools/` in the [old player repo](https://github.com/737max6/cc-music-player))

Unconverted files are still listed but tagged `(转)` and cannot be played.

## How do I use it?

**Keyboard**

  * `↑↓` select, `PageUp` / `PageDown` page
  * `Enter` play selected song / press again to stop
  * `Space` stop
  * `←→` previous / next
  * `=` / `-` volume up / down
  * `r` rescan `/music`

**Touch / mouse**

  * Tap a song: play / stop (tapping the currently playing song stops it)
  * Bottom buttons: `[上首] [停止] [下首] [音量-] [音量+] [刷新]`
  * Right scrollbar: tap to jump

**Features**

  * Window title becomes `♪ song name` while playing; status line shows volume, speaker count, track number and progress
  * Auto-advances to the next song; playlist loops
  * Keeps playing while **minimized or in the background**; stops when the window is closed
  * Clear messages for no speaker / no songs / unsupported files
  * Reads `/music` by default; `open music /other/dir` in the terminal opens another folder

## License

**MIT** (see `LICENSE`)

## AI

Script written by DeepSeek.
