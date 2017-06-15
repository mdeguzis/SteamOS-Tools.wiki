<p align=center><img src="https://raw.githubusercontent.com/mdeguzis/SteamOS-Tools/master/artwork/banners/Kodi.png" title="home" width=100% /><span></span></p>
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


  - [Installation via packaged source build](#installation-via-packaged-source-build)
  - [Building from source code:](#building-from-source-code)
- [Adding to SteamOS](#adding-to-steamos)
- [Kodi PVR Addons](#kodi-pvr-addons)
- [Extra software and addons](#extra-software-and-addons)
- [Tips and tricks](#tips-and-tricks)
- [Controls and Navigation](#controls-and-navigation)
- [Troubleshooting](#troubleshooting)
  - [Netflixbmc will not launch movies?](#netflixbmc-will-not-launch-movies)
  - [Controller input does not work in Kodi 17?](#controller-input-does-not-work-in-kodi-17)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
#About
***
This page details information for Kodi installation and usage on SteamOS. Currently, the Libregeek brewmaster repository hosts the latest Kodi 15 "Isengard" release from upstream Git, with the Kodi 16 "Jarvis" release residing in the Libregeek brewmaster_testing repository.

Please see [Development and features](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Development-and-Features), and the [Package Repository](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository) wiki pages. for more detailed information.

#Usage
***
Please ensure you have this GitHub repository [cloned](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/README.md) and Debian/Libregeek [sources](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Adding-Debian-Sources-and-Repositories) are added.

## Installation via packaged source build
This packaged version is currently available via the brewmaster and brewmaster dist releases of the Libregeek package repository. Please see the [package repository](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository) wiki page for more details on release versions available.

```
sudo apt-get install kodi
```

## Building from source code:
***
```
git clone https://github.com/ProfessorKaos64/SteamOS-Tools-Packaging
cd SteamOS-Tools-Packaging/kodi
./build-kodi.sh [optional argument]
```
**Available [argument] types:**  

`--cores #n`  
Specify #n is the number of concurrent threads/core threads you wish to use. Typically use 2 for dual-core CPUs, or 4 for quad-core CPUs.

You do not need to specify [extra_opts] or [#cores].

# Adding to SteamOS

If you installed via apt-get, Choose the Kodi shortcut from Settings > Add Shortcut. Otherwise you will need to create your own desktop shortcut in `/usr/share/applications/`

# Kodi PVR Addons
***
You can install the Kodi PVR addons via `apt-get` like so:
```
sudo apt-get install [addon]
```

Replace "[addon]" with any of the available addons listed below

* kodi-pvr-dev
* kodi-pvr-tvheadend-ht
* kodi-pvr-argustv
* kodi-pvr-demo
* kodi-pvr-dev
* kodi-pvr-dvblink
* kodi-pvr-dvbviewer
* kodi-pvr-filmon
* kodi-pvr-hts
* kodi-pvr-iptvsimple
* kodi-pvr-mediaportal-tvserver
* kodi-pvr-mythtv
* kodi-pvr-nextpvr
* kodi-pvr-njoy
* kodi-pvr-pctv
* kodi-pvr-stalker
* kodi-pvr-tvheadend-hts
* kodi-pvr-vbox
* kodi-pvr-vdr-vnsi
* kodi-pvr-vuplus
* kodi-pvr-wmc

# Extra software and addons
***
* [Super Repo for XBMC/Kodi](https://superrepo.org/kodi/addon/plugin.video.netflixbmc/) (Netflix and other software).

# Tips and tricks
***
* [Adding virtual sources to Kodi](http://www.instructables.com/id/Cutting-Cable-With-a-Streaming-Media-Box-XBMCKodi/step8/Add-an-External-File-Source-for-3rd-Party-Addons/)

# Controls and Navigation
***
* [Gamepad controls](http://kodi.wiki/view/Xbox_360_Wireless_Controller)
* [Keyboard controls](http://kodi.wiki/view/Keyboard_controls)

# Troubleshooting
***

## Netflixbmc will not launch movies?

Note: The SteamOS beta channel as recently (as of about 20151021) added the ability to watch many protected/DRM content in the native BPM browser. I am unsure how to work this into Kodi, or if I even could.

Prior info:  
You will need Chrome installed. This still seems a bit buggy, and movies will not seem to launch. This is being looked into. More than likely, the Chrome window is not being presented front and center, a previous issue with the "Web apps" this repository also offers.

## Controller input does not work in Kodi 17?

Try installing the package kodi-peripheral-joystick via console:

`sudo apt-get install -f kodi-peripheral-joystick`