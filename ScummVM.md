# ScummVM is an application that allows you to play classic point-and-click adventure games and RPGs.

Website: https://www.scummvm.org/

Github: https://github.com/scummvm/scummvm

Compatibility List: https://www.scummvm.org/compatibility/

ScummVM's Wiki: https://docs.scummvm.org/en/v2.6.0/

# Configuration
* Config Location: `/home/deck/.var/app/org.scummvm.ScummVM`
* Game location: `/Emulation/roms/scummvm`
* ScummVM does not need any additional BIOS files or firmware to run. 

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.

## File Formats

**It varies.**

Refer to https://docs.scummvm.org/en/latest/use_scummvm/game_files.html and https://wiki.scummvm.org/index.php?title=Category:Supported_Games for additional detail. 

For Steam Rom Manager and EmulationStation-DE support, once you place a compatible ScummVM game in `/Emulation/roms/scummvm`, you need to create a .scummvm file matching the game name. 

Instructions:

1. In `/Emulation/roms/scummvm`, rename your game folder to `[gamename].scummvm` (No spaces, all lowercase including the file extension `.scummvm`)
2. In the game folder, right click and create a new text file
3. Name it `[gamename].scummvm`, matching the folder name exactly (No spaces, all lowercase including the file extension `.scummvm`)
4. Save the text file
5. Repeat for each ScummVM game
6. Your game should now be compatible with both Steam Rom Manager and EmulationStation-DE

**Note:** Refer to https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#scummvm, for additional detail. 

# Updating this Emulator

* Use `Discover` (Shopping Bag icon) to update ScummVM
* Run `Update Emulators and Tools` in the `Tools & stuff` section of `EmuDeck`
 