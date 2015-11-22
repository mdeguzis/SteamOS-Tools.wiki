<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Prerequisites](#prerequisites)
- [Installing](#installing)
- [How to use](#how-to-use)
- [Please note](#please-note)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This script installs the necessary packages for pairing Sony Dualshcok 3 PS3 Controllers, 
and subsequently attempts to pair them.
 
# Prerequisites
You will need to properly have added the Debian and Libregeek sources added to your system, You can use the `add-debian-repos.sh` script in the main SteamOS-Tools repository to add these automatically. You will need a supported bluetooth receiver, a generic listing of which can be found [here](http://elinux.org/RPi_USB_Bluetooth_adapters). You will also need a micro-USB cable for your PS3 controller to pair it to the bluetooth receiver, commonly used with mobile phones ([example](http://cdn.instructables.com/FGN/DYBR/GAPV7ZJX/FGNDYBRGAPV7ZJX.MEDIUM.jpg)).
 
# Installing
As of 20151122, ds4drv is now packaged for packages.libregeek.org. You must have enabled the Debian/Libregeek repositories noted in the main readme file for this repository.

Install ds4drv using the following command:
```
sudo apt-get install ds4drv
```

# How to use
After prerequisites packages are installed, some post-install configuration steps will fire off. The systemd service should now be running. To Pair your PS4 controller, please press the **Share button, followed by the PS** button. The front LED will rapidly flash. After about 4-8 seconds, it should change to a solid color, indicating pairing completion. If you experience issues pairing, please reboot.

A video tutorial can be found at the [[Videos-and-Tutorials]] wiki page.

# Please note

Submit all questions, comments, and pull requests to the issues and pull requests area.