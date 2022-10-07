# Primehack is a fork of Dolphin (Gamecube and Wii Emulator), intended to modernize the Metroid Prime Trilogy.

***

Website: https://forums.dolphin-emu.org/Thread-fork-primehack-fps-controls-and-more-for-metroid-prime

Github: https://github.com/shiiion/metroid-prime-source-mod/releases/

Primehack Wiki: https://github.com/shiiion/dolphin/wiki

Primehack FAQ: https://github.com/shiiion/dolphin/wiki/Frequently-Asked-Questions

Updating this Emulator:
* Use `Discover` (Shopping Bag icon) to update Primehack

# Configuration
* Config Location: `/home/deck/.var/app/io.github.shiiion.primehack`
* ROM location: `/Emulation/roms/primehacks`
* Primehack does not need any additional BIOS files to run.

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

**IMPORTANT:** Only `Metroid Prime Trilogy` (Wii)'s controls are configured. The Gamecube versions do not have controls configured at this time.

***

## File Formats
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

# General Tips

***

## Power Tools

Primehack may stutter on the Steam Deck. `Power Tools`, a plugin for `Decky Loader`, can negate these stutters. In `Power Tools`, it's recommended to turn SMT off. 

In addition to `Power Tools`, you can use the Steam Deck's pre-included battery menu in the `QAM` ("..." button), enable `Advance View`, scroll down, enable `Manual GPU Clock Control`, and set it to `1200`. 

Step by Step Instructions on how to Install Power Tools: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-power-tools

***

## Compression

To save space, you can compress `Metroid Prime Trilogy` from ISO to RVZ. To do so, use the `Emudeck Compression Tool` on your desktop. 

***

## Installing Custom Textures

To install custom textures for Primehack: 

* Place texture files directly in ` /home/deck/.var/app/io.github.shiiion.primehack/data/dolphin-emu/Load/Textures/R3M`.
  * Refer to https://github.com/dragoonDorise/EmuDeck/wiki/Primehack#configuration, if you cannot find the `~/.var` folder. 
  * Either create the `R3M` folder if it does not exist or copy the `R3M` folder directly from the texture pack if it includes one.
  * **Visual reference:** <img src="https://user-images.githubusercontent.com/108900299/194626704-56bff35f-f3fa-4f25-95d1-2a4ec0b7b4ca.png" width="400" height="400">
* Make sure `Load Custom Textures` is checked in the `Graphics` > `Advanced` tab. 
  * **Visual reference:** <img width="640" alt="Primehack Graphic Settings" src="https://user-images.githubusercontent.com/108900299/194638432-e44da32f-9639-47f5-bcc9-c40ffed55ad6.png">


***

## Configuring Primehack to work with EmulationStation-DE

You need to move your `Metroid Prime Trilogy` to `Emulation/roms/wii` and choose an alternative emulator for the ROM in EmulationStation-DE.

For further instructions, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/EmulationStation-DE#how-to-pick-a-different-emulator-on-a-per-game-basis. 

***

# Hotkeys

**Important Note:** Primehack does not have a way of opening the menu if you are launching the game directly. It is recommended that you change any settings in the Primehack UI itself before launching a game. 

| Controls            | Primehack |
|---------------------|-----------|
| Jump, Spring Ball   | `A`       |
| Grapple, Boost      | `B`       |
| Morph               | `Y`       |
| Missile, Super Bomb | `X`       |
| Lock On, Grapple    | `LT`      |
| Shoot, Interact     | `RT`      |

**IMPORTANT:** Only `Metroid Prime Trilogy` (Wii)'s controls are configured. The Gamecube versions do not have controls configured at this time.
