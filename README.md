LaunchME Retro v1.0.0
=====================

*Español: ver LEEME.txt (LEEME.md).*

LaunchME Retro is a free retro game launcher for Windows. It shows your Super Nintendo and Nintendo 64 games as a
library you browse with a controller, and plays them through RetroArch with good settings already chosen: widescreen
where it works, bezels for 4:3 games, save states, play time and a menu on the Guide button.

LaunchME is free and will never be sold.

Website, with screenshots and a 30-second film: https://launchme-retro.vercel.app

> LaunchME is an independent game library organizer and launcher. No commercial games, copyrighted ROMs, or
> proprietary console BIOS files are included with this software.

It comes with four free homebrew SNES games, so there is something to play right away: Castle Platformer, Pipes,
Bat Cave and Pink Wall. They were made by their authors and are shared under their own licenses (see below).


What you need
-------------

- Windows 10 or 11, 64-bit.
- A controller. Xbox-style (XInput) controllers work best.
- A graphics card with OpenGL 3.3 and Direct3D 11 (almost any PC from the last ten years).
- About 1 GB of free space.


Start it
--------

1. Unzip `LaunchME-Retro-1.0.0.zip` anywhere: your desktop, a games folder or a USB drive.
2. Open the `LaunchME Retro` folder and run `LaunchME Retro.exe`.

There is no installer. LaunchME Retro runs from its folder, writes only inside that folder, and does not use the
internet. To remove it, delete the folder.

**"Windows protected your PC"**: LaunchME Retro is not code-signed (a signing certificate costs money every year), so
Windows SmartScreen may warn you the first time. Click **More info**, then **Run anyway**. Only do this for a copy
you downloaded from the official release page: https://github.com/K-ROSS-777/launchme-retro/releases


Using it
--------

- **A** plays the selected game, **Y** marks a favorite, **LB / RB** switch between All, SNES, N64 and Favorites.
- **View** (the small button left of the Guide button) opens Settings: language, picture, performance, controllers,
  players, play stats and save backups.
- In a game, press the **Guide** button (the Xbox button) for the LaunchME menu: save or load a state, change the
  look, or quit back to the library.
- The language follows Windows (English or Spanish). Change it in Settings → Language.


Add your own games
------------------

Put game files you made yourself from cartridges you own into the `Games` folder:

- Super Nintendo: `Games\SNES` (`.sfc`, `.smc`, `.swc`, `.fig`, `.bs`, or a `.zip` holding one)
- Nintendo 64: `Games\N64` (`.z64`, `.n64`, `.v64`, or a `.zip` holding one)

LaunchME Retro finds new games by itself (Settings → Auto-rescan Games folder), or use Settings → Rescan library. Games you add
show their title until they have a cover. LaunchME does not provide, link to or download games.


Licenses
--------

LaunchME Retro is free to use and to share as the unmodified zip. It may not be sold, or bundled with games you do
not have the right to share.

It includes RetroArch and its bsnes-hd, Mupen64Plus-Next and Snes9x cores (GPL and the Snes9x license), Electron
and other components, and the four homebrew games. `THIRD-PARTY-NOTICES.txt` lists every component, its license and
where to get its source; the license texts are in the `licenses` folder and beside each game.

Nintendo, Super Nintendo, SNES, Nintendo 64 and N64 are trademarks of Nintendo. LaunchME is not made, endorsed or
sponsored by Nintendo.
