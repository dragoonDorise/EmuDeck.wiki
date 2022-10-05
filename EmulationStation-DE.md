# EmulationStation-DE is a frontend application to manage all of your ROMS. 

EmuDeck installs EmulationStation-DE (https://es-de.org/), which allows you to manage your ROMS through a single frontend application. It can either be used as an alternative or in tandem with Steam Rom Manager (an application that adds ROMS as game shortcuts to your Steam Library).

EmulationStation-DE's wiki can be found here: https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md. 


***
# How to add EmulationStation-DE to your Steam Library

Use Steam Rom Manager and turn all of the parsers except for `EmulationStation-DE`. Click `Preview` in the top left of the application, click `Generate app list`, wait a moment, click `Save app list`, wait for a message to pop up: `Done adding/removing entries`, and now EmulationStation-DE is in your Steam Library. 

Watch the following GIF for a visual: 

![Adding EmulationStation-DE to Steam](https://github.com/rawdatafeel/Emudeck-GIFS/blob/c165d87500dd88a51b8ec80c5173e0950aebfe25/GIFs/Adding%20EmulationStation-DE%20to%20Steam.gif)


***
# How to pick a different emulator on a per-game basis

EmulationStation-DE allows you to pick alternative emulators on a per-game basis. This may come in handy when different emulators have different levels of compatibility. You can use this option to switch between Yuzu and Ryujinx on a per-game basis for the Nintendo Switch. 

On a game in a console list, press the `select ` button, scroll down and select `EDIT THIS GAME'S METADATA`, scroll down and select `ALTERNATIVE EMULATOR`, pick which emulator you would like to use for that game. 

**Note:** This feature is also required to get PrimeHack to work through EmulationStation-DE. For Primehack, place your `Metroid Prime Trilogy` ROM in the `wii` folder. Follow the above steps, and choose `PrimeHack [Standalone] ` for `Metroid Prime Trilogy`.

Watch the following GIF for a visual:

![Alternative Emulators in ES-DE](https://user-images.githubusercontent.com/108900299/193986411-74c137f0-c4d3-4c4a-a354-fd8f26fb546a.gif)

# How to Manage Multiple Discs

## Method 1: Create an m3u file and hide each of the disc entries in EmulationStation-DE

1. Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#method-1-creating-an-m3u-file on how to create an m3u file.
2. In EmulationStation-DE, press select on a disc entry, press `EDIT THIS GAME'S METADATA`, scroll down, toggle on `Hidden`, press `save`, `apply`.
Repeat for each disc entry. 

## Method 2:  Directories interpreted as files

1. Refer to https://github.com/dragoonDorise/EmuDeck/wiki/File-Management#method-1-creating-an-m3u-file on how to create an m3u file.
2. Place all of your bin/cue or chd files with the m3u file in a folder. 
3. Rename the folder to match the m3u file exactly. 

**Note:** This method is not compatible with Steam Rom Manager. 

**Note:** Refer to https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE.md#directories-interpreted-as-files for additional details.


***
