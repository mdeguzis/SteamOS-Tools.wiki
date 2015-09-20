<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Software details](#software-details)
- [Options for SteamOS Alchemist](#options-for-steamos-alchemist)
  - [Creation](#creation)
- [Options for SteamOS Brewmaster](#options-for-steamos-brewmaster)
  - [Creation](#creation-1)
  - [Post-SteamOS installation instructions](#post-steamos-installation-instructions)
- [Installing VMware Tools](#installing-vmware-tools)
- [Accessing your installation over SSH](#accessing-your-installation-over-ssh)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Software details
In my testing, the following was used:
* VMWare Workstation 11
* Version: 11.1.2 build-2780323
* Host OS: Arch Linux

# Options for SteamOS Alchemist
***
## Creation
OS
* Standard
* Linux
* Debian 64 bit

Hardware
* Memory: 2 GB
* Processors: 4
* Display: Accelerate 3D graphics

# Options for SteamOS Brewmaster
***

## Creation
OS
* Standard
* Linux
* Debian 64 bit

Hardware
* Memory: 2 GB
* Processors: 4
* Display: Accelerate 3D graphics

## Post-SteamOS installation instructions
* Settings > Interface > Enabled access to the Linux desktop
* Exit > Switch to Desktop Mode
* Activities (top left) > Terminal
* Set desktop user password with `passwd`
* Insert the guest additions CD-ROM in VMware Workstation
* See [Installing VMware Tools](#installing-vmware-tools) below for the rest of these instructions.

# Installing VMware Tools
```
cd /media/cdrom0
cp VMWareTools*.tar.gz
cp /home/desktop
tar -xzvf VMWareTools*.tar.gz
cd vmware-tools-distrib
sudo ./vmware-install.pl
```

Accept all defaults for installation

# Accessing your installation over SSH
* Ensure `openssh-server` in installed in the guest OS
* Ensure that you are using a Network Adapter type of Bridged or local only. This is possibly for NAT types, but I do not know currently how to arrange this.