<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Services](#services)
  - [Using pastebinit](#using-pastebinit)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This page details services good for attaching log output

# Services
* [slexy](http://slexy.org/)
* [GitHub Gist](https://gist.github.com/)
* pastebinit (see below)

## Using pastebinit

A patched version of pastebinit is also available via this repository [here](http://packages.libregeek.org/SteamOS-Tools/pool/main/p/pastebinit/). The default package from Valve does not work currently. Please see [issue 449](https://github.com/ValveSoftware/SteamOS/issues/449) over at the SteamOS issue tracker.

Installing:

```
sudo apt-get install gdebi
wget -P "/tmp/http://packages.libregeek.org/SteamOS-Tools/pool/main/p/pastebinit/pastebinit_1.4-4+git+bsos4_all.deb"
sudo gdebi /tmp/pastebinit_1.4-4+git+bsos4_all.deb
```