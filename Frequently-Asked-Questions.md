# Frequently Asked Questions
# Table of Contents

1. [Getting Started with EmuDeck](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#getting-started-with-emudeck)

     - [Where do I put my games?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#where-do-i-put-my-games)
     - [Where do I put BIOS files?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#where-do-i-put-bios-files)
     - [How do I update EmuDeck and emulators?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#how-do-i-update-emudeck-and-emulators)
     - [Why are my emulators stuttering? How do I improve emulator performance?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#why-are-my-emulators-stuttering-How-do-I-improve-emulator-performance)


# Getting Started with EmuDeck
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

[EmuDeck](https://www.emudeck.com/) is a collection of scripts that allows you to autoconfigure your Steam Deck for emulation, it creates your ROMS directory structure and downloads all of the needed emulators for you along with optimized configurations.

[The EmuDeck Cheat Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vQB2BrVAl7FMsUCs7m3byS5iKXYrAW5CUSPNY7_Ru_5QlbZvvJ5oPKxYdG_r0gaML_-Rflgrr_dsHfs/pubhtml) should be by your side when you're first setting up EmuDeck. It contains a list of included emulators, ROM formats, and the names of the expected files in `Emulation/bios`. 

## Where do I put my games?
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

If you installed EmuDeck to your SD Card (any of the following paths work): 
1. `/run/media/SDCARDNAME/Emulation/roms` 
2. In Dolphin (file manager), click `Primary` on the left. Open `/Emulation/roms`

**Note:** To locate the file path in #1, open Dolphin (file manager), click `rootfs` on the left, follow the above path. 

If you installed EmuDeck to your internal SSD: `/home/deck/Emulation/roms`

## Where do I put BIOS files?
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

If you installed EmuDeck to your SD Card (any of the following paths work): 
1. `/run/media/SDCARDNAME/Emulation/bios` 
2. In Dolphin (file manager), click `Primary` on the left. Open `/Emulation/bios`

**Note:** To locate the file path in #1, open Dolphin (file manager), click `rootfs` on the left, follow the above path. 

If you installed EmuDeck to your internal SSD: `/home/deck/Emulation/bios`

**IMPORTANT:** Unless otherwise specified on the cheat sheet (linked above), do not create any additional folders in `/Emulation/bios`.

## How do I update EmuDeck and emulators?
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

1) EmuDeck: 
> * Rerun the original installer, or the icon on your desktop that says EmuDeck (version) . This will update you to the latest iteration of EmuDeck, or let you customize your install.

2) Emulators: 
> * Some emulators come from the system repository as flatpaks. These are updated by using the Discover store. updating EmuDeck will NOT update these, but it will install ones which have been uninstalled.
> * The rest of the emulators can be updated with the EmuDeck Tool Updater icon on your desktop. You can choose what to update. Note this script is dumb, and will just pull the very latest available from the creator.

3) EmulationStation-DE or Steam Rom Manager:

> * The EmuDeck Tool updater can update both of these as well. Steam Rom Manager will also autoupdate itself.

## Why are my emulators stuttering? How do I improve emulator performance?
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

There may be a number of reasons for this, but your first debugging tool should be to ensure that both the frame limiter and the refresh rate are off. Consider turning off half rate shading if you had it previously on. Half rate shading may cause visual glitches as well. 

To find these options, press the QAM ("..." button), press the battery icon, press advanced view. 

**Note:** It's a good idea to use per game profiles if you intend on changing any of these settings. 

