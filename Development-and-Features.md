### Table of Contents
* [Development Cycle](#dev)
* [How it all works](#how-it-works)
* [Upcoming Planned Features](#upcoming)
* [Requesting Features](#requests)

<a name="dev"></a>
***
## Development Cycle

Generally speaking "unstable" release marks are odd numbers, "stable" release marks are well...stable. The master branch is considered the most stable, but beta versions that feel "comfortable" can have these version numbers too. Sometimes, an "rc", aka a "release candidate" may show up, where I feel things are fairly good, but still need some verification.

**Version notation:**    
[0.0.0], denoting [milestone.subrelease.fixes]


<a name="how-it-works"></a>
***
## How it all works

This section notes how this repository is setup to give you a better idea of where objects come from, how to improve upon them, and make suggestions, corrections, or report issues.

##### The big cheese - desktop-software.sh
This file drives all key components for installations. While utilities/ and a few other directories contain some standalone scripts, `desktop-software.sh` drives all of this. Below is a general account of the flow the script.

1. User requests a [software type](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L410) to be installed
2. A [warning screen](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L646) is shown, which also doubles to check, and add upon request, the needed Debian sources.
3. The script checks for [arguments](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L23), and also determines if we are dealing with a [custom software list](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L47), over pre-made types.
4. [script modules](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L213) are sourced via a [common import function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L114)
5. The [main function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L735) runs, importing the modules based on the path to the module within `scriptmodules/`
6. The [software type](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L410) function runs, assigning specific software lists and/or running a specific script for the given type.
7. Software types are [checked](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L765) for which action they should be performing, may it be uninstall, list packages, check packages, or install.
8. Further checks occur to ensure multi-arch support, and [Pre-requisite packages](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L410) are installed for general use of the main script.
9. The [software function](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L500) then runs on types that requested it, setting the correct mode, and apt-cache directory. Each item in the software list is ran through a for-loop to install the package. Some basic checks account for failure.
10. [Supplemental scripts](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/testing-b/desktop-software.sh#L801) are hooked into the requested software type, if needed.
11. Packages are cleaned up for those that are not needed any more.

<a name="upcoming"></a>
***
## Upcoming Planned Features

* Repack of Libretro Stable PPA to provide direct deb packages over building Retroarch and Libretro cores from source
* Script to generate new Retorarch/Libretro deb packages when needed

<a name="requests"></a>
***
## Requesting Features

Please understand that working in new features takes time. 