# PCSX2-QT is a Sony Playstation 2 emulator. 

Website: https://pcsx2.net/

Compatibility List: https://github.com/PCSX2


***

# Table of Contents

1. [Getting Started with PCSX2](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#getting-started-with-pcsx2)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#configuration)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#file-formats)
      - [Updating and Launching PCSX2](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#updating-and-launching-pcsx2)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#hotkeys)

2. [PCSX2 Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#pcsx2-tips-and-tricks)
      - [Compression](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#compression)

***

## Getting Started with PCSX2
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

* Config Location: `/home/deck/.config/PCSX2`
  * Contains: `cheats`, `cheats_ni`, `cheats_ws`, `gamesettings`, `inis`, `inputprofiles`, and `logs`
* ROM location: `/Emulation/roms/ps2/`
* BIOS location: `/Emulation/bios/`  
  * **IMPORTANT:** Files go directly in this folder. Do not make or use a `PS2`, `PCSX2`, or any sort of folder here. PCSX2 will not be able to find your bios files if they are in a folder. 
* Required BIOS (Example Set): `SCPH-70004_BIOS_V12_EUR_200.BIN`, `SCPH-70004_BIOS_V12_EUR_200.EROM`, `SCPH-70004_BIOS_V12_EUR_200.ROM1`, `SCPH-70004_BIOS_V12_EUR_200.ROM2`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

**Important Info:** Prior to version 0.17.6 of EmuDeck, we used the Flatpak version of PCSX2. This was installed from the discover store. We have since moved away from this release for performance reasons, and usability reasons (menus not opening).

### Works with:
* Steam Rom Manager
* EmulationStation-DE

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

* .iso 
* .bin 
* .chd

***

## Updating and Launching PCSX2
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

Updating this Emulator:
* Run the Emudeck installation script
* Run the `Emudeck Tool Updater`.
* Manual file replacement of pcsx2-Qt.AppImage (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

Methods for launching this emulator in desktop mode:
* Launch `PCSX2-QT-EmuDeck` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager
* Launch the script from `Emulation/tools/launchers`, `pcsx2-Qt.sh`
* Launch the AppImage in `~/Applications/pcsx2-Qt.AppImage`

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

Combo hotkeys have been mapped for this emulator.

|  Hotkey                 | PCSX2-QT       |
|-------------------------|----------------|
| Menu                    | Select + R3    |
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |
| Load State              | Select + L1    |
| Save State              | Select + R1    |
| Full Screen             | Select + R3    |

***

# PCSX2 Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

***

## Compression
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

To save space, you can compress a PCSX2 ROM from ISO or BIN/CUE to CHD. To do so, use the `Emudeck Compression Tool` on your desktop.

***