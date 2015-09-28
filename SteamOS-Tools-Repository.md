<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [About](#about)
- [Stable vs testing Libregek repositories](#stable-vs-testing-libregek-repositories)
  - [Package build origins](#package-build-origins)
  - [Manually adding the SteamOS-Tools repository.](#manually-adding-the-steamos-tools-repository)
  - [Hosted packages](#hosted-packages)
  - [Outdated packages](#outdated-packages)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## About
***
This page offers some details into the hosted Debian package repository at [packages.libregeek.org](http://packages.libregeek.org). Now that the repository is live, it now offers some software to make installations much easier. A perfect example is RetroaAch and the cores (packages starting with libretro-*)

Packages are sourced from hosted sites, Debian, Ubuntu, and more. If you should have any questions about a packages origin, you can either unpack it with `dpkg -x`, or ask on irc. I Typically hang out in the #steamos IRC channel on irc.freenode.net. You can also email webmaster@libregeek.org

# Libregeek repository structure and release schedule
Currently, the brewmaster Libregeek repository contains a stable (brewmaster), and unstable (brewmaster_testing) dist release. Once some of the packaging efforts stabilize here and a regular schedule of rebuilding / testing is established, the overall flow will be:

1. Review any packaging requests and updated package versions
2. Package software for brewmaster_testing for a period of 2 weeks
3. Move brewmaster_testing software to brewmaster (if deemed stable enough).
4. Evaluation of remaining software or future plans

Eventually some kind of monthly check will take place at the start of each month to validate package versions and if they can be updated. This is barring other duties and responsibilities that require more attention. Help is very appreciated here. 

If you should want to, you could add the public release schedule with the links below.
* [ICAL](https://www.google.com/calendar/ical/5efmctbpkcsq97lgbboia0ud9k%40group.calendar.google.com/public/basic.ics)
* [HTML](https://www.google.com/calendar/embed?src=5efmctbpkcsq97lgbboia0ud9k%40group.calendar.google.com&ctz=America/New_York)

## Package build origins
For complete details regarding origin, release, and more, please see the [Packaging Information](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/Packaging-Information) wiki page. Otherwise, the "Hosted packages" section below offers a basic view of what's available. This list may not be up to date. If anything appears to be missing, be sure to report it.

## Manually adding the SteamOS-Tools repository.
***
It is highly suggested you use the `add-debian-repos.sh` script in the root of this repository. However, if you wish to only add the steamos-tools repository, its information can be found below. The pin preference value is subject to change. I've found that it seems to play nice with `apt-cache policy` and the order of the universe :)

**Source list location (preferred)**
```
/etc/apt/sources.d/steamos-tools
```

**Preferences file location (preferred)**
```
/etc/apt/preferences.d/steamos-tools
```

**Source lists**

brewmaster
```
deb http://packages.libregeek.org/SteamOS-Tools/ brewmaster main
deb-src http://packages.libregeek.org/SteamOS-Tools/ brewmaster main
```

brewmaster_testing
```
deb http://packages.libregeek.org/SteamOS-Tools/ brewmaster_testing main
```

**Preferences pinning**

pinned by origin
```
Package: *
Pin: origin "steamos-tools"
Pin-Priority:150
```

## Hosted packages
***
For more detailed information, please see the [Package build origins](#package-build-origins) section above.

**brewmaster**

|   package name   |            Description           | 
|------------------|----------------------------------|
|  kodi 15 "Isengard"  |   Kodi Media Center          |
|  plexhometheater | Plex Home Theater                |
|  antimicro       | Antimicro remapping software     |
|  retroarch       | RetroArch client frontend        |
|  libretro-*      | Libretro cores                   |
|  lutris          | Lutris open gaming platform      |
|  stepmania       | DDR-Like arcade game             |

**brewmaster_testing**

|   package name        |            Description           | 
|-----------------------|----------------------------------|
|  kodi 16 "Jarvis"     | Kodi Media Center                |


## Outdated packages
***
If you or anyone should see a package that is out of date, please let me know. I will try to accomdate updating it in a reasonable amount of time. You can do this by submitting an issues ticket. Most packages that are rebuilt from Ubuntu, are of the Trust release, but this is subject to change.