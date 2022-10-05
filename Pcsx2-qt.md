# PCSX2-QT is a Sony PlayStation 2 emulator.

Quickstart guide: https://pcsx2.net/guides/basic-setup/

* executable location: `~/Applications/pcsx2-Qt.AppImage`
* config location: `~/.config/share/PCSX2/`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

# Releases

https://github.com

Updating this Emulator:
1. Running the Emudeck installation script
2. Running the Emudeck Tools Updater.
3. Manual file replacement of pcsx2-Qt.AppImage


Methods for launching this emulator in desktop mode:
1. Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager
2. Launch the script from Emulation/tools/launchers called pcsx2-Qt.sh
3. Launch the Appimage in ~/Applications/pcsx2-Qt.AppImage

Important info: Prior to version 0.17.6 of Emudeck, we used the Flatpak version of pcsx2. This was installed from the discover store. We have since moved away from this release for performance reasons, and usability reasons (menus not opening).
 
# Works with:
* Steam Rom Manager
* EmulationStation-DE


# Special Configuration:
* Roms: `Emulation/roms/ps2/`
* Bios: `Emulation/bios/`.  *** Important *** files go directly in this folder. Do not make another folder here, or pcsx2 won't be able to find your bios files.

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