LaunchME Retro v1.0.0: third-party notices
==========================================

LaunchME Retro bundles the software and games below. Each keeps its own license; full license texts are in the
`licenses` folder beside this file, or in the folder named for that component. Nothing listed here was modified by
LaunchME. Where a license and this summary differ, the license wins.

No commercial games, copyrighted ROMs or console BIOS files are included.

**Source code.** The release page (https://github.com/K-ROSS-777/launchme-retro/releases/tag/v1.0.0) carries the
complete source of RetroArch and of the three cores at the exact versions shipped, as
`RetroArch-1.22.2-source.zip`, `bsnes-hd-fc26b25-source.zip`, `mupen64plus-next-8623e49-source.zip` and
`snes9x-libretro-204ea1c-source.zip`. Each link below also points to that version upstream.


Emulation (resources\emulators\retroarch)
-----------------------------------------

**RetroArch 1.22.2** (git 69a4f0e), the official Windows x64 build, unmodified.
- License: GNU General Public License v3.0 (`licenses\GPL-3.0.txt`).
- Source: https://github.com/libretro/RetroArch/tree/v1.22.2
- Menu assets (`assets\`) and overlays (`overlays\`): Creative Commons Attribution 4.0 (`assets\COPYING`,
  `overlays\COPYING`), by the libretro team and contributors.
- Shaders (`shaders\`): the libretro shader collections; each shader states its own license in its file header.
  Source: https://github.com/libretro/slang-shaders and https://github.com/libretro/glsl-shaders

**bsnes-hd beta** libretro core (`cores\bsnes_hd_beta_libretro.dll`), by DerKoun, based on bsnes by byuu (Near).
- License: GNU General Public License v3.0 (`licenses\GPL-3.0.txt`).
- Source: https://github.com/DerKoun/bsnes-hd/tree/fc26b25ea236f0f877f0265d2a2c37dfd93dfde9 (reports version 10.6)

**Mupen64Plus-Next** libretro core (`cores\mupen64plus_next_libretro.dll`), by the Mupen64Plus and libretro teams.
- License: GNU General Public License v2.0 (`licenses\GPL-2.0.txt`).
- Source: https://github.com/libretro/mupen64plus-libretro-nx/tree/8623e490a8773fcb6c10f424cebbdb0ac44e88ea

**Snes9x** libretro core (`cores\snes9x_libretro.dll`), by the Snes9x team.
- License: the Snes9x license (`licenses\Snes9x.txt`): free for non-commercial use and distribution. LaunchME Retro
  is given away free and is never sold.
- Source: https://github.com/libretro/snes9x/tree/204ea1c0b851f960cbf223075eb1c25641cb483c (Snes9x 1.63)

**Libraries shipped with RetroArch's Windows build** (the `.dll` files beside `retroarch.exe`). They come unmodified
in RetroArch's official package; RetroArch needs them to start. Their licenses, as their projects publish them:

| Library files | Project | License |
|---|---|---|
| Qt5Core, Qt5Gui, Qt5Network, Qt5Widgets | Qt 5 | LGPL-3.0 (`licenses\LGPL-3.0.txt`) |
| SDL2 | SDL | zlib (`licenses\Zlib.txt`) |
| avcodec, avdevice, avfilter, avformat, avresample, avutil, postproc, swresample, swscale | FFmpeg | GPL (built with GPL parts such as x264 and Xvid; `licenses\GPL-2.0.txt`, `licenses\GPL-3.0.txt`) |
| libx264, xvidcore, libvidstab | x264, Xvid, vid.stab | GPL-2.0 or later |
| libmp3lame | LAME | LGPL-2.0 or later |
| libopencore-amrnb, libopencore-amrwb, libvo-amrwbenc | opencore-amr, VisualOn AMR-WB | Apache-2.0 |
| libass, libfribidi, libharfbuzz, libfreetype, libfontconfig, libexpat | text rendering | ISC, LGPL-2.1, MIT, FreeType License, MIT, MIT |
| libbluray, libglib-2.0, libgnutls, libiconv, libintl, libtasn1, nvdaControllerClient64 | | LGPL-2.1 (`licenses\LGPL-2.1.txt`) |
| libgmp, libnettle, libhogweed, libidn2, libunistring | | LGPL-3.0 (`licenses\LGPL-3.0.txt`) |
| libcrypto-1_1, libssl-1_1 | OpenSSL 1.1 | OpenSSL and SSLeay licenses |
| libogg, libvorbis, libvorbisenc, libtheoradec, libopus, libspeex, libsamplerate, libzstd, libpcre, libpcre2-16 | | BSD-style |
| libpng16, zlib1, libbz2, liblzma, libbs2b, libcaca, libglut, libncurses5, libxml2 | | libpng, zlib, bzip2, public domain, MIT, WTFPL, MIT (freeglut), MIT-style, MIT |
| libgcc_s_seh, libstdc++, libgomp, libssp, libwinpthread | GCC runtime, MinGW-w64 | GPL-3.0 with the GCC Runtime Library Exception; winpthreads MIT/BSD |

Source for these libraries: the MSYS2 packages they were built from (https://packages.msys2.org, each package page
links its source) and each project's own site.


Application
-----------

**Electron 45.5.0** and **Chromium**: MIT (`LICENSE.electron.txt`); Chromium and its components: `LICENSES.chromium.html`,
both in the main LaunchME Retro folder. Source: https://github.com/electron/electron/tree/v45.5.0

**koffi 3.3.8** by Niels Martignène: MIT (`licenses\koffi-MIT.txt`). Source: https://github.com/Koromix/koffi

**Game databases**: game names, years and genres come from the No-Intro and libretro databases
(https://github.com/libretro/libretro-database), used to match your own games. N64 widescreen codes come from
Mupen64Plus's cheat list (GPL-2.0).


Bundled homebrew games (Games\SNES)
-----------------------------------

Each game's license is in `<Title> - license.txt` beside it. All are free games made for the SNES by their authors,
included unmodified with their permission as granted by their licenses.

| Game | Author | License | Source |
|---|---|---|---|
| Castle Platformer | undisbeliever | MIT; graphics CC0 (OpenGameArt: Jetrel, qubodup, Jason-Em) | https://github.com/undisbeliever/castle_platformer (v1.04) |
| Pipes | undisbeliever | MIT | https://github.com/undisbeliever/pipes (v1.02) |
| Bat Cave | undisbeliever | MIT; bat sprite CC0 (OpenGameArt: MoikMellah) | https://github.com/undisbeliever/bat-cave (v1.02) |
| Pink Wall | Luciano C. Siqueira | GPL-3.0; music is the PVSnesLib example module (MIT) | https://github.com/LucianoCSiqueira/pinkwall (v1.0.1) |

The covers of these games are screenshots taken by LaunchME.


Trademarks
----------

Nintendo, Super Nintendo, SNES, Nintendo 64 and N64 are trademarks of Nintendo. LaunchME is an independent project,
not made, endorsed or sponsored by Nintendo or by any author listed above. Names are used only to say which games and
consoles it works with.
