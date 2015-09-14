# Viewing FPS stats on SteamOS
Viewing FPS stats on SteamOS is not straightforward at the moment. This is also true for Big Picture Mode users. You may have tried enabling FPS stats in the desktop client in the ordinary Steam for Linux client, only to find that doesn't show up in BPM. You have some options with the custom compositor in SteamOS. One of the following below _should_ work for you.

## VaporOS Xbox 360 binds via an Xbox 360 gamepad (SteamOS Alchemist only!)

You can display FPS stats very easily, on screen, with your gamepad. Normally a part of VaprOS, or VaporOS-mod, this package can be installed from SteamOS-Tools by running:
```
./desktop-software install xb360-bindings
```

LB+RB+X on the Xbox 360 gamepad will then toggle FPS stats.

## Manually run `steamos-displayfps.sh` over SSH

This method involves code from the script `steamos-displayfps.sh`, dumped into `/usr/bin`. While you could manually run this script as the steam user, doing so requires first installing the package specified in the first section above, then manually specifying the script with `sudo runuser -l steam -c  '/usr/bin/steamos-displayfps.sh'`. 

To do so, enable the Linux desktop, by going to Settings > Interface > Enabled Access to the Linux desktop. Once there, open a Terminal window by clicking the top left "Activities" word, and typing "Terminal." 

Set the user password
```
passwd
```

Install SSH access
```
sudo apt-get install openssh-server
```

From another computer, run:
```
ssh desktop@steamos
```

Then, toggle FPS stats
```
sudo runuser -l steam -c '/usr/bin/steamos-displayfps.sh'
```
