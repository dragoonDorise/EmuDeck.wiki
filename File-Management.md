# File Management, learn how to manage your files like a wizard.

***

# Table of Contents


1. [Managing ROM Files](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#managing-rom-files)
      - [How to Manage ROMs with Multiple Discs](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#how-to-manage-roms-with-multiple-discs)

2. [Managing Emulators and Tools](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#managing-emulators-and-tools)
      - [How to Swap out AppImages and Binaries](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#how-to-swap-out-appimages-and-binaries)

***

# Managing ROM Files
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#table-of-contents)

***

## How to Manage ROMs with Multiple Discs
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#table-of-contents)

***

### Preface

**Quick Note:** To reduce the amount of files for a single game, it's recommended to use EmuDeck's `Compression Tool`. Place your ROMs as you normally would in their respective folders, run the `Compression Tool` on your desktop, and simply wait. If you run the compression tool and you ran Steam ROM Manager previously, you need to re-run Steam ROM Manager after compression to update your shortcuts. 

However, managing multi-track games requires a different process. You can create a playlist file (M3U) and place all of your tracks in this file. After creating the playlist file, use it to launch your game and when the time comes to switch discs, you can use the various emulator quick-menus to seamlessly move onto the next disc. You can view the hotkeys for the various quick-menus here: https://github.com/dragoonDorise/EmuDeck/wiki/Hotkeys. 

This section will go over how to create a playlist file, but guides to manage those within Steam ROM Manager and EmulationStation-DE can be found on their respective pages. Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Steam-ROM-Manager#how-to-hide-an-entry-in-steam-rom-manager, on how to hide multiple disc entries in Steam ROM Manager. Refer to https://github.com/dragoonDorise/EmuDeck/wiki/EmulationStation-DE#how-to-manage-multiple-discs, on how to manage multiple disc entries in EmulationStation-DE.

In addition to playlist files, Playstation 1 can use PBP files, which compresses multiple discs into one file. For instructions, jump to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#method-2-creating-a-pbp-file-for-psx-only. 

**Important:** 

* PCSX2 does not support M3U files. 
* Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Steam-ROM-Manager#how-to-hide-an-entry-in-steam-rom-manager, on how to hide multiple disc entries in Steam ROM Manager. 
* Refer to https://github.com/dragoonDorise/EmuDeck/wiki/EmulationStation-DE#how-to-manage-multiple-discs, on how to manage multiple disc entries in EmulationStation-DE.


***

### Method 1: Create an M3U File

When it comes time to switch discs, various emulators have an option or a button to switch from one disc to the next. An M3U file allow you to manage ROMS with multiple discs and continue playing without any hiccup. 

Fortunately these M3U files are easy to create. 

**Here's How:**

1. In your ROM folder, right click, click `Create New Text File`
2. Name it `[gamename].m3u`
3. Right click the text file, click `Open with Kate`
4. Place the full file name of each ROM disc including the file extension on a separate line
   * Example (Using D2 for the Dreamcast):
      * Folder: <img src="https://user-images.githubusercontent.com/108900299/211213411-713804bb-8d96-4b21-9b0a-afd40d461d3b.png" height="300">
      * M3U File: <img src="https://user-images.githubusercontent.com/108900299/211213427-05c57715-8bc5-443d-9824-8ae410bc6859.png" height="300">
5. Save and close out of the text file
6. From now on, you can treat the M3U as the game file, and play the respective ROM discs by running the newly created M3U file through one of EmuDeck's included front-ends: Steam Shortcuts created by Steam ROM Manager or EmulationStation-DE, or by running the emulator directly
   * Steam ROM Manager:
        * Steam ROM Manager will still parse all of your discs in addition to the M3U file. To solve this, you can hide each disc entry, and only allow Steam ROM Manager to parse the M3U file
             * How to hide discs in Steam ROM Manager: https://github.com/dragoonDorise/EmuDeck/wiki/Steam-ROM-Manager#how-to-hide-an-entry-in-steam-rom-manager
    * EmulationStation-DE:
        * EmulationStation-DE will display all of your discs in addition to the M3U file. You can either hide the discs and only display the M3U or use one of EmulationStation-DE's workarounds to only display the M3U
             * How to hide discs or learn about EmulationStation-DE's workarounds: https://github.com/dragoonDorise/EmuDeck/wiki/EmulationStation-DE#how-to-manage-multiple-discs


Watch the following GIF for a visual: 

<img src="https://user-images.githubusercontent.com/108900299/193983784-20703e94-a2ae-4a61-9869-af527d7cbdc6.gif" height="400">

***

### Method 2: Create a PBP file (for PSX only)

For Playstation 1 specifically, you can convert your multi-disc games to a single `.pbp` file.

Refer to this Reddit guide for instructions: https://www.reddit.com/r/miniSNESmods/comments/7nx6z3/guide_how_to_convert_psx_multiple_discs_game_in/

**Caveat:** PBP is  a lossy compression of audio and video tracks

***

# Managing Emulators and Tools
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#table-of-contents)

***

## How to Swap out AppImages and Binaries
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/file-management#table-of-contents)

**Supported Emulators/Tools**

* Cemu (Swap out its EXE)
  * Executable Location: `Emulation/roms/wiiu/cemu.exe`
  * Download Link: https://github.com/cemu-project/Cemu
* EmulationStation-DE
  * Executable Location: `Emulation/tools/EmulationStation-DE-x64_SteamDeck.AppImage`
  * Download Link: https://gitlab.com/es-de/emulationstation-de/-/packages/
* PCSX2-QT
  * Executable Location: `/home/deck/Applications/pcsx2-Qt.AppImage`
  * Download Link: https://pcsx2.net/downloads/#nightly-anchor
* Ryujinx
  * Executable Location: `/home/deck/Applications/publish/Ryujinx`
  * Download Link: https://github.com/Ryujinx/release-channel-master/releases
* Steam ROM Manager
  * Executable Location: `Emulation/tools/srm/Steam-ROM-Manager.AppImage`
  * Download Link: https://github.com/SteamGridDB/steam-rom-manager/releases
* Vita3K
  * Executable Location: `/home/deck/Applications/Vita3K/Vita3K`
* Yuzu
  * Executable Location: `/home/deck/Applications/yuzu.AppImage`
  * Download Link: https://github.com/yuzu-emu/yuzu-mainline/releases

Sometimes, when an emulator updates, there can be regressions for certain games or bugs that break the emulator temporarily. You can downgrade to a previous version by replacing the files in `/home/deck/Applications`. Additionally for Yuzu, you can also use this feature to download the `Early Access` version of Yuzu. 

You do not have to match the original name to Yuzu, which may help with keeping track of which versions you have installed. As long as your replaced file retains the original emulator's name, you can add whatever string of characters after the emulator name. For example, `Yuzu1180.AppImage`, allows you to record your current version number and still works properly with EmuDeck's integrations. 

**Here's How:**

1. Download the version of the emulator you would like to use, from the list above. 
2. Open the respective emulator location, using the list above.
3. Rename or delete the original emulator file.
   1. Rename it so it can be distinguished from your downloaded file (`Yuzu` to `Yauzu` or add a `.bak` to the end of the file extension) 
4. Right click the newly downloaded emulator, click `Properties`, click `Permissions`, check `Is executable`. 

Watch the following GIF for a visual (Yuzu is being used as an example in this GIF):

<img src="https://github.com/rawdatafeel/Emudeck-GIFS/blob/3c461f555ed3eb882e2ee1273a53429ae3fda486/GIFs/Swapping%20out%20AppImages%20and%20Binaries.gif" height="400">

***



