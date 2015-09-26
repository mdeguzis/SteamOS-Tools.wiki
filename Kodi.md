#Usage
***
Please ensure you have this github repository cloned and Debian/Libreek [sources](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Adding-Debian-Sources-and-Repositories) are added.

## Installation via packaged source build
This packaged version is currently only available via the brewmaster_testing dist release of the Libregeek package repository. Please see the [package repository](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository) wiki page for more.
```
sudo apt-get install kodi
```

## Building from source code:

Building the latest Kodi software packages from source is called from the main `desktop-software` script.

```
./desktop-software.sh install kodi-src
```