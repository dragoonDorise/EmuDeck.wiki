# Community Creations, cool things made by you! 

***

# Table of Contents

1. [Controller Configurations](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#controller-configurations)
      1. [Steam Input](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#steam-input)
          1. [Nintendo 64 Controller](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#nintendo-64-controller)
      2. [Dolphin](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin)
          1. [Sharing Dolphin Profiles](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#sharing-dolphin-profiles)
          2. [Downloading Dolphin Profiles](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#downloading-dolphin-profiles)
          3. [Dolphin Config 1](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-1)
          4. [Dolphin Config 2](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-2)
          5. [Dolphin Config 3](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-3)
          6. [Dolphin Config 4](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-4)
          7. [Dolphin Config 5](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-5)
          8. [Dolphin Config 6](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#dolphin-config-6)

2. [Special Game Configurations](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#special-game-configurations)
      1. [Playstation 3](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#playstation-3)
          1. [Metal Gear Solid 4](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#metal-gear-solid-4)

***

# Controller Configurations
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

***

## Steam Input
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

***

### Nintendo 64 Controller
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Piximator, an EmuDeck community member, created a Steam Input profile for the NSO Nintendo 64 Controller, https://www.nintendo.com/store/products/nintendo-64-controller/. 

You can use the Steam Input profile here: steam://controllerconfig/2156317717/2877406493. 

***

## Dolphin
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

For instructions on how to create Dolphin controller profiles, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/dolphin#how-to-create-per-game-controller-layouts.

For instructions on how to share Dolphin controller profiles, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#sharing-dolphin-profiles. 

For instructions on how to download Dolphin controller profiles, refer to: https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#downloading-dolphin-profiles. 


***

### Sharing Dolphin Profiles
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

This section will go over how to share and post your Dolphin controller layouts on this page. 

To begin, locate your profile layout:

Your Gamecube controller layouts are located here: `home/deck/.var/app/org.DolphinEmu.dolphin-emu/config/dolphin-emu/Profiles/GCPad`

Your Wii controller layouts are located here: `/home/deck/.var/app/org.DolphinEmu.dolphin-emu/config/dolphin-emu/Profiles/Wiimote`

**Note:** ~/.var is an invisible folder by default. In Dolphin (file manager), click the ☰ (hamburger menu) in the top right, click view hidden files to see these folders.

**Tutorial**

1. Create a new section on this page under Dolphin in the `Table of Contents`, refer to `Dolphin Config 1` as a sample
   1. At the moment, `Dolphin Config 2` through `Dolphin Config 6` can be edited and replaced with your templates. 
2. After locating your profile layout, click `Open with Kwrite`
3. Either:
    1. Right click, click `Select All`, right click, click `Copy`
    2. Press `Ctrl` + `A`, Press `Ctrl` + `C`
4. Paste the contents of the file into your newly created section
5. Place ``` at the top and the bottom of the pasted profile, refer to `Dolphin Config 1` as a sample
6. Save the page
7. You have now successfully shared your profile

***

### Downloading Dolphin Profiles
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

**Tutorial**

1. Copy the contents of a profile you would like to use by clicking the copy icon in the top right
   1. Visual Reference: <img src="https://user-images.githubusercontent.com/108900299/196857393-76dfa11b-ed76-464a-a665-4970505a848c.png" height="300">
2. In either the `Gamecube` or the `Wii` profile folders, right click, `Create New`, `Text File`
3. Paste the contents of a profile you would like to use
4. Save the profile, either matching the profile name or something descriptive with an `.ini` file extension
   1. Without the `.ini` file extension, the profile will not work
5. You now have successfully downloaded a profile 

***

### Dolphin Config 1
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

**Sample Profile**

**Profile Name:** `Wii_base_nunchuck_with_touchpad.ini`

```
[Profile]
Device = evdev/0/Microsoft X-Box 360 pad 0
Buttons/A = SOUTH
Buttons/B = EAST
Buttons/1 = NORTH
Buttons/2 = WEST
Buttons/- = SELECT
Buttons/+ = START
Buttons/Home = Return
IR/Vertical Offset = 12.0
IR/Total Yaw = 19.0
IR/Total Pitch = 22.0
IR/Auto-Hide = True
IR/Up = `XInput2/0/Virtual core pointer:Cursor Y-`|`Axis 4-`
IR/Down = `XInput2/0/Virtual core pointer:Cursor Y+`|`Axis 4+`
IR/Left = `XInput2/0/Virtual core pointer:Cursor X-`|`Axis 3-`
IR/Right = `XInput2/0/Virtual core pointer:Cursor X+`|`Axis 3+`
IR/Hide = THUMBR
IR/Calibration = 100.00 101.96 108.24 112.67 116.44 114.62 108.11 101.96 100.00 101.96 108.11 113.10 115.81 113.90 108.24 101.96 100.00 101.96 108.24 114.93 115.13 115.19 108.24 101.96 100.00 101.96 108.13 112.88 112.20 110.97 108.24 101.96
Tilt/Forward = `Full Axis 2+`&`Full Axis 1-`
Tilt/Backward = `Full Axis 2+`&`Full Axis 1+`
Tilt/Left = `Full Axis 2+`&`Full Axis 0-`
Tilt/Right = `Full Axis 2+`&`Full Axis 0+`
Tilt/Modifier/Range = 50.0
Shake/X = TL
Shake/Y = TL
Shake/Z = TL
IMUAccelerometer/Up = `Accel Up`
IMUAccelerometer/Down = `Accel Down`
IMUAccelerometer/Left = `Accel Left`
IMUAccelerometer/Right = `Accel Right`
IMUAccelerometer/Forward = `Accel Forward`
IMUAccelerometer/Backward = `Accel Backward`
IMUGyroscope/Pitch Up = `Gyro Pitch Up`
IMUGyroscope/Pitch Down = `Gyro Pitch Down`
IMUGyroscope/Roll Left = `Gyro Roll Left`
IMUGyroscope/Roll Right = `Gyro Roll Right`
IMUGyroscope/Yaw Left = `Gyro Yaw Left`
IMUGyroscope/Yaw Right = `Gyro Yaw Right`
IMUIR/Enabled = False
Extension = Nunchuk
Nunchuk/Buttons/C = TR
Nunchuk/Buttons/Z = `Full Axis 5+`
Nunchuk/Stick/Up = `Axis 1-`
Nunchuk/Stick/Down = `Axis 1+`
Nunchuk/Stick/Left = `Axis 0-`
Nunchuk/Stick/Right = `Axis 0+`
Nunchuk/Stick/Modifier/Range = 50.0
Nunchuk/Stick/Calibration = 100.00 101.96 107.70 111.02 112.30 107.98 106.91 101.96 100.00 101.96 108.24 113.14 114.55 111.79 108.24 101.96 100.00 101.96 108.24 113.60 114.92 113.33 108.24 101.96 100.00 101.96 108.24 110.60 109.10 108.88 108.24 101.96
Nunchuk/Tilt/Modifier/Range = 50.0
Nunchuk/Shake/X = `Full Axis 2+`
Nunchuk/Shake/Y = `Full Axis 2+`
Nunchuk/Shake/Z = `Full Axis 2+`
Classic/Buttons/A = EAST
Classic/Buttons/B = SOUTH
Classic/Buttons/X = WEST
Classic/Buttons/Y = NORTH
Classic/Buttons/ZL = TL
Classic/Buttons/ZR = TR
Classic/Buttons/- = SELECT
Classic/Buttons/+ = START
Classic/Left Stick/Up = `Axis 1-`
Classic/Left Stick/Down = `Axis 1+`
Classic/Left Stick/Left = `Axis 0-`
Classic/Left Stick/Right = `Axis 0+`
Classic/Left Stick/Modifier/Range = 50.0
Classic/Left Stick/Calibration = 100.00 101.96 107.63 112.05 110.67 111.78 105.49 101.89 100.00 101.96 108.24 112.08 112.34 109.50 107.04 101.96 100.00 101.96 106.95 114.00 115.73 117.91 108.24 101.96 100.00 101.96 108.24 106.97 109.81 109.07 108.24 101.96
Classic/Right Stick/Up = `Axis 4-`
Classic/Right Stick/Down = `Axis 4+`
Classic/Right Stick/Left = `Axis 3-`
Classic/Right Stick/Right = `Axis 3+`
Classic/Right Stick/Modifier/Range = 50.0
Classic/Right Stick/Calibration = 100.00 101.96 107.60 112.29 113.04 111.78 108.24 101.96 100.00 101.96 108.24 109.67 111.62 109.71 104.61 101.96 100.00 101.96 108.12 116.15 116.97 117.85 107.67 101.96 100.00 101.96 108.24 107.11 107.45 110.21 108.24 101.96
Classic/Triggers/L = `Full Axis 2+`
Classic/Triggers/R = `Full Axis 5+`
Classic/Triggers/L-Analog = `Full Axis 2+`
Classic/Triggers/R-Analog = `Full Axis 5+`
Guitar/Stick/Modifier/Range = 50.0
Drums/Stick/Modifier/Range = 50.0
Turntable/Stick/Modifier/Range = 50.0
uDraw/Stylus/Modifier/Range = 50.0
Drawsome/Stylus/Modifier/Range = 50.0
Rumble/Motor = Strong
D-Pad/Up = `Axis 7-`
D-Pad/Down = `Axis 7+`
D-Pad/Left = `Axis 6-`
D-Pad/Right = `Axis 6+`
Options/Upright Wiimote = `Full Axis 2+`
Hotkeys/Sideways Toggle = SELECT&THUMBR
```

***

### Dolphin Config 2
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Replace this with your controller config and a brief description. 

***

### Dolphin Config 3
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Replace this with your controller config and a brief description. 

***

### Dolphin Config 4
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Replace this with your controller config and a brief description. 

***


### Dolphin Config 5
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Replace this with your controller config and a brief description. 

***


### Dolphin Config 6
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

Replace this with your controller config and a brief description. 

***

# Special Game Configurations
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

**Important:** This section is for game configurations that require elaborate setup. For minor tweaks and settings, please use Manacharge's community database. You can link back here in the community database as well. 

You can contribute to the community games database here: https://docs.google.com/forms/d/e/1FAIpQLScavGFOuGpEVpyHdRVcPjdrCEquG9ItBaloa8Q0XaiNlu_Afg/viewform

You can view the community database here: https://docs.google.com/spreadsheets/d/1fRqvAh_wW8Ho_8i966CCSBgPJ2R_SuDFIvvKsQCv05w/edit?usp=sharing

***

## Playstation 3
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

***

### Metal Gear Solid 4
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/community-creations#table-of-contents)

AwkwaBear, an EmuDeck community member, created a guide on how to configure Metal Gear Solid 4 for RPCS3. 

You can find the guide here: https://github.com/dragoonDorise/EmuDeck/wiki/Metal-Gear-Solid-4---RPCS3-Setup-Guide.

***