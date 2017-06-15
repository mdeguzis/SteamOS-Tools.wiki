<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Big fonts (text scaling) fix for SteamOS desktop mode](#big-fonts-text-scaling-fix-for-steamos-desktop-mode)
- [How To](#how-to)
- [Reset scaling](#reset-scaling)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Big fonts (text scaling) fix for SteamOS desktop mode

# How To

1. Enable linux desktop in Settings -> Interface, then exit to desktop. 
2. Run Terminal

The fix:

```
gsettings set org.gnome.desktop.interface text-scaling-factor 1.0
```

# Reset scaling

```
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

Source: [SteamCommunity](http://steamcommunity.com/groups/steamuniverse/discussions/1/648814841787410621/)