<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Enabling Debian and Libregeek sources](#enabling-debian-and-libregeek-sources)
- [Hosted packages](#hosted-packages)
- [Usage](#usage)
  - [Options](#options)
  - [Types](#types)
- [Warning regarding the retroarch-src type and kodi-src](#warning-regarding-the-retroarch-src-type-and-kodi-src)
  - [Post build instructions for Retroarch](#post-build-instructions-for-retroarch)
- [Please note](#please-note)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
***
This script aids in installing basic, extra, emulation,or custom 
sets of Debian software to SteamOS. 

The package install loop checks all packages one by one if they are installed first. 
If any given pkg is not, it then checks for a prefix !broken! in any dynamically called list
(basic,extra,emulation, and so on). Pkg names marked !broken! are skipped and the rest are attempted to be installed. 

# Enabling Debian and Libregeek sources

Please see the [Add Debian Sources and Repositories](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Adding-Debian-Sources-and-Repositories) wiki page.

# Hosted packages

There is now a Debian personal repository hosted at packages.libregeek.org. Be sure to check out the "hosted packages" section below! The wiki entry also contains repository information if you should wish to add the repository manually.

[SteamoS-Tools Repository](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository)

# Usage

You can run the utility using the following options:

```
git clone https://github.com/ProfessorKaos64/SteamOS-Tools
cd SteamOS-Tools
./desktop-software.sh [option] [type]
```

## Options
***
`install`     
installs software based on type desired 

`uninstall`     
uninstalls software based on type installed already  

`list`     
lists softare pacakges in each install group  

`test`       
perform a dry-run installation of package(s) 

`check`         
Run quick check on package(s)  

## Types
***
`basic`    
installs basic Debian software (based on [Distrowatch](http://distrowatch.com/table.php?distribution=debian))  

`extra`  
installs extra softare based on feedback and personal preference  

`emulation`          
retroarch and associated emulators. (in-progress, debs need built)  

`emulation-src-deps`            
Packages required for [building](https://wiki.debian.org/CreatePackageFromPPA) Debian packages from emulator source code (e.g. ppa:libretro/stable). (in-progress)  

`games-pkg`           
Installs a some Linux games that you can then add to Steam via the "add non-Steam game" option.

`gaming-tools`         
Installs some gaming tools, such as jstest, WINE, and more.

`kodi`  
Installs the media center software, Kodi (currently broken).

`kodi-src`  
Builds Kodi from source. Please reference the [Kodi wiki page](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Kodi-from-source)

`plex`      
Kicks off an automated script to install Plex Home Theater  

`retroarch`  
Installs Retroarch and available cores using rebuilt packages from the [Libretro/stable](https://launchpad.net/~libretro/+archive/ubuntu/stable) Ubuntu PPA.

`retroarch-src`  
Installs prerequisite packages for compiling emulation packages from source and then compiles and builds libretro packages from source (will take some time to install). See the [script header](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/master/scriptmodules/emu-from-source.shinc) for the latest test stats on build time.

`upnp-dlna`            
packages required UPnP / DLNA streaming from a mobile device (experimental / in-progres)   

`<pkg_name>`     
Installs package(s) specifified from Alchemist/Wheezy. You can specify any number of space-delimited packages such as "pkg1 pkg2 pkg3".  

`webapp`  
Installs Chrome and configures "web apps" to be used in SteamOS BPM, controlled using a controller

`xbox-bindings`      
Installs the nice set of controller bindings from [Sharkwouter](https://github.com/sharkwouter) and his [VaporOS 2](https://steamcommunity.com/groups/steamuniverse/discussions/1/612823460253620427/) SteamOS variant

# Warning regarding the retroarch-src type and kodi-src
***
Installing retroarch and the emulators takes a very long time!. Please be aware of this before attempting the installation. Installing prerequisite packages, building Retorarch, and the libretro cores, is time-intensive. The MAME and MESS cores take up most of this time.

The same overall warnings apply to building Kodi from source as well.

## Post build instructions for Retroarch
***

Please see the [Retroarch](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Retroarch) wiki page.

# Please note
***

Submit all questions, comments, and pull requests to the issues and pull requests area of this git repository here. `sudo` access is required for package installations. All code is available for review.