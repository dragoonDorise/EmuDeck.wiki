# Retroarch is an open source and cross platform frontend/framework for emulators.

Website: https://www.retroarch.com/

Github: https://github.com/libretro/RetroArch

## Configuration

Updating Retroarch:
* Use `Discover` (Shopping Bag icon) to update Retroarch

Config Location: 
* `/home/deck/.var/app/org.libretro.RetroArch`

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

# Table of Contents

1. [Retroarch](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#retroarch)

      - [List of Retroarch Cores Used by Emudeck](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#list-of-retroarch-cores-used-by-emudeck)
      - [How to Change Shaders in Retroarch](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#how-to-change-shaders-in-retroarch)

# List of Retroarch Cores Used by EmuDeck
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/retroarch#table-of-contents)
| Console/System            | Folder Name                                   | Retroarch Core                       | Libretro Page                                                                                | BIOS Files (Files go directly into Emulation/bios unless otherwise specified)                                      |
|---------------------------|-----------------------------------------------|--------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Atari 2600                | atari2600                                     | Retroarch Stella core                | https://docs.libretro.com/library/stella/                                                    |                                                                                                                    |
| Atari Lynx                | lynx                                          | Retroarch Stella core                | https://docs.libretro.com/library/handy/                                                     |                                                                                                                    |
| Final Burn Neo            | fbneo                                         | Retroarch Fbn core                   | https://docs.libretro.com/library/fbneo/                                                     | BIOS will be searched through 3 folders: 1) folder of the current romset 2) Emulation/bios/fbneo 3) Emulation/bios |
| Mame 2003 Plus            | mame2003                                      | Retroarch Mame 2003 Plus core        | https://docs.libretro.com/library/mame2003_plus/                                             |                                                                                                                    |
| Mame 2010                 | mame2010                                      | Retroarch Mame 2010 core             | https://docs.libretro.com/library/mame_2010/                                                 |                                                                                                                    |
| mame-current              | mame                                          | Retroarch Mame Current core          | https://docs.libretro.com/development/cores/core-specific/mame/                              |                                                                                                                    |
| NEC TurboGrafx-16         | tg16, tg-cd, pcengine (SRM), pcenginecd (SRM) | Retroarch Beetle PCE                 | https://docs.libretro.com/library/beetle_pce_fast/                                           | syscard1.pce, syscard2.pce, syscard3.pce, gexpress.pce                                                             |
| Neo Geo Pocket & Color    | ngp                                           | Retroarch Beetle NeoPop              | https://docs.libretro.com/library/beetle_neopop/                                             |                                                                                                                    |
| Nintendo 64               | n64                                           | Retroarch Mupen64plus-Next           | https://docs.libretro.com/library/mupen64plus/                                               |                                                                                                                    |
| Nintendo DS               | nds                                           | Retroarch melonDS core               | https://docs.libretro.com/library/melonds/                                                   |                                                                                                                    |
| Nintendo GameBoy          | gb                                            | Retroarch Gambatte core              | https://docs.libretro.com/library/gambatte/                                                  |                                                                                                                    |
| Nintendo GameBoy Advance  | gba                                           | Retroarch mGBA core                  | https://docs.libretro.com/library/mgba/                                                      |                                                                                                                    |
| Nintendo GameBoy Color    | gbc                                           | Retroarch Gambatte core              | https://docs.libretro.com/library/gambatte/                                                  |                                                                                                                    |
| Nintendo NES              | nes                                           | Retroarch Nestopia core              | https://docs.libretro.com/library/mesen/                                                     |                                                                                                                    |
| Sega 32X                  | sega32x                                       | Retroarch PicoDrive core             | https://docs.libretro.com/library/picodrive/                                                 |                                                                                                                    |
| Sega CD                   | segacd                                        | Retroarch Genesis Plus GX core       | https://docs.libretro.com/library/genesis_plus_gx/                                           | bios_CD_E.bin, bios_CD_U.bin, bios_CD_J.bin                                                                        |
| Sega Dreamcast            | dreamcast                                     | Retroarch FlyCast Core               | https://docs.libretro.com/library/flycast/                                                   | dc/dc_boot.bin (requires subfolder called dc)                                                                      |
| Sega Game Gear            | gamegear                                      | Retroarch Genesis Plus GX core       | https://docs.libretro.com/library/genesis_plus_gx/                                           |                                                                                                                    |
| Sega Genesis / Mega Drive | genesis                                       | Retroarch Genesis Plus GX core       | https://docs.libretro.com/library/genesis_plus_gx/                                           |                                                                                                                    |
| Sega Genesis Widescreen   | genesiswide                                   | Retroarch Genesis Plus GX Wide core  | https://www.libretro.com/index.php/genesis-plus-gx-wide-now-available-for-libretroretroarch/ |                                                                                                                    |
| Sega Master System        | mastersystem                                  | Retroarch Genesis Plus GX core       | https://docs.libretro.com/library/emux_sms/#sega-master-system-mark-iii                      |                                                                                                                    |
| Sega Saturn               | saturn                                        | Retroarch Yabause core               | https://docs.libretro.com/library/beetle_saturn/                                             | sega_101.bin, mpr-17933.bin                                                                                        |
| Sony Playstation          | psx                                           | Retroarch Beetle HW                  | https://docs.libretro.com/library/beetle_psx/                                                | example set: scph5500.bin, scph5501.bin, scph5502.bin                                                              |
| Sony Playstation Portable | psp                                           | PPSSPP Standalone                    | https://docs.libretro.com/library/ppsspp/                                                    | The retroarch core requires ppsspp.zip in the bios folder. You can obtain it from within RetroArch's downloader.   |
| Super Nintendo            | snes                                          | Retroarch Snes9x Current core        | https://docs.libretro.com/library/snes9x//                                                   |                                                                                                                    |
| Super Nintendo Widescreen | sneshd                                        | Retroarch bsnes hd beta Current core | https://github.com/DerKoun/bsnes-hd                                                          |                                                                                                                    |
| Wonderswan & Color        | wonderswan                                    | Retroarch Beetle Cygne core          | https://docs.libretro.com/library/beetle_cygne/                                              |                                                                                                                    |

# How to Change Shaders in Retroarch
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
