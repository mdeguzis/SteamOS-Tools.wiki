<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [SteamOS alchemist](#steamos-alchemist)
- [SteamOS alchemist_testing](#steamos-alchemist_testing)
- [SteamOS brewmaster main](#steamos-brewmaster-main)
- [SteamOS brewmaster games](#steamos-brewmaster-games)
- [SteamOS brewmaster_testing](#steamos-brewmaster_testing)
- [Notes regarding Ubuntu vs. Debian releases](#notes-regarding-ubuntu-vs-debian-releases)
- [Known external deb-src URLs and GPG key strings](#known-external-deb-src-urls-and-gpg-key-strings)
  - [Ubuntu packages](#ubuntu-packages)
  - [Binary-only packages](#binary-only-packages)
    - [Spotify](#spotify)
- [Annotations](#annotations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This page will hold detailed information on builds for source code, deb packages, and PPA packages. New packages that are built will start to follow the `bsos` for "Brewmaster SteamOS" to keep names shorter.

Packages last checked for updates: 20151001

# SteamOS alchemist
***

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|

# SteamOS alchemist_testing
***

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|

# SteamOS brewmaster main
***

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|antimicro|source|2.20.2+git+bsos3|[GitHub](https://github.com/Ryochan7/antimicro)|Antimicro|
|afpfs-ng|source|0.8.1+git+bsos|[git](https://github.com/simonvetter/afpfs-ng)|Apple protocol|
| chromium-browser| Vivid | 47.0.2526.58 | [Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)| chromium-dev browser|
|ffmpeg|Vivid|2.5.8|[Ubuntu](http://packages.ubuntu.com/vivid/ffmpeg)|FFMPEG|
|kodi|source|15.2|[GitHub](https://github.com/xbmc/xbmc)| Kodi 15.2 "Isengard"|
|lgogdownloader|source|2.26+git+bsos|[git](https://github.com/Sude-/lgogdownloader)|unofficial GOG downloader|
|libafpclient|source|0.8.1+git+bsos|[git](https://github.com/simonvetter/afpfs-ng)|Apple protocol|
|libcec|source| 3.0.1+git|[git](https://github.com/Pulse-Eight/libcec)|library|
|libcrossguid1|source|20151123+git+bsos|[git](https://github.com/graeme-hill/crossguid)|CXX C++ GUID/UUID library|
|libplatform |source|1 1.0.10+git|[git](https://github.com/Pulse-Eight/platform/) |library |
|libkodiplatform |source|16.0.0+git|[git](https://github.com/xbmc/kodi-platform) |library |
|libshairplay0|source|0.9.0+git+bsos-1|[git](https://github.com/juhovh/shairplay) |AirPlay server implementation|
|libxwiimote-dev|source|20151218+git+bsos-1|[git](https://github.com/BrainTech/xwiimote) |xwiimote dev files|
|libxwiimote-dev|source|20151218+git+bsos-1|[git](https://github.com/BrainTech/xwiimote) |runtime library files|
|lutris|source|0.3.7+git+bsos|[git](https://github.com/lutris) |Open gaming platform|
|mpv|source|0.11.0|[git](https://github.com/mpv-player/mpv-build")|CLI Media Player|
|mpv-build-deps|source|0.11.0|[git](https://github.com/mpv-player/mpv-build")|Build deps for mpv|
| native-client| Vivid|20151119+git|[Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)|Native Client toolchain|
|obs-studio|source|0.12.3+git|[git](https://github.com/jp9000/obs-studio)|Broadcasting program|
|openpht|source|20151207+git+bsos-1|[git](https://github.com/RasPlex/OpenPHT) |Community fork of PHT |
|pastebinit|source|1.4+git+bsos-1|[git](https://github.com/ProfessorKaos64/pastebinit)| patched pastebin |
|python-speedtest-cli|source|20151209+git|[git](https://github.com/sivel/speedtest-cli)| Network speed test |
|qtsixa |source|20151027+git|[git](https://github.com/arcsur/qtsixa) |QTSixa |
|shairplay|source|0.9.0+git+bsos-1|[git](https://github.com/juhovh/shairplay) |AirPlay server implementation|
|simplescreenrecorder|source|0.3.6+git+SteamOS2|[git](https://github.com/MaartenBaert/ssr) |Simple Screen Recorder|
|skype[<sup>1</sup>](#cite1)|Vivid|4.3.0.37|[deb-src](deb-src http://archive.canonical.com/ubuntu/vivid partner)| Skype VOIP software |
|spotify-client[<sup>3</sup>](#cite2)|Unknown|0.9.17.1|[binary only](deb http://repository.spotify.com/ stable non-free)| Music service |
|taglib|source|1.9.1|[git](https://github.com/taglib) |Audio Meta-Data Library |
|vaporos-binds-xbox360[<sup>6</sup>](#cite6)|binary|1.0_all|[link](https://github.com/sharkwouter/vaporos/raw/master/pool/main/v/vaporos-binds-xbox360) |Xbox 360 bindings|
|xwiimote|source|20151218+git+bsos-1|[git](https://github.com/BrainTech/xwiimote) |Wii/WiiU device driver|

# SteamOS brewmaster games
***

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|dolphin-emu|Vivid|5.0~rc-34-9~13|[Launchpad](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa?field.series_filter=vivid)|Dolphin Emulator (stable)|
|dolphin-emu-master|Vivid|5.0+git+r81~13|[Launchpad](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa?field.series_filter=vivid)|Dolphin (daily build)|
|emulationstation|source|20151025+git|[git](https://github.com/Aloshi/EmulationStation)|Emulator front-end|
|libretro-*|Vivid|multiple|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) | Libretro cores |
|pcsx2[<sup>5</sup>](#cite5)|source|1.3.1~git20151219|[git](https://github.com/PCSX2/pcsx2)|PS2 Emulator|
|ppsspp-qt|source|1.1.1+git+bsos|[git](https://github.com/hrydgard/ppsspp)|PPSSPP Emulator|
|retroarch |Vivid|1.2.2|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) |RetroArch |
|sm-ssc[<sup>2</sup>](#cite2)|Vivid|5.0~beta3|[deb-src](http://archive.getdeb.net/ubuntu vivid-getdeb games)|Stepmania|
|snis|source|20151216+git+bsos|[git](https://github.com/ProfessorKaos64/space-nerds-in-space)|Space Nerds In Space|

# SteamOS brewmaster_testing
***

|   package name   |      release     |  version |         link                          | Short description | 
|------------------|------------------|----------|---------------------------------------|-------------------|
| Kodi |source| 16.0b4-Jarvis~git20151211 | [git](https://github.com/xbmc/xbmc)| Kodi 16.0b4 Jarvis |
|libretro* |source|20151203+git+bsos|[git](https://github.com/libretro/RetroArch) |RetroArch |
|retroarch |source|1.2.2+git+bsos|[git](https://github.com/libretro/RetroArch) |RetroArch cores|
|retroarch-assets |source|0.1+git+bsos1|[git](https://github.com/libretro/retroarch-assets) |RetroArch |
|retroarch-cg2glsl |source|1.2.2+git+bsos|[git](https://github.com/libretro/RetroArch) |RetroArch |
|retroarch-joypad-autoconfig |source|0.1+git+bsos1|[git](https://github.com/libretro/retroarch-joypad-autoconfig) |joypad configs |

# Notes regarding Ubuntu vs. Debian releases
You can find the Debian version on which your Ubuntu version is based in the file: `/etc/debian_version`. For this reason, some packages will get "upgraded" into the 15.04 equivalent. In making a build script for the Kodi stable PPA, it makes life much, much easier to base off of Vivid.
 
From 11.10 up to 15.04:
* 15.04  vivid      jessie / sid
* 14.10  utopic     jessie / sid
* 14.04  trusty     jessie / sid
* 13.10  saucy      wheezy / sid
* 13.04  raring     wheezy / sid
* 12.10  quantal    wheezy / sid
* 12.04  precise    wheezy / sid
* 11.10  oneiric    wheezy / sid

# Known external deb-src URLs and GPG key strings

## Ubuntu packages
Ubuntu packages are not "PPA's" so example deb-src lines are:
* deb-src http://archive.ubuntu.com/ubuntu vivid main restricted universe multiverse
* GPG-key(s): 437D05B5, C0B21F32

## Binary-only packages

### Spotify
* deb http://repository.spotify.com/ stable non-free
* GPG-keys(s): 94558F59

# Annotations

1. <a name="cite1"></a>While the source code of the main Skype client is available for rebuild, the core package "skype-bin" is not.
2. <a name="cite2"></a>[GetDeb Instructions for adding public key](http://www.getdeb.net/updates/ubuntu/15.04/#how_to_install)
3. <a name="cite3"></a>Binary only package, no source code available
4. <a name="cite4"></a>Requires FFMPEG to build from source
5. <a name="cite5"></a>Warning: This build is a "daily" (when I have time) build of the latest PCSX2 git source code. 
5. <a name="cite6"></a>Please be advised this package no longer provides gamepad control of script functions placed in /usr/bin. However, the scripts are still useful. Please see [this](https://github.com/ValveSoftware/SteamOS/issues/339) upstream issues ticket.