# Retroarch is an open source and cross platform frontend/framework for emulators.

Website: https://www.retroarch.com/

Github: https://github.com/libretro/RetroArch

Retroarch's Wiki: https://docs.libretro.com/

Retroarch's FAQ: https://www.retroarch.com/?page=faq

***

# Table of Contents

1. [Getting Started with Retroarch](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#getting-started-with-retroarch)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#configuration)
      - [Updating Retroarch and its Cores](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#updating-retroarch-and-its-cores)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#hotkeys)
      - [List of Retroarch Cores Used by Emudeck](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#list-of-retroarch-cores-used-by-emudeck)
2. [Retroarch Tips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#retroarch-tips-and-tricks)      
      - [How to Change Shaders in Retroarch](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#how-to-change-shaders-in-retroarch)

***

# Getting Started with Retroarch
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

Config Location: 
* `/home/deck/.var/app/org.libretro.RetroArch`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

***

## Updating Retroarch and its Cores
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

### Updating Retroarch

* Use `Discover` (Shopping Bag icon) to update Retroarch

### Updating Retroarch Cores

1. Open `Retroarch`
2. Open the `Main Menu`
3. Scroll down and select `Online Updater`
4. Select `Update Installed Cores`

**Visual Reference:** <img src="https://github.com/rawdatafeel/Emudeck-GIFS/blob/38f8243de29195d6390802226c9356118fb31ae0/GIFs/How%20to%20Update%20Retroarch%20Cores.gif" height="300">

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

| Hotkeys            | Retroarch          |
|--------------------|--------------------|
| Menu               | `L3` + `R3`        |
| Exit               | `Select` + `Start` |
| Pause/Unpause      | `Select` + `A`     |
| Fast Forward       | `Select` + `R2`    |
| Save State         | `Select` + `R1`    |
| Load State         | `Select` + `L1`    |
| Swap Screens (NDS) | `R2`               |

***

## List of Retroarch Cores Used by EmuDeck
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

| System                    | Folder Name             | Emulator                             | File Format                                                                               | BIOS Files                                                                                                                                                                                                                                 |
| ------------------------- | ----------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Atari 2600                | atari2600               | Retroarch Stella core                | .7z .a26 .bin .zip                                                                        |                                                                                                                                                                                                                                            |
| Atari Lynx                | lynx                    | Retroarch Beetle Lynx core           | .7z .lnx .bin .zip                                                                        |                                                                                                                                                                                                                                            |
| Doom                      | doom                    | Retroarch PrBoom core                | .wad .iwad .pwad                                                                          | prboom.wad                                                                                                                                                                                                                                 |
| Final Burn Neo            | fbneo                   | Retroarch Fbn core                   | .zip .7z                                                                                  | Bioses will be searched through 3 folders :<br>\* the folder of the current romset<br>\* the Emulation/bios/fbneo/<br>\* the Emulation/bios/                                                                                               |
| Mame 2003 Plus            | mame2003                | Retroarch Mame 2003 Plus core        | .zip                                                                                      |                                                                                                                                                                                                                                            |
| Mame 2010                 | mame2010                | Retroarch Mame 2010 core             | .zip                                                                                      |                                                                                                                                                                                                                                            |
| mame-current              | mame                    | Retroarch Mame Current core          | .zip                                                                                      |                                                                                                                                                                                                                                            |
| Mame (Standalone)         | arcade                  | MAME                                 | .zip .chd                                                                                 | Bioses will be searched through 3 folders :<br>\* the Emulation/roms/arcade/ folder<br>\* the Emulation/bios/mame/<br>\* the Emulation/bios/<br>EmulationStation-DE will ONLY work with the bios in the arcade folder.                     |
| Microsoft Xbox            | xbox                    | Xemu                                 | .iso (xiso formatted)                                                                     | Emulation/bios:<br>mcpx\_1.0.bin<br>modified retail "COMPLEX 4627" BIOS                                                                                                                                                                    |
| NEC TurboGrafx-16         | tg16, pcengine (SRM)    | Retroarch Beetle PCE                 | .pce,.cue, .ccd, .iso, .img, .bin, .chd                                                   | syscard1.pce, syscard2.pce, syscard3.pce, gexpress.pce                                                                                                                                                                                     |
| NEC TurboGrafx-16 CD      | tg-cd, pcenginecd (SRM) | Retroarch Beetle PCE                 | .pce,.cue, .ccd, .iso, .img, .bin, .chd                                                   | syscard1.pce, syscard2.pce, syscard3.pce, gexpress.pce                                                                                                                                                                                     |
| Neo Geo Pocket & Color    | ngp                     | Retroarch Beetle NeoPop              | .7z .ngp .ngc .bin .zip                                                                   |                                                                                                                                                                                                                                            |
| Nintendo 3DS              | 3ds                     | Citra                                | .3ds .3dsx .app .axf .cii .cxi .elf<br>.cia(FOR INSTALL ONLY - DO NOT PUT IN ROMS FOLDER) | aes\_keys required for encrypted rom types                                                                                                                                                                                                 |
| Nintendo 64               | n64                     | Retroarch Mupen64plus-Next           | .7z .bin .n64 .ndd .u1 .v64 .z64 .zip                                                     |                                                                                                                                                                                                                                            |
| Nintendo DS               | nds                     | Retroarch melonDS core               | .7z .nds .zip                                                                             | bios7.bin<br>bios9.bin<br>firmware.bin                                                                                                                                                                                                     |
| Nintendo GameBoy          | gb                      | Retroarch Gambatte core              | .7z .gb .dmg .zip                                                                         |                                                                                                                                                                                                                                            |
| Nintendo GameBoy Advance  | gba                     | Retroarch mGBA core                  | .7z .gba .zip                                                                             |                                                                                                                                                                                                                                            |
| Nintendo GameBoy Color    | gbc                     | Retroarch Gambatte core              | .7z .gb .gbc .dmg .zip                                                                    |                                                                                                                                                                                                                                            |
| Nintendo GameCube         | gc or gamecube          | Dolphin Standalone                   | .ciso .dol .elf .gcm .gcz .iso .nkit .iso .rvz .wad .wia .wbfs                            |                                                                                                                                                                                                                                            |
| Nintendo NES              | nes                     | Retroarch Nestopia core              | .7z .nes .fds .unf .unif .zip                                                             |                                                                                                                                                                                                                                            |
| Nintendo PrimeHack        | primehacks              | PrimeHack (Metroid Prime specific)   | .ciso .dol .elf .gcm .gcz .iso .json .nkit.iso .rvz .wad .wia .wbfs                       |                                                                                                                                                                                                                                            |
| Nintendo Switch           | switch                  | Ryujinx                              | .kp .nca .nro .nso .nsp .xci .nsz                                                         | Prod Keys go in Emulation/bios/ryujinx/keys<br>firmware installation required                                                                                                                                                              |
| Nintendo Switch           | switch                  | Yuzu                                 | .kp .nca .nro .nso .nsp .xci                                                              | Prod Keys go in Emulation/bios/yuzu/keys<br>Firmware files go in Emulation/bios/yuzu/firmware                                                                                                                                              |
| Nintendo Wii              | wii                     | Dolphin Standalone                   | .ciso .dol .elf .gcm .gcz .iso .json .nkit.iso .rvz .wad .wia .wbfs                       |                                                                                                                                                                                                                                            |
| Nintendo Wii U            | wiiu/roms               | Cemu                                 | .rpx .wud .wux .elf .iso .wad                                                             | Title keys required for encrypted rom types.<br>Keys go in Emulation/roms/wiiu/keys.txt                                                                                                                                                    |
| Sega 32X                  | sega32x                 | Retroarch PicoDrive core             | .7z .32x .bin .zip                                                                        |                                                                                                                                                                                                                                            |
| Sega CD                   | segacd                  | Retroarch Genesis Plus GX core       | .7z .32x .cue .chd .iso .zip                                                              | bios\_CD\_E.bin<br>bios\_CD\_U.bin<br>bios\_CD\_J.bin                                                                                                                                                                                      |
| Sega Dreamcast            | dreamcast               | Retroarch FlyCast Core               | .cdi .chd .cue .gdi                                                                       | dc/dc\_boot.bin (requires subfolder called dc!)                                                                                                                                                                                            |
| Sega Game Gear            | gamegear                | Retroarch Genesis Plus GX core       | .7z .gg .zip                                                                              |                                                                                                                                                                                                                                            |
| Sega Genesis / Mega Drive | genesis                 | Retroarch Genesis Plus GX core       | .7z .gen .md .smd .zip                                                                    |                                                                                                                                                                                                                                            |
| Sega Genesis Widescreen   | genesiswide             | Retroarch Genesis Plus GX Wide core  | .7z .gen .md .smd .zip                                                                    |                                                                                                                                                                                                                                            |
| Sega Master System        | mastersystem            | Retroarch Genesis Plus GX core       | .7z .gen .sms .zip                                                                        |                                                                                                                                                                                                                                            |
| Sega Saturn               | saturn                  | Retroarch Beetle Saturn core         | .7z .cue .iso .chd .zip                                                                   | sega\_101.bin<br>mpr-17933.bin                                                                                                                                                                                                             |
| Sega Saturn               | saturn                  | Retroarch Yabause core               | .7z .cue .iso .chd .zip                                                                   | sega\_101.bin<br>mpr-17933.bin                                                                                                                                                                                                             |
| Sony Playstation          | psx                     | DuckStation Standalone               | .cue .chd .ecm .iso .m3u .mds .pbp                                                        | Bios files are required. Here is an example set.<br>There are many like it:<br><br>scph5500.bin<br>scph5501.bin<br>scph5502.bin                                                                                                            |
| Sony Playstation          | psx                     | <br>Retroarch Beetle HW core         | .cue .chd .ecm .iso .m3u .mds .pbp                                                        | Bios files are required. Here is an example set.<br>There are many like it:<br><br>scph5500.bin<br>scph5501.bin<br>scph5502.bin                                                                                                            |
| Sony Playstation          | psx                     | Retroarch SwanStation core           | .cue .chd .ecm .iso .m3u .mds .pbp                                                        | Bios files are required. Here is an example set.<br>There are many like it:<br><br>scph5500.bin<br>scph5501.bin<br>scph5502.bin                                                                                                            |
| Sony Playstation 2        | ps2                     | PCSX2 -QT                            | .bin .chd .cso .dump .gz .img .iso .mdf .nrg                                              | Bios files are required. Here is an example set.<br>There are many like it:<br>SCPH-70004\_BIOS\_V12\_EUR\_200.BIN<br>SCPH-70004\_BIOS\_V12\_EUR\_200.EROM<br>SCPH-70004\_BIOS\_V12\_EUR\_200.ROM1<br>SCPH-70004\_BIOS\_V12\_EUR\_200.ROM2 |
| Sony Playstation 3        | ps3                     | RPCS3                                | /PS3\_GAME/USRDIR/eboot.bin<br>also you can install .pkg files in RPCS3                   | Firmware installation in the Emulator is required.                                                                                                                                                                                         |
| Sony Playstation Portable | psp                     | PPSSPP Standalone                    | .elf .cso .iso .pbp .prx                                                                  | Standalone PPSSPP does not require anything special.                                                                                                                                                                                       |
| Sony Playstation Portable | psp                     | <br>PPSSPP Retroarch core            | .7z .elf .cso .iso .pbp .prx                                                              | The retroarch core requires ppsspp.zip in the bios folder.<br>You can obtain it from within RetroArch's downloader.                                                                                                                        |
| Super Nintendo            | snes                    | Retroarch Snes9x Current core        | .7z .bs .fig .sfc .smc .swx .zip                                                          |                                                                                                                                                                                                                                            |
| Super Nintendo Widescreen | sneshd                  | Retroarch bsnes hd beta Current core | .7z .bs .fig .sfc .smc .swx .zip                                                          |                                                                                                                                                                                                                                            |
| Wonderswan & Color        | wonderswan              | Retroarch Beetle Cygne core          | .7z .pc2 .ws .wsc .zip                                                                    |                                                                                                                                                                                                                                            |


***

# Retroarch Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

***

## How to Change Shaders in Retroarch
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

Load content that has a shader applied automatically. Go to the quick menu via both sticks in retroarch. from there, navigate to shaders.
![image](https://user-images.githubusercontent.com/1683513/174447565-be119f1e-38a3-4297-9248-ae3fcc48ee0f.png)
in shaders find remove, and select it.
![image](https://user-images.githubusercontent.com/1683513/174447588-6390f58b-2606-4f10-9935-3f82acbf3ad1.png)
hit the button that says remove content directory preset
![image](https://user-images.githubusercontent.com/1683513/174447596-38bc3c39-d667-4c5a-8b06-8cc8c3b9505b.png)
close retroarch, reload content. no shaders applied (yes it's hard to see, but no more lcd squares)
![image](https://user-images.githubusercontent.com/1683513/174447652-b4ca78d1-7b5a-4ae9-b3f9-120a5b16f3cc.png)

Conversely in that same shader menu - if you want to set up a different shader you would make the changes and apply them. When satistified you go to save:
![image](https://user-images.githubusercontent.com/1683513/174447945-3929b8d0-cb9f-45f8-9e15-18d172703cd7.png)
the order they are listed in is the order they take precedence, from most general to most specific.
1. Global = Everything.
1. Core = Anything run by a specfic cores.
1. Content Directory = Any rom in a specific directory. *these are used for the emudeck applied shaders.
1. Game = that specific rom.

As you get lower in this list it takes precedence, so if you do nothing but set a core shader preset, it will  not override the content directory preset already applied.


***