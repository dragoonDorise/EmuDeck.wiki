# The Cheat Sheet is Your Tool to Success.

***
[Retroarch Stella](https://docs.libretro.com/library/stella/)
# Table of Contents

1. [Cheat Sheets](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheets)
      - [Cheat Sheet Deluxe](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#cheat-sheet-deluxe)
      - [Retroarch Core Cheat Sheet](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#retroarch-core-cheat-sheet)
      - [Standalone Emulator Cheat Sheet](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#standalone-emulator-cheat-sheet)

***

# Cheat Sheets

***

## Cheat Sheet Deluxe
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#table-of-contents)

### The Full Package

[Jump to the Bottom](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#end)


**IMPORTANT:** 
* Files go directly into the `/Emulation/bios` folder. **Do not** make or use any additional folders unless otherwise specified on the chart below.
* If the BIOS box contains: `N/A`, that means the BIOS file is not required to play the respective system.

| System | Folder Name | Emulator | File Format | BIOS Files |
|:---:|:---:|:---:|:---:|:---:|
| Atari 2600 | atari2600 | Retroarch Stella | .7z <br>.a26 <br>.bin <br>.zip | N/A |
| Atari Lynx | lynx | Retroarch Beetle Lynx | .7z <br>.lnx <br>.bin <br>.zip | N/A |
| Doom | doom | Retroarch PrBoom | .wad <br>.iwad <br>.pwad | prboom.wad |
| Final Burn Neo | fbneo | Retroarch Fbneo | .zip <br>.7z | BIOS will be searched through 3 folders: <br>1) the folder of the current ROM Set <br>2) `Emulation/bios/fbneo/` <br>3) `Emulation/bios/` |
| MAME 2003 Plus | mame2003 | Retroarch MAME 2003 Plus | .zip | N/A |
| MAME 2010 | mame2010 | Retroarch MAME 2010 | .zip | N/A |
| MAME Current | mame | Retroarch MAME Current | .zip | N/A |
| MAME (Standalone) | arcade | MAME | .zip <br>.chd | BIOS will be searched through 3 folders: <br>1) `Emulation/roms/arcade/` <br>2) `Emulation/bios/mame/` <br>3) `Emulation/bios/` <br>Note: EmulationStation-DE will ONLY work with the BIOS,<br>in `Emulation/roms/arcade/` folder. |
| Microsoft Xbox | xbox | Xemu | .iso (xiso formatted) | `mcpx_1.0.bin` <br>modified retail `COMPLEX 4627` BIOS, `Complex_4627v1.03.bin` |
| NEC TurboGrafx-16 | tg16, pcengine (SRM) | Retroarch Beetle PCE | .pce<br>.cue and .bin <br>.ccd<br>.iso <br>.img<br>.bin<br>.chd | syscard1.pce <br>syscard2.pce<br> syscard3.pce  <br>gexpress.pce |
| NEC TurboGrafx-16 CD | tg-cd, pcenginecd (SRM) | Retroarch Beetle PCE | .pce<br>.cue and .bin <br>.ccd<br>.iso <br>.img<br>.bin<br>.chd | syscard1.pce <br>syscard2.pce<br> syscard3.pce  <br>gexpress.pce |
| Neo Geo Pocket & Color | ngp | Retroarch Beetle NeoPop | .7z <br>.ngp <br>.ngc <br>.bin <br>.zip | N/A |
| Nintendo 3DS | 3ds or n3ds | Citra | .3ds <br>.3dsx <br>.app <br>.axf <br>.cii <br>.cxi <br>.elf <br>.cia is for INSTALL ONLY<br>.cia is incompatible with ES-DE/SRM | Requires `aes_keys_text` for encrypted ROMs |
| Nintendo 64 | n64 | Retroarch Mupen64plus-Next | .7z <br>.bin <br>.n64 <br>.ndd <br>.u1 <br>.v64 <br>.z64 <br>.zip | N/A |
| Nintendo DS | nds | Retroarch melonDS | .7z <br>.nds <br>.zip | bios7.bin <br>bios9.bin <br>firmware.bin |
| Nintendo GameBoy | gb | Retroarch Gambatte | .7z <br>.gb <br>.dmg <br>.zip | N/A |
| Nintendo GameBoy Advance | gba | Retroarch mGBA | .7z <br>.gba <br>.zip | N/A |
| Nintendo GameBoy Color | gbc | Retroarch Gambatte | .7z <br>.gb <br>.gbc <br>.dmg <br>.zip | N/A |
| Nintendo GameCube | gc or gamecube | Dolphin Standalone | .ciso <br>.dol <br>.elf <br>.gcm <br>.gcz <br>.iso <br>.nkit <br>.iso <br>.rvz <br>.wad <br>.wia <br>.wbfs | N/A |
| Nintendo NES | Nintendo NES | Retroarch Nestopia | .7z <br>.nes <br>.fds <br>.unf <br>.unif <br>.zip | FDS (Famicom Disk System) games require a BIOS: <br>`disksys.rom` in `Emulation/bios` |
| Nintendo PrimeHack | primehacks | PrimeHack (Metroid Prime) | .ciso <br>.dol <br>.elf <br>.gcm <br>.gcz <br>.iso <br>.json <br>.nkit.iso <br>.rvz <br>.wad <br>.wia <br>.wbfs |  |
| Nintendo Switch | switch | Ryujinx | .kp <br>.nca <br>.nro <br>.nso <br>.nsp <br>.xci <br>.nsz | Place `Prod Keys` in:<br> `Emulation/bios/ryujinx/keys` <br>Firmware installation required through Ryujinx UI |
| Nintendo Switch | switch | Yuzu | .kp <br>.nca <br>.nro <br>.nso <br>.nsp <br>.xci | Place `Prod Keys` in:<br> `Emulation/bios/yuzu/keys` <br>Place `Firmware` files in:<br> `Emulation/bios/yuzu/firmware` |
| Nintendo Wii | wii | Dolphin Standalone | .ciso <br>.dol <br>.elf <br>.gcm <br>.gcz <br>.iso <br>.json <br>.nkit.iso <br>.rvz <br>.wad <br>.wia <br>.wbfs | N/A |
| Nintendo Wii U | `/wiiu/roms` | CEMU | .rpx <br>.wud <br>.wux <br>.elf <br>.iso <br>.wad | Place `keys_txt` (for encrypted ROMs) in:  <br>`Emulation/roms/wiiu/keys.txt` |
| Sega 32X | sega32x | Retroarch PicoDrive | .7z <br>.32x <br>.bin <br>.zip | N/A |
| Sega CD | segacd | Retroarch Genesis Plus GX | .7z <br>.32x <br>.cue and .bin <br>.chd <br>.iso <br>.zip | bios_CD_E.bin <br>bios_CD_U.bin <br>bios_CD_J.bin |
| Sega Dreamcast | dreamcast | Retroarch FlyCast | .cdi <br>.chd <br>.cue and .bin <br>.gdi | Create `dc` folder in `/Emulation/bios` <br>Place `dc_boot.bin` in `/Emulation/bios/dc` |
| Sega Game Gear | gamegear | Retroarch Genesis Plus GX | .7z <br>.gg <br>.zip | N/A |
| Sega Genesis / Mega Drive | genesis | Retroarch Genesis Plus GX | .7z <br>.gen <br>.md <br>.smd <br>.zip | N/A |
| Sega Genesis Widescreen | genesiswide | Retroarch Genesis Plus GX Wide | .7z <br>.gen <br>.md <br>.smd <br>.zip | N/A |
| Sega Master System | mastersystem | Retroarch Genesis Plus GX | .7z <br>.gen <br>.sms <br>.zip | N/A |
| Sega Saturn | saturn | Retroarch Beetle Saturn | .7z <br>.cue and .bin <br>.iso <br>.chd <br>.zip | sega_101.bin <br>mpr-17933.bin |
| Sega Saturn | saturn | Retroarch Yabause | .7z <br>.cue and .bin <br>.iso <br>.chd <br>.zip | saturn_bios.bin |
| Sony Playstation | psx | DuckStation | .cue and .bin<br>.chd <br>.ecm <br>.iso <br>.m3u <br>.mds <br>.pbp | Example Set: <br>scph5500.bin (JP) <br>scph5501.bin (US) <br>scph5502.bin (EU) |
| Sony Playstation | psx | Retroarch Beetle HW | .cue and .bin<br>.chd <br>.ecm <br>.iso <br>.m3u <br>.mds <br>.pbp | Example Set: <br>scph5500.bin (JP) <br>scph5501.bin (US) <br>scph5502.bin (EU) |
| Sony Playstation | psx | Retroarch SwanStation | .cue and .bin<br>.chd <br>.ecm <br>.iso <br>.m3u <br>.mds <br>.pbp | Example Set: <br>scph5500.bin (JP) <br>scph5501.bin (US) <br>scph5502.bin (EU) |
| Sony Playstation 2 | ps2 | PCSX2 -QT | .cue and .bin <br>.chd <br>.cso <br>.dump <br>.gz <br>.img <br>.iso <br>.mdf <br>.nrg | Example Set (EU Set): <br>SCPH-70004_BIOS_V12_EUR_200.BIN <br>SCPH-70004_BIOS_V12_EUR_200.EROM <br>SCPH-70004_BIOS_V12_EUR_200.ROM1 <br>SCPH-70004_BIOS_V12_EUR_200.ROM2<br>Example Set (US Set):<br>SCPH-70012_BIOS_V12_USA_200.BIN |
| Sony Playstation 3 | ps3 | RPCS3 | Game Folder: `/PS3_GAME/USRDIR/eboot.bin` in `/Emulation/roms/ps3`<br>An installed pkg file through RPCS3 | Firmware installation required,<br> through RPCS3 directly |
| Sony Playstation Portable | psp | PPSSPP Standalone | .elf<br>.cso <br>.iso<br>.pbp <br>.prx | N/A |
| Sony Playstation Portable | psp | PPSSPP Retroarch | .7z<br>.elf<br>.cso <br>.iso <br>.pbp <br>.prx | The retroarch core requires `ppsspp.zip` in:<br> `/Emulation/bios` <br>Provided through RetroArch's downloader |
| Sony Playstation Vita | psvita | Vita3K | Game Folder in `/Emulation/roms/psvita/ux0`<br>A valid installed ROM file through Vita3K | Firmware installation required,<br> through Vita3K directly |
| Super Nintendo | snes | Retroarch Snes9x | .7z <br>.bs <br>.fig <br>.sfc <br>.smc <br>.swx <br>.zip | N/A |
| Super Nintendo Widescreen | sneshd | Retroarch bsnes hd | .7z <br>.bs <br>.fig <br>.sfc <br>.smc <br>.swx <br>.zip | N/A |
| Wonderswan & Color | wonderswan | Retroarch Beetle Cygne | .7z <br>.pc2 <br>.ws <br>.wsc <br>.zip | N/A |

