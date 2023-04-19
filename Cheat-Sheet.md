# The Cheat Sheet is Your Tool to Success.

***

# Cheat Sheet Table of Contents

1. [Cheat Sheets](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheets)
      - [How to Use the Cheat Sheets](#how-to-use-the-cheat-sheets)
      - [Arcade Cheat Sheet](#arcade-cheat-sheet)
      - [Atari Cheat Sheet](#atari-cheat-sheet)
      - [Microsoft Cheat Sheet](#microsoft-cheat-sheet)
      - [Miscellaneous Systems Cheat Sheet](#miscellaneous-systems-cheat-sheet)
         * Includes: 3DO, EasyRPG, Neo Geo, Pico-8, TurboGrafx, and Wonderswan
      - [Nintendo Cheat Sheet](#nintendo-cheat-sheet)
      - [Personal Computers Cheat Sheet](#personal-computers-cheat-sheet)
      - [Sega Cheat Sheet](#sega-cheat-sheet)
      - [Sony Cheat Sheet](#sony-cheat-sheet)

***

# Cheat Sheets
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

***

## How to Use the Cheat Sheets
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)


* BIOS files go directly into the `Emulation/bios` folder. **Do not** make or use any additional folders unless otherwise specified on the charts below
* If the BIOS box contains: `N/A`, BIOS files are not required to play the respective system
* The chart can be scrolled horizontally
* In many cases, BIOS names are case sensitive. Match the casing to the `BIOS` column in the chart 
* In some cases, BIOS must be named a specific way. Match the file name to the `BIOS` column in the chart
* To distinguish from RetroArch cores, standalone emulators are indicated in bold and are written with: `(Standalone)` 
* If you are on a computer, press `CTRL` + `F` or `CMD` + `F` together to search the chart 
   * <img src="https://user-images.githubusercontent.com/108900299/215289134-a79b8b74-2317-4128-a1d6-4e51fe046b88.png" height="300">


***

***

## Arcade Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

|     Console/System     | Folder Name |                        Retroarch Core (Click for Libretro Article)                        |      File Types      |                                                                                                      BIOS Files                                                                                                     |
|:----------------------:|:-----------:|:-----------------------------------------------------------------------------------------:|:--------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|     Final Burn Neo     |    fbneo    |            [Retroarch FinalBurn Neo](https://docs.libretro.com/library/fbneo/)            |       .zip  .7z      |               BIOS will be searched through 3 folders: `Emulation/roms/arcade/` `Emulation/bios/mame/` `Emulation/bios/` EmulationStation-DE will ONLY work with the BIOS in `Emulation/roms/arcade/`               |
|     MAME 2003 Plus     |   mame2003  |        [Retroarch MAME 2003 Plus](https://docs.libretro.com/library/mame2003_plus/)       |         .zip         |                                                                                                         N/A                                                                                                         |
|        MAME 2010       |   mame2010  |            [Retroarch MAME 2010](https://docs.libretro.com/library/mame_2010/)            |         .zip         |                                                                                                         N/A                                                                                                         |
|      MAME Current      |     mame    | [Retroarch MAME Current](https://docs.libretro.com/development/cores/core-specific/mame/) |         .zip         |                                                                                                         N/A                                                                                                         |
|    **MAME (Standalone)**   |    arcade   |                        [**MAME (Standalone)**](https://www.mamedev.org/)                       |      .zip   .chd     | BIOS will be searched through 3 folders: <br> `Emulation/roms/arcade/` <br> `Emulation/bios/mame/` <br> `Emulation/bios/` <br> EmulationStation-DE will ONLY work with the BIOS in `Emulation/roms/arcade/` folder. |
| Neo Geo Pocket & Color |     ngp     |        [Retroarch Beetle NeoPop](https://docs.libretro.com/library/beetle_neopop/)        | .7z  .ngp  .ngc .zip |                                                                                                         N/A                                                                                                         |

***

## Atari Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

| Console/System | Folder Name |               Retroarch Core (Click for Libretro Article)               |        File Types        |   BIOS Files   |
|:--------------:|:-----------:|:-----------------------------------------------------------------------:|:------------------------:|:--------------:|
| Atari 2600     | atari2600   | [Retroarch Stella](https://docs.libretro.com/library/stella/)           | .7z .a26   .bin   .zip   | N/A            |
| Atari Lynx     | lynx        | [Retroarch Beetle Lynx](https://docs.libretro.com/library/beetle_lynx/) | .7z   .lnx   .bin   .zip | `lynxboot.img` |

***

## Microsoft Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

|         Console/System         |    Folder Name    |  Emulator (Click for Link) |       File Types      |                                  BIOS Files                                 |
|:------------------------------:|:-----------------:|:--------------------------:|:---------------------:|:---------------------------------------------------------------------------:|
| Microsoft Xbox                 | xbox              | [**Xemu (Standalone)**](https://xemu.app/)  | .iso (xiso formatted) | `mcpx_1.0.bin`  modified retail COMPLEX 4627 BIOS:  `Complex_4627v1.03.bin` |
| Microsoft Xbox 360             | xbox360/roms      | [**Xenia (Standalone)**](https://xenia.jp/) | .iso                  | N/A                                                                         |
| Microsoft Xbox 360 Live Arcade | xbox360/roms/xbla | [**Xenia (Standalone)**](https://xenia.jp/) | No file extension     | N/A                                                                         |

***

## Miscellaneous Systems Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

|     Console/System     |    Folder Name    |                 Retroarch Core (Click for Libretro Article)                 |                      File Types                      |                            BIOS Files                           |
|:----------------------:|:-----------------:|:---------------------------------------------------------------------------:|:----------------------------------------------------:|:---------------------------------------------------------------:|
|           3DO          |        3do        |         [Retroarch Opera](https://docs.libretro.com/library/opera/)         |               .iso .chd `.cue and bin`               |                          `panafz1.bin`                          |
|         EasyRPG        |      easyrpg      |       [Retroarch EasyRPG](https://docs.libretro.com/library/easyrpg/)       |                     .ldb .easyrpg                    |                               N/A                               |
|    NEC TurboGrafx-16   |   tg16, pcengine  |  [Retroarch Beetle PCE](https://docs.libretro.com/library/beetle_pce_fast/) | .pce  `.cue and .bin`  .ccd  .iso   .img  .bin  .chd | `syscard1.pce`   `syscard2.pce`   `syscard3.pce` `gexpress.pce` |
|  NEC TurboGrafx-16 CD  | tg-cd, pcenginecd |  [Retroarch Beetle PCE](https://docs.libretro.com/library/beetle_pce_fast/) | .pce  `.cue and .bin`  .ccd  .iso   .img  .bin  .chd |   `syscard1.pce` `syscard2.pce` `syscard3.pce` `gexpress.pce`   |
| Neo Geo Pocket & Color |        ngp        | [Retroarch Beetle NeoPop](https://docs.libretro.com/library/beetle_neopop/) |                 .7z  .ngp  .ngc .zip                 |                               N/A                               |
|         Pico-8         |       pico8       |              [Retroarch Pico-8](https://github.com/Jakz/retro8)             |                   .7z .zip .p8 .png                  |                               N/A                               |
|   Wonderswan & Color   |     wonderswan    |  [Retroarch Beetle Cygne](https://docs.libretro.com/library/beetle_cygne/)  |              .7z  .pc2  .ws  .wsc  .zip              |                               N/A                               |

***

## Nintendo Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)
| System                                | Folder Name    | Emulator (Click for Link)                                                                                                 | File Format                                                                                           | BIOS Files                                                                                                                                                                                  |
|---------------------------------------|----------------|---------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nintendo 3DS                          | 3ds or n3ds    | [**Citra (Standalone)**](https://citra-emu.org/)                                                                                           | .3ds .3dsx .app .axf .cci .cxi   .elf   .cia is for INSTALL ONLY  .cia is incompatible with ES-DE/SRM | Place `aes_keys.txt` (for encrypted ROMs) in `Emulation/bios/citra/keys`                                                                                                                    |
| Nintendo 64 (Standalone)              | n64, n64dd     | [**Rosalie's Mupen GUI (Standalone)**](https://github.com/Rosalie241/RMG)                                                                  | .7z   `.bin` .n64   .ndd   .u1   .v64   .z64   .zip                                          | Nintendo 64DD BIOS (Optional): <br> * `64DD_IPL_US.n64`, `64DD_IPL_JP.n64`, `64DD_IPL_DEV.n64`                                                                                              |
| Nintendo 64                           | n64            | [Retroarch Mupen64plus-Next](https://docs.libretro.com/library/mupen64plus/)                                              | .7z   `.bin`  .n64   .ndd   .u1   .v64   .z64   .zip                                         | N/A                                                                                                                                                                                         |
| Nintendo DS (Standalone)              | nds            | [**melonDS (Standalone)**](https://melonds.kuribo64.net/)                                                                     | .nds .app                                                                                             | Nintendo DS BIOS (Optional): <br> * `bios7.bin`, `bios9.bin`, `firmware.bin` <br> Nintendo DSI BIOS (Optional): <br> * `dsi_bios9.bin`, `dsi_bios7.bin`, `dsi_firmware.bin`, `dsi_nand.bin` |
| Nintendo DS                           | nds            | [Retroarch melonDS](https://docs.libretro.com/library/melonds/)                                                           | .7z   .nds   .zip                                                                                     | `bios7.bin`   `bios9.bin`   `firmware.bin`                                                                                                                                                  |
| Nintendo GameBoy (Standalone)         | gb             | [**mGBA (Standalone)**](https://mgba.io/)                                                                                     | .7z   .gb   .dmg   .zip                                                                               | N/A                                                                                                                                                                                         |
| Nintendo GameBoy                      | gb             | [Retroarch SameBoy](https://docs.libretro.com/library/sameboy/)                                                           | .7z   .gb   .dmg   .zip                                                                               | N/A                                                                                                                                                                                         |
| Nintendo GameBoy                      | gb             | [Retroarch Gambatte](https://docs.libretro.com/library/gambatte/)                                                         | .7z   .gb   .dmg   .zip                                                                               | N/A                                                                                                                                                                                         |
| Nintendo GameBoy Advance (Standalone) | gba            | [**mGBA (Standalone)**](https://mgba.io/)                                                                                     | .7z   .gba   .zip                                                                                     | N/A                                                                                                                                                                                         |
| Nintendo GameBoy Advance              | gba            | [Retroarch mGBA](https://docs.libretro.com/library/mgba/)                                                                 | .7z   .gba   .zip                                                                                     | N/A                                                                                                                                                                                         |
| Nintendo GameBoy Color (Standalone)   | gbc            | [**mGBA (Standalone)**](https://mgba.io/)                                                                                     | .7z   .gb   .gbc   .dmg   .zip                                                                        | N/A                                                                                                                                                                                         |
| Nintendo GameBoy Color                | gbc            | [Retroarch SameBoy](https://docs.libretro.com/library/sameboy/)                                                           | .7z   .gb   .gbc   .dmg   .zip                                                                        | N/A                                                                                                                                                                                         |
| Nintendo GameBoy Color                | gbc            | [Retroarch Gambatte](https://docs.libretro.com/library/gambatte/)                                                         | .7z   .gb   .gbc   .dmg   .zip                                                                        | N/A                                                                                                                                                                                         |
| Nintendo GameCube                     | gc or gamecube | [**Dolphin (Standalone)**](https://dolphin-emu.org/)                                                                            | .ciso   .dol   .elf   .gcm   .gcz   .iso   .nkit   .iso   .rvz   .wad   .wia   .wbfs .m3u                  | N/A                                                                                                                                                                                         |
| Nintendo NES                          | nes or famicom | [Retroarch Mesen](https://docs.libretro.com/library/mesen/)                                                               | .7z   .nes   .fds   .unf   .unif   .zip                                                               | FDS (Famicom Disk System) games require a BIOS:  `disksys.rom` in `Emulation/bios`                                                                                                          |
| Nintendo NES                          | nes or famicom | [Retroarch Nestopia](https://docs.libretro.com/library/nestopia_ue/)                                                      | .7z   .nes   .fds   .unf   .unif   .zip                                                               | FDS (Famicom Disk System) games require a BIOS:  `disksys.rom` in `Emulation/bios`                                                                                                          |
| Super Nintendo                        | snes, snesna   | [Retroarch Snes9x](https://docs.libretro.com/library/snes9x/)                                                             | .7z   .bs   .fig  .sfc   .smc   .swx   .zip                                                           | N/A                                                                                                                                                                                         |
| Super Nintendo Widescreen             | sneshd         | [Retroarch bsnes hd beta](https://github.com/DerKoun/bsnes-hd)                                                            | .7z   .bs   .fig   .sfc   .smc   .swx   .zip                                                          | N/A                                                                                                                                                                                         |
| Nintendo PrimeHack                    | primehacks     | [**PrimeHack (Metroid Prime) (Standalone)**](https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime) | .ciso   .dol   .elf   .gcm   .gcz   .iso   .json   .nkit.iso   .rvz   .wad   .wia   .wbfs             | N/A                                                                                                                                                                                         |
| Nintendo Switch                       | switch         | [**Ryujinx (Standalone)**](https://ryujinx.org/)                                                                                           | .kp   .nca   .nro   .nso   .nsp   .xci   .nsz                                                         | Place `prod.keys` in:  `Emulation/bios/ryujinx/keys`   Firmware installation required through Ryujinx UI                                                                                    |
| Nintendo Switch                       | switch         | [**Yuzu (Standalone)**](https://yuzu-emu.org/)                                                                                             | .kp   .nca   .nro   .nso   .nsp   .xci                                                                | Place `prod.keys` in: `Emulation/bios/yuzu/keys`   Place `Firmware` files in: `Emulation/bios/yuzu/firmware`                                                                                |
| Nintendo Wii                          | wii            | [**Dolphin (Standalone)**](https://dolphin-emu.org/)                                                                            | .ciso   .dol   .elf   .gcm   .gcz   .iso   .json   .nkit .iso   .rvz   .wad   .wia   .wbfs .m3u             | N/A                                                                                                                                                                                         |
| Nintendo Wii U                        | `wiiu/roms`    | [**Cemu (Standalone)**](https://cemu.info/)                                                                                                | .rpx   .wud   .wux   .elf  .wad  .wua                                                         | Place `keys_txt` (for encrypted ROMs) in: `Emulation/roms/wiiu`                                                                                                                             |

***

## Personal Computers Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

***

|      System      | Folder Name |                                        Emulator                                        |                                                                  File Format                                                                 |                                    BIOS Files                                    |
|:----------------:|:-----------:|:--------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------:|
| Amiga            | amiga       | [Retroarch PUAE](https://docs.libretro.com/library/puae/)                              | .adf .adz .dms .fdi .ipf .hdf .hdz .lha .slave .info `.cue and .bin` .ccd .chd .nrg .mds .iso .uae .m3u .zip .7z                             | [Read the Libretro Wiki](https://docs.libretro.com/library/puae/)                |
| Amiga 600        | amiga600    | [Retroarch PUAE](https://docs.libretro.com/library/puae/)                              | .adf .adz .dms .fdi .ipf .hdf .hdz .lha .slave .info `.cue and .bin` .ccd .chd .nrg .mds .iso .uae .m3u .zip .7z                             | [Read the Libretro Wiki](https://docs.libretro.com/library/puae/)                |
| Amiga 1200       | amiga1200   | [Retroarch PUAE](https://docs.libretro.com/library/puae/)                              | .adf .adz .dms .fdi .ipf .hdf .hdz .lha .slave .info `.cue and .bin` .ccd .chd .nrg .mds .iso .uae .m3u .zip .7z                             | [Read the Libretro Wiki](https://docs.libretro.com/library/puae/)                |
| Amiga CD32       | amigacd32   | [Retroarch PUAE](https://docs.libretro.com/library/puae/)                              | .adf .adz .dms .fdi .ipf .hdf .hdz .lha .slave .info `.cue and .bin` .ccd .chd .nrg .mds .iso .uae .m3u .zip .7z                             | [Read the Libretro Wiki](https://docs.libretro.com/library/puae/)                |
| Amstrad CPC      | amstradcpc  | [Retroarch Caprice32](https://docs.libretro.com/library/caprice32/)                    | .7z .cdt .dsk .sna .tap                                                                                                                      | N/A                                                                              |
| Commodore 16     | c16         | [Retroarch Vice](https://docs.libretro.com/library/vice/)                              | .d64 .d71 .d80 .d81 .d82 .g64 .g41 .x64 .t64 .tap .prg .p00 .crt `.cue and .bin` .d6z .d7z .d8z .g6z .g4z .x6z .cmd .m3u .vsf .nib .nbz .zip | [Read the Libretro Wiki](https://docs.libretro.com/library/vice/)                |
| Commodore 64     | c64         | [Retroarch Vice](https://docs.libretro.com/library/vice/)                              | .d64 .d71 .d80 .d81 .d82 .g64 .g41 .x64 .t64 .tap .prg .p00 .crt `.cue and .bin` .d6z .d7z .d8z .g6z .g4z .x6z .cmd .m3u .vsf .nib .nbz .zip | [Read the Libretro Wiki](https://docs.libretro.com/library/vice/)                |
| Commodore VIC-20 | vic20       | [Retroarch Vice](https://docs.libretro.com/library/vice/)                              | .d64 .d71 .d80 .d81 .d82 .g64 .g41 .x64 .t64 .tap .prg .p00 .crt `.cue and .bin` .d6z .d7z .d8z .g6z .g4z .x6z .cmd .m3u .vsf .nib .nbz .zip | [Read the Libretro Wiki](https://docs.libretro.com/library/vice/)                |
| DOS              | dos         | [Retroarch DOSBox Pure](https://docs.libretro.com/library/dosbox_pure/)                | .zip .7z                                                                                                                                     | N/A                                                                              |
| NEC PC-98        | pc98        | [Retroarch Neko Project II Kai](https://docs.libretro.com/libraryneko_project_ii_kai/) | .d98 .zip .98d .fdi .fdd .2hd .tfd .d88 .88d .hdm .xdi .dup .cmd .hdi .thd .nhd .hdd .hdn                                                    | [Read the Libretro Wiki](https://docs.libretro.com/library/neko_project_ii_kai/) |
| Sharp X68000     | x68000      | [Retroarch PX68k](https://docs.libretro.com/library/px68k/)                            | .dim .zip .img .d8 .88d .hdm .dup .2hd .xdf .hdf .cmd .m3u                                                                                   | [Read the Libretro Wiki](https://docs.libretro.com/library/px68k/)               |
| ZX Spectrum      | zxspectrum  | [Retroarch Fuse](https://docs.libretro.com/library/fuse/)                              | .7z .tzx .tap .z80 .rzx .scl .trd .tzx .tap .z80 .zx .scl .trd .zip                                                                          | [Read the Libretro Wiki](https://docs.libretro.com/library/fuse/)                |

***

## Sega Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

|           System          |  Folder Name |                                                 Emulator (Click for Link)                                                 |                    File Format                   |                                     BIOS Files                                     |
|:-------------------------:|:------------:|:-------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------:|:----------------------------------------------------------------------------------:|
|          Sega 32X         |    sega32x   |                            [Retroarch PicoDrive](https://docs.libretro.com/library/picodrive/)                            |             .7z   .32x   .bin   .zip             |                                         N/A                                        |
|          Sega CD          |    segacd, megacd    |                      [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                      | .7z   .32x   `.cue and .bin`  .chd   .iso   .zip .m3u |                 `bios_CD_E.bin`   `bios_CD_U.bin`   `bios_CD_J.bin`                |
|       Sega Dreamcast      |   dreamcast  |                              [Retroarch FlyCast](https://docs.libretro.com/library/flycast/)                              |        .cdi   .chd  `.cue and .bin`  .gdi        | Create `dc` folder in `Emulation/bios`  Place `dc_boot.bin` in `Emulation/bios/dc` |
|       Sega Game Gear      |   gamegear   |                      [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                      |                 .7z   .gg   .zip                 |                                         N/A                                        |
| Sega Genesis / Mega Drive |    genesis, megadrive   |                      [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                      |       .7z   .gen   .md   .smd   .zip  .bin       |                                         N/A                                        |
|  Sega Genesis Widescreen  |  genesiswide | [Retroarch Genesis Plus GX](https://www.libretro.com/index.php/genesis-plus-gx-wide-now-available-for-libretroretroarch/) |        .7z   .gen   .md   .smd   .zip .bin       |                                         N/A                                        |
|     Sega Master System    | mastersystem |                      [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                      |             .7z   .gen   .sms   .zip             |                                         N/A                                        |
|        Sega Saturn        |    saturn    |                        [Retroarch Beetle Saturn](https://docs.libretro.com/library/beetle_saturn/)                        |     .7z   `.cue and .bin`  .iso   .chd   .zip    |                          `sega_101.bin`   `mpr-17933.bin`                          |
|        Sega Saturn        |    saturn    |                               [Retroarch Kronos](https://docs.libretro.com/library/kronos/)                               |     .7z   `.cue and .bin`  .iso   .chd   .zip    |                              `kronos/saturn_bios.bin`                              |
|        Sega Saturn        |    saturn    |                              [Retroarch Yabause](https://docs.libretro.com/library/yabause/)                              |     .7z   `.cue and .bin` .iso   .chd   .zip     |                                  `saturn_bios.bin`                                 |

***

## Sony Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-table-of-contents)

|           System          | Folder Name |                             Emulator (Click for Link)                             |                                                   File Format                                                   |                                                                                                             BIOS Files                                                                                                            |
|:-------------------------:|:-----------:|:---------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Sony Playstation (Standalone)          | psx         | [**DuckStation (Standalone)**](https://www.duckstation.org/)                                       | `.cue and .bin`  .chd   .ecm   .iso   .m3u   .mds   .pbp                                                        | Example Set:   `scph5500.bin` (JP)   `scph5501.bin` (US)   `scph5502.bin` (EU)                                                                                                                                                    |
| Sony Playstation          | psx         | [Retroarch Beetle HW](https://docs.libretro.com/library/beetle_psx/)              | `.cue and .bin`  .chd   .ecm   .iso   .m3u   .mds   .pbp                                                        | Example Set:   `scph5500.bin` (JP)   `scph5501.bin` (US)   `scph5502.bin` (EU)                                                                                                                                                    |
| Sony Playstation          | psx         | [Retroarch Swanstation](https://www.libretro.com/index.php/category/swanstation/) | `.cue and .bin`  .chd   .ecm   .iso   .m3u   .mds   .pbp                                                        | Example Set:   `scph5500.bin` (JP)   `scph5501.bin` (US)   `scph5502.bin` (EU)                                                                                                                                                    |
| Sony Playstation 2        | ps2         | [**PCSX2 (Standalone)**](https://pcsx2.net/)                                                       | `.bin`  .chd   .cso   .dump  .gz   .img   .iso   .mdf   .nrg                                                    | Example Set (EU Set):   `SCPH-70004_BIOS_V12_EUR_200.BIN`   `SCPH-70004_BIOS_V12_EUR_200.EROM`   `SCPH-70004_BIOS_V12_EUR_200.ROM1`   `SCPH-70004_BIOS_V12_EUR_200.ROM2` Example Set (US Set):  `SCPH-70012_BIOS_V12_USA_200.BIN` |
| Sony Playstation 3        | ps3         | [**RPCS3 (Standalone)**](https://rpcs3.net/)                                                       | * Game Folder: `/PS3_GAME/USRDIR/eboot.bin` in `Emulation/roms/ps3` <br>  * An installed pkg file through RPCS3 | * Firmware installation required through RPCS3 directly <br> * Read the [Quickstart Guide](https://rpcs3.net/quickstart) for more information                                                                                                           |
| Sony Playstation Portable (Standalone) | psp         | [**PPSSPP (Standalone)**](https://www.ppsspp.org/)                                      | .elf  .cso   .iso  .pbp   .prx                                                                                  | N/A                                                                                                                                                                                                                               |
| Sony Playstation Portable | psp         | [Retroarch PPSSPP](https://docs.libretro.com/library/ppsspp/)                     | .7z  .elf  .cso   .iso   .pbp   .prx                                                                            | The retroarch core requires `ppsspp.zip` in:  `Emulation/bios` <br>  Provided through RetroArch's downloader                                                                                                                          |
| Sony Playstation Vita     | psvita      | [**Vita3K (Standalone)**](https://vita3k.org/)                                                     | * Game Folder in `Emulation/roms/psvita/ux0` <br> * A valid installed ROM file through Vita3K                   | Firmware installation required through Vita3K directly                                                                                                                                                                            |

***