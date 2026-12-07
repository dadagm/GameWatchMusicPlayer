# G&W Music Player — v1.0.4

Standalone Retro-Go SD homebrew music player for the Game & Watch.
Author: **dadagm**

![screenshot](./player-menu-green-320x240.png)

- Version: `v1.0.4` (single source of truth: `CORE_VERSION` in the Makefile)
- 320×240 interface, light-green and light-red skins
- MP3 (minimp3) and PCM WAV from any folder under `/music`
- **Album cover** on the play screen: 96×96, read from the track's own folder
  or from the MP3's embedded APIC frame
- **Lyrics (.lrc)**: current line + next line on a translucent band, 7 vertical
  positions, one-way marquee for long lines
- **Bilingual UI** (English / Simplified Chinese) and **two skins**
- **Bilingual text engine**: 8×8 bitmap ASCII plus a 14×14 CJK subset covering
  GB2312 in full and Big5 level 1 (8836 glyphs), so both simplified and
  traditional lyrics render
- Remembers the last file and its play position in `/music/.last`, per track
- **Never starts playing by itself** — A starts playback
- Progress bar with elapsed / remaining time, title / artist / album, live
  spectrum bars, header clock and battery gauge
- Empty `/music` shows a "no music found" modal; B returns to the launcher

## SD layout

```text
SD:/music/song.mp3
SD:/music/song.lrc            (optional, same base name)
SD:/music/.last               (written automatically)
SD:/roms/homebrew/MusicPlayer.bin
```




## Lyrics

Put a `.lrc` beside the track with the same base name (`song.mp3` → `song.lrc`):

```text
[00:12.50]The line that is being sung
[00:16.00]The line that comes next
```
## Controls

| Button | Action |
|---|---|
| Left / Right | Tap (<550 ms, on release): previous / next track; hold (>=550 ms): seek −/+5 s, repeating every 450 ms |
| A | Play / pause |
| Up / Down | Volume + / − |
| TIME | Cycle R1 → SHUF → ALL |
| GAME | Open / close the app menu |
| B | Ask to exit: A = yes (saves the position, returns to the launcher), B = cancel |
| PAUSE/SET | Retro-Go system menu |

App menu (GAME): language, skin, lyrics on/off, lyric style 1–7, close.
