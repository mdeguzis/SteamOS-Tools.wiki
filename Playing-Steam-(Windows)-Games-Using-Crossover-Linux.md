<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [!!! THIS PAGE IS WIP !!!](#-this-page-is-wip-)
- [About](#about)
- [Key files](#key-files)
- [Set user passwords](#set-user-passwords)
- [Install the required software](#install-the-required-software)
- [Install Steam under the "steam" user with CrossOver Linux](#install-steam-under-the-steam-user-with-crossover-linux)
  - [Installing Steam for Windows (under CrossOver Linux):](#installing-steam-for-windows-under-crossover-linux)
- [Install your games](#install-your-games)
- [Adding your Steam-Wine games to SteamOS / BPM](#adding-your-steam-wine-games-to-steamos--bpm)
  - [Configuring the launcher](#configuring-the-launcher)
    - [WINEVERSION](#wineversion)
    - [GAME_APPID](#game_appid)
    - [GAME_DIR](#game_dir)
    - [GAME_EXE](#game_exe)
  - [An Example game launcher](#an-example-game-launcher)
  - [Adding the desktop shortcut](#adding-the-desktop-shortcut)
  - [Adding the game to SteamOS / BPM](#adding-the-game-to-steamos--bpm)
- [Demo test video](#demo-test-video)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# !!! THIS PAGE IS WIP !!! 

# About
***

This guide will instruct you on how to play games using PlayOnLinux from the Steam (for Windows) client, using SteamOS. 

This process entails several components:

* Debian sources
* PlayOnLinux
* A virtual desktop (from CrossOver Linux)
* Passing arguments to the virtual desktop to start the game under Steam (for Windows).

**Note:**  
Please see [AUTHORS.md](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/AUTHORS.md) for a list of contributions regarding this code. This could _not_ have been done without them.

# Key files
***
* Skeleton / template script file
* Desktop file template
* Desktop shortcut

# Set user passwords
***
Set the desktop user password:
```
passwd desktop
```

Set the steam user password:
```
sudo passwd steam
```

# Install the required software
***
This assumes you have added [Debian sources](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Adding-Debian-Sources-and-Repositories)
```
sudo apt-get install x11-utils gksu
```

Now we will install a quick shortcut to making managing CrossOver Linuxunder the steam user easier

```
sudo cp SteamOS-Tools/cfgs/wine/Steam-Crossover.sh /usr/bin/Steam-CrossOver Linux
sudo cp SteamOS-Tools/cfgs/wine/Steam-CrossOver-Linux.desktop $HOME/Desktop
```

# Install Steam under the "steam" user with CrossOver Linux
***


## Installing Steam for Windows (under CrossOver Linux):


# Install your games
***
Install any games you wish to use under Steam for CrossOver Linux. I highly recommend at least launching the game once while still in Steam under CrossOver Linux. Make _sure_ you also close Steam properly with Steam > Exit.

# Adding your Steam-Wine games to SteamOS / BPM
***

## Configuring the launcher


### WINEVERSION
All available versions are nested under `LOCATION`

```
PENDING
```

### GAME_APPID
Vist [steamdb.info](https://steamdb.info) and search for your game. Take note of the AppID found.

### GAME_DIR
This is not used right now, but typically falls under `LOCATION`

```
PENDING
```

### GAME_EXE
This will be what we want to specify the virtual desktop starts. Once you located your game on [steamdb.info](https://steamdb.info), click the AppID to visit the game page. From there, click on the configuration link, located on the left side. Note the game executable full name.

## An Example game launcher
Below is one example of a completed launcher:

```
PENDING
```

## Adding the desktop shortcut
Copy a default desktop template file from SteamOS-Tools. be sure to replace "my_game" with the desired name. I advise not to use spaces, but hyphens "-" instead. You can always change the Name field below to suit your needs.

```
PENDING
```

Per our example above, we would modify the desktop file as follows:

```
PENDING
```

The icon file can be a path to any artwork you wish to use. /r/steamgrid on Reddit is a fantastic resource for these images. Also, in a Google Image search, click the "Search Tools" tab and set the search size to exactly 460x215. This is the standard size for Steam images and you will be able to search for specific grid images much easier.

## Adding the game to SteamOS / BPM
Ensure Steam (Windows) is closed properly, and exit CrossOver Linux. Click "Return to Steam." Navigate to Settings > Add Library Shortcut. Add your game.

# Demo test video
***
Coming soon!