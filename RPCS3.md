# RPCS3 is a Sony Playstation 3 Emulator.

Website: https://rpcs3.net/

Quickstart Guide: https://rpcs3.net/quickstart

Github: https://github.com/RPCS3/rpcs3

Compatibility List: https://rpcs3.net/compatibility

RPCS3 Wiki: https://wiki.rpcs3.net/index.php?title=Main_Page

***

# Table of Contents

1. [Getting Started with RPCS3](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#getting-started-with-rpcs3)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#configuration)
      - [Updating and Launching RPCS3](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#updating-and-launching-rpcs3)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#file-formats)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#hotkeys)

2. [RPCS3 Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#rpcs3-tips-and-tricks)
      - [How to Configure RPCS3 For EmulationStation-DE](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#how-to-configure-rpcs3-for-emulationstation-de)
      - [Special Game Configurations](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#special-game-configurations)

***

# Getting Started with RPCS3
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

In order to play a game on RPCS3, you need to install the firmware through the RPCS3 UI. In desktop mode, open RPCS3, either in the application menu or through its shortcut in `Emulation/tools/launchers/rpcs3.sh`. In RPCS3, click  `File`, click `Install Firmware`. Firmware is provided legally by Sony. 

Follow RPCS3's Quickstart Guide for a step by step process on setting up RPCS3: https://wiki.rpcs3.net/index.php?title=Main_Page. 

**RPCS3 Checklist**

* Learn how to open RPCS3 in Desktop Mode: https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#updating-and-launching-rpcs3
* Install firmware through the RPCS3 GUI
* Learn about the correct file formats for RPCS3: https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#file-formats
  * ISO is not supported (use PowerISO or PeaZip from the Discover Store to extract)
* Place PS3 Folder ROMs in `Emulation/roms/ps3` or install PS3 PKG files through the RPCS3 GUI
* (Optional) Learn how to configure RPCS3 for EmulationStation-DE: https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#how-to-configure-rpcs3-for-emulationstation-de 
* (Optional) Learn how to navigate to your SD Card through RPCS3: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-navigate-to-my-sd-card-through-an-emulators-menu


***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

* Config Location: `/home/deck/.var/app/net.rpcs3.RPCS3`
* Storage Location: `Emulation/storage/rpcs3`
  * Contains: `dev_hdd0` (contains `disc`, `game`, `home`, `photo`, and `savedata`)
* ROM location: `Emulation/roms/ps3`
* Firmware: Install the firmware following the [Quickstart Guide](https://rpcs3.net/quickstart)

**Note:** 
* Firmware is required to play RPCS3
* `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  
* Your game will not show in the RPCS3 UI until you add it manually through the `Add Game` option under `File` in the top left. 

### Works With
* Steam ROM Manager
* EmulationStation-DE (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#how-to-configure-rpcs3-for-emulationstation-de for instructions)

***

## Updating and Launching RPCS3
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

**Updating RPCS3**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Launching RPCS3 in Desktop Mode**

* Launch `RPCS3` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `Emulation/tools/launchers`, `rpcs3.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager`

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

* Folder Format: `/PS3_GAME/USRDIR/eboot.bin`
  * `.iso` files can be extracted into a folder (use PowerISO or PeaZip from the Discover Store to extract)
  * Place the folder in `Emulation/roms/ps3`
  * **Visual Reference:** <img src="https://user-images.githubusercontent.com/1683513/197632719-71784143-e637-4dc8-81f4-d61c59d4f28c.png" height="300">
* Install `.pkg` files directly through the RPCS3 UI
  * **Note:** You can drag and drop `.pkg` files to the RPCS3 UI
  * `.pkg` files are installed to: `Emulation/storage/rpcs3/dev_hdd0/game/`
* Install `.rap` files directly through the RPCS3 UI
  * **Note:** You can drag and drop `.rap` files to the RPCS3 UI
  * `.rap` files are installed to: `Emulation/storage/rpcs3/dev_hdd0/game/`

**Steam ROM Manager Parsers**

* Folder Format: Use the `Sony PlayStation 3 - RPCS3 (Extracted ISO/PSN)` parser
* PKG Format: Use the `Sony PlayStation 3 - RPCS3(Flatpak) (Installed PKG)` parser

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

N/A

# RPCS3 Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

***

## How to Configure RPCS3 For EmulationStation-DE
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

1. In `Desktop Mode`, open RPCS3
2. In the top left click, `File`, click `Add Game`, locate your game
3. Right click your game, click `Create Shortcut`, click `Create Desktop Shortcut`
4. On your desktop, you should see an icon for your game. Move this icon to `Emulation/roms/ps3`
5. Right click the shortcut, click `Open with KWrite`
6. Edit the Exec line using the following template (Asura's Wrath is being used as an example):

**Original Line:** `Exec="/app/bin/rpcs3" --no-gui`

**Updated Line:** `Exec="/usr/bin/flatpak" run net.rpcs3.RPCS3 --no-gui`

**Example (Using Asura's Wrath):** `Exec="/usr/bin/flatpak" run net.rpcs3.RPCS3 --no-gui "/run/media/[SDCARDNAME]/Emulation/roms/ps3/Asura's Wrath/PS3_GAME"`

7. Your game should now show up in EmulationStation-DE and work

Refer to https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#sony-playstation-3, for additional information. 

For a visual, watch the following GIF: 

<img src="https://github.com/rawdatafeel/Emudeck-GIFS/blob/bb022f3adf8e4772e2f1b9ffd2bf6389a057c77a/GIFs/How%20to%20Configure%20RPCS3%20For%20EmulationStation-DE.gif" height="400">

***

## Special Game Configurations
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/rpcs3#table-of-contents)

Some games will take additional setup, requiring mods or an extensive alteration of settings. The EmuDeck Community Creations page collects these configurations in one centralized location. 

You can submit or view special game configurations here: https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#rpcs3-playstation-3

***

