<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Viewing FPS stats on SteamOS](#viewing-fps-stats-on-steamos)
  - [Voglperf](#voglperf)
  - [Using your Xbox 360 gamepad](#using-your-xbox-360-gamepad)
  - [Manually running `steamos-displayfps.sh` over SSH](#manually-running-steamos-displayfpssh-over-ssh)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Viewing FPS stats on SteamOS
Viewing FPS stats on SteamOS is not straightforward at the moment. This is also true for Big Picture Mode users. You may have tried enabling FPS stats in the desktop client in the ordinary Steam for Linux client, only to find that doesn't show up in BPM. You have some options with the custom compositor in SteamOS. One of the following below _should_ work for you.

## Voglperf

`voglperf` is now available via packages.libregeek.org. It may not work with every game (such as wrapper-based games). See https://github.com/ProfessorKaos64/voglperf

## Using your Xbox 360 gamepad

Previously, FPS stats could be toggled via an Xbox 360 gamepad. However, due to major changes with SteamOS Brewmaster, the previous udev rules in SteamOS Alchemist no longer work. The developer of VaporOS is currently looking into solutions for Brewmaster

## Manually running `steamos-displayfps.sh` over SSH

This method involves code from the script `steamos-displayfps.sh`, dumped into `/usr/bin`. You will first have to enable access to the Linux desktop by going to Settings > Interface > Enable Access to the Linux desktop. Once there, open a Terminal window by clicking the top left "Activities" word, and typing "Terminal." 

Set the user password
```
passwd
```

Install SSH access
```
sudo apt-get install openssh-server
```

From another computer, run:
```
ssh desktop@steamos
```

Install the VaporOS bindings package

```
./desktop-software install xb360-bindings
```

Then, toggle FPS stats
```
sudo runuser -l steam -c '/usr/bin/steamos-displayfps.sh'
```
