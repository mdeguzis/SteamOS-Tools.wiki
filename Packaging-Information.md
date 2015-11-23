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

Packages last checked for updates: 20150926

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
|antimicro|source|20151006+git|[GitHub](https://github.com/Ryochan7/antimicro)|Antimicro|
|afpfs-ng|Vivid| 0.8.1-5|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa)|Apple protocol|
| chromium-browser| Vivid | 47.0.2526.58 | [Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)| chromium-dev browser|
|libcrossguid1|source|20151123+git+bsos|[git](https://github.com/graeme-hill/crossguid)|CXX C++ GUID/UUID library|
|ffmpeg|Vivid|2.5.8|[Ubuntu](http://packages.ubuntu.com/vivid/ffmpeg)|FFMPEG|
|Kodi|source|15.2|[GitHub](https://github.com/xbmc/xbmc)| Kodi 15.2 "Isengard"|
|plexhometheater |Trusty |1.4.1.469|[Launchpad](https://launchpad.net/~plexapp/+archive/ubuntu/plexht)   | Plex Home Theater |
|libcec|source| 3.0.1+git|[git](https://github.com/Pulse-Eight/libcec)|library|
|mpv|source|0.11.0|[git](https://github.com/mpv-player/mpv-build")|CLI Media Player|
|mpv-build-deps|source|0.11.0|[git](https://github.com/mpv-player/mpv-build")|Build deps for mpv|
|obs-studio|source|0.12.2+git|[git](https://github.com/jp9000/obs-studio)|Broadcasting program|
|libplatform |source|1 1.0.10+git|[git](https://github.com/Pulse-Eight/platform/) |library |
|libkodiplatform |source|16.0.0+git|[git](https://github.com/xbmc/kodi-platform) |library |
| cmake | source| 20151025+git | [git](https://cmake.org/cmake.git)| cmake (For PMP builds)|
| Kodi | source| 16.0 "Jarvis" | [GitHub](https://github.com/xbmc/xbmc)| Kodi Media Center|
| native-client| Vivid|20151119+git|[Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)|Native Client toolchain|
|qtsixa |source|20151027+git|[git](https://github.com/arcsur/qtsixa) |QTSixa |
|shairplay*|Vivid (nightly)|0.9.0.1-2|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/xbmc-nightly/+packages?field.name_filter=&field.status_filter=published&field.series_filter=vivid) | Libretro cores |
|simplescreenrecorder|source|0.3.6+git+SteamOS2|[Launchpad](hhttps://github.com/MaartenBaert/ssr) | Simple Screen Recorder |
|simplescreenrecorder-lib|source|0.3.6+git+SteamOS2|[Launchpad](hhttps://github.com/MaartenBaert/ssr) | SSR lib |
|skype<sup>1</sup>|Vivid|4.3.0.37|[deb-src](deb-src http://archive.canonical.com/ubuntu/vivid partner)| Skype VOIP software |
|python-speedtest-cli|source|20151006+git|[git](https://github.com/sivel/speedtest-cli)| Network speed test |
|spotify-client<sup>2</sup>|Unknown|0.9.17.1|[binary only](deb http://repository.spotify.com/ stable non-free)| Network speed test |
|tablib |Vivid|1.9.1-2.2|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa) |library |

# SteamOS brewmaster games
***

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|dolphin-emu|Vivid|5.0~rc-34-9~13|[Launchpad](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa?field.series_filter=vivid)|Dolphin Emulator (stable)|
|dolphin-emu-master|Vivid|4.0+git+r70~10|[Launchpad](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa?field.series_filter=vivid)|Dolphin (daily build)|
|emulationstation|source|20151025+git|[git](https://github.com/Aloshi/EmulationStation)|Emulator front-end|
|libretro-*|Vivid|multiple|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) | Libretro cores |
|pcsx2|Vivid|3:1.3.1~git20150810|[Launchpad](https://launchpad.net/~gregory-hainaut/+archive/ubuntu/pcsx2.official.ppa)|PS2 Emulator|
|ppsspp-qt|Vivid|1.0.1+r45|[Launchpad](https://launchpad.net/~ppsspp/+archive/ubuntu/stable)|PPSSPP Emulator|
|retroarch |Vivid|1.2.2|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) |RetroArch |
|sm-ssc<sup>2</sup>|Vivid|5.0~beta3|[deb-src](http://archive.getdeb.net/ubuntu vivid-getdeb games)|Stepmania|
|snis|source|20151122+git+SteamOS2|[GitHub](https://github.com/smcameron/space-nerds-in-space)|Space Nerds In Space|

# SteamOS brewmaster_testing
***

|   package name   |      release     |  version |         link                          | Short description | 
|------------------|------------------|----------|---------------------------------------|-------------------|
| chromium-browser| Vivid | 47.0.2526.58 | [Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)| chromium-dev browser|
| cmake | source| 20151025+git | [git](https://cmake.org/cmake.git)| cmake (for PMP build)|
| Kodi | source| 16.0 "Jarvis" | [GitHub](https://github.com/xbmc/xbmc)| Kodi Media Center|
| native-client| Vivid|20151119+git|[Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)|Native Client toolchain|
|obs-studio<sup>4</sup>|source|20151005+git|[GitHub](https://github.com/jp9000/obs-studio)|obs-studio|
|pcsx2-unstable|source|1.3.1+r134814|[GitHub](https://github.com/PCSX2/pcsx2)|PCSX2|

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

1. While the source code of the main Skype client is available for rebuild, the core package "skype-bin" is not.
2. [GetDeb Instructions for adding public key](http://www.getdeb.net/updates/ubuntu/15.04/#how_to_install)
3. Binary only package, no source code available
4. Requires FFMPEG to build from source