# Retroarch is an open source and cross platform frontend/framework for emulators.

Website: https://www.retroarch.com/

Github: https://github.com/libretro/RetroArch

Retroarch Wiki: https://docs.libretro.com/

Retroarch FAQ: https://www.retroarch.com/?page=faq

***

# Table of Contents

1. [Getting Started with Retroarch](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#getting-started-with-retroarch)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#configuration)
      - [Launching and Updating Retroarch and its Cores](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#launching-and-updating-retroarch-and-its-cores)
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

* Config Location: `/home/deck/.var/app/org.libretro.RetroArch`
* Storage: `/Emulation/storage/retroarch`
  * Contains: `cheats`
* ROMs: Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Retroarch#list-of-retroarch-cores-used-by-emudeck for a full list of Retroarch folders. 
* BIOS `/Emulation/roms/bios`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

### Works With
* Steam Rom Manager
* EmulationStation-DE

***

## Launching and Updating Retroarch and its Cores
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

**Launching Retroarch in Desktop Mode**

* Launch `RetroArch` from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
* Launch the script from `/Emulation/tools/launchers`, `retroarch.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam Rom Manager`

**Updating Retroarch**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Updating Retroarch Cores**

1. Open `Retroarch`
2. Open the `Main Menu`
3. Scroll down and select `Online Updater`
4. Select `Update Installed Cores`

**Visual Reference:** <img src="https://github.com/rawdatafeel/Emudeck-GIFS/blob/ce5601424c16b85d3a2a92b3266374d0793eb73e/GIFs/How%20to%20Update%20Retroarch%20Cores.gif" height="300">

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

|       Hotkeys      |        Retroarch        |
|:------------------:|:-----------------------:|
| Menu               | `L3` + `R3`             |
| Exit               | `Select` + `Start `     |
| Pause/Unpause      | `Select + A`            |
| Fast Forward       | `Select` + `R2`         |
| Rewind             | `Select` + `L1`         |
| Save State         | `Select` + `R1`         |
| Load State         | `Select` + `L1`         |
| Next Save Slot     | `Select` + `DPAD Right` |
| Previous Save Slot | `Select` + `DPAD Left`  |
| Toggle Runahead    | `Select` + `DPad Up`    |
| Toggle FPS Display | `Select` + `X`          |
| Screenshot         | `Select` + `B`          |
| Swap Screens (NDS) | `R2`                    |

**Note:** Screenshots are saved in: `/home/deck/.var/app/org.libretro.RetroArch/config/retroarch/screenshots`


***

## List of Retroarch Cores Used by EmuDeck
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)

| Console/System            | Folder Name             | Retroarch Core                 | Libretro Page                                                                                | File Types                              | BIOS Files                                                                                                         |
|---------------------------|-------------------------|--------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Atari 2600                | atari2600               | Retroarch Stella               | https://docs.libretro.com/library/stella/                                                    | .7z .a26 .bin .zip                      |                                                                                                                    |
| Atari Lynx                | lynx                    | Retroarch Stella               | https://docs.libretro.com/library/handy/                                                     | .7z .lnx .bin .zip                      |                                                                                                                    |
| Doom                      | doom                    | Retroarch PrBoom               | https://docs.libretro.com/library/prboom/                                                    | .wad .iwad .pwad                        | prboom.wad                                                                                                         |
| Final Burn Neo            | fbneo                   | Retroarch Fbneo                | https://docs.libretro.com/library/fbneo/                                                     | .zip .7z                                | BIOS will be searched through 3 folders: 1) folder of the current romset 2) Emulation/bios/fbneo 3) Emulation/bios |
| MAME 2003 Plus            | mame2003                | Retroarch Mame 2003 Plus       | https://docs.libretro.com/library/mame2003_plus/                                             | .zip                                    |                                                                                                                    |
| MAME 2010                 | mame2010                | Retroarch Mame 2010            | https://docs.libretro.com/library/mame_2010/                                                 | .zip                                    |                                                                                                                    |
| MAME Current              | mame                    | Retroarch Mame Current         | https://docs.libretro.com/development/cores/core-specific/mame/                              | .zip                                    |                                                                                                                    |
| NEC TurboGrafx-16         | tg16, pcengine (SRM)    | Retroarch Beetle PCE           | https://docs.libretro.com/library/beetle_pce_fast/                                           | .pce,.cue, .ccd, .iso, .img, .bin, .chd | syscard1.pce, syscard2.pce, syscard3.pce, gexpress.pce                                                             |
| NEC TurboGrafx-CD         | tg-cd, pcenginecd (SRM) | Retroarch Beetle PCE           | https://docs.libretro.com/library/beetle_pce_fast/                                           | .pce,.cue, .ccd, .iso, .img, .bin, .chd | syscard1.pce, syscard2.pce, syscard3.pce, gexpress.pce                                                             |
| Neo Geo Pocket & Color    | ngp                     | Retroarch Beetle NeoPop        | https://docs.libretro.com/library/beetle_neopop/                                             | .7z .ngp .ngc .bin .zip                 |                                                                                                                    |
| Nintendo 64               | n64                     | Retroarch Mupen64plus-Next     | https://docs.libretro.com/library/mupen64plus/                                               | .7z .bin .n64 .ndd .u1 .v64 .z64 .zip   |                                                                                                                    |
| Nintendo DS               | nds                     | Retroarch melonDS              | https://docs.libretro.com/library/melonds/                                                   | .7z .nds .zip                           | bios7.bin, bios9.bin, firmware.bin                                                                                 |
| Nintendo GameBoy          | gb                      | Retroarch Gambatte             | https://docs.libretro.com/library/gambatte/                                                  | .7z .gb .dmg .zip                       |                                                                                                                    |
| Nintendo GameBoy Advance  | gba                     | Retroarch mGBA core            | https://docs.libretro.com/library/mgba/                                                      | .7z .gba .zip                           |                                                                                                                    |
| Nintendo GameBoy Color    | gbc                     | Retroarch Gambatte             | https://docs.libretro.com/library/gambatte/                                                  | .7z .gb .gbc .dmg .zip                  |                                                                                                                    |
| Nintendo NES              | nes                     | Retroarch Nestopia             | https://docs.libretro.com/library/mesen/                                                     | .7z .nes .fds .unf .unif .zip           |                                                                                                                    |
| Sega 32X                  | sega32x                 | Retroarch PicoDrive            | https://docs.libretro.com/library/picodrive/                                                 | .7z .32x .bin .zip                      |                                                                                                                    |
| Sega CD                   | segacd                  | Retroarch Genesis Plus GX      | https://docs.libretro.com/library/genesis_plus_gx/                                           | .7z .32x .cue .chd .iso .zip            | bios_CD_E.bin, bios_CD_U.bin, bios_CD_J.bin                                                                        |
| Sega Dreamcast            | dreamcast               | Retroarch FlyCast              | https://docs.libretro.com/library/flycast/                                                   | .cdi .chd .cue .gdi                     | dc/dc_boot.bin (requires subfolder: `/Emulation/bios/dc`)                                                          |
| Sega Game Gear            | gamegear                | Retroarch Genesis Plus GX      | https://docs.libretro.com/library/genesis_plus_gx/                                           | .7z .gg .zip                            |                                                                                                                    |
| Sega Genesis / Mega Drive | genesis                 | Retroarch Genesis Plus GX      | https://docs.libretro.com/library/genesis_plus_gx/                                           | .7z .gen .md .smd .zip                  |                                                                                                                    |
| Sega Genesis Widescreen   | genesiswide             | Retroarch Genesis Plus GX Wide | https://www.libretro.com/index.php/genesis-plus-gx-wide-now-available-for-libretroretroarch/ | .7z .gen .md .smd .zip                  |                                                                                                                    |
| Sega Master System        | mastersystem            | Retroarch Genesis Plus GX      | https://docs.libretro.com/library/emux_sms/#sega-master-system-mark-iii                      | .7z .gen .sms .zip                      |                                                                                                                    |
| Sega Saturn               | saturn                  | Retroarch Beetle Saturn        | https://docs.libretro.com/library/beetle_saturn/                                             | .7z .cue .iso .chd .zip                 | sega_101.bin, mpr-17933.bin                                                                                        |
| Sega Saturn               | saturn                  | Retroarch Yabause              | https://docs.libretro.com/library/yabause/                                                   | .7z .cue .iso .chd .zip                 | saturn_bios.bin                                                                                                    |
| Sony Playstation          | psx                     | Retroarch Beetle HW            | https://docs.libretro.com/library/beetle_psx/                                                | .cue .chd .ecm .iso .m3u .mds .pbp      | Example Set: scph5500.bin, scph5501.bin, scph5502.bin                                                              |
| Sony Playstation          | psx                     | Retroarch Swanstation          | https://www.libretro.com/index.php/category/swanstation/                                     | .cue .chd .ecm .iso .m3u .mds .pbp      | Example Set: scph5500.bin, scph5501.bin, scph5502.bin                                                              |
| Sony Playstation Portable | psp                     | Retroarch PPSSPP               | https://docs.libretro.com/library/ppsspp/                                                    | .7z .elf .cso .iso .pbp .prx            | The retroarch core requires ppsspp.zip in the bios folder. You can obtain it from within RetroArch's downloader.   |
| Super Nintendo            | snes                    | Retroarch Snes9x               | https://docs.libretro.com/library/snes9x/                                                    | .7z .bs .fig .sfc .smc .swx .zip        |                                                                                                                    |
| Super Nintendo Widescreen | sneshd                  | Retroarch bsnes hd beta        | https://github.com/DerKoun/bsnes-hd                                                          | .7z .bs .fig .sfc .smc .swx .zip        |                                                                                                                    |
| Wonderswan & Color        | wonderswan              | Retroarch Beetle Cygne         | https://docs.libretro.com/library/beetle_cygne/                                              | .7z .pc2 .ws .wsc .zip                  |                                                                                                                    |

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