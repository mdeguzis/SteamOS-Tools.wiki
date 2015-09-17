### About
***
This page offers some details into the hosted Debian package repository at packages.libregeek.org. Now that the repository is live, it now offers some software to make installations much easier. A perfect example is RetroaAch and the cores (packages starting with libretro-*)

### Manually adding the SteamOS-Tools repository.
It is highly suggested you use the `add-debian-repos.sh` script in the root of this repository. However, if you wish to only add the steamos-tools repository, its information can be found below. The pin preference value is subject to change. I've found that it seems to play nice with `apt-cache policy` and the order of the universe :)

Source list location (preferred)
```
/etc/apt/sources.d/steamos-tools
```

Preferences file location (preferred)
```
/etc/apt/preferences.d/steamos-tools
```

Source list (add as steamos-tools.list)
```
deb http://packages.libregeek.org/SteamOS-Tools/ jessie main
deb-src http://packages.libregeek.org/SteamOS-Tools/ jessie main
```
Preferences pin
```
Package: *
Pin: origin "steamos-tools"
Pin-Priority:150
```



### Hosted packages
* Retroarch
* All available libretro cores, reuilt from [libretro/stable](https://launchpad.net/~libretro/+archive/ubuntu/stable)

More to come!