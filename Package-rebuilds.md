# Based off of a Ubuntu PPA

SteamOS Alchemist

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|

SteamOS brewmaster

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|antimicro|Vivid|2.19.2-1|[Launchpad](https://launchpad.net/~ryochan7/+archive/ubuntu/antimicro) | Antimicro |
|plexhometheater |Trusty |1.4.1.469|[Launchpad](https://launchpad.net/~plexapp/+archive/ubuntu/plexht)   | Plex Home Theater |
|retroarch |Trusty|1.2.2|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) |RetroArch |
|libretro-*|Trusty|multiple|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) | Libretro cores |

SteamOS brewmaster_testing

|   package name   |      release     |  version |         link                       | Short description | 
|------------------|------------------|----------|---------------------------------------|-------------------|
| grive | vivid | 0.4.0-1 | [Launchpad](https://launchpad.net/~nilarimogard/+archive/ubuntu/webupd8)| Google drive integration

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

