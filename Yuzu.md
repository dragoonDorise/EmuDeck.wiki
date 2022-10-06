# Yuzu is a Nintendo Switch emulator.

Website: https://yuzu-emu.org/

Github: https://github.com/yuzu-emu/yuzu-mainline/releases

Compatibility List: https://yuzu-emu.org/game/

Quickstart guide: https://yuzu-emu.org/help/quickstart/

# Configuration:

* executable location: `~/Applications/yuzu.AppImage`
* config location: `~/.local/share/yuzu/`
* persistent storage: `Emulation/storage/yuzu`
* ROMS: `Emulation/roms/switch/`
* Firmware: `Emulation/bios/yuzu/firmware/`
* Keys: `Emulation/bios/yuzu/keys/`

**Note:** `~/.local` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

## Installing DLC and Updates
Installing DLC and Updates are done through the Yuzu menu.

Do not keep your DLC / update files in the rom folder or Steam Rom Manager will try to parse and launch them. They can be discarded once they are installed.

## File Formats

.kp .nca .nro .nso .nsp .xci

\* Some of these formats may require title keys. We cannot help you get these.


## Works with:
* Steam Rom Manager
* EmulationStation-DE

# Updating this Emulator

1. Running the Emudeck installation script
2. Running the Emudeck Tools Updater. (This currently has a bug where it will not replace the version if it exists. You must delete the file in `~/Applications/yuzu.AppImage` and then it will download the new version. Scheduled to be fixed with the next release.)
3. Manual file replacement of yuzu.AppImage  (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

Methods for launching this emulator in desktop mode:
1. Launch `Yuzu EmuDeck` from the `Applications Launcher` (Steam Deck icon in the bottom left of the taskbar)
2. Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager * NOTE Open Mod location and similar features do not work if you do this.
3. Launch the script from `Emulation/tools/launchers`, `yuzu.sh`
4. Launch the Appimage in `~/Applications/yuzu.AppImage`

Important info: Prior to version 0.17.5 of Emudeck, we used the Flatpak version of Yuzu. This was installed from the discover store. We have since moved away from this release for performance reasons, and usability reasons (menus not opening).  When updating to Emudeck 0.17.5 or later your data will be migrated from the flatpak location to the appimage location. During this time, your nand (installed data) will also be migrated to the Emulation/storage/yuzu folder.

If you happened to use the Appimage at a prior time, and you have data in its data paths, you will be prompted about which one to keep. The data will be backed up, and your choice will be used.

# General Tips

## Gyro
Gyro requires a plugin for the deck called SteamDeckGyroDSU. This can be installed via Emudeck in expert mode, or it can be installed manually. Deck account must have a password. 

Step by Step Instructions on how to Install Gyro: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-gyro

## Special Characters (', é)
Files with special characters in the name will not launch from steam, (é in Pokémon, especially). Rename your ROMS if they have this character.

If you used Steam Rom Manager previously, re-run Steam Rom Manager after renaming your ROMS. 

# Hotkeys

Combo hotkeys have been mapped for this emulator.

|  Hotkey                 | Yuzu           |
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

# Known Issues:
* Some versions of yuzu may crash with Pokemon Legends Arceus. Known good for this game: Mainline 984: https://github.com/yuzu-emu/yuzu-mainline/releases/download/mainline-0-984/yuzu-20220414-0d81d4395.AppImage
* Files with special characters in the name will not launch from steam. (é in Pokémon, especially) rename your roms if they have this character.