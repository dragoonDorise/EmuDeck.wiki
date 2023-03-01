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

### How to Compile zelda3 on the Steam Deck

### What is zelda3?

`A reverse engineered clone of Zelda 3 - A Link to the Past.`

Source: https://github.com/snesrev/zelda3

### Prerequisites: Sudo Password

**Note:** Skip this section if you have already set a sudo password

1. In Desktop Mode, open `Konsole`, type in `passwd`, and press enter
2. You'll be prompted to create a password. Your text will not be visible. After you press enter, you will need to type your password again to confirm
3. Exit out of Konsole

### How to Install Distrobox

This will require your sudo password for the setup

```
curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/install | sh -s -- --prefix ~/.local
curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/extras/install-podman | sh -s -- --prefix ~/.local
```

Add these two lines to `/home/deck/.bashrc` and reload your terminal
```
export PATH=$HOME/.local/bin:$PATH
export PATH=$HOME/.local/podman/bin:$PATH
xhost +si:localuser:$USER
```

### How to Set Up Distrobox

1. Open Konsole
2. Create an Ubuntu distrobox: `distrobox create --name ubuntu -i ubuntu:22.10`
3. Enter the distrobox by opening Konsole and entering: `distrobox enter ubuntu`
4. Enter the following: 
   * `sudo apt install libsdl2-dev python3-pip make`

### How to Set Up zelda3

**Note:** The following folder locations are recommendations. You can choose a different folder location. 

1. In `/home/deck/Applications`, create a `Distrobox` folder
2. In the `Distrobox` folder, right click `Open Terminal Here`, enter:
   * `git clone https://github.com/snesrev/zelda3`
4. A `zelda3` folder will be created, place your US Link to the Past ROM in `/home/deck/Applications/zelda3/tables`
   * SHA256 Hash: `66871d66be19ad2c34c927d6b14cd8eb6fc3181965b6e517cb361f7316009cfb`
5. Rename the Link to the Past ROM to `zelda3.sfc`

### How to Build zelda3

1. In `/home/deck/Applications/Distrobox/zelda3/`, right click `Open Terminal Here`, enter:
   * `distrobox enter ubuntu`
2. Enter: 
   * `make`
3. Wait for it to finish building
4. To play zelda3, open `zelda3` in `/home/deck/Applications/Distrobox/zelda3/`

### How to Configure zelda3

1. In `/home/deck/Applications/Distrobox/zelda3/`, right click `zelda3.ini`, click `Open with Kate` or a text editor of your choice
2. Customize settings

**Recommended** 

* Set `ExtendedAspectRatio` to `16:10`
* Set `Fullscreen` to `1`

### How to Customize Sprites

1. In `/home/deck/Applications/Distrobox/zelda3/`, right click `Open Terminal Here`, enter:
   * `git clone https://github.com/snesrev/sprites-gfx.git`
2. In `/home/deck/Applications/Distrobox/zelda3/`, right click `zelda3.ini`, click `Open with Kate` or a text editor of your choice
3. Remove the `#` at the beginning of this line: `# LinkGraphics = sprites-gfx/snes/zelda3/link/sheets/megaman-x.2.zspr`
4. Replace `megaman-x.2.zspr` with the sprite of your choice

For a full list of sprites, visit: http://alttp.mymm1.com/sprites/

#### To find the file name to place in zelda3.ini

1. On http://alttp.mymm1.com/sprites/, right click the link above the sprite you would like to use, click `Copy Link`
2. In a new tab, paste the URL
   * If you press enter, it will download the sprite
3. The sprite file name will be at the end of the URL
4. Example (Crewmate): https://alttpr-assets.s3.us-east-2.amazonaws.com/crewmate.2.zspr
5. In `zelda3.ini`, replace `megaman-x.2.zspr` at the end: `LinkGraphics = sprites-gfx/snes/zelda3/link/sheets/megaman-x.2.zspr` with `crewmate2.zspr`
6. Example: `LinkGraphics = sprites-gfx/snes/zelda3/link/sheets/crewmate2.zspr`


### How to Enable MSU1 CD Soundtrack Files

Choose a soundtrack from: https://www.zeldix.net/t791-the-legend-of-zelda-a-link-to-the-past

**Example**


1.  Download `Alternative New Soundtrack For Randomizers by JUD6MENT (updated: Sep 27, 2021)` from: https://www.zeldix.net/t791-the-legend-of-zelda-a-link-to-the-past to your `/home/deck/Downloads` folder
2. Right click `Zelda Alternative Soundtrack by JUD6MENT (update Sep-21-2021).zip`, click `Extract archive here, autodetect subfolder`
3. Rename the newly extracted `Zelda Alternative Soundtrack by JUD6MENT (update Sep-21-2021)` folder to `msu`
   * `msu` is case sensitive
4. Move the `msu` folder to `/home/deck/Applications/Distrobox/zelda3/`
5. In `/home/deck/Applications/Distrobox/zelda3/`, right click `zelda3.ini`, click `Open with Kate` or a text editor of your choice
6. Edit the line: `EnableMSU = false` so it instead writes: `EnableMSU = true`
7. MSU1 CD Soundtrack Files are now enabled

### How to Add zelda3 to Steam

1. In `/home/deck/Applications/Distrobox/zelda3`, right click `zelda3`, click `Add to Steam`
2. After adding it to Steam, you may rename the shortcut in Steam directly


   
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

1. Download the Model 2 emulator from here: https://www.mediafire.com/file/luw7g37xsvzklvu/Model2.zip/file, place it in `/home/deck/Games/Lutris/Games`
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