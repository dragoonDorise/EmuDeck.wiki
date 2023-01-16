# Xemu is an Original Xbox Emulator.

Website: https://xemu.app/

Github: https://github.com/mborgerson/xemu

Compatibility List: https://xemu.app/#compatibility

Xemu Wiki: https://xemu.app/docs/download/

Quickstart Guide (Skip the HDD requirement, it is pre-included with EmuDeck): https://xemu.app/docs/required-files/

Updating this Emulator:
* Use `Discover` (Shopping bag icon) to update Xemu

***

# Table of Contents

1. [Getting Started with Xemu](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#getting-started-with-xemu)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#configuration)
      - [Updating and Launching Xemu](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#updating-and-launching-xemu)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#file-formats)
      - ["The guest has not initialized the display"](#the-guest-has-not-initialized-the-display)
      - ["Please insert an Xbox disc"](#please-insert-an-xbox-disc)

2. [Xemu Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#xemu-tips-and-tricks)
      - [How to Convert ROMs to XISO Format](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#how-to-convert-roms-to-xiso-format)

***

# Getting Started with Xemu
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

**Xemu Checklist**

* Learn how to open Xemu in Desktop Mode: https://github.com/dragoonDorise/EmuDeck/wiki/xemu#updating-and-launching-xemu
* Place Xbox ROMs in `Emulation/roms/xbox`
* Place Xbox BIOS in `Emulation/bios`
  * **IMPORTANT:** Files go directly in this folder. Do not make or use a `Xbox`, `Xemu`, or any sort of folder here. Xemu will not be able to find your bios files if they are in a folder. 
* Learn how to convert your Xbox ROMs to XISO Format: https://github.com/dragoonDorise/EmuDeck/wiki/xemu#how-to-convert-roms-to-xiso-format
   * Xemu will only run XISO formatted ROMs
***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

* Config Location: `/home/deck/.var/app/app.xemu.xemu`
* ROM location: `Emulation/roms/xbox`
* BIOS location: `Emulation/bios` (Do not create any additional folders in this folder for Xbox BIOS)
* Required BIOS: `mcpx_1.0.bin` and modified retail BIOS 
  * Example: `"COMPLEX 4627" BIOS`, named `Complex_4627v1.03.bin` exactly 

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam ROM Manager
* EmulationStation-DE

***

## Updating and Launching Xemu
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

**Updating Xemu**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Launching Xemu in Desktop Mode**

* Launch `xemu` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `Emulation/tools/launchers`, `xemu.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager`

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

* .iso (xiso formatted)
   * How to Convert ROMs to XISO Format: https://github.com/dragoonDorise/EmuDeck/wiki/Xemu#how-to-convert-roms-to-xiso-format

***

## "The guest has not initialized the display"
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

This is likely due to a mismatch of MCPX and BIOS images, or a corrupt MCPX boot ROM.

***

## "Please insert an Xbox disc"
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

Try restarting xemu. If you continue to get the message, your ISO may not be dumped in a compatible way. Try using extract-xiso to pack your ISO. 

How to Convert ROMs to XISO Format: https://github.com/dragoonDorise/EmuDeck/wiki/Xemu#how-to-convert-roms-to-xiso-format

***

# Xemu Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

***

## How to Convert ROMs to XISO Format
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/xemu#table-of-contents)

***

### Method 1: Use XDVDMulleter (Windows)

Link: https://archive.org/details/xdvdmulleterv10.2beta

![1](https://user-images.githubusercontent.com/108900299/194170038-5b4f69ed-853c-4332-b9c5-00b43679b449.png)
![2](https://user-images.githubusercontent.com/108900299/194170057-95e650e2-7dfb-4dcc-99b8-f4e6b5aaf689.png)
![3](https://user-images.githubusercontent.com/108900299/194170067-4062edeb-cafc-4606-88db-7f091030606e.png)


***

### Method 2: extract-iso (Windows)

Link: https://github.com/XboxDev/extract-xiso

**Instructions**

1. Go to the releases tab: https://github.com/XboxDev/extract-xiso/releases/tag/build-202204252159
2. Download the release .ZIP
3. Extract it somewhere on your computer
4. Put the untrimmed Xbox .ISO in the same directory
5. Rename the .ISO to something without spaces like `game-redump.iso` (doesn't have to be this exact name)
6. Open command prompt on your computer
7. Navigate to the directory containing the .EXE and your .ISO
8. Run `extract-xiso -r game-redump.iso` 

Xemu's Tutorial: https://xemu.app/docs/disc-images/

***

### Method 3: extract-iso (Linux)

Note: Cannot be *built* on the Steam Deck, but can be built elsewhere and copied. Then, it is usable on Steam Deck.

1. Enter these commands in your terminal
```
# Install dependencies
# Example for Arch:
sudo pacman -Syu build-essential cmake

# Clone Repo
git clone https://github.com/XboxDev/extract-xiso.git

# cd into directory
cd extract-xiso

# Create working directory
mkdir build
cd build

# Build project
cmake ..
make
```
2. Put the untrimmed Xbox .ISO in the same directory
3. Rename the .ISO to something without spaces like `game-redump.iso` (doesn't have to be this exact name)
4. Navigate to the directory containing your .ISO
5. Run `extract-xiso -r game-redump.iso` 

***

### Method 4: extract-iso (Mac)

1. ⁠Open terminal
2. In terminal type the following: `Xcode-select --install`
3. Click allow on the Pop-up
4. Navigate to `extract-xiso`, cd `the/path/to/extract-xiso`
5. Type `make`
6. Then type the following: `sudo chmod +x extract-iso`
7. Finally run the executable: `./extract-xiso name\of\game.iso`

***

### Method 5: dd (Linux)

**Note:** May not work on Steam Deck, needs testing.

Refer to Xemu's wiki for instructions, https://xemu.app/docs/disc-images/#about-redump-isos. 

***