<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [SteamOS alchemist](#steamos-alchemist)
- [SteamOS alchemist_testing](#steamos-alchemist_testing)
- [SteamOS brewmaster main](#steamos-brewmaster-main)
- [SteamOS brewmaster games](#steamos-brewmaster-games)
- [SteamOS brewmaster_testing](#steamos-brewmaster_testing)
- [Notes regarding Ubuntu vs. Debian releases](#notes-regarding-ubuntu-vs-debian-releases)
- [Known external deb-src URLs and GPG key strings](#known-external-deb-src-urls-and-gpg-key-strings)
  - [Ubuntu packages](#ubuntu-packages)
  - [Binary-only packages](#binary-only-packages)
    - [Spotify](#spotify)
- [Annotations](#annotations)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About
This page will hold detailed information on builds for source code, deb packages, and PPA packages. New packages that are built will start to follow the `bsos` for "Brewmaster SteamOS" to keep names shorter.

Packages last checked for updates: 20151001

# Package listings
Please see the distribution lists in the root of http://packages.libregeek.org/ for a list of packages and which releases they belong to. This is updated each time the pool is synced.

# Notes regarding Ubuntu vs. Debian releases
You can find the Debian version on which your Ubuntu version is based in the file: `/etc/debian_version`. For this reason, some packages will get "upgraded" into the 15.04 equivalent. In making a build script for the Kodi stable PPA, it makes life much, much easier to base off of Vivid.
 
From 11.10 up to 15.04:
* 15.04  vivid      jessie / sid
* 14.10  utopic     jessie / sid
* 14.04  trusty     jessie / sid
* 13.10  saucy      wheezy / sid
* 13.04  raring     wheezy / sid
* 12.10  quantal    wheezy / sid
* 12.04  precise    wheezy / sid
* 11.10  oneiric    wheezy / sid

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
3. <a name="cite3"></a>Binary only package, no source code available
4. <a name="cite4"></a>Requires FFMPEG to build from source
5. <a name="cite5"></a>Warning: This build is a "daily" (when I have time) build of the latest PCSX2 git source code. 
5. <a name="cite6"></a>Please be advised this package no longer provides gamepad control of script functions placed in /usr/bin. However, the scripts are still useful. Please see [this](https://github.com/ValveSoftware/SteamOS/issues/339) upstream issues ticket.