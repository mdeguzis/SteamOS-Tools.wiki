<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Package listings](#package-listings)
- [Packages sourced by PPA's](#packages-sourced-by-ppas)
- [Binary-only packages](#binary-only-packages)
- [Notes regarding Ubuntu vs. Debian releases](#notes-regarding-ubuntu-vs-debian-releases)
- [Known external deb-src URLs and GPG key strings](#known-external-deb-src-urls-and-gpg-key-strings)
  - [Ubuntu packages](#ubuntu-packages)
  - [Backports packages](#backports-packages)
  - [Binary-only packages](#binary-only-packages)
    - [Spotify](#spotify)
- [Annotations](#annotations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This page will hold detailed information on builds for source code, deb packages, and PPA packages. New packages that are built will start to follow the `bsos` for "Brewmaster SteamOS" to keep names shorter.

Packages last checked for updates: 20151001

# Package listings
Please see the [distribution lists](http://packages.libregeek.org/SteamOS-Tools/package_lists/) in the root of the repository pool for a list of packages and which releases they belong to. This is updated each time the pool is synced. Maintaining a separate list was beginning to take too much time. There is a list below that contains packages still sourced by PPA's. Source built package build scripts contain the upsteam source details.

# Backports packages

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
| libmbedtls-dev | sid |  2.3.0 | [Debian](https://packages.debian.org/stretch/libmbedtls-dev)| libmbedtls-dev|
| x265-79 | jessie-backports |  1.9.3 | [Debian](https://packages.debian.org/jessie-backports/libx265-79)| x265-79|

# Binary-only packages

These packages have no publicly available source code, or Debian files. There is no choice but to only include the Debian package.

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
| spotify-client | n/a |  1.0.28.89 | [Spotify website](https://www.spotify.com/us/download/linux/)| Spotify|

# Packages sourced by PPA's

Below is a list of packages built only from PPAs. This list is maintained to keep track of PPA source links.

brewmaster

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
| chromium-browser| Vivid | 47.0.2526.58 | [Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)| chromium-dev browser|
|ffmpeg|Wily|2.7.6|[Ubuntu](http://packages.ubuntu.com/vivid/ffmpeg)|FFMPEG|
|libav* packages|Wily|2.7.6|[Ubuntu](http://packages.ubuntu.com/vivid/ffmpeg)|FFMPEG|
| native-client| Vivid|20151119+git|[Launchpad](https://launchpad.net/~saiarcot895/+archive/ubuntu/chromium-dev)|Native Client toolchain|
|skype[<sup>1</sup>](#cite1)|Vivid|4.3.0.37|[deb-src](deb-src http://archive.canonical.com/ubuntu/vivid partner)| Skype VOIP software |

brewmaster_games

|   package name   |      release     |    version    |           link             | Short description | 
|------------------|------------------|---------------|----------------------------|-------------------|
|sm-ssc[<sup>2</sup>](#cite2)|Vivid|5.0~beta3|[deb-src](deb-src http://archive.getdeb.net/ubuntu vivid-getdeb games)|Stepmania|
|sorr[<sup>3</sup>](#cite3)|Vivid|5.1-1ug|[Launchpad](https://launchpad.net/~ubuntugames/+archive/ubuntu/games)|Streets of Rage Remake|

# Notes regarding Ubuntu vs. Debian releases
You can find the Debian version on which your Ubuntu version is based in the file: `/etc/debian_version`. For this reason, some packages will get "upgraded" into the 15.04 equivalent. In making a build script for the Kodi stable PPA, it makes life much, much easier to base off of Vivid.
 
From 11.10 up to 16.04:

* 16.04  xenial     stretch / sid
* 15.10  wily       jessie  / sid
* 15.04  vivid      jessie  / sid
* 14.10  utopic     jessie  / sid
* 14.04  trusty     jessie  / sid
* 13.10  saucy      wheezy  / sid
* 13.04  raring     wheezy  / sid
* 12.10  quantal    wheezy  / sid
* 12.04  precise    wheezy  / sid
* 11.10  oneiric    wheezy  / sid

# Known external deb-src URLs and GPG key strings

## Ubuntu packages
Ubuntu packages are not "PPA's" so example deb-src lines are:
* deb-src http://archive.ubuntu.com/ubuntu vivid main restricted universe multiverse
* GPG-key(s): 437D05B5, C0B21F32

## Binary-only packages

### Spotify
* deb http://repository.spotify.com/ stable non-free
* GPG-keys(s): 94558F59

# Annotations

1. <a name="cite1"></a>While the source code of the main Skype client is available for rebuild, the core package "skype-bin" is not.
2. <a name="cite2"></a>[GetDeb Instructions for adding public key](http://www.getdeb.net/updates/ubuntu/15.04/#how_to_install)
3. <a name="cite3"></a> **Must be built in a 32 bit environment**. [Git VCS source](https://launchpadlibrarian.net/193863207/sorr_5.1-1ug.dsc) seems to be protected or not available to non-Debian-maintainers. Sourcing directly from PPA for now.