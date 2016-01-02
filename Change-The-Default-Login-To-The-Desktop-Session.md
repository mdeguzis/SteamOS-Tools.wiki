# About
This is really only useful for testing, or those who must rely on VirtualBox (or wish to) for tinkering with SteamOS. Under VirtualBox, the default steamos-session is very slow. Therefore, it is ideal to use desktop mode as the default session.

# How To
The best way would probably be disabling autologin. In desktop open terminal. If you haven't made a password yet, do so now by typing "passwd".

```
sudo nano /etc/lightdm/lightdm.conf
```

Scroll the file until you find these two lines

```
user-session=steamos
autologin-user=steam
```

Comment them out like this

```
# user-session=steamos  
# autologin-user=steam
```

Now when you reboot you'll see a login screen where you can do several things:

1. To get to "desktop" account desktop
Login: desktop; Password: the one created earlier;

2. To get to "steam" account desktop (with access to regular Steam client)
Login: steam; no password.

3. To get to Big Picture Mode

# Source
This was sourced from the [Steam Community](http://steamcommunity.com/groups/steamuniverse/discussions/1/558749190419636800/)