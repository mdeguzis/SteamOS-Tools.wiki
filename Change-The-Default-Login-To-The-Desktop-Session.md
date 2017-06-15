<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [How To](#how-to)
- [Source](#source)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This is really only useful for testing, or those who must rely on VirtualBox (or wish to) for tinkering with SteamOS. Under VirtualBox, the default steamos-session is very slow. Therefore, it is ideal to use desktop mode as the default session.

# How To
The best way would probably be disabling autologin. In desktop open terminal. If you haven't made a password yet, do so now by typing "passwd".

```
sudo nano /etc/lightdm/lightdm.conf
```

Scroll the file until you find these two lines

```
#user-session=default
#autologin-user=
```

Modify them to be:

```
user-session=gnome-session  
autologin-user=desktop
```

# Source
This was sourced from the [Steam Community](http://steamcommunity.com/groups/steamuniverse/discussions/1/558749190419636800/)