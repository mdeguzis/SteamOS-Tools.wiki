# Some backstory
There are [various problems](https://wiki.ubuntu.com/AutomaticUpdates) associated with unattended upgrades. The debian packages are not designed for unattended upgrades. Various things may require user intervention.

# Problems:

* package may prompt in the postinst script (using the read command)
* package may ask questions with debconf
* conffile questions may be asked by dpkg 

Fortunately, there are only few packages that ask prompt using "read". But especially for universe, it can not be guaranteed that they do not do this. Important packages like the kernel, libc, etc do it still. Debconf questions can be tackled by running with it with the noninteractive frontend.

Conffile questions may come up if a package ships with an insecure configuration by default and the conffile is updated in the package, but the user modified that conffile (security upgrades like this happend in the past). You can read further about this at the [Debian wiki](https://wiki.debian.org/UnattendedUpgrades). If a package upgrade makes changes in the directory /etc or if there are new configfiles (e.g. "interactive mode," such as apt-get upgrade asking you what to do with the old configuration file), you may run into issues.

# Further reading
* [Debian policy](https://www.debian.org/doc/debian-policy/ch-files.html#s-config-files)
* [Everything you need to know about conffiles: configuration files managed by dpkg](https://raphaelhertzog.com/2010/09/21/debian-conffile-configuration-file-managed-by-dpkg/)