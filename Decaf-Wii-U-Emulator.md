<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Warning!](#warning)
- [Decaf](#decaf)
- [File formats](#file-formats)
- [Running games](#running-games)
- [Demo videos](#demo-videos)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Warning!

Decaf is an **experimental** research project

# Decaf

[Decaf](https://github.com/decaf-emu/decaf-emu) is an open source project dedicated to researching Wii U emulation. The project Licensed under the terms of the GNU General Public License, version 2 or later (GPLv2+). You can discuss decaf at `#wiiu-emu` on freenode.

This package is available via the [decaf package](http://packages.libregeek.org/steamos-tools/pool/games/d/decaf/)  at packages.libregeek.org. This requires use of the testing repository. See README.md in the root of this repository for enabling this repository.

```
sudo apt-get install decaf
```

# File formats

Decaf does not accept .WUD data files currently. You must extract the data files with tools, such as [UWizard](https://gbatemp.net/threads/uwizard-all-in-one-wii-u-pc-program.386508/). UWizard is a Windows-only program, but launching the self-contained .exe via "Windows Wine Loader Application" works just fine.

A CLI tool, named `wudecrypt` is currently being packaged (Linux native).

# Running games

The extracted directory will usually follow the game ID, such as "WUP-P-ARDE" for Super Mario 3D World. Running a game is quite simple.

From the compiled git source root:

```
build_dir/src/decaf-sdl/decaf-sdl play <WII_DIR>/<WII_GAME_DIR_EXTRACED>
```

From the packaged version SteamOS-Tools provides

```
decaf play <WII_DIR>/<WII_GAME_DIR_EXTRACED>
```

# Demo videos

* [Super Mario 3D World (short video)](https://www.youtube.com/watch?v=_QCGXJhOBjc&feature=youtu.be)