# About 

Notes and instructions for using Plex Media Player with SteamOS

# Installation

Due to a high pin value on the SteamOS packages (900), the required version of `libass5` cannot be installed via this repository. This is done so that none of Valve's packages are overwritten (for good reason). I am still unsure how I want to go about this in the future. This is proof enough fact that until SteamOS version 3, this package will never leave the testing repository. 

Until then, or a better route is discovered, the following is required to install PlexMediaPlayer

* The testing repository must be enabled
* You must have a Plex Pass subscription

Installation:

```
sudo apt-get install libass5=0.13.2+git+bsos1-1
sudo apt-get install plex-media-player
```

Please reference the current versio nof libass5 from the [package repository](http://packages.libregeek.org/steamos-tools/package_lists/brewmaster_testing_main.txt). You must use the exact version.

# Troubleshooting