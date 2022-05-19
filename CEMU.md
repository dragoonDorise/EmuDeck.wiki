# Cemu is a Wii U emulator for windows.
# Works with:
* Steam Rom Manager
* EmulationStation-DE

We have implemented this by making a custom script to launch via Valve's Proton.

Once you put roms in place, you must refresh the list of games by right clicking and hitting Refresh games list

# Special Configuration:
Roms go in `Emulation/roms/wiiu/roms` (Please notice the second roms folder). 

NOTE:

there is outdated info on the interet that indicates you need to set proton on the app in steam. This is no longer the case with our setup. Please DO NOT set proton compatibity on games added to steam. You also do NOT need to set STEAM_COMPAT_MOUNTS in parameters.

# Formats:
* Loadline (rpx)
    *three folders (code, content, meta). folders should be inside a folder with the name of the game, which is inside the roms directory.
* WUA (requires Cemu 1.27 or higher)
* WUX
* WUD

DLC and Updates must be installed using the title manager. They save to mlc01 which resides in the wiiu folder. Because of the way proton launches this, it may claim you are out of space. You can adjust your config to use E: instead of Z: in the settings.xml


# Tips:

Gyro requires a plugin for the deck. This can be installed via Emudeck in expert mode. requires a password.

A second controller profile is setup for use with gyro.