### END

[Jump to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#the-full-package)

***

## Retroarch Core Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#table-of-contents)

### Only Retroarch!

**IMPORTANT:** 
* Files go directly into the `/Emulation/bios` folder. **Do not** make or use any additional folders unless otherwise specified on the chart below.
* If the BIOS box contains: `N/A`, that means the BIOS file is not required to play the respective system.

| Console/System            | Folder Name             | Retroarch Core (Click for Libretro Article)                                                                               | File Types                              | BIOS Files                                                                                                                                                                                          |
|---------------------------|-------------------------|---------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Atari 2600                | atari2600               | [Retroarch Stella](https://docs.libretro.com/library/stella/)                                                             | .7z .a26 .bin .zip                      | N/A                                                                                                                                                                                                 |
| Atari Lynx                | lynx                    | [Retroarch Stella](https://docs.libretro.com/library/stella/)                                                             | .7z .lnx .bin .zip                      | N/A                                                                                                                                                                                                 |
| Doom                      | doom                    | [Retroarch PrBoom](https://docs.libretro.com/library/prboom/)                                                             | .wad .iwad .pwad                        | prboom.wad                                                                                                                                                                                          |
| Final Burn Neo            | fbneo                   | [Retroarch Fbneo](https://docs.libretro.com/library/fbneo/)                                                               | .zip .7z                                | BIOS will be searched through 3 folders:<br>`Emulation/roms/arcade/`<br>`Emulation/bios/mame/`<br>`Emulation/bios/`<br>EmulationStation-DE will ONLY work with the BIOS in `Emulation/roms/arcade/` |
| MAME 2003 Plus            | mame2003                | [Retroarch MAME 2003 Plus](https://docs.libretro.com/library/mame2003_plus/)                                              | .zip                                    | N/A                                                                                                                                                                                                 |
| MAME 2010                 | mame2010                | [Retroarch MAME 2010](https://docs.libretro.com/library/mame_2010/)                                                       | .zip                                    | N/A                                                                                                                                                                                                 |
| MAME Current              | mame                    | [Retroarch MAME Current](https://docs.libretro.com/development/cores/core-specific/mame/)                                 | .zip                                    | N/A                                                                                                                                                                                                 |
| NEC TurboGrafx-16         | tg16, pcengine (SRM)    | [Retroarch Beetle PCE](https://docs.libretro.com/library/beetle_pce_fast/)                                                | .pce,.cue, .ccd, .iso, .img, .bin, .chd | syscard1.pce<br>syscard2.pce<br>syscard3.pce <br>gexpress.pce                                                                                                                                       |
| NEC TurboGrafx-CD         | tg-cd, pcenginecd (SRM) | [Retroarch Beetle PCE](https://docs.libretro.com/library/beetle_pce_fast/)                                                | .pce,.cue, .ccd, .iso, .img, .bin, .chd | syscard1.pce<br>syscard2.pce<br>syscard3.pce <br>gexpress.pce                                                                                                                                       |
| Neo Geo Pocket & Color    | ngp                     | [Retroarch Beetle NeoPop](https://docs.libretro.com/library/beetle_neopop/)                                               | .7z .ngp .ngc .bin .zip                 | N/A                                                                                                                                                                                                 |
| Nintendo 64               | n64                     | [Retroarch Mupen64plus-Next](https://docs.libretro.com/library/mupen64plus/)                                              | .7z .bin .n64 .ndd .u1 .v64 .z64 .zip   | N/A                                                                                                                                                                                                 |
| Nintendo DS               | nds                     | [Retroarch melonDS](https://docs.libretro.com/library/melonds/)                                                           | .7z .nds .zip                           | bios7.bin<br>bios9.bin<br>firmware.bin                                                                                                                                                              |
| Nintendo GameBoy          | gb                      | [Retroarch Gambatte](https://docs.libretro.com/library/gambatte/)                                                         | .7z .gb .dmg .zip                       | N/A                                                                                                                                                                                                 |
| Nintendo GameBoy Advance  | gba                     | [Retroarch mGBA core](https://docs.libretro.com/library/mgba/)                                                            | .7z .gba .zip                           | N/A                                                                                                                                                                                                 |
| Nintendo GameBoy Color    | gbc                     | [Retroarch Gambatte](https://docs.libretro.com/library/gambatte/)                                                         | .7z .gb .gbc .dmg .zip                  | N/A                                                                                                                                                                                                 |
| Nintendo NES              | nes                     | [Retroarch Nestopia](https://docs.libretro.com/library/mesen/)                                                            | .7z .nes .fds .unf .unif .zip           | FDS (Famicom Disk System) games require a BIOS - `disksys.rom` in `Emulation/bios`                                                                                                                                                                                                 |
| Sega 32X                  | sega32x                 | [Retroarch PicoDrive](https://docs.libretro.com/library/picodrive/)                                                       | .7z .32x .bin .zip                      | N/A                                                                                                                                                                                                 |
| Sega CD                   | segacd                  | [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                                           | .7z .32x .cue .chd .iso .zip            | bios_CD_E.bin<br>bios_CD_U.bin<br>bios_CD_J.bin                                                                                                                                                     |
| Sega Dreamcast            | dreamcast               | [Retroarch FlyCast](https://docs.libretro.com/library/flycast/)                                                           | .cdi .chd .cue .gdi                     | dc_boot.bin<br>placed in subfolder: `Emulation/bios/dc`                                                                                                                                             |
| Sega Game Gear            | gamegear                | [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                                           | .7z .gg .zip                            | N/A                                                                                                                                                                                                 |
| Sega Genesis / Mega Drive | genesis                 | [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                                           | .7z .gen .md .smd .zip                  | N/A                                                                                                                                                                                                 |
| Sega Genesis Widescreen   | genesiswide             | [Retroarch Genesis Plus GX](https://www.libretro.com/index.php/genesis-plus-gx-wide-now-available-for-libretroretroarch/) | .7z .gen .md .smd .zip                  | N/A                                                                                                                                                                                                 |
| Sega Master System        | mastersystem            | [Retroarch Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)                                           | .7z .gen .sms .zip                      | N/A                                                                                                                                                                                                 |
| Sega Saturn               | saturn                  | [Retroarch Beetle Saturn](https://docs.libretro.com/library/beetle_saturn/)                                               | .7z .cue .iso .chd .zip                 | sega_101.bin<br>mpr-17933.bin                                                                                                                                                                       |
| Sega Saturn               | saturn                  | [Retroarch Yabause](https://docs.libretro.com/library/yabause/)                                                           | .7z .cue .iso .chd .zip                 | saturn_bios.bin                                                                                                                                                                                     |
| Sony Playstation          | psx                     | [Retroarch Beetle HW](https://docs.libretro.com/library/beetle_psx/)                                                      | .cue .chd .ecm .iso .m3u .mds .pbp      | Example Set:<br>scph5500.bin (JP)<br>scph5501.bin (US)<br>scph5502.bin (EU)                                                                                                                         |
| Sony Playstation          | psx                     | [Retroarch Swanstation](https://www.libretro.com/index.php/category/swanstation/)                                         | .cue .chd .ecm .iso .m3u .mds .pbp      | Example Set:<br>scph5500.bin (JP)<br>scph5501.bin (US)<br>scph5502.bin (EU)                                                                                                                         |
| Sony Playstation Portable | psp                     | [Retroarch PPSSPP](https://docs.libretro.com/library/ppsspp/)                                                             | .7z .elf .cso .iso .pbp .prx            | The retroarch core requires ppsspp.zip in the bios folder. You can obtain it from within RetroArch's downloader.                                                                                    |
| Super Nintendo            | snes                    | [Retroarch Snes9x](https://docs.libretro.com/library/snes9x/)                                                             | .7z .bs .fig .sfc .smc .swx .zip        | N/A                                                                                                                                                                                                 |
| Super Nintendo Widescreen | sneshd                  | [Retroarch bsnes hd beta](https://github.com/DerKoun/bsnes-hd)                                                            | .7z .bs .fig .sfc .smc .swx .zip        | N/A                                                                                                                                                                                                 |
| Wonderswan & Color        | wonderswan              | [Retroarch Beetle Cygne](https://docs.libretro.com/library/beetle_cygne/)                                                 | .7z .pc2 .ws .wsc .zip                  | N/A                                                                                                                                                                                                 |

***

## Standalone Emulator Cheat Sheet
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/cheat-sheet#table-of-contents)

### Only the Standalones! 

**IMPORTANT:** 
* Files go directly into the `/Emulation/bios` folder. **Do not** make or use any additional folders unless otherwise specified on the chart below.
* If the BIOS box contains: `Not Required`, that means the BIOS file is not required to play the respective system.

|                           |                |                           |                                                                                                                      |                                                                                                                                                                                                             |
|---------------------------|----------------|---------------------------|----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| System                    | Folder<br>Name | Emulator                  | File<br>Format                                                                                                       | BIOS<br>Files                                                                                                                                                                                               |
| MAME (Standalone)         | arcade         | MAME                      | .zip .chd                                                                                                            | BIOS will be searched through 3 folders:<br>`Emulation/roms/arcade/`<br>`Emulation/bios/mame/`<br>`Emulation/bios/`<br>EmulationStation-DE will ONLY work with the BIOS in `Emulation/roms/arcade/` folder. |
| Microsoft Xbox            | xbox           | Xemu                      | .iso (xiso formatted)                                                                                                | `mcpx_1.0.bin`<br>modified retail COMPLEX 4627 BIOS: <br>`Complex_4627v1.03.bin`                                                                                                                            |
| Nintendo 3DS              | 3ds or n3ds    | Citra                     | .3ds .3dsx .app .axf .cii .cxi .elf<br>.cia(FOR INSTALL ONLY - DO NOT PUT IN ROMS FOLDER)                            | Requires `aes_keys_text` (for encrypted ROMs) in: <br>`/home/deck/.var/app/org.citra_emu.citra/data/citra-emu/sysdata/aes_keys.text`                                                                        |
| Nintendo GameCube         | gc or gamecube | Dolphin                   | .ciso .dol .elf .gcm .gcz .iso .nkit .iso .rvz .wad .wia .wbfs                                                       | Not Required                                                                                                                                                                                                |
| Nintendo PrimeHack        | primehacks     | PrimeHack (Metroid Prime) | .ciso .dol .elf .gcm .gcz .iso .json .nkit.iso .rvz .wad .wia .wbfs                                                  | Not Required                                                                                                                                                                                                |
| Nintendo Switch           | switch         | Ryujinx                   | .kp .nca .nro .nso .nsp .xci .nsz                                                                                    | Prod Keys go in `Emulation/bios/ryujinx/keys`<br>Firmware installation required                                                                                                                             |
| Nintendo Switch           | switch         | Yuzu                      | .kp .nca .nro .nso .nsp .xci                                                                                         | Prod Keys go in `Emulation/bios/yuzu/keys`<br>Firmware files go in `Emulation/bios/yuzu/firmware`                                                                                                           |
| Nintendo Wii              | wii            | Dolphin Standalone        | .ciso .dol .elf .gcm .gcz .iso .json .nkit.iso .rvz .wad .wia .wbfs                                                  | Not Required                                                                                                                                                                                                |
| Nintendo Wii U            | `/wiiu/roms`   | Cemu                      | .rpx .wud .wux .elf .iso .wad                                                                                        | Requires `keys_txt` (for encrypted ROMs) in: `Emulation/roms/wiiu/keys.txt`                                                                                                                                 |
| Sony Playstation          | psx            | DuckStation               | .cue .chd .ecm .iso .m3u .mds .pbp                                                                                   | Example Set:<br>scph5500.bin (JP)<br>scph5501.bin (US)<br>scph5502.bin (EU)                                                                                                                                 |
| Sony Playstation 2        | ps2            | PCSX2-QT                  | .bin .chd .cso .dump .gz .img .iso .mdf .nrg                                                                         | Example Set (EU Set):<br>SCPH-70004_BIOS_V12_EUR_200.BIN<br>SCPH-70004_BIOS_V12_EUR_200.EROM<br>SCPH-70004_BIOS_V12_EUR_200.ROM1<br>SCPH-70004_BIOS_V12_EUR_200.ROM2                                        |
| Sony Playstation 3        | ps3            | RPCS3                     | Requires Game Folder: `/PS3_GAME/USRDIR/eboot.bin` in `Emulation/roms/ps3`<br>or an installed pkg file through RPCS3 | Firmware installation required,<br>through RPCS3 directly                                                                                                                                                   |
| Sony Playstation Portable | psp            | PPSSPP                    | .elf .cso .iso .pbp .prx                                                                                             | Standalone PPSSPP does not require anything special.                                                                                                                                                        |
| Sony Playstation Vita     | psvita         | Vita3K                    | Requires Game Folder in `/Emulation/roms/psvita`<br>or a valid installed ROM file through Vita3K                     | Firmware installation required,<br>through Vita3K directly                                                                                                                                                  |
***