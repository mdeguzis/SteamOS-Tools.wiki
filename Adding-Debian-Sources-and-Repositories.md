<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*


- [About](#about)
- [Usage](#usage)
- [packages.libregeek.org](#packageslibregeekorg)
  - [Adding the Libregeek sources manually](#adding-the-libregeek-sources-manually)
- [Issues with the package repository](#issues-with-the-package-repository)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# About

This script automatically adds or removes the Debian and Libreek repositories from SteamOS. Existing source and preferences files are backed up each time the script is ran. Omitting `--enable-testing` will revert you back to the stable Libregeek repository sources.
 
# Usage

Install and run the utility using the script file provided in the root directory:
```
 ./configure-repos.sh  [--default|--repair|--enable-testing|--remove-testing|remove]
```

Alternatively, and ideally, clone the repo for easy updates
```
git clone https://github.com/ProfessorKaos64/SteamOS-Tools
cd SteamOS-Tools
./configure-repos.sh [ [--default|--repair|--enable-testing|--remove-testing|remove]
```

# packages.libregeek.org

Libregeek now hosts a package repository. The repository currently hosts software for the following releases:

* brewmaster

There is also a testing branch for software
* brewmaster_testing

## Adding the Libregeek sources manually

For whatever reason, if you require or need to add the Libregeek sources manually, please follow [this](https://github.com/ProfessorKaos64/SteamOS-Tools/wiki/SteamOS-Tools-Repository#manually-adding-the-steamos-tools-repository) wiki entry.

# Issues with the package repository
Submit all questions, comments, and pull requests to the issues and pull requests area of this git repository.
