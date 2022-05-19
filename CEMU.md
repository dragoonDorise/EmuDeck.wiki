# Cemu is a Wii U emulator for windows.

We have implemented via a custom script to launch via Valve's Proton.

Once you put roms in place, you must refresh the list of games by right clicking and hitting Refresh games list

# Configuration:
Roms go in `Emulation/roms/wiiu/roms` (Please note the second roms folder). 

# Formats:
* Loadline (rpx)
    *three folders (code, content, meta). folders should be inside a folder with the name of the game, which is inside the roms directory.
* WUA (requires Cemu 1.27 or higher)
* WUX
* WUD

DLC and Updates must be installed using the title manager.

They save to mlc01 which resides in the wiiu folder.


# Tips:

Gyro requires a plugin for the deck. This can be installed via Emudeck in expert mode.

A second controller profile is setup for use with gyro.