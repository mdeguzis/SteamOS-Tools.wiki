<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Troubleshooting](#troubleshooting)
  - [I can't launch the game, even after generating the WAD files](#i-cant-launch-the-game-even-after-generating-the-wad-files)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

Doom64EX is a reverse-engineering project aimed to recreate Doom64 as close as possible with additional modding features.

# Troubleshooting

## I can't launch the game, even after generating the WAD files

When you generate the doom files with the executable, they may not be marked executable:

```
Sucessfully created /home/desktop/doom64.wad
Writing Soundfont File...

Sucessfully created /home/desktop/doomsnd.sf2
desktop@steamos:~$ ls -la /home/desktop/doom64.wad
-r-------- 1 desktop desktop 8641888 Jul 30 07:25 /home/desktop/doom64.wad

desktop@steamos:~$ ls -la /home/desktop/doomsnd.sf2
-r-------- 1 desktop desktop 5429302 Jul 30 07:25 /home/desktop/doomsnd.sf2
```

Correct them with:

```
chmod 644 doom64.wad
chmod 644 doomsnd.sf2
```