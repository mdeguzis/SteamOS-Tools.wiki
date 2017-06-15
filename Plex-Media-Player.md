<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Installation](#installation)
- [Troubleshooting](#troubleshooting)
  - [Known Issues](#known-issues)
    - [Error details: Uncaught TypeError: Cannot read property 'webChannelTransport' of undefined](#error-details-uncaught-typeerror-cannot-read-property-webchanneltransport-of-undefined)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About 

Notes and instructions for using Plex Media Player with SteamOS

# Installation

Due to a high pin value on the SteamOS packages (900), the required version of `libass5` cannot be installed via this repository. This is done so that none of Valve's packages are overwritten (for good reason). I am still unsure how I want to go about this in the future. This is proof enough that until SteamOS version 3, this package will never leave the testing repository. 

Until then, or a better route is discovered, the following is required to install PlexMediaPlayer

* The testing repository must be enabled

Installation:

```
sudo apt-get install -t brewmaster-testing libass5
sudo apt-get install plexmediaplayer
```
# Troubleshooting

## Known Issues

### Error details: Uncaught TypeError: Cannot read property 'webChannelTransport' of undefined

Known bug, will be fixed in the next build. It happens when the UI is somehow reloaded, which happens when signing in. Restarting PMP should workaround the error.

Source:  [Plex Forums](http://forums.plex.tv/discussion/comment/1186081#Comment_1186081)