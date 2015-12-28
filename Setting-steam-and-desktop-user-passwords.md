# About
In order to use elevated privileges requiring use of "sudo," the desktop users password must be set. Additionally, performing actions as the "steam" user requires a password to be set in order to use `su -` (switching to the home environment of user: steam). All actions must be performed from a terminal window.

# Desktop mode
This can be enabled in Steam > Settings > Display > Interface. The official support article from Valve can be found [here](https://support.steampowered.com/kb_article.php?s=a2a5aa0d55f606402a38c14aecf13316&ref=2799-WOGK-1165).

# Locating gnome-terminal
This is located by either:

1. Clicking "Activities" (top left) in desktop mode, and typing gnome-terminal
2. Navigating to `/usr/share/applications` in a file browser and opening "Terminal"

# Set the desktop password 

```
passwd
```

# Set the steam passwd

```
sudo passwd steam
```
