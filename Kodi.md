<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Usage](#usage)
  - [Installation via packaged source build](#installation-via-packaged-source-build)
  - [Building from source code:](#building-from-source-code)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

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