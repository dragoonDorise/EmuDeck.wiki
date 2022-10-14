# PCSX2-QT is a Sony Playstation 2 emulator. 

Website: https://pcsx2.net/

Compatibility List: https://github.com/PCSX2

PCSX2 Wiki: https://wiki.pcsx2.net/Main_Page

***

# Table of Contents

1. [Getting Started with PCSX2](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#getting-started-with-pcsx2)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#configuration)
      - [Updating and Launching PCSX2](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#updating-and-launching-pcsx2)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#file-formats)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#hotkeys)

2. [PCSX2 Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#pcsx2-tips-and-tricks)
      - [Power Tools](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#power-tools)
      - [Compression](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#compression)

***

## Getting Started with PCSX2
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

* Executable Location: `/home/deck/Applications/pcsx2-Qt.AppImage`
* Config Location: `/home/deck/.config/PCSX2`
  * Contains: `cheats`, `cheats_ni`, `cheats_ws`, `gamesettings`, `inis`, `inputprofiles`, and `logs`
* Storage Location: `/Emulation/storage/PCSX2`
  * Contains: `cache`, `covers`, `snaps`, and `textures`
* ROM location: `/Emulation/roms/ps2/`
* BIOS location: `/Emulation/bios/`  
  * **IMPORTANT:** Files go directly in this folder. Do not make or use a `PS2`, `PCSX2`, or any sort of folder here. PCSX2 will not be able to find your bios files if they are in a folder. 
* Required BIOS (Example Set): `SCPH-70004_BIOS_V12_EUR_200.BIN`, `SCPH-70004_BIOS_V12_EUR_200.EROM`, `SCPH-70004_BIOS_V12_EUR_200.ROM1`, `SCPH-70004_BIOS_V12_EUR_200.ROM2`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

**Important Info:** Prior to version 0.17.6 of EmuDeck, we used the Flatpak version of PCSX2. This was installed from the discover store. We have since moved away from this release for performance reasons, and usability reasons (menus not opening).

### Works With
* Steam Rom Manager
* EmulationStation-DE

***

## Updating and Launching PCSX2
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

**Updating PCSX2**

* Run `Update Emulators & Tools` in `EmuDeck`
* Run through the `EmuDeck` install
* Manual file replacement of `pcsx2-Qt.AppImage` 
  * Refer to /Emulation/tools/EmulationStation-DE-x64_SteamDeck.AppImage for instructions.
*  Run through the `EmuDeck` install with a fresh download from https://www.emudeck.com/ 

**Launching PCSX2 in Desktop Mode**

* Launch `PCSX2-QT-EmuDeck` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `/Emulation/tools/launchers`, `pcsx2-Qt.sh`
* Launch the AppImage in `/home/deck/Applications/pcsx2-Qt.AppImage`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam Rom Manager`

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

* .iso 
* .bin 
* .chd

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

## Power Tools
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

In some games on PCSX2, you may notice stuttering. `Power Tools`, a plugin for `Decky Loader`, can negate these stutters. In `Power Tools`, it's recommended to turn SMT off. 

In addition to `Power Tools`, you can use the Steam Deck's pre-included battery menu in the `QAM` ("..." button), enable `Advance View`, scroll down, enable `Manual GPU Clock Control`, and set it to `1200`. It's a good idea to use per game profiles if you intend on changing any of these settings.

**Step by Step Instructions on how to Install Power Tools:** https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-power-tools-and-deckyloader

**An Explanation of Power Tools:** 

> The Steam Deck has a 4 Core and 8 threads CPU. A thread refers to multi threading. Multi threading in turn refers to virtual cores, which can handle two tasks per core. 
> In game mode, the Steam Deck spoofs that it has a 8 core CPU, so a game can spawn more multi threaded jobs. If the game is optimized for more multi-threading jobs, it can be more energy efficient. 
> Turning SMT off in Power Tools is the equivalent of turning multi threading off, which allows the CPU to become a 4 core CPU with 4 threads. This reduction allows for jobs to hit less cores which means that the clock curve clocks them higher, due to a higher load. As a result, the four cores are less energy efficient because the cores are higher clocked. In some emulators, turning off SMT leads to better performance.

## Compression
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/pcsx2-qt#table-of-contents)

To save space, you can compress a PCSX2 ROM from ISO or BIN/CUE to CHD. To do so, use the `Emudeck Compression Tool` on your desktop.

***