# PPSSPP is a Playstation Portable emulator.

Website: https://www.ppsspp.org/

Github: https://github.com/hrydgard/ppsspp

Compatibility List: https://forums.ppsspp.org/showthread.php?tid=1473

Updating this Emulator:
* Use `Discover` (Shopping bag icon) to update PPSSPP

***

# Table of Contents

1. [Getting Started with PPSSPP](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#getting-started-with-ppsspp)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#configuration)
      - [Updating and Launching PPSSPP](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#updating-and-launching-ppsspp)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#file-formats)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#hotkeys)

2. [PPSSPP Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#ppsspp-tips-and-tricks)

***

# Getting Started with PPSSPP
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

**PPSSPP Checklist**

* Learn how to open PPSSPP in Desktop Mode: https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#updating-and-launching-primehack
* Place your PSP ROMs in `Emulation/roms/psp`
  * No BIOS are required for PPSSPP
* Learn the PPSSPP hotkeys: https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#hotkeys

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

* Config Location: `/home/deck/.var/app/org.ppsspp.PPSSPP`
* ROM location: `Emulation/roms/psp`
* PPSSPP does not require any additional BIOS or firmware
* Saves: 
   * Symlink: `Emulation/saves/ppsspp/saves`
   * Target: `/home/deck/.var/app/org.ppsspp.PPSSPP/config/ppsspp/PSP/SAVEDATA`
* Savestates:
   * Symlink: `Emulation/saves/ppsspp/states/`
   * Target: `/home/deck/.var/app/org.ppsspp.PPSSPP/config/ppsspp/PSP/PPSSPP_STATE`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam ROM Manager
* EmulationStation-DE

***

## Updating and Launching PPSSPP
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

**Updating PPSSPP**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Launching PPSSPP in Desktop Mode**

* Launch `PPSSPP` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `Emulation/tools/launchers`, `ppsspp.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager`

***


## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

* .elf 
* .cso 
* .iso 
* .pbp 
* .prx

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

PPSSPP comes with a Steam Input profile for Hotkeys. Activate the Steam Input profile by clicking the `Game Controller` icon in `Game Mode`, change the template to `Emudeck - PPSSPP Standalone`. The hotkeys below can only be used if you have the Steam Input profile active.

| Hotkey         | PPSSPP               |
|----------------|----------------------|
| Quick Menu     | Left Trackpad Radial Menu |
| Save State     | Left Trackpad Radial Menu |
| Load State     | Left Trackpad Radial Menu |
| Next Save Slot | Left Trackpad Radial Menu |
| Fast Forward   | Left Trackpad Radial Menu |

For a tutorial on how to select Steam Input Profiles, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/hotkeys#how-to-select-a-steam-input-profile.

**Steam Deck Button Layout:** https://github.com/dragoonDorise/EmuDeck/wiki/Hotkeys#steam-deck-button-layout

***

# PPSSPP Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ppsspp#table-of-contents)

***