<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Booting directly into Kodi or a certain application](#booting-directly-into-kodi-or-a-certain-application)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About 
This wiki page details various "tips and tricks" around SteamOS and SteamOS-Tools. 

# Booting directly into Kodi or a certain application
You achieve what this by replacing the last line of `/usr/bin/steamos-session` with:

```
steam -tenfoot -steamos -enableremotecontrol steam://rungameid/11312753474682224640
```

You can obtain this application ID of a non-Steam game by typically running the application, then checking the output out `/tmp/dumps/steam_stdout.txt' 