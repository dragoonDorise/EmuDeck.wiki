# Xemu is an Original Xbox Emulator

Website: https://xemu.app/

Github: https://github.com/mborgerson/xemu

Compatibility List: https://xemu.app/#compatibility

Quickstart Guide (Skip the HDD requirement, it is pre-included with EmuDeck): https://xemu.app/docs/required-files/

Updating this Emulator:
* Use `Discover` (Shopping bag icon) to update Xemu

# Configuration
* Config Location: `/home/deck/.var/app/app.xemu.xemu`
* ROM location: `/Emulation/roms/xbox`
* BIOS location: `/Emulation/bios` (Do not create any additional folders in this folder for Xbox BIOS)
* Required BIOS: `mcpx_1.0.bin` and `modified retail "COMPLEX 4627" BIOS`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

## File Formats
* .iso (xiso formatted) 

# General Tips

## Formatting ROMS in xiso format

### Method 1: Use XDVDMulleter (Windows)

Link: https://archive.org/details/xdvdmulleterv10.2beta

![1](https://user-images.githubusercontent.com/108900299/194170038-5b4f69ed-853c-4332-b9c5-00b43679b449.png)
![2](https://user-images.githubusercontent.com/108900299/194170057-95e650e2-7dfb-4dcc-99b8-f4e6b5aaf689.png)
![3](https://user-images.githubusercontent.com/108900299/194170067-4062edeb-cafc-4606-88db-7f091030606e.png)
 
### Method 2: extract-iso (Windows)

Link: https://github.com/XboxDev/extract-xiso

**Instructions**

1. Go to the releases tab: https://github.com/XboxDev/extract-xiso/releases/tag/build-202204252159
2. Download the .EXE
3. Extract it somewhere on your computer
4. Put the untrimmed Xbox .ISO in the same directory
5. Rename the .ISO to something without spaces like `game-redump.iso` (doesn't have to be this exact name)
6. Open command prompt on your computer
7. Navigate to the directory containing the .EXE and your .ISO
8. Run `extract-xiso -r game-redump.iso` 


Additional Instructions: https://xemu.app/docs/disc-images/

### Method 3: Konsole (Steam Deck)

1. In your Xbox roms folder (`Emulation/roms/xbox`), right click, select `Open Terminal`.
2. Enter this command to convert a game from redump to xiso: `dd if=game-redump.iso of=game.iso skip=387k bs=1M`, press `Enter`.

