# Yuzu is a Nintendo Switch emulator.

Quickstart guide: https://yuzu-emu.org/help/quickstart/

executable location: `/home/deck/Applications/yuzu.AppImage`

config location: `/home/deck/.config/share/yuzu/`

persistant storage: Emulation/storage/yuzu

Updating this Emulator:
1. Running the Emudeck installation script
2. Running the Emudeck Tools Updater.
3. Manual file replacement of yuzu.AppImage


To launch the emulator in Desktop mode on the deck
1. Launch the emulator from Steam after adding it via the Emulators Parser in Steam Rom Manager
2. Launch the script from Emulation/rools/launchers called yuzu.sh
3. Launch the Appimage in ~/Applications/yuzu.AppImage
 
# Works with:
* Steam Rom Manager
* EmulationStation-DE


# Special Configuration:
* Roms: `Emulation/roms/switch/`
* Firmware: `Emulation/bios/yuzu/firmware/`
* Keys: `Emulation/bios/yuzu/keys/`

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

# Formats:
.kp .nca .nro .nso .nsp .xci

\* Some of these formats may require title keys. We cannot help you get these.

# Installing DLC and Updates
Installing DLC and Updates are done through the Yuzu menu.

# General Tips:
Gyro requires a plugin for the deck called SteamDeckGyroDSU. This can be installed via Emudeck in expert mode, or it can be installed manually. Deck account must have a password.

# Known Issues:
* Some versions of yuzu may crash with Pokemon Legends Arceus. Known good for this game: Mainline 984
* Files with special characters in the name may not launch. We have an issue open to investigate.