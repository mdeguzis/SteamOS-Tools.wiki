<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Console commands](#console-commands)
- [Troubleshooting](#troubleshooting)
  - [I can't save the video settings!](#i-cant-save-the-video-settings)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

Info for FTE Quake

# Console commands

See: [The Console Commands List](http://quake.wikia.com/wiki/Console_Commands)

# Troubleshooting

## I can't save the video settings!

I am still looking into this. What seems to work, is adding `vid_restart "1"` below to your video section in `$HOME/.fte/id1/fte.cfg`:

```
// Video config
vid_desktopsettings "0" //Ignore the values of vid_width and vid_height, and just use the same settings that are used for the desktop.
vid_displayfrequency ""
vid_height "768"        //The screen height to attempt to use, in physical pixels. 0 means use desktop resolution.
vid_width "1366"        //The screen width to attempt to use, in physical pixels. 0 means use desktop resolution.
...
vid_wait "0"
vid_restart "1"
```

This should work, and has worked for me in situations like this. Other than this, it could mean there are permissions issues in/on your id1/ folder, or a `vid_restart` command in another conflicting configuration file. You may have to remove this hack, if you wish to change the video settings again.