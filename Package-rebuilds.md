# Based off of a Ubuntu PPA

SteamOS Alchemist

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|

SteamOS brewmaster

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|antimicro|Vivid|2.19.2-1|[Launchpad](https://launchpad.net/~ryochan7/+archive/ubuntu/antimicro)|Antimicro|
|afpfs-ng|Vivid| 0.8.1-5|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa)|Apple protocol|
|plexhometheater |Trusty |1.4.1.469|[Launchpad](https://launchpad.net/~plexapp/+archive/ubuntu/plexht)   | Plex Home Theater |
|libcec|Vivid| 3.0.1-1|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa)|library|
|libretro-*|Trusty|multiple|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) | Libretro cores |
|platform |Vivid|1.0.10-1|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa) |library |
|retroarch |Trusty|1.2.2|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa) |RetroArch |
|shairplay*|Vivid (nightly)|0.9.0.1-2|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/xbmc-nightly/+packages?field.name_filter=&field.status_filter=published&field.series_filter=vivid) | Libretro cores |
|tablib |Vivid|1.9.1-2.2|[Launchpad](https://launchpad.net/~team-xbmc/+archive/ubuntu/ppa) |library |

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

