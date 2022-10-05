# Ryujinx is a Nintendo Switch Emulator

Website: https://ryujinx.org/

Github: https://github.com/Ryujinx/Ryujinx

Compatibility List: https://github.com/Ryujinx/Ryujinx-Games-List/issues

Quickstart guide: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide

# Configuration:

* executable location: `~/Applications/publish/Ryujinx`
* config location: `~/.config/share/Ryujinx/`
* persistent storage: `Emulation/storage/Ryujinx`
* ROMS: `Emulation/roms/switch/`
* Firmware: Install through Ryujinx UI
* Keys: `Emulation/bios/ryujinx/keys/`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

## DLC and Updates
Create a folder for DLC and Updates. In the next update, this folder will be pre-created by EmuDeck: `Emulation/storage/Ryujinx`

Do not keep your DLC / update files in the rom folder or Steam Rom Manager will try to parse and launch them.

## Works with:
* Steam Rom Manager
* EmulationStation-DE

# Updating this Emulator

1. Running the Emudeck installation script
2. Running the Emudeck Tool Updater. 
3. Manual file replacement of `Ryujinx `(Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

Methods for launching this emulator in desktop mode:
1. Launch `Ryujinx EmuDeck` from the `Applications Launcher` (Steam Deck icon in the bottom left of the taskbar)
2. Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager * NOTE Open Mod location and similar features do not work if you do this.
3. Launch the script from Emulation/tools/launchers, `ryujinx.sh`
4. Launch from `~/Applications/publish/Ryujinx`

# General Tips

## Gyro
Gyro requires a plugin for the deck called SteamDeckGyroDSU. This can be installed via Emudeck in expert mode, or it can be installed manually. Deck account must have a password. 

Step by Step Instructions on how to Install Gyro: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-gyro

## Special Characters (', é)
Files with special characters in the name will not launch from steam, (é in Pokémon, especially). Rename your ROMS if they have this character.

If you used Steam Rom Manager previously, re-run Steam Rom Manager after renaming your ROMS. 

# Hotkeys

Combo hotkeys have been mapped for this emulator.

|  Hotkey                 | Ryujinx        |
|-------------------------|----------------|
| Menu                    | -              |
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |
| Load State              | -              |
| Save State              | -              |
| Full Screen             | -              |
| Swap Screens            | -              |
| Toggle Layout           | -              |

# Formats:
.kp .nca .nro .nso .nsp .xci