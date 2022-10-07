# ScummVM is an application that allows you to play classic point-and-click adventure games and RPGs.

Website: https://www.scummvm.org/

Github: https://github.com/scummvm/scummvm

Compatibility List: https://www.scummvm.org/compatibility/

ScummVM's Wiki: https://docs.scummvm.org/en/v2.6.0/

# Configuration
* Config Location: `/home/deck/.var/app/org.scummvm.ScummVM`
* Game location: `/Emulation/roms/scummvm` (`InstalledGames` is a symlink to `/Emulation/storage/Vita3K/uxo/app`)
* ScummVM does not need any additional BIOS files or firmware to run. 

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.

## File Formats

**It varies.**

Refer to https://docs.scummvm.org/en/latest/use_scummvm/game_files.html and https://wiki.scummvm.org/index.php?title=Category:Supported_Games for additional detail. 

For Steam Rom Manager and EmulationStation-DE support, once you place a compatible ScummVM game in `/Emulation/roms/scummvm`, you need to create a scummvm file matching the game name. 

Instructions:

1. In `/Emulation/roms/scummvm`, right click and create a new text file 
2. Name it `[gamename].scummvm`
3. Save
4. Place this file in the respective ScummVM game's directory
5. Rename the folder of the ScummVM game to match the file you created in `Step 2`, `[gamename].scummvm`
6. Repeat for each ScummVM game
7. Your game should now be compatible with both Steam Rom Manager and EmulationStation-DE

**Note:** Refer to https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#scummvm, for additional detail. 

# Updating this Emulator

* Use `Discover` (Shopping bag icon) to update ScummVM
* Run `Update Emulators and Tools` in the `Tools & stuff` section of `EmuDeck`
 