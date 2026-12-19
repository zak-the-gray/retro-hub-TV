# RETRO HUB - TV Launcher
### Classic Games & App Launcher

**Turn any Android-based TV, stick or even cheap TV-box into a retro console and a clean home screen, all in one tiny app.**

Retro Hub is a launcher made for the couch. Your classic games, your streaming apps, a web browser and a file manager, all on one screen and all driven by a gamepad or a TV remote. It's light (about 6 MB) and smooth even on old sticks and those square Android boxes. It runs on Android 5.0 and up, on TVs and on phones.

![Retro Hub home screen](screenshots/home.png)

## What's inside

- 🎮 **Eight built-in emulators. Nothing else to install.**
  NES, Super Nintendo, Game Boy / Color / Advance, Sega Mega Drive / Master System / Game Gear, PlayStation, and Atari 2600 & 5200.
- 📲 **Send games from your phone.**
  On the TV, open Settings > Data > Send from phone, scan the QR code and pick your files. They go into the right console over your home Wi-Fi, with no size limit (PlayStation discs too).
- 📺 **Your device's apps on the home screen.**
  Streaming apps such as YouTube, Netflix and Prime Video appear automatically when installed. You can hide any of them, or put apps above games.
- 🌐 **Built-in web browser.**
  A mouse pointer you move with the D-pad or stick, zoom in and out, bookmarks, history, downloads and full-screen video.
- ⌨️ **On-screen keyboard for gamepads.**
  Type web addresses and search without a touchscreen.
- 📁 **Built-in file manager.**
  Copy, move and delete files and open media. Bring games in from a USB stick or SD card.
- 🕹️ **Gamepads done right.**
  - Players 1 and 2 per pad.
  - A/B swap for Nintendo-style pads.
  - Analog sticks on or off.
  - Button mapping per console.
  - A game menu combo you choose (Select + Start by default).
- 💾 **Five save slots per game**, each with a picture and the date, plus "Undo last load".
- 🖼️ **Box art** downloaded automatically, or picked from Google Images or your own files.
- 📼 **Retro TV frame.**
  A 3D CRT TV around the picture, and a handheld for Game Boy games. You can switch it off.
- 🎞️ **Smooth European games.**
  Retro Hub switches the TV to 50 Hz while a European (PAL) game plays, so fast games scroll evenly. You can switch it off in Display.
- 📱 **Phones too.**
  Touch controls that hide when a gamepad is connected, and split screen for clip-on controllers.

<p>
<img src="screenshots/emulators.png" width="49%"> <img src="screenshots/controllers.png" width="49%">
<img src="screenshots/device-apps.png" width="49%"> <img src="screenshots/files.png" width="49%">
</p>

## Install

1. Download the latest version: **[RetroHub-1.9.14.apk](https://github.com/zak-the-gray/retro-hub/raw/main/download/RetroHub-1.9.14.apk)**.
2. Install it.
   - **On a TV or stick:** use the *Downloader* app, a USB stick plus a file manager, or `adb install RetroHub-1.9.14.apk`.
   - **On a phone:** open the APK and allow installing from that source.
3. **Optional, on a TV:** make it the home screen. Press Home and choose Retro Hub, or run:
   ```
   adb shell cmd package set-home-activity com.retroarcade.zak/.Home
   ```

## Your games

Retro Hub doesn't include any games or BIOS files. Use your own legal copies.

Put games in `Games/<console>` on the device:

```
Games/
  nes/  snes/  gameboy/  sega/  ps1/  atari/
  bios/     (optional, e.g. your PlayStation BIOS)
```

Atari 5200 games go in `atari/` too, as `.a52` files. A 5200 game saved as `.bin` needs renaming to `.a52`, because `.bin` files play as Atari 2600.

You can also use **Settings > Data > SEND FROM PHONE** or **IMPORT GAMES**, or point Retro Hub at a folder you already have. Zip files work. For PlayStation, `.chd`, `.cue/.bin`, `.pbp` and `.iso` are supported, and `.chd` is the smallest.

## Controls in a game

- **Select + Start** (or your chosen combo, or Back on the remote) opens the game menu.
- The game menu has save and load state, emulator settings, controllers, reset and exit.

## Credits & licences

Retro Hub is free and non-commercial. A fun project by **Zak The Gray**.

The emulators are unmodified open-source libretro cores, used under their own licences. The full texts are in [`LICENSES/`](LICENSES), and the exact source of each core is in [`source/`](source):

| Console | Core | Source (commit used) | Licence |
|---|---|---|---|
| NES | FCEUmm | [libretro/libretro-fceumm](https://github.com/libretro/libretro-fceumm) `fb919fb` | GPL-2.0 |
| Super Nintendo | Snes9x 2005 | [libretro/snes9x2005](https://github.com/libretro/snes9x2005) `a79dfe9` | Snes9x licence (non-commercial) |
| Game Boy / Color | Gambatte | [libretro/gambatte-libretro](https://github.com/libretro/gambatte-libretro) `b14881d` | GPL-2.0 |
| Game Boy Advance | gpSP | [libretro/gpsp](https://github.com/libretro/gpsp) `5819380` | GPL-2.0 |
| Sega | PicoDrive | [libretro/picodrive](https://github.com/libretro/picodrive) `1890c29` | MAME-style (non-commercial) |
| PlayStation | PCSX ReARMed | [libretro/pcsx_rearmed](https://github.com/libretro/pcsx_rearmed) `69dbeba` | GPL-2.0 |
| Atari 2600 | Stella 2014 | [libretro/stella2014-libretro](https://github.com/libretro/stella2014-libretro) `7d1361e` | GPL-2.0 |
| Atari 5200 | a5200 | [libretro/a5200](https://github.com/libretro/a5200) `40c6f2f` | GPL-2.0 |

- **Box art:** [libretro-thumbnails](https://github.com/libretro-thumbnails).
- **Fonts:** Nunito and Press Start 2P (SIL Open Font License).
- **QR codes:** [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT). "QR Code" is a registered trademark of DENSO WAVE.
- **Trademarks:** all console names and trademarks belong to their owners. Retro Hub isn't affiliated with any of them.
