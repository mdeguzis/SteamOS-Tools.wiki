# About
This guide will instruct you on how to play games from the Steam (for Windows) client, using SteamOS. This process entails several components:
* Debian sources
* PlayOnLinux
* A virtual desktop (from POL)
* Passing arguments to the virtual desktop to start the game under Steam (for Windows).

# Key files
* [Skeleton / template script file](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/cfgs/wine/wine-launcher.skel)
* [Desktop file template](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/cfgs/wine/Default.desktop)

# How to add your game
Please read all instructions carefully.

## Ensure user passwords are set
Set the desktop user password:
```
passwd desktop
```

Set the steam user password:
```
sudo passwd steam
```

## Install the required software
This assumes you have added [Debian sources](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Adding-Debian-Sources-and-Repositories)
```
sudo apt-get install playonlinux x11-utils
```

Now we will install a quick shortcut to making managing POL under the steam user easier

```
sudo cp SteamOS-Tools/cfgs/wine/Steam-POL.sh /usr/bin/Steam-POL
sudo cp SteamOS-Tools/cfgs/wine/Steam-POL.desktop $HOME/Desktop
```

## Install Steam under the "steam" user with PlayOnLinux
Start up Steam-POL on your desktop. You will notice that buttons are kind of "not right," with the scaling off. This is how SteamOS desktop mode is setup for television use. In POL, the first button on the left is usually "OK," with the second being "Cancel."  If you wish to fix this (even temporarily), please see the [Fixing SteamOS Desktop Font Scaling](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Fixing-SteamOS-Desktop-Font-Scaling) wiki page. On that page, you will see examples of each window.

