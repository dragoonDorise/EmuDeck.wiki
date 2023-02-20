# Third Party Emulation: Non-EmuDeck Tools and Resources

Learn how to install various tools and resources related to emulation on your Steam Deck outside of what EmuDeck installs. These tools and resources are either difficult to implement into EmuDeck's installation script directly, require elaborate setup, or may be added to EmuDeck in the future pending time and resources. 

The guides on this page are not officially supported by EmuDeck. Many require some level of comfort in the terminal to successfully install. Regardless of your comfort with the terminal, the guides will cover as much detail as possible to address a wide variety of expertise levels. If you get stuck on a certain part, it is encouraged you Google and troubleshoot. The EmuDeck Discord will not be able to promise support for the guides available on this page.

# Table of Contents

1. [Decompilations and Reverse Engineered PC Ports](#decompilations-and-reverse-engineered-pc-ports)
      - [Render96ex](#render96ex)
      - [Super Mario 64 Plus](#super-mario-64-plus)
      - [zelda3: A Link to the Past](#zelda3-a-link-to-the-past)
      - [Ship of Harkinian: Ocarina of Time](#ship-of-harkinian-ocarina-of-time)
      - [OpenGOAL: Jak and Dexter: The Precursor Legacy](#opengoal-jak-and-dexter-the-precursor-legacy)

2. [Emulators](#emulators)
      - [BlueMaxima's Flashpoint](#bluemaximas-flashpoint)
      - [Model 2 Emulator](#model-2-emulator)
      - [Supermodel: Model 3 Emulator](#supermodel-model-3-emulator)
      - [Super Smash Bros: Project+](#super-smash-bros-project)
      - [WideGB](#widegb)

***

## Decompilations and Reverse Engineered PC Ports
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

***

## Render96ex
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/167c7934c31f0311041e4d35e471e99f

***
    
## Super Mario 64 Plus 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/96996c387bc60fcdbfd29fa732e282e7

***

## zelda3: A Link to the Past 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/e77e2fa4a86d6244765e1d90507f01e7
   
*** 

## Ship of Harkinian: Ocarina of Time 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/a4444fca05ee413964476395c5ed1635

***

## OpenGOAL: Jak and Dexter: The Precursor Legacy
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link:  https://gist.github.com/rawdatafeel/5c9db747d936c9f13fef9a3da6f0e640

***

## Emulators
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

***

## BlueMaxima's Flashpoint
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/parkerlreed/4bd1f5fa38f7ffa72f9ceacb7d7f636d

***

## Model 2 Emulator
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

**Note:** The following folder locations are recommendations. You can choose a different folder location.

### Setting up Lutris Folders

1. In `/home/deck/Games`, create a `Lutris` folder
2. In `/home/deck/Games/Lutris`, create two folders, `Games` and `Prefixes`
3. In `/home/deck/Games/Lutris/Games`, create a `Model2` folder
4. In `/home/deck/Games/Lutris/Prefixes`, create a `Model2` folder

### Setting up Lutris

1. Open Discover, and install Lutris
2. Open Lutris, click the icon to the right of the `Wine` button under `Runners` on the left 
3. Install `lutris-GE-Proton7-35`

### Setting up Model 2

1. Download the Model 2 emulator from here: https://drive.google.com/file/d/165XXJ06C4Kko_GobGow-oLt98i354c-t/view?usp=sharing, place it in `/home/deck/Games/Lutris/Games`
2. Right click `Model2.zip`, click `Extract > Extract archive here`

### Adding Model 2 to Lutris

1. Open Lutris
2. Click the `+` icon in the top left
3. Click `Add locally installed game`
4. `Game info` Tab:
   * Name: `Model 2`
   * Runner: `Wine (Runs Windows games)`
5. `Game options` Tab
   * Executable: `/home/deck/Games/Lutris/Games/Model2/Sega Model 2 UI.exe`
   * Arguments: Leave blank
   * Working directory: Leave blank
   * Wine prefix: `/home/deck/Games/Lutris/Prefixes/Model2`
   * Prefix architecture: `Auto (default)`
6. `Runner options` tab
   * `Wine Version`: `lutris-GE-Proton7-35`
   * Leave everything else as is
7. Click `Save` in the top right
8. In Lutris, select your Model 2 shortcut, and click `Play` in the bottom left, wait, it'll take a moment while it creates a Wine prefix
9. After placing ROMs in `/home/deck/Games/Lutris/Games/Model2/ROMs`, you can launch ROMs using the `Load ROM` option on the right side of the GUI

### How to add Model 2 to Steam

1. Open Lutris
2. Right click `Model 2`
3. Click `Create Steam shortcut`


***

## Supermodel: Model 3 Emulator
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

**Note:** The following folder locations are required so EmulationStation-DE can properly recognize the emulator and your ROMs. 

Prerequisites: 

* EmulationStation-DE 2.0

### Updating EmulationStation-DE to 2.0

1. Download `EmulationStation-DE-2.0.0-beta-2023-02-20-x64_SteamDeck.AppImage` from: https://es-de.org/#Download
   * The version number may look different depending on when you are reading this
2. In `Emulation/tools`, delete `EmulationStation-DE-x64_SteamDeck.AppImage`
3. Move the AppImage you downloaded in Step 1 to `Emulation/tools`
4. Rename it to `EmulationStation-DE-x64_SteamDeck.AppImage`
5. Right click `EmulationStation-DE-x64_SteamDeck.AppImage`, click `Properties`, click `Permissions`, click `Is Executable`

### Setting up Supermodel

1. Download `Supermodel` from: https://gitlab.com/es-de/emulationstation-de/-/blob/master/USERGUIDE-DEV.md#arcade-and-neo-geo, under `Sega Model 3` to your `/home/deck/Downloads` folder
2. Right click `Supermodel_2022-10-07.tar.gz`, click `Extract > Extract archive here`
3. Move the `Config` and `NVRAM` folders from the extracted folder in Step 2 to `Emulation/roms/model3`
4. In `/home/deck/Applications`, create a `Supermodel` folder
5. Move the `supermodel` file from the extracted folder in Step 2 to `/home/deck/Applications/Supermodel`

### Running Supermodel

1. After placing ROMs in `Emulation/roms/model3`, open `EmulationStation-DE` in Game Mode, and run your Supermodel 3 ROMs

**Note:** Your ROMs should be zipped

***

## Super Smash Bros: Project+
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/WingofaGriffin/3202698447ca2452a9431137cfc18d21

***

## WideGB
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Coming Soon:tm:

***