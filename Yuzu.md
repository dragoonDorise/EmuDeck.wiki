# Yuzu is a Nintendo Switch emulator.

Website: https://yuzu-emu.org/

Github: https://github.com/yuzu-emu/yuzu-mainline/releases

Compatibility List: https://yuzu-emu.org/game/

Quickstart guide: https://yuzu-emu.org/help/quickstart/

***


# Table of Contents

1. [Getting Started with Yuzu](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#getting-started-with-yuzu)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#configuration)
      - [Updating and Launching Yuzu](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#updating-and-launching-yuzu)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#file-formats)
      - [Installing DLC and Updates](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#installing-dlc-and-updates)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#hotkeys)
      - [Known Issues](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#known-issues)

2. [Yuzu Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#yuzu-tips-and-tricks)
      - [Gyro](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#gyro)
      - [Special Characters](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#special-characters)


***

# Getting Started with Yuzu
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

***

## Configuration:
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

* Executable Location: `/home/deck/Applications/yuzu.AppImage`
* Config Location: `/home/deck/.local/share/yuzu/`
* Persistent Storage: `/Emulation/storage/yuzu`
* ROMs: `/Emulation/roms/switch/`
* Firmware: `/Emulation/bios/yuzu/firmware/`
* Keys: `/Emulation/bios/yuzu/keys/`

**Note:** `~/.local` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works with:
* Steam Rom Manager
* EmulationStation-

***

## Updating and Launching Yuzu
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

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

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

* .kp 
* .nca 
* .nro 
* .nso 
* .nsp 
* .xci

***

## Installing DLC and Updates
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

Installing DLC and Updates are done through the Yuzu menu.

Do not keep your DLC / update files in the rom folder or Steam Rom Manager will try to parse and launch them. They can be discarded once they are installed.


***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

Combo hotkeys have been mapped for this emulator.

|  Hotkey                 | Yuzu           |
|-------------------------|----------------|
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |

***

## Known Issues
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

* Some versions of yuzu may crash with Pokemon Legends Arceus. Known good for this game: Mainline 984: https://github.com/yuzu-emu/yuzu-mainline/releases/download/mainline-0-984/yuzu-20220414-0d81d4395.AppImage
* Files with special characters in the name will not launch from steam. (é in Pokémon, especially) rename your roms if they have this character.

***

# Yuzu Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

***

## Gyro
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

Gyro requires a plugin for the deck called SteamDeckGyroDSU. This can be installed via Emudeck in expert mode, or it can be installed manually. Deck account must have a password. 

Step by Step Instructions on how to Install Gyro: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-gyro

***

## Special Characters 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/yuzu#table-of-contents)

Files with special characters in the ROM name will not launch from steam. Rename your ROMs and remove the special character.

Known **Cases**:
* `é` in `Pokémon`
* `'` in `The Legend of Zelda: Link's Awakening`

If you used Steam Rom Manager previously, re-run Steam Rom Manager after renaming your ROMs. 

***
