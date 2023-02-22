# MelonDS is a Nintendo DS emulator.

Website: https://melonds.kuribo64.net/

MelonDS' FAQ: https://melonds.kuribo64.net/faq.php

Github: https://github.com/melonDS-emu/melonDS

Compatibility List: https://melonds.kuribo64.net/board/forum.php?id=3


***

# Table of Contents

1. [Getting Started with MelonDS](#getting-started-with-melonds)
      - [Configuration](#configuration)
      - [How to Update MelonDS](#how-to-update-melonds)
      - [How to Launch MelonDS in Desktop Mode](#how-to-launch-melonds-in-desktop-mode)
      - [File Formats](#file-formats)
      - [Hotkeys](#hotkeys)

2. [MelonDS Tips and Tricks](#melonds-tips-and-tricks)
      - [How to Use Cheats](#how-to-use-cheats)
      - [How to Set up DSIWare](#how-to-set-up-dsiware)

***

# Getting Started with MelonDS
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)


* Config Location: `/home/deck/.var/app/net.kuribo64.melonDS`
* Type of Emulator: Flatpak
* ROM Location: `Emulation/roms/nds`
* BIOS Location: `Emulation/bios`
   * Required BIOS (Nintendo DS): `bios7.bin`, `bios9.bin`, `firmware.bin`
   * Optional BIOS (Nintendo DSI): `dsi_bios9.bin`, `dsi_bios7.bin`, `dsi_firmware.bin`, `dsi_nand.bin`
* Saves: `Emulation/saves/melonds/saves`
* Savestates: `Emulation/saves/melonds/states`
* Cheats Location: `Emulation/storage/melonds/cheats`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam ROM Manager
* EmulationStation-DE


***

## How to Update MelonDS
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

**How to Update MelonDS**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

***

## How to Launch MelonDS in Desktop Mode
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

**How to Launch MelonDS in Desktop Mode**

* Launch `MelonDS` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `Emulation/tools/launchers`, `melonds.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager`


***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

* .nds

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

**Pending**


***

# MelonDS Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

***

## How to Use Cheats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

Coming Soon:tm:

***

## How to Set Up DSIWare
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/melonds#table-of-contents)

1. If you have a game that when extracted is just "00000000", change the extension to ".app" so it becomes "00000000.app". This makes the game recognizable in melonDS.
2. Download the latest 0.9.5 version of melonDS
3. Download or dump the DSi BIOS (USA)
4. Open melonDS. At the main screen, select Config -> Emu Settings
5. In General: Console type -> DSi (experimental)
6. In DSi-mode: Point the ARM9 BIOS, ARM7 BIOS, Firmware, and NAND to the files you acquired
7. At the main screen, select System -> Manage DSi titles
8. In DSi Title Manager: Import title
9. Select your 00000000.app as the Executable, then for Metadata select "Download from NUS"
10. At the main screen, select File -> Boot Firmware
11. Select your newly-installed DSiWare game and start playing

***