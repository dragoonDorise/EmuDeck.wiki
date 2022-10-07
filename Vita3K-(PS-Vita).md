# Vita3K is a Playstation Vita emulator.

Website: https://vita3k.org/

Github: https://github.com/Vita3K/Vita3K

Compatibility List: https://vita3k.org/compatibility.html?lang=en

Quickstart Guide: https://vita3k.org/quickstart.html

# Configuration
* Executable Location: `/home/deck/Applications/Vita3K/Vita3K`
* Storage Location: `/Emulation/storage/Vita3K`
* ROM location: `/Emulation/roms/psvita/InstalledGames` (`InstalledGames` is a symlink to `/Emulation/storage/Vita3K/uxo/app`)
* Firmware: Install the firmware through [The Quickstart Guide](https://vita3k.org/quickstart.html)

## File Formats
* .pkg
* NoNpDrm
* FAGDec
* Manually decrypted games
* Installed `.vpk`

**Note:** Vitamin dumps are not supported and Maidump is unstable.

# Updating this Emulator

1. Run the `Emudeck` icon on your desktop. 
2. Run the Emudeck Tool Updater in the `Tools and Stuff` section of `Emudeck`
3. Manual file replacement of Vita3K  (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

# General Tips

## How to Configure Vita3K For EmulationStation-DE

1. In `/Emulation/roms/psvita`, right click and create a new text file 
2. Name it [gamename].psvita`
3. Edit and paste the game ID's title id on a single line (if you're not sure, open the Vita3K emulator, it'll be the alphanumerical string next to the game name) 
4. Save
5. Repeat for each psvita ROM
5. Your game should now be added to Emulation Station and work

For additional detail, read EmulationStation-DE's section on Vita3K: https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#sony-playstation-vita

## Workaround for a failed .vpk Install

1. Extract the VPK (if it extracted files and not a folder, create a folder for the extracted files)
2. Rename the folder to match the game ID (typically in this format: PCSEXXXXX, PCSAXXXXX)
3. Place the game folder in Emulation/roms/psvita/InstalledGames
4. Open Vita3K, and click the refresh button in the top right
5. (optional) Parse the game in Steam Rom Manager
6. (optional) For ES-DE, create a text file and place it in Emulation/roms/psvita, name it: "[gamename].psvita", edit the text file and put the game ID on a single line 


