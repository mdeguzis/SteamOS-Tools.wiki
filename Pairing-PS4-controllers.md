Skip to content
This repository  
Search
Pull requests
Issues
Gist
 @ProfessorKaos64
 Unwatch 9
  Star 30
 Fork 3 ProfessorKaos64/SteamOS-Tools
 Delete Page Page History New Page
Editing Pairing PS3 controllers
 
Pairing PS3 controllers
Write Preview
h1 h2 h3   B i   Edit mode:  
Block Elements
Span Elements
Miscellaneous
Paragraphs & Breaks
Headers
Blockquotes
Lists
Code Blocks
Horizontal Rules
To create a paragraph, simply create a block of text that is not separated by one or more blank lines. Blocks of text separated by one or more blank lines will be parsed as paragraphs.

If you want to create a line break, end a line with two or more spaces, then hit Return/Enter.


<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
- [Please note](#please-note)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### About
This script installs the necessary packages for pairing Sony Dualshcok 3 PS3 Controllers, 
and subsequently attempts to pair them.
 
### Prerequisites
You will need to properly have added the Debian and Libregeek sources added to your system, You can use the `add-debian-repos.sh` script in the main SteamOS-Tools repository to add these automatically. You will need a supported bluetooth receiver, a generic listing of which can be found [here](http://elinux.org/RPi_USB_Bluetooth_adapters). You will also need a micro-USB cable for your PS3 controller to pair it to the bluetooth receiver, commonly used with mobile phones ([example](http://cdn.instructables.com/FGN/DYBR/GAPV7ZJX/FGNDYBRGAPV7ZJX.MEDIUM.jpg)).
 
### Usage

Install and run the script using the following command:
```
./pair-ps4-bluetooth.sh
```

Alternatively, and ideally, clone the repo for easy updates
```
git clone https://github.com/ProfessorKaos64/SteamOS-Tools
cd SteamOS-Tools/utilties
./pair-ps4-bluetooth.sh
```

After prerequisites packages are installed, some post-install configuration steps will fire off. The systemd service should now be running. To Pair your PS4 controller, please press the Share+PS button until it rapidly starts to flash. After about 4-8 seconds, it should change to a solid color, indicating pairing completion. If you experience issues pairing, please reboot.

A video tutorial can be found at the [[Videos-and-Tutorials]] wiki page.

### Please note

Submit all questions, comments, and pull requests to the issues and pull requests area.