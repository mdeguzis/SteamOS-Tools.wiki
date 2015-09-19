# About
***
This page describes using the `kodi-src` desktop-software.sh install type, as well as the `utilities/build-scripts/build-kodi-from-src.sh` build script.

# Usage
***
##From the root github directory
```
./desktop-software.sh install kodi-src [argument]
```
**Available [argument] types:**  

`--cores #n`, where #n is the number of concurrent threads/core threads you wish to use. Typically use 2 for dual-core CPUs, or 4 for quad-core CPUs.

You do not need to specify [extra_opts] or [#cores].

##From the `utilities/build-scripts/build-kodi-from-src
```
./build-kodi-from-src.sh [argument]
```

**Available [argument] types:**  
`--cores #n`, where #n is the number of concurrent threads/core threads you wish to use. Typically use 2 for dual-core CPUs, or 4 for quad-core CPUs.