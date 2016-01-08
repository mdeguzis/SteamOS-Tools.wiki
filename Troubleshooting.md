<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Debugging SteamOS upgrade issues](#debugging-steamos-upgrade-issues)
  - [Digging further down the rabbit hole**](#digging-further-down-the-rabbit-hole)
  - [Notes regarding unattended upgrades](#notes-regarding-unattended-upgrades)
  - [Examples of logs with issues](#examples-of-logs-with-issues)
- [Script [NAME] doesn't work! Fix it!](#script-name-doesnt-work-fix-it)
- [I can't install [PACKAGE_NAME] after adding the extra repositories!](#i-cant-install-package_name-after-adding-the-extra-repositories)
- [Kodi crashes frequently for me!](#kodi-crashes-frequently-for-me)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->



# Debugging SteamOS upgrade issues
If you still get a message in your inbox saying "Restart to update SteamOS" but no matter how many restarts you perform, and it doesn't seem update beyond your current version, you may have an underlying technical issue.

**Review the output from these commands**  

* `apt -s install`
* `apt -s dist-upgrade`

These commands will simulate some package upgrades.

## Digging further down the rabbit hole**  

`sudo unattended-upgrade -d` will debug the unattended upgrades in a terminal window. `sudo unattended-upgrade --dry-run` will simulate the upgrade process for safety. If you choose to do a dry run first, check the logs.

Take note of these logs below:

```
desktop@steamos:~$ sudo ls /var/log/unattended-upgrades/
unattended-upgrades-dpkg.log  unattended-upgrades-shutdown.log
unattended-upgrades.log       unattended-upgrades-shutdown-output.log
```

The upgrades.log file will show the debug-like info for the unattended upgrade. The dpkg log will show apt-get output related information. The shutdown log are more akin to dmesg output. I never see much in the shutdown-output specific log.

## Notes regarding unattended upgrades
There are [various problems](https://wiki.ubuntu.com/AutomaticUpdates) associated with unattended upgrades. The debian packages are not designed for unattended upgrades. Various things may require user intervention.

Problems:

* package may prompt in the postinst script (using the read command)
* package may ask questions with debconf
* conffile questions may be asked by dpkg 

Fortunately, there are only few packages that ask prompt using "read". But especially for universe, it can not be guaranteed that they do not do this. Important packages like the kernel, libc, etc do it still. Debconf questions can be tackled by running with it with the noninteractive frontend.

Conffile questions may come up if a package ships with an insecure configuration by default and the conffile is updated in the package, but the user modified that conffile (security upgrades like this happend in the past). You can read further about this at the [Debian wiki](https://wiki.debian.org/UnattendedUpgrades)

##Examples of logs with issues
* [here](http://sprunge.us/XCIH) is an example where a Debian package was caught between a rock and a hard place, in which it was being prevented from being installed. Presumably, another package from SteamOS-Tools/Debian requested it, and it wasn't "trusted."

# Script [NAME] doesn't work! Fix it!
While I have had some great help from people in recent times, there are bound to be mistakes and even unfinished scripts in this repository. If you find one, please [report](https://github.com/ProfessorKaos64/SteamOS-Tools/issues) it. If you know how to fix it, [pull requests](https://github.com/ProfessorKaos64/SteamOS-Tools/pulls) are very welcome. When I have an idea of something I want to do here, it may not be complete yet, but I try to maintain some semblance of balance, stability, and structure. For this reason, the `testing-a` and `testing-b` repository branches exist to server as testing grounds for SteamOS Alchemist, and SteamOS Brewmaster, respectively. 

I do ask that people be patient with me. I have many other distractions to keep me busy, but you're still free to shout at me :)

# I can't install [PACKAGE_NAME] after adding the extra repositories!
The same issue that often affects i386 packages needed for applications like PlayOnLinux and PCSX2 require that you remove the changelog files manually for now.

The changelog usually lives at `/usr/share/doc/PACKAGE/changelog.Debian.gz`

Since the time of writing, the [libselinux1:i386](https://github.com/ValveSoftware/SteamOS/issues/381) conflict has been resolved. and [libattr:i386](https://github.com/ValveSoftware/SteamOS/issues/363) have been resolved with Brewmaster beta 2.55 onward . Please note the Debian approach only works if both the amd64 and i386 packages are the exact same version.

If you still experience this, legacy instructions for correcting this are below (example libattr1).

```
sudo rm -f /usr/share/doc/libattr1/changelog.Debian.gz
sudo rm -f /usr/share/doc/libselinux1/changelog.Debian.gz
sudo apt-get install -f
sudo apt-get install PKGNAME
```

# Kodi crashes frequently for me!
Please see [issue #91](https://github.com/ProfessorKaos64/SteamOS-Tools/issues/91) for this matter. This commonly is reported by users with AMD hardware utilizing FGLRX proprietary drivers. While Kodi can* work to a degree, FGLRX (the default drive used under SteamOS) is [not supported](https://github.com/ProfessorKaos64/SteamOS-Tools/issues/91#issuecomment-156790202). Also note that software decoding (i.e. turning off vaapi and vdpau) will work fine on fglrx. Usually gaming rigs have more then enough power for that.

To enable/disable software decoding, please see the [Kodi wiki](http://kodi.wiki/view/Settings/Videos#Acceleration)