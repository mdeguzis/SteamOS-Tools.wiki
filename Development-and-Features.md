<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Development Cycle](#development-cycle)
- [How it all works](#how-it-all-works)
  - [The big cheese - desktop-software.sh](#the-big-cheese---desktop-softwaresh)
- [Functions](#functions)
- [Repository structure](#repository-structure)
- [Upcoming Planned Features](#upcoming-planned-features)
- [Requesting Features](#requesting-features)
- [Contributing](#contributing)
  - [Merge conflicts](#merge-conflicts)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->



<a name="dev"></a>
***
# Development Cycle

Generally speaking "unstable" release marks are odd numbers, "stable" release marks are well...stable. The master branch is considered the most stable, but beta versions that feel "comfortable" can have these version numbers too. Sometimes, an "rc", aka a "release candidate" may show up, where I feel things are fairly good, but still need some verification.

**Version notation:**    
[0.0.0], denoting [milestone.subrelease.fixes]

# Libregeek Repository cycle
Please see the [SteamOS Tools Repository](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository) wiki page.

<a name="how-it-works"></a>
***
# How it all works

This section notes how this repository is setup to give you a better idea of where objects come from, how to improve upon them, and make suggestions, corrections, or report issues.

## The big cheese - desktop-software.sh
This file drives all key components for installations. While utilities/ and a few other directories contain some standalone scripts, `desktop-software.sh` drives all of this. Below is a general account of the flow the script.

1. User requests a [software type](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L367) to be installed
2. A [warning screen](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L601) is shown, which also doubles to check, and add upon request, the needed Debian sources.
3. The script checks for [arguments](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L23), and also determines if we are dealing with a [custom software list](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L47), over pre-made types.
4. [script modules](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L213) are sourced via a [common import function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L131)
5. The [main function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L706) runs, importing the modules based on the path to the module within `scriptmodules/`
6. The [software type](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L410) function runs, assigning specific software lists and/or running a specific script for the given type.
7. Software types are [checked](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L736) for which action they should be performing, may it be uninstall, list packages, check packages, or install.
8. The [software function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L500) then runs on types that requested it, setting the correct mode, and apt-cache directory. Each item in the software list is ran through a for-loop to install the package. Some basic checks account for failure.
9. [Supplemental scripts](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L772) are hooked into the requested software type, if needed.
10. Packages are cleaned up for those that are not needed any more.

# Functions

* Function names follow (or try to) the location or purpose they serve. For example, script modules are prefixed with the acronym they follow, such as `rpc_configure_common` that lives with `scriptmodules/retroarch-post-cfgs.shinc`

# Repository structure

This section describes what each directory is on a general level.

* Main directory - desktop-software.sh script, add-debian-repos.sh script, authors file, readme file, contributing guide, and the repo disclaimer.
* Artwork - SteamOS BPM banners and various images.
* cfgs - Configuration files for desktop shortcuts, gamepads, init scripts, retroarch, software lists, web apps, and other various software.
* docs - External installation guides.
* ext-game-istallers - installer scripts and files for games outside of Steam, or modification of those within it.
* extra - scripts not intended for general users, such as uploading built packages to libregeek.org
* scriptmodules - pluggable script modules for use with desktop-software.sh only. This allows all scripts called by desktop-software (as well as sub-scripts) to utilize functions at any time. 
* Supplemental - This directory is not used for much, and may be consolidated into the "extra" directory, or vice-versa. Currently only holds some libraries for Widevine support under Chromium.
* Utilities - Various tools to supplement desktop-software.sh script types or facilitate other duties, such as building packages, test environments, automation scripts, and more. 

# Upcoming Planned Features

* Start conversion of Launchpad sources for packages to use upstream sources instead
* Add pairing script for Sony DS4 ([DS4DRV](https://github.com/chrippa/ds4drv))
* A lot of code cleanup for bash code
* Create a workable script helper for EmulationStation to allow custom emulators to be used within SteamOS (vs. using Retroarch). 
  * This would be a bit like Ice, but not destroy/inflate your Steam categories (one thing I do not care for, and a pain to cleanly remove). 
  * The aim would be to launch a front-end from one shortcut vs. having 100/1000 tiles to scroll through in BPM.
  * Setup configuration files for common controllers, making it as seamless as possible and remove guesswork for user.
* Create Bluetooth pairing script for Dualshock 4 Playstation controllers.
* Display rate tool for Steam session (steamcompmgr)? Possibly some sort of `xrandr --output DVI-I-1 --mode 1920x1080 --rate 144` script.
* Add a build of the new [Plex Media Player](https://github.com/plexinc/plex-media-player) application to brewmaster_testing

<a name="requests"></a>
***
# Requesting Features

Please understand that working in new features takes time. 

<a name="contributing"></a>
***
# Contributing
Please take time to read the [Testing checklist](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Testing-Checklist), as well as [this](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project) helpful guide.

# Backporting packages
Backporting a newer Debian package is not out of the questin. [Here](https://wiki.debian.org/SimpleBackportCreation) is an example for mame, detailed in the Debain wiki. release available in sid/experimental. If the package you're looking for not available in Sid, but in a Ubuntu PPA, you can have a look at [CreatePackageFromPPA](https://wiki.debian.org/CreatePackageFromPPA).

See "Creating Packages" for more information.

# Creating packages
There are available [build scripts](https://github.com/ProfessorKaos64/SteamOS-Tools/tree/brewmaster/utilities/build-scripts) for building from src, PPA, or by using  a template.
* [Templates](https://github.com/ProfessorKaos64/SteamOS-Tools/tree/brewmaster/utilities/build-scripts/templates)
* build-deb-from-ppa.sh
* build-deb-from-src.sh

## Merge conflicts
If you are contributing code, and merging upstream commits against your own, a useful practice is to setup a 'mergetool' like kdiff3. For more, please see the [gitguys](http://www.gitguys.com/topics/merging-with-a-gui/) tutorial.