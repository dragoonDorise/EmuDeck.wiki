# Ryujinx is a Nintendo Switch Emulator.

Website: https://ryujinx.org/

Github: https://github.com/Ryujinx/Ryujinx

Github Releases: https://github.com/Ryujinx/release-channel-master/releases

Compatibility List: https://github.com/Ryujinx/Ryujinx-Games-List/issues

Quickstart guide: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide

***

# Table of Contents

1. [Getting Started with Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#getting-started-with-ryujinx)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#configuration)
      - [How to Update Ryujinx](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-update-ryujinx)
      - [How to Launch Ryujinx in Desktop Mode](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-launch-ryujinx-in-desktop-mode)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#file-formats)
      - [How To Manage DLC and Updates](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-manage-dlc-and-updates)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#hotkeys)

2. [Ryujinx Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#ryujinx-tips-and-tricks)
      - [How to Configure Gyro](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-configure-gyro)
      - [How to Optimize Performance (Power Tools)](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#how-to-optimize-performance-power-tools)
      - [How to Install Mods](#how-to-install-mods)
      - [Special Characters](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#special-characters)

***

# Getting Started with Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

In order to play Nintendo Switch games on Ryujinx, you need a `prod.keys` file to decrypt your ROMs. You will need to continue to keep your `prod.keys` up to date as new Nintendo Switch firmware releases. 

If you play a Nintendo Switch game with Miis (example - Mario Kart 8 Deluxe), you will need firmware files. 

Read Ryujinx's Quick Start guide to learn how to dump Nintendo Switch keys, firmware, and ROMs: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-%26-Configuration-Guide. 

***

## Configuration:
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

* Executable Location: `/home/deck/Applications/publish/Ryujinx`
* Config Location: `/home/deck/.config/Ryujinx/`
* Storage: `Emulation/storage/Ryujinx`
  * It's recommended that you place your DLC and Updates directly in this folder. However, you can create any folder for Ryujinx DLC and Updates as long as it is not `Emulation/roms/switch`.
  * Contains: `games`
* ROMs: `Emulation/roms/switch/`
* Keys: `Emulation/bios/ryujinx/keys/`
* Firmware: Install through Ryujinx GUI
* Saves: `Emulation/saves/ryujinx/`

**Note:** `~/.config` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam ROM Manager
* EmulationStation-DE

***

## How to Update Ryujinx
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

**How to Update Ryujinx**

* Run `Update Emulators & Tools` in `EmuDeck`
* Run through the `EmuDeck` install on your desktop
* Manual file replacement of `Ryujinx`
  * Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#how-to-swap-out-appimages-and-binaries for instructions. 
*  Run through the `EmuDeck` install with a fresh download from https://www.emudeck.com/ 

***

## How to Launch Ryujinx in Desktop Mode
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

**How to Launch Ryujinx in Desktop Mode**

1. Launch `Ryujinx EmuDeck` from the `Applications Launcher` (Steam Deck icon in the bottom left of the taskbar)
2. Launch the script from `Emulation/tools/launchers`, `ryujinx.sh`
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

## How to Manage DLC and Updates
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

* Place updates and DLC files in `Emulation/storage/patchesAndDlc`
  * After placing updates and DLC files in this folder, open Ryujinx, right click the ROM, and click `Manage Title Updates` or `Manage DLC` to ensure that Ryujinx is detecting these files properly
  * Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/202064994-68ff1a71-010d-41d9-8b29-7d851ae78db8.png" height="300">

**Note:** Do not keep your DLC / update files in the rom folder or Steam ROM Manager will try to parse and launch them.

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

N/A

***

# Ryujinx Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

***

## How to Configure Gyro
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Gyro for Ryujinx requires SteamDeckGyroDSU. SteamDeckGyroDSU can be installed via EmuDeck in the `Tools & Stuff` menu, or it can be installed manually.

**Visual Reference:** <img src="https://user-images.githubusercontent.com/108900299/203438190-68cd4120-c416-4af0-a48f-069afeebe7f5.png" height="400"> 

***

## How to Optimize Performance (Power Tools)
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

**Prerequisites**

* Decky Loader and Power Tools
  * Power Tools can be installed via EmuDeck in the `Tools & Stuff` menu, or it can be installed manually
     * **Visual Reference:** <img src="https://user-images.githubusercontent.com/108900299/203443895-be44fb04-e855-4cdf-a45e-23e339ac5fc9.png" height="400"> 
     * Although this screen does not explicitly state Decky Loader, Decky Loader is included in this installation
  *  **Step by Step Instructions on How to Install Power Tools:** https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-power-tools-and-deckyloader

***

**Recommended Settings**
* Power Tools: Turn SMT off 
  * Open the `QAM` ("..." button), select the `Socket` icon, select `POWERTOOLS`, turn off `SMT`
      * Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/207160535-d57e2ecf-c4dc-499a-9682-16183000aff7.png" height="200">
  * (Optional) Use the `Persistent` toggle to set these settings on a per-game basis
      * Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/207163585-3e3cb3a0-486e-4bf5-bbcd-b44e2f431b28.png" height="200">
* Steam Deck Performance Menu: Set Manual GPU Clock Control to 1200 frequency
  * Open the `QAM` ("..." button), select the `Battery` icon, enable `Advance View`, scroll down, enable `Manual GPU Clock Control`, and set it to `1200` 
      * Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/207160899-88b5f89c-788d-480e-ba89-de9435d0b454.png" height="200">
  * Toggle per game profiles
      * Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/207160776-07742e76-a082-4a91-b05f-193a42288662.png" height="200">
* **IMPORTANT:** Some Nintendo Switch games will not perform well regardless and will require the Ryujinx team to improve compatibility 
  * In some cases, these games may have workarounds through modifying settings or applying patches or mods. Search on Google for your respective game, and see if these workarounds exist
  * Check the Ryujinx Compatibility List: https://github.com/Ryujinx/Ryujinx-Games-List/issues

***

## How to Install Mods
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

**Mod Resources**

_This list is not comprehensive_

* Ryujinx's Discord
  * https://ryujinx.org/
* GameBanana Mods: https://gamebanana.com/
  * Search by game name
* Nexus Mods: https://www.nexusmods.com/
  * Search by game name
* GBAtemp: https://gbatemp.net/forums/nintendo-switch.283/?prefix_id=56
  * Use https://gbatemp.net/search/?type=post to search
      * Sort by `ROM Hack` in the prefixes list and `Nintendo Switch` in the `Search in forums` list
      * To narrow search results, use the `Search titles only` toggle
* SweetFX: http://sfx.thelazy.net/games/
  * Search by game name
* theboy181
  * 1: Github Collection: https://github.com/theboy181/switch-ptchtxt-mods
  * 2: Github Collection: https://github.com/theboy181/switch-cheat-mods
  * 3: theboy181's Discord: https://linktr.ee/theboy181

***

**Preface**

Read Ryujinx's instructions on how to install mods here: https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide/87dc34d49facc69bb1b4fde45e1f10b520171671#managing-mods

The important part to keep in mind is the folder structure of a mod. It should generally look like the following:

```
mod_directory
  - exefs
  - romfs
  - romfs_ext
```

***

**Tutorial**

1. In Desktop Mode, open Ryujinx
2. Right click a game you intend on modding
3. Click `Open Mod Data Location`
   1. <img src="https://user-images.githubusercontent.com/108900299/216734189-2a54fdcf-2720-41de-9dbd-3126f6ab4009.png" height="300">
4. Place your mod folder in the opened folder
   1. You may need to extract the mod first
   2. <img src="https://user-images.githubusercontent.com/108900299/216734205-c48b06a7-bfed-4e1c-9f3a-e02e9bac93e7.png" height="300">
5. Your mod is now installed


***

## Special Characters 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/ryujinx#table-of-contents)

Files with special characters in the ROM name will not launch from steam. Rename your ROMs and remove the special character.

Known **Cases**:
* `é` in `Pokémon`
* `'` in `The Legend of Zelda: Link's Awakening`

If you used Steam ROM Manager previously, re-run Steam ROM Manager after renaming your ROMs.

***