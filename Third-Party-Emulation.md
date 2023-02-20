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
    
### Super Mario 64 Plus 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/96996c387bc60fcdbfd29fa732e282e7

***

### zelda3: A Link to the Past 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/e77e2fa4a86d6244765e1d90507f01e7
   
*** 

### Ship of Harkinian: Ocarina of Time 
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/rawdatafeel/a4444fca05ee413964476395c5ed1635

***

### OpenGOAL: Jak and Dexter: The Precursor Legacy
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link:  https://gist.github.com/rawdatafeel/5c9db747d936c9f13fef9a3da6f0e640

***

## Emulators
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

***

### BlueMaxima's Flashpoint
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/parkerlreed/4bd1f5fa38f7ffa72f9ceacb7d7f636d

***

### Model 2 Emulator
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

**Note:** The following folder locations are recommendations. You can choose a different folder location.

### Setting up Lutris Folders

1. In `/home/deck/Games`, create a `Lutris` folder
2. In `/home/deck/Games/Lutris`, create two folders, `Games` and `Prefixes`
3. In `/home/deck/Games/Lutris/Games`, create a `Model2` folder
3. In `/home/deck/Games/Lutris/Games/Model2`, create a `ROMs` folder
5. In `/home/deck/Games/Lutris/Prefixes`, create a `Model2` folder

Finished Product: ![image](https://user-images.githubusercontent.com/108900299/220197474-1ce963cf-61be-42ee-9bec-d159a6a1988d.png)

### Setting up Lutris

1. Open Discover, and install Lutris
2. Open Lutris, click the icon to the right of the `Wine` button under `Runners` on the left 
3. Install `lutris-GE-Proton7-35`

### Setting up Model 2

1. Download the Model 2 emulator from here: https://drive.google.com/file/d/17o91RALo-0G_wjNZq3NM8VewuIE5nhPZ/view?usp=sharing, place it in `/home/deck/Games/Lutris/Games/Model2`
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
9. After placing ROMs in `/home/deck/Games/Lutris/Games/Model2/ROMs`, you can launch ROMs using the `Load ROM` option under the `Emulator` dropdown menu in the top left 

### Configuration

1. Download: ,to `/home/deck/games/Lutris/Games/Model2`
2. Right click, click `Extract > Extract archive here`
3. Check `Apply to All`, and click `Overwrite`

### How to add Model 2 to Steam

1. Open Lutris
2. Right click `Model 2`
3. Click `Create Steam shortcut`


***

### Super Smash Bros: Project+
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Link: https://gist.github.com/WingofaGriffin/3202698447ca2452a9431137cfc18d21

***

### WideGB
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/third-party-emulation#table-of-contents)

Coming Soon:tm:

***