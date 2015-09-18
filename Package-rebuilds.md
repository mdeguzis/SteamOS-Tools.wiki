## Based off of Ubuntu PPA


SteamOS Alchemist

|   package name   |      release     |     link                                        | Short description | 
|------------------|------------------|-------------------------------------------------|-------------------|

SteamOS brewmaster

|   package name   |      release     |     link                                        | Short description | 
|------------------|------------------|-------------------------------------------------|-------------------|
|plexhometheater |Trusty |[Launchpad](https://launchpad.net/~plexapp/+archive/ubuntu)   | Plex Home Theater |
|retroarch |Trusty|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) |RetroArch |
|libretro-*|Trusty|[Launchpad](https://launchpad.net/~libretro/+archive/ubuntu/stable) | Libretro cores |

SteamOS brewmaster_testing

|   package name   |      release     |     link                                        | Short description | 
|------------------|------------------|-------------------------------------------------|-------------------|
|grive             | trusty           |[Launchpad](https://launchpad.net/~nilarimogard/+archive/ubuntu/webupd8)| Google drive integration (grive2)

## Notes regarding Ubuntu vs. Debian releases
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

