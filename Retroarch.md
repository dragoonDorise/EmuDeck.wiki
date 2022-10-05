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

| Console/System            | Retroarch Core                       |
|---------------------------|--------------------------------------|
| Atari 2600                | Retroarch Stella core                |
| Atari Lynx                | Retroarch Stella core                |
| Final Burn Neo            | Retroarch Fbn core                   |
| Mame 2003 Plus            | Retroarch Mame 2003 Plus core        |
| Mame 2010                 | Retroarch Mame 2010 core             |
| mame-current              | Retroarch Mame Current core          |
| Neo Geo Pocket & Color    | Retroarch Beetle NeoPop              |
| Nintendo 64               | Retroarch Mupen64plus-Next           |
| Nintendo DS               | Retroarch melonDS core               |
| Nintendo GameBoy          | Retroarch Gambatte core              |
| Nintendo GameBoy Advance  | Retroarch mGBA core                  |
| Nintendo GameBoy Color    | Retroarch Gambatte core              |
| Nintendo NES              | Retroarch Nestopia core              |
| Sega 32X                  | Retroarch PicoDrive core             |
| Sega CD                   | Retroarch Genesis Plus GX core       |
| Sega Dreamcast            | Retroarch FlyCast Core               |
| Sega Game Gear            | Retroarch Genesis Plus GX core       |
| Sega Genesis / Mega Drive | Retroarch Genesis Plus GX core       |
| Sega Genesis Widescreen   | Retroarch Genesis Plus GX Wide core  |
| Sega Master System        | Retroarch Genesis Plus GX core       |
| Sega Saturn               | Retroarch Yabause core               |
| Sony Playstation          | Retroarch Beetle HW                  |
| Sony Playstation Portable | Retroarch PPSSPP core                |
| Super Nintendo            | Retroarch Snes9x Current core        |
| Super Nintendo Widescreen | Retroarch bsnes hd beta Current core |
| Wonderswan & Color        | Retroarch Beetle Cygne core          |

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
