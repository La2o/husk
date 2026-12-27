<p align="center">
  <img src="src/app/Husk/Assets.xcassets/AppIcon.appiconset/Icon-Default.png" width="120" height="120" alt="Husk">
</p>

<h1 align="center">Husk</h1>

<p align="center">Android apps and games on your iPhone.</p>

<p align="center">
  <a href="https://itslevii.dev/docs/install">Install</a>
  ·
  <a href="https://itslevii.dev/husk">Compatibility</a>
  ·
  <a href="https://itslevii.dev">Website</a>
  ·
  <a href="https://github.com/Leviidev/Husk/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/Leviidev/Husk/releases"><img src="https://img.shields.io/github/downloads/Leviidev/Husk/total?style=flat-square&color=5B49EB&labelColor=111111" alt="Downloads"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Leviidev/Husk?style=flat-square&color=5B49EB&labelColor=111111" alt="GPL-2.0-or-later"></a>
</p>

## This version: Idling to Rule the Gods, with online saves

This is **[Husk by Leviidev](https://github.com/Leviidev/Husk)** with the fixes that make **Idling to Rule the Gods** play on
iPhone, with its online save:

- **Play Games sign-in** with your own Google account, so Load Online and Save Online use the same save as your other devices.
- **Unity 6 fixes:** no crashes at start or after switching apps, and the time you were away is counted when you come back.
- **Play without JIT** for Unity 6 games, so they start offline.

The fixes are offered to the original Husk in [pull request #245](https://github.com/Leviidev/Husk/pull/245). Until it is
merged, only this version has them.

### What you need

- An iPhone on iOS 15.5 or later
- A way to sideload apps (install them from outside the App Store): [AltStore](https://altstore.io) is free; SideStore and
  Feather work too
- To continue your game: the Google account you use for ITRTG's online save

### Install and play

1. Add this source in AltStore, SideStore or Feather, and install Husk from it:
   ```
   https://github.com/La2o/husk/releases/download/feed/source.json
   ```
2. Set up **Play without JIT** (recommended: no Wi-Fi needed) with its [guide](https://itslevii.dev/docs/play-without-jit),
   or turn on [JIT](https://itslevii.dev/docs/jit).
3. In Husk's **Store** tab, sign in with the Google account you play ITRTG with.
4. Download **Idling to Rule the Gods** from Husk's Store, not from an APK file (an APK from elsewhere may be re-signed, and
   then Play Games cannot sign in).
5. Start it and use **Load Online** right away, before the game saves online by itself (every 30 minutes) over your save.

### Older versions

Every build stays available. To go back to one, pick it from Husk's version list in AltStore, SideStore or Feather, or
download its `Husk.ipa` from [Releases](https://github.com/La2o/husk/releases). 3.4.18 is the last build on Husk 3.4, and a
smaller download than the ones on Husk 3.5. Back up your saves first (the game's page › **Back Up Saves**).

### Updating the game

When Idling to Rule the Gods gets a new version, open its page in Husk's Library and, under **Version**, press **Check for
Update**, then **Update**. Husk downloads the new version from Google Play and puts it in the game's place; everything the
game has saved stays. (Downloading the game again from the Store adds a second copy with nothing saved in it. If you do that
anyway, Husk asks whether it is an update of the game you have.) Close Husk and open it again first if the game has been
started since Husk was opened.

Husk itself updates through AltStore, SideStore or Feather, from the source above. That keeps your games and their saves.

### Problems

[Open an issue](https://github.com/La2o/husk/issues/new/choose) and attach the game's log: its page in Husk › Technical
Details › Share Log. How it all works: [docs/07-itrtg-online-saves.md](docs/07-itrtg-online-saves.md).

---

Add an APK, tap it, and it opens full-screen.

- **Translation layer** — the game’s own 64-bit Android code runs on the iPhone. Husk stands in for Android around it (C library, Java, GL, Vulkan, audio, input). No Android boot; a game starts in seconds.
- **Emulation** — a full LineageOS guest under QEMU, for apps the translation layer cannot run yet.
- **PS4** — fake packages and game folders on iOS 17.4+.

## Install

**This version:** use the source in [Install and play](#install-and-play) above. The source and releases below are the
original Husk's, without the fixes above.

Sideload with SideStore, AltStore, or TrollStore. iOS 15.5 or later.

**Guide:** [itslevii.dev/docs/install](https://itslevii.dev/docs/install)

Add this source in SideStore or AltStore (Sources › +). It also lists AetherPS4, Utsuro, Podium and Fathom:

```
https://itslevii.dev/repo.json
```

Or download `Husk.ipa` from [Releases](https://github.com/Leviidev/Husk/releases).

Games need [JIT](https://itslevii.dev/docs/jit), or they can run from [Play without JIT](https://itslevii.dev/docs/play-without-jit) after you import the certificate that installed Husk.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="Screenshots/gta-san-andreas.jpeg" alt="GTA: San Andreas"><br><sub>GTA: San Andreas</sub></td>
    <td align="center"><img src="Screenshots/minecraft-dungeons.jpeg" alt="Minecraft Dungeons"><br><sub>Minecraft Dungeons</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="Screenshots/library.png" alt="Library"><br><sub>Library</sub></td>
    <td align="center" width="33%"><img src="Screenshots/game-settings.png" alt="Game Settings"><br><sub>Game Settings</sub></td>
    <td align="center" width="33%"><img src="Screenshots/settings.png" alt="Settings"><br><sub>Settings</sub></td>
  </tr>
</table>

## Building

On a Mac with Xcode, plus `meson`, `ninja`, `pkg-config`, `python3`, `xcodegen`, `qemu-img`, and a Rust toolchain with `aarch64-apple-ios`:

```sh
./scripts/ci_build.sh
```

That produces `build/Husk.ipa`. Later app-only rebuilds: `./scripts/package_ipa.sh` → `~/Desktop/Husk.ipa`.

The PS4 layer is the one piece `ci_build.sh` does not build: `libhuskps4.dylib` is husk-fex's FEXCore plus Bachata-S4's core (branch `husk`), two trees this repository does not vendor. `./scripts/build_ps4_ios.sh` builds it into `build/ios-arm64/lib` from `BACHATA_DIR` and `HUSK_FEX_DIR`, and `package_ipa.sh` refuses to package a bundle without it, so build it first if you want a complete IPA.

## Licence

GPL-2.0-or-later. Husk links QEMU (GPLv2), so the shipped binary is a combined GPLv2 work. It cannot go on the App Store. See [docs/01-licensing.md](docs/01-licensing.md).
