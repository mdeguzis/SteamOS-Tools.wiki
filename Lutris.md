# About
Lutris is an open source gaming platform for GNU/Linux. It makes gaming on Linux easier by taking care of managing, installing and providing optimal settings for games.Lutris does not sell games, you have to provide your own copy of the games unless they are Open Source or Freeware. The games can be installed anywhere you want on your system, the tool does not impose anything.

Lutris relies on various programs referenced as 'runners' to provide a vast library of games. These runners (with the exception of Steam,Desura and Web browsers) are provided by lutris, you don't need to install them with your package manager

# Resources
* [Main website](https://lutris.net/)
* [GitHub](https://github.com/lutris/lutris)
* [Wiki](https://github.com/lutris/lutris)

# Steam integration
Note:  
This piece was sourced from the [Lutris wiki](https://github.com/lutris/lutris/wiki/Steam-Integration).

Running [Lutris](http://lutris.net) games from [Steam](http://store.steampowered.com/) allows you to easily both install and run games directly from the Steam interface. Perform the following steps to add Lutris games to Steam:

1. Select *Games* -> *Add a non-Steam game to my Library*...
2. Click *Browse*, filter by file type of *All Files*, and the find the executable of `lutris`
3. Right click on the new "lutris" shortcut and select *Properties*
4. Rename the title to the name of the game you would like to add. For example: [`SuperTux`](https://lutris.net/games/supertux/)
5. Set the launch options to `lutris:supertux`, where [`supertux`](https://lutris.net/games/supertux/) is the slug of the game, found in the URL of the game on the [Lutris website](https://lutris.net)
6. Add an icon from either [Steam Banners](http://steambanners.booru.org/), [/r/steamgrid](https://reddit.com/r/steamgrid), or [TheGamesDB](http://thegamesdb.net/)

# Kodi integration
Rob Loach, a Steam community member, Redditor, and Lutris aficionado, recently worked out integration of Lutris into Kodi. This is a work in progress, and will not currently work with the master tree of Lutris until the pull request is merged. This integration may be worked into SteamOS-Tools, but the decision on how, or if, has yet to be decided.

## Install

1. Download the addon
  ```
  git clone https://github.com/RobLoach/script.lutris.git /tmp/script.lutris
  ```

2. Move file into steam user account location, 
  ```
  sudo mv /tmp/script.lutris /home/steam/.kodi/addons
  ```

3. Correct owner/permissions 
  ```
  sudo chown steam:steam /home/steam/.kodi/addons/script.lutris
  ```

4. Enable the addon in Kodi
  ```
  System -> Addons -> Program add-ons -> Lutris -> Enable
  ```

5. Configure the addon to ensure the Lutris executable is correct

6. This requires [Lutris JSON support](https://github.com/lutris/lutris/pull/240), so get @strycore to merge it and make a Lutris release

## About

- Author: [Rob Loach](http://robloach.net)
- Source: [GitHub](http://github.com/RobLoach/script.lutris/)