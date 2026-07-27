<H1 align = "center">Road Fighter Remake </H1>



<div align="center">
  <img src="RoadFighter.png" alt="Road Fighter Remake" width="500" />
</div>

<p>

This repository contains an updated version of the source code for Road Fighter, a remake of a classic game created by Konami in the 80s.

Road Fighter was originally developed by Braingames for the 2003 Retro Remakes Competition. Competing among 83 entries, it finished in 7th place and received excellent reviews.

The official website of Brain Games' Road Fighter Remake is available here:

http://roadfighter.jorito.net


## Project Goals

After so many years, the code of the game has naturally begun to show its age. RoadFighter was originally developed using SDL 1.2, which is now obsolete and no longer maintained. In addition, only 32-bit binaries were available, with no native builds for modern platforms such as Apple Silicon (ARM) systems.

Our goal is to refactor the source code to use SDL3, while also introducing new features, bug fixes and general improvements. 

## What's New

- Migrated the project from SDL 1.2 to SDL3, enabling modern builds and native 64-bit binaries.
- Added four selectable music soundtracks (press F9 to toggle):
  - Original soundtrack created by Jorito;
  - Extended original soundtrack (also created by Jorito), featuring music from another Brain Games remake, F1 Spirit;
  - Alternative soundtrack (created by Wolf), originally composed for the Road Fighter Wave MSX patch.
  - classic MSX PSG Roadfighter soundtrack, composed by Konami, with no level gameplay music.
- Added keyboard shortcuts (press + and -) to adjust the sound effects (SFX) volume.
- Added a cheat mode (press T to toggle).
- removed old retroremakes screen (disclaimer screen goes directly to the konami screen).
- Improved error reporting by displaying messages whenever required files are missing, making installation problems easier to diagnose.
- Pause mode now mutes both music and sound effects while the game is paused.
- Bug fixes.


## Credits

- Game Programming: Santi "Brain" Ontañón
- Graphics: Miikka "MP83" Poikela
- Music / SFX: Jorrith "Jorito" Schaap
- Additional Programming (SDL3 port, new features  and bug fixes): Maurício "Mauk" Braga
- Beta Testers: Jason Eames, Miikka Poikela, Jorrith Schaap, Santi Ontañón, Maurício Braga.


* Copyright © **(Brain Games)** 


## Thanks

 * The Retro Remakes crew, for organizing such a wonderful competition!
 * Konami, for creating the original game!
 * Lars the 18TH, for the gamemap picture.
 * Manuel Bilderbeek, for the Linux port.

## Legal Notice

This project is an unofficial remake of **Konami's Road Fighter**, originally released in 1985 for the **MSX** home computer.

This repository is provided **"as is"**. 

All rights to the original game, its characters, graphics, music, and trademarks remain the property of Konami and their respective owners.

The Braingames team would also like to make it clear that we are not affiliated with Konami in any way other than being fans of their excellent games.

This remake is distributed free of charge and is not intended for commercial use. 



