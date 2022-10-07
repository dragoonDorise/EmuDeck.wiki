# MAME is a Multiple Arcade Machine Emulator

Website: https://www.mamedev.org/

Github: https://github.com/mamedev/mame

MAME Wiki: https://docs.mamedev.org/whatis.html

MAME FAQ: https://wiki.mamedev.org/index.php/Frequently_Asked_Questions

Arcade Database: http://adb.arcadeitalia.net/default.php

Updating this Emulator:
* Use `Discover` (Shopping Bag icon) to update MAME

# Configuration
* Config Location: `/home/deck/.mame`
* Storage: `Emulation/storage/mame` (contains `artwork`, `ctrlr`, `ini`, and `samples` folders)
* ROM location: `/Emulation/roms/arcade`

**Note:** `~/.mame` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

## File Formats
* .zip 
* .chd

## BIOS files

BIOS will be searched through 3 folders:
* `Emulation/roms/arcade/`
* `Emulation/bios/mame/*`
* `Emulation/bios/`

**Note:** EmulationStation-DE will ONLY work with the BIOS in the arcade folder

# General Tips

## Maintaining ROM Versions

Ideally use ROMS that are the same version as MAME's version. MAME often releases improved versions of ROMS to fix issues. Issues are less of a concern with the most popular classics because most of those haven't changed in years. But to avoid having to track multiple different versions of your ROMS, most people just keep their romsets updated as  the emulator updates. 

To understand how MAME works, look up the difference between merged and split ROM sets, and learn what a sample and a chd are and how they're used in conjunction with roms to deliver a playable game. 

**Note:** Refer to https://docs.mamedev.org/usingmame/aboutromsets.html, for additional information. 

## How to Add Custom Bezels
1. Open `Emulation/storage/mame`
2. Copy bezel files, in .zip format, into this folder, named the same as the rom. 
3. Done.

**Note:** Use the Bezel Project to locate bezels for your MAME ROMS: https://github.com/thebezelproject/BezelProject-Windows


# Hotkeys

|  Hotkey                 | MAME           |
|-------------------------|----------------|
| Fast Forward            | Select + R2    |

