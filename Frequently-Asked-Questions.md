# Frequently Asked Questions
# Table of Contents

1. [Getting Started with EmuDeck](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#getting-started-with-emudeck)

     - [Where do I put my games?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#where-do-i-put-my-games)
     - [Where do I put my bios files?](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#where-do-i-put-my-bios-files)


# Getting Started with EmuDeck
[Back to the Top](https://github.com/dragoonDorise/EmuDeck/wiki/frequently-asked-questions#table-of-contents)

[EmuDeck](https://www.emudeck.com/) is a collection of scripts that allows you to autoconfigure your Steam Deck for emulation, it creates your ROMS directory structure and downloads all of the needed emulators for you along with optimized configurations.

[EmuDeck Cheat Sheet](https://docs.google.com/spreadsheets/d/e/2PACX-1vQB2BrVAl7FMsUCs7m3byS5iKXYrAW5CUSPNY7_Ru_5QlbZvvJ5oPKxYdG_r0gaML_-Rflgrr_dsHfs/pubhtml) should be by your side when you're first setting up EmuDeck. It contains a list of included emulators, ROM formats, and the names of the expected files in `Emulation/bios`. 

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