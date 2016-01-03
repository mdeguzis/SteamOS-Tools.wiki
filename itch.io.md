# About
***
Itch.io is an _in progress_ desktop application that you can download and run games from itch.io with. Additionally you should be able to update games and get notified when games are updated. The goal is not to replace the itch.io website.

# Installing
***
Due to current issues building from scratch (uses newer Sid packages), a precompiled Debian package is installed and configured by the desktop-software.sh script hook. See `ep_install_itchio` [here](https://github.com/ProfessorKaos64/SteamOS-Tools/blob/brewmaster/scriptmodules/extra-pkgs.shinc#L192). 

```
cd SteamOS-Tools
./desktop-software.sh install itchio
```

Add "Itch.io" as a non-Steam game in Settings > Add Library Shortcut.

# Issues
***
This application is under heavy development. 

## I get "Error on login: socket hang up"
This often happens with nNetwork issues. Reboot SteamOS.

log:  http://slexy.org/view/s20Bbqig1m  
See: [this issues ticket](https://github.com/itchio/itch/issues/120) on the Itch.io github tracker.   

## I can't launch games after installing them on SteamOS BPM
This is being actively looked at. Games launch in Desktop mode, but not BPM.
