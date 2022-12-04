# ScummVM is an application that allows you to play classic point-and-click adventure games and RPGs.

Website: https://www.scummvm.org/

Github: https://github.com/scummvm/scummvm

Compatibility List: https://www.scummvm.org/compatibility/

ScummVM's Wiki: https://docs.scummvm.org/en/v2.6.0

***

# Table of Contents

1. [Getting Started with ScummVM](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#getting-started-with-scummvm)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#configuration)
      - [Updating and Launching ScummVM](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#updating-and-launching-scummvm)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#file-formats)

2. [ScummVM Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#scummvm-tips-and-tricks)
      - [How to Configure ScummVM to Work With Steam ROM Manager](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-steam-rom-manager)
      - [How to Configure ScummVM to Work With EmulationStation-DE](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-emulationstation-de)

***

# Getting Started with ScummVM
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

**ScummVM Checklist**

* Learn how to open ScummVM in Desktop Mode: https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#updating-and-launching-scummvm
* Place ScummVM ROMs in `Emulation/roms/scummvm`
* (Optional) Learn how to configure ScummVM to work with Steam ROM Manager: https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-steam-rom-manager
* (Optional) Learn how to configure ScummVM to work with EmulationStation-DE: https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-emulationstation-de


***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

* Config Location: `/home/deck/.var/app/org.scummvm.ScummVM`
* Game location: `Emulation/roms/scummvm`
* ScummVM does not need any additional BIOS files or firmware to run. 

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.

### Works With
* Steam ROM Manager (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-steam-rom-manager for instructions)
* EmulationStation-DE (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#how-to-configure-scummvm-to-work-with-emulationstation-de for instructions)

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

**It varies.**

Refer to https://docs.scummvm.org/en/latest/use_scummvm/game_files.html and https://wiki.scummvm.org/index.php?title=Category:Supported_Games for additional detail. 

***

## Updating and Launching ScummVM
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

**Updating ScummVM**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Launching ScummVM in Desktop Mode**

* Launch `ScummVM` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `Emulation/tools/launchers`, `scummvm.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager`

***

# ScummVM Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

***

## How to Configure ScummVM to Work With Steam ROM Manager
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

For Steam ROM Manager, once you place a compatible ScummVM game in `Emulation/roms/scummvm`, you need to both create a `.scummvm` file matching the game name and rename the game folder to match that `.scummvm` file. 

**Instructions:**

1. In `Emulation/roms/scummvm`, rename your game folder to `[gamename].scummvm` 
  1. No spaces, all lowercase including the file extension `.scummvm`
  2. Use https://www.steamgriddb.com/ to find the game name
2. In the game folder, right click and create a new text file
3. Name it `[gamename].scummvm`, matching the folder name exactly (No spaces, all lowercase including the file extension `.scummvm`)
4. Save the text file
5. Repeat for each ScummVM game
6. Your game should now be compatible with Steam ROM Manager

Example: <img src="https://user-images.githubusercontent.com/108900299/205513639-6c00d306-5f88-4ccb-906f-7eb0c4d526b4.png" height="300">

**Note:** This method is not compatible with EmulationStation-DE. Read https://github.com/dragoonDorise/EmuDeck/wiki/ScummVM#how-to-configure-scummvm-to-work-with-emulationstation-de, on how to configure ROMs to work with both Steam ROM Manager and EmulationStation-DE. 

***
 
## How to Configure ScummVM to Work With EmulationStation-DE
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/scummvm#table-of-contents)

For EmulationStation-DE, once you place a compatible ScummVM game in `Emulation/roms/scummvm`, you need to both create a .scummvm file matching the game's short name and rename the game folder to match that .scummvm file. 

**Instructions:**

1. Open https://www.scummvm.org/compatibility, and note the game's `short name` in the `ScummVM ID` column, after the colon. For example, Discworld's shortname is `dw`. Use the game's `short name` for these instructions
1. In `Emulation/roms/scummvm`, rename your game folder to `[shortname].scummvm` (No spaces, all lowercase including the file extension `.scummvm`)
2. In the game folder, right click and create a new text file
3. Name it `[shortname].scummvm`, matching the folder name exactly (No spaces, all lowercase including the file extension `.scummvm`)
4. Save the text file
5. Repeat for each ScummVM game
6. Your game should now be compatible with EmulationStation-DE

**Note:** 

* This method is compatible with Steam ROM Manager, but your ROMs may not be parsed  correctly. You may need to create exceptions to properly match your ROMs to their respective SteamGridDB entry. Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Steam-ROM-Manager#how-to-fix-a-mismatched-entry for instructions.
* Refer to https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#scummvm, for additional detail. 


***