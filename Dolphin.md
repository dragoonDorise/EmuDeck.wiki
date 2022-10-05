# Dolphin is a Gamecube and Wii emulator.

Website: https://dolphin-emu.org/

Github: https://github.com/dolphin-emu/dolphin

Compatibility List: https://dolphin-emu.org/compat/

Updating this Emulator:
* Use `Discover` (Shopping Bag icon) to update Dolphin

# Configuration
* Config Location: `/home/deck/.var/app/org.DolphinEmu.dolphin-emu`
* ROM location (Gamecube): `/Emulation/roms/gc` or `/Emulation/roms/gamecube`
* ROM location (Wii): `/Emulation/roms/wii`
* Dolphin does not need any additional bios files to run.

**Note:** `~/.var` is an invisible folder by default. In Dolphin (file manager), click the hamburger menu in the top right, click "view hidden files" to see these folders.  

# General Tips

## Power Tools

Dolphin may stutter on the Steam Deck. `Power Tools`, a plugin for `Decky Loader`, can negate these stutters. In `Power Tools`, it's recommended to turn SMT off. 

In addition to `Power Tools`, you can use the Steam Deck's pre-included battery menu in the `QAM` ("..." button), enable `Advance View`, scroll down, enable `Manual GPU Clock Control`, and set it to `1200`. 

Step by Step Instructions on how to Install Power Tools: https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-install-power-tools

## Compression

To save space, you can compress a Gamecube/Wii rom from ISO to RVZ. To do so, use the `Emudeck Compression Tool` on your desktop. 

# Hotkeys

**Important Note:** Dolphin does not have a way of opening the menu if you are launching the game directly. It is recommended that you change any settings in the Dolphin UI itself before launching a game. 

|  Hotkey                 | Dolphin        |
|-------------------------|----------------|
| Exit                    | Select + Start |
| Pause/Unpause Emulation | Select + A     |
| Fast Forward            | Select + R2    |
| Load State              | Select + L1    |
| Save State              | Select + R1    |
| Full Screen             | Select + R3    |

# File Formats

.ciso .dol .elf .gcm .gcz .iso .nkit .iso .rvz .wad .wia .wbfs