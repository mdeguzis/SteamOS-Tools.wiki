<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [add-debian-repos-readme.md](#add-debian-repos-readmemd)
    - [About](#about)
    - [Usage](#usage)
    - [packages.libregeek.org](#packageslibregeekorg)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# add-debian-repos-readme.md

### About
This script automatically adds or removes the Debian and Libreek repositories from SteamOS. Existing source and preferences files are backed up each time the script is ran. Omitting `--enable-testing` will revert you back to the stable Libregeek repository sources.
 
### Usage

Install and run the utility using the script file provided here:
```
 ./add-debian-repos.sh [install|uninstall|--enable-testing]
```

Alternatively, and ideally, clone the repo for easy updates
```
git clone https://github.com/ProfessorKaos64/SteamOS-Tools
cd SteamOS-Tools
./add-debian-repos.sh [install|uninstall|--enable-testing]
```

### packages.libregeek.org
Libregeek now hosts a package repository. The repository currently hosts software for the following releases:
* brewmaster

There is also a testing branch for software
* brewmaster_testing


Submit all questions, comments, and pull requests to the issues and pull requests area of this git repository.
