# Ryujinx is a Nintendo Switch Emulator.

Website: https://ryujinx.org/

Github: https://github.com/Ryujinx/Ryujinx

Compatibility List: https://github.com/Ryujinx/Ryujinx-Games-List/issues

Quickstart guide: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide

***

# Table of Contents

1. [Getting Started with Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#getting-started-with-ryujinx)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#configuration)
      - [Updating and Launching Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#updating-and-launching-ryujinx)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#file-formats)
      - [DLC and Updates](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#dlc-and-updates)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#hotkeys)

2. [Ryujinx Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#ryujinx-tips-and-tricks)
      - [How to Configure Gyro](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-configure-gyro)
      - [Special Characters](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#special-characters)

***

# Getting Started with Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

***

## Configuration:
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

* Executable Location: `/home/deck/Applications/publish/Ryujinx`
* Config Location: `/home/deck/.config/Ryujinx/`
* Storage: `/Emulation/storage/Ryujinx`
  * It's recommended that you place your DLC and Updates directly in this folder. However, you can create any folder for Ryujinx DLC and Updates as long as it is not `/Emulation/roms/switch`.
  * Contains: `games`
* ROMs: `/Emulation/roms/switch/`
* Keys: `/Emulation/bios/ryujinx/keys/`
* Firmware: Install through Ryujinx GUI

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam ROM Manager
* EmulationStation-DE

***

## Updating and Launching Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

**Updating Ryujinx**

* Run `Update Emulators & Tools` in `EmuDeck`
* Run through the `EmuDeck` install on your desktop
* Manual file replacement of `Ryujinx`
  * Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimages-and-binaries for instructions. 
*  Run through the `EmuDeck` install with a fresh download from https://www.emudeck.com/ 

**Launching Ryujinx in Desktop Mode**

1. Launch `Ryujinx EmuDeck` from the `Applications Launcher` (Steam Deck icon in the bottom left of the taskbar)
2. Launch the script from `/Emulation/tools/launchers`, `ryujinx.sh`
3. Launch the binary in `/home/deck/Applications/publish/Ryujinx`
4. Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam ROM Manager` 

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

## DLC and Updates
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

It's recommended that you place your DLC and Updates directly in this folder. However, you can create any folder for Ryujinx DLC and Updates as long as it is not `/Emulation/roms/switch`.

Do not keep your DLC / update files in the rom folder or Steam ROM Manager will try to parse and launch them.

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

N/A

***

# Ryujinx Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

***

## How to Configure Gyro
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Gyro for Ryujinx requires SteamDeckGyroDSU. SteamDeckGyroDSU can be installed via EmuDeck in custom mode, or it can be installed manually.

**How to Install SteamDeckGyroDSU:** https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-steamdeckgyrodsu

***

## Special Characters 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Files with special characters in the ROM name will not launch from steam. Rename your ROMs and remove the special character.

Known **Cases**:
* `é` in `Pokémon`
* `'` in `The Legend of Zelda: Link's Awakening`

If you used Steam ROM Manager previously, re-run Steam ROM Manager after renaming your ROMs.

***