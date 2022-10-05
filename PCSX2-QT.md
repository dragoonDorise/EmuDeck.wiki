# PCSX2-QT is a Sony Playstation 2 emulator. 

Website: https://pcsx2.net/

Compatibility List: https://github.com/PCSX2

Updating this Emulator:
* Run the Emudeck installation script
* Run the `Emudeck Tool Updater`.
* Manual file replacement of pcsx2-Qt.AppImage (Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimagesbinaries-for-yuzu-ryujinx-and-pcsx2 for instructions)

Methods for launching this emulator in desktop mode:
* Launch `PCSX2-QT-EmuDeck` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager
* Launch the script from `Emulation/tools/launchers`, `pcsx2-Qt.sh`
* Launch the AppImage in `~/Applications/pcsx2-Qt.AppImage`

**Important Info:** Prior to version 0.17.6 of Emudeck, we used the Flatpak version of pcsx2. This was installed from the discover store. We have since moved away from this release for performance reasons, and usability reasons (menus not opening).

# Configuration
* Config Location: `/home/deck/.config/PCSX2`
* ROM location: `Emulation/roms/ps2/`
* BIOS location: `Emulation/bios/  *** Important *** files go directly in this folder. Do not make another folder here, or PCSX2 won't be able to find your bios files.
* Required BIOS (Example Set): `SCPH-70004_BIOS_V12_EUR_200.BIN`, `SCPH-70004_BIOS_V12_EUR_200.EROM`, `SCPH-70004_BIOS_V12_EUR_200.ROM1`, `SCPH-70004_BIOS_V12_EUR_200.ROM2`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

## Works with:
* Steam Rom Manager
* EmulationStation-DE

# Hotkeys

Combo hotkeys have been mapped for this emulator.

|  Hotkey                 | pcsx2          |
|-------------------------|----------------|
| Menu                    | Select + R3    |
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |
| Load State              | Select + L1    |
| Save State              | Select + R1    |
| Full Screen             | Select + R3    |
| Swap Screens            | -              |
| Toggle Layout           | -              |

# File Formats
.iso .bin .chd
