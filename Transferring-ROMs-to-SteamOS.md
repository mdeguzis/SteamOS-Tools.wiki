<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [About](#about)
- [Local transfer](#local-transfer)
- [SSH ROM transfer](#ssh-rom-transfer)
    - [Prompts](#prompts)
- [Please note](#please-note)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### About
This script transfers ROMs / requested files over your local network using the `scp` Linux application.

### Local transfer from your SteamOS installation

Place any roms into /home/desktop/ROMs

### SSH ROM transfer over your local network (preferred)

SSH should already be setup, and ready for connection. If it is not, you will need to install the `openssh-server` package. Please also make sure you have set the password for the "desktop" user with `passwd`.

Connect to your SteamOS installation
```
ssh desktop@steamos
```
Transfer roms either into the ROMs folder (for your games) or the BIOS folder (for game console BIOS files). You can easily transfer entire folders using a trailing slash, or append an * after the slash to only copy the contents inside the folder.

Example: Copying the SNES folder into ROMs/
```
scp -r SNES/ desktop@steamos:/home/desktop/ROMs
```

Example: Copying the contents of the SNES folder into ROMs/
```
scp -r SNES/* desktop@steamos:/home/desktop/ROMs
```

### Using Samba / Graphical file browser
You should see "SteamOS" under Network > Windows Network > Workgroup from your host machine you are transferring from. This is how some graphical file browsers handle Samba connections, such as Nemo or Nautilus. 

Otherwise, this location should resolve to the shares:
```
smb://steamos/
```

Once there, all folders and files are copied over using the desktop user of the remote machine. 

### Please note

Submit all questions, comments, and pull requests to the issues and pull requests area of this git repository.
