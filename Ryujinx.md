# Ryujinx is a Nintendo Switch Emulator

Website: https://ryujinx.org/

Github: https://github.com/Ryujinx/Ryujinx

Compatibility List: https://github.com/Ryujinx/Ryujinx-Games-List/issues

Quickstart guide: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide

***

# Table of Contents

1. [Getting Started with Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#getting-started-with-ryujinx)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#configuration)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#file-formats)
      - [Updating and Launching Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#updating-and-launching-ryujinx)
      - [DLC and Updates](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#dlc-and-updates)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#hotkeys)

2. [Ryujinx Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#ryujinx-tips-and-tricks)
      - [Gyro](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#gyro)
      - [Special Characters](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#special-characters)

***

# Getting Started with Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

***

## Configuration:
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

* Executable Location: `/home/deck/Applications/publish/Ryujinx`
* Config Location: `/home/deck/.config/Ryujinx/`
* Persistent Storage: `/Emulation/storage/Ryujinx`
* ROMs: `/Emulation/roms/switch/`
* Keys: `Emulation/bios/ryujinx/keys/`
* Firmware: Install through Ryujinx GUI

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works with:
* Steam Rom Manager
* EmulationStation-DE

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

* .kp 
* .nca 
* .nro 
* .nso 
* .nsp 
* .xci

***

## Updating and Launching Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

1. Running the Emudeck installation script
2. Running the Emudeck Tool Updater. 
3. Manual file replacement of `Ryujinx `(Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

Methods for launching this emulator in desktop mode:
1. Launch `Ryujinx EmuDeck` from the `Applications Launcher` (Steam Deck icon in the bottom left of the taskbar)
2. Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager * NOTE Open Mod location and similar features do not work if you do this.
3. Launch the script from Emulation/tools/launchers, `ryujinx.sh`
4. Launch from `~/Applications/publish/Ryujinx`

***

## DLC and Updates
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Create a folder for DLC and Updates. In the next update, this folder will be pre-created by EmuDeck: `Emulation/storage/Ryujinx`

Do not keep your DLC / update files in the rom folder or Steam Rom Manager will try to parse and launch them.

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

|  Hotkey                 | Yuzu           |
|-------------------------|----------------|
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |

***

# Ryujinx Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

***

## Gyro
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Gyro requires a plugin for the deck called SteamDeckGyroDSU. This can be installed via Emudeck in expert mode, or it can be installed manually. Deck account must have a password. 

Step by Step Instructions on how to Install Gyro: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-gyro

***

## Special Characters 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Files with special characters in the ROM name will not launch from steam. Rename your ROMs and remove the special character.

Known **Cases**:
* `é` in `Pokémon`
* `'` in `The Legend of Zelda: Link's Awakening`
* 

If you used Steam Rom Manager previously, re-run Steam Rom Manager after renaming your ROMs.

***