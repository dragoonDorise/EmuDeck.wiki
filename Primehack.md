# Primehack is a fork of Dolphin (Gamecube and Wii Emulator), intended to modernize the Metroid Prime Trilogy.

***

Website: https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime

Github: https://github.com/shiiion/metroid-prime-source-mod/releases/

Primehack Wiki: https://github.com/shiiion/dolphin/wiki

Primehack FAQ: https://github.com/shiiion/dolphin/wiki/Frequently-Asked-Questions

Updating this Emulator:
* Use `Discover` (Shopping Bag icon) to update Primehack

***

# Table of Contents

1. [Getting Started with Primehack](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#getting-started-with-primehack)
      - [Configuration](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#configuration)
      - [Updating and Launching Primehack](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#updating-and-launching-primehack)
      - [File Formats](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#file-formats)
      - [Controls](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#controls)
      - [Hotkeys](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#hotkeys)

2. [PrimehackTips and Tricks](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#primehack-tips-and-tricks)
      - [Power Tools](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#power-tools)
      - [Compression](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#compression)
      - [Installing Custom Textures](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#installing-custom-textures)
      - [How to Configure Primehack to work with EmulationStation-DE](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#how-to-configure-primehack-to-work-with-emulationstation-de)

***

# Getting Started with Primehack
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

***

## Configuration
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

* Config Location: `/home/deck/.var/app/io.github.shiiion.primehack`
* ROM location: `/Emulation/roms/primehacks`
* Primehack does not need any additional BIOS files to run.

**Note:** 
* `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  
* Only `Metroid Prime Trilogy` (Wii)'s controls are configured. The Gamecube versions do not have controls configured at this time.

### Works With
* Steam Rom Manager
* EmulationStation-DE

***

## Updating and Launching Primehack
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

**Updating Primehack**

* Update through `Discover` (Shopping bag icon)
* Run `Update Emulators & Tools` in `EmuDeck`

**Launching Primehack in Desktop Mode**

* Launch `Dolphin Emulator` (Metroid Prime Icon) from the Applications Launcher (Steam Deck icon in the bottom left of the taskbar)
  * Icon: <img src="https://user-images.githubusercontent.com/108900299/195756130-4040ed75-0041-481a-9e26-87e913a6c6e2.png" height="25">
* Launch the script from `/Emulation/tools/launchers`, `primehack.sh`
* Launch the emulator from `Steam` after adding it via the `Emulators` parser in `Steam Rom Manager`

***

## File Formats
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

* .ciso 
* .dol 
* .elf 
* .gcm 
* .gcz 
* .iso 
* .nkit 
* .iso 
* .rvz 
* .wad 
* .wia 
* .wbfs

***

## Controls
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)


| Controls            | Primehack                |
|---------------------|--------------------------|
| Jump, Spring Ball   | `A`                      |
| Grapple, Boost      | `B`                      |
| Morph               | `Y`                      |
| Missile, Super Bomb | `X`                      |
| Lock On, Grapple    | `L2`                     |
| Shoot, Interact     | `R2`                     |
| Cycle Beams         | `L1` + `DPad Up/Down`    |
| Cycle Visors        | `L1` + `DPad Left/Right` |

**IMPORTANT:** Only `Metroid Prime Trilogy` (Wii)'s controls are configured. The Gamecube versions do not have controls configured at this time.

***

## Hotkeys
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

**Important Note:** Primehack does not have a way of opening the menu if you are launching the game directly. It is recommended that you change any settings in the Primehack UI itself before launching a game. 

|  Hotkey                 | Primehack      |
|-------------------------|----------------|
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |
| Load State              | Select + L1    |
| Save State              | Select + R1    |

# Primehack Tips and Tricks
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

***

## Power Tools
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

Primehack may stutter on the Steam Deck. `Power Tools`, a plugin for `Decky Loader`, can negate these stutters. In `Power Tools`, it's recommended to turn SMT off. 

In addition to `Power Tools`, you can use the Steam Deck's pre-included battery menu in the `QAM` ("..." button), enable `Advance View`, scroll down, enable `Manual GPU Clock Control`, and set it to `1200`. 

**Step by Step Instructions on how to Install Power Tools:** https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-power-tools-and-deckyloader

***

## Compression
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

To save space, you can compress `Metroid Prime Trilogy` from ISO to RVZ. To do so, use the `Emudeck Compression Tool` on your desktop. 

***

## Installing Custom Textures
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

To install custom textures for Primehack: 

* Place texture files directly in `/home/deck/.var/app/io.github.shiiion.primehack/data/dolphin-emu/Load/Textures/R3M`.
  * Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Primehack#configuration, if you cannot find the `~/.var` folder. 
  * Either create the `R3M` folder if it does not exist or copy the `R3M` folder directly from the texture pack if it includes one.
  * **Visual reference:** <img src="https://user-images.githubusercontent.com/108900299/194626704-56bff35f-f3fa-4f25-95d1-2a4ec0b7b4ca.png" height="300">
* Make sure `Load Custom Textures` is checked in the `Graphics` > `Advanced` tab. 
  * **Visual reference:** <img width="500" alt="Primehack Graphic Settings" src="https://user-images.githubusercontent.com/108900299/194638432-e44da32f-9639-47f5-bcc9-c40ffed55ad6.png">

Refer to https://retrogamecorps.com/2022/03/16/metroid-prime-hd-emulation-guide/ for additional instructions. 

***

## How to Configure Primehack to work with EmulationStation-DE
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/primehack#table-of-contents)

You need to move your `Metroid Prime Trilogy` ROM to `Emulation/roms/wii` and choose an alternative emulator for the ROM in EmulationStation-DE.

For further instructions, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/EmulationStation-DE#how-to-select-a-different-emulator-on-a-per-game-basis. 

***

