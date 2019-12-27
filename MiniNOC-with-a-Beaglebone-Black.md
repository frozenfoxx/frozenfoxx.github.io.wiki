# Overview
Lightweight machines coupled with lightweight system images and a browser can be a powerful tool for continuous dashboard monitoring.  This page describes one setup utilizing the Beaglebone Black (BBB).

# Requirements
* [Beaglebone Black](http://beagleboard.org/Products/BeagleBone%20Black)
* MicroSD card
* Micro HDMI adapter
* Linux workstation
* A spare monitor

# Installation
* Insert the MicroSD card into your Linux workstation and using *dmesg* locate the device name.  It should be something like, */dev/sdb* or */dev/sde*.  Make a note for later.
* Download one of the SDcard images from [rcn-ee.net](http://rcn-ee.net/deb/rootfs/)
* Decompress the image and untar (`tar xJf <image downloaded>`)
* Change into the decompressed directory and run the `setup_sdcard.sh` script (`sudo ./setup_sdcard.sh --mmc /dev/<inserted_sdcard_name> --uboot bone_dtb`
 __Note:__  it will take a few minutes to flash
* Eject the SDcard.
* Insert the SDcard.
* Unplug the power from the BBB.
* Depress the boot button.
* As soon as the four blue lights above the power connection light up but __BEFORE__ they flicker release the boot button.
* Log in with the default user/pass.
* Change directory into /tmp and retrieve the latest Ubuntu server from [ARMHF](http://www.armhf.com/index.php/boards/beaglebone-black/) (`cd /tmp ; wget http://s3.armhf.com/debian/raring/bone/ubuntu-raring-13.04-armhf-3.8.13-bone20.img.xz`)
* Decompress the image onto the internal eMMC storage (`xz -cd ubuntu-raring-13.04-armhf-3.8.13-bone20.img.xz > /dev/mmcblk1`)
* Power down and unplug the power, then replug and let the system boot Ubuntu server.
* Log in (default user/pass is typically *ubuntu*:*ubuntu*).
* Create a `dashboard` user.
```
 sudo useradd -m -d /home/dashboard -s /bin/bash dashboard
 sudo passwd dashboard
```
* Add an `admin` group.
```
 sudo groupadd admin
```
* Add the `dashboard` user to the admin group by modifying the `/etc/group` file.
* Log out as `ubuntu`, relog in as `dashboard`, and verify sudo access.
* Delete the `ubuntu` user (`sudo userdel ubuntu`)
* Update apt-get and upgrade (`sudo apt-get update ; sudo apt-get upgrade`)
*Install Xmonad, vim, and firefox (`sudo apt-get install xmonad vim firefox xloadimage xinit`)

# Configuration
* Fix the `xorg.conf` default settings to something more appropriate to the BBB with [this](https://raw.github.com/RobertCNelson/tools/master/ubuntu/setup-xorg.sh) script.
```
 wget https://raw.github.com/RobertCNelson/tools/master/ubuntu/setup-xorg.sh
 chmod +x setup-xorg.sh
 ./setup-xorg.sh
```
* Edit the `/etc/X11/xorg.conf` to look like the following:

 `/etc/X11/xorg.conf`
```
 Section "Monitor"
        Identifier      "Builtin Default Monitor"
        HorizSync       31.5-75
        VertRefresh     60
 EndSection
 
 Section "Device"
        Identifier      "Builtin Default fbdev Device 0"
        Driver  "fbdev"
 EndSection
 
 Section "Screen"
        Identifier      "Builtin Default fbdev Screen 0"
        Device  "Builtin Default fbdev Device 0"
        Monitor "Builtin Default Monitor"
        DefaultDepth    16
        SubSection "Display"
                Depth   16
                #Modes "1280x1024_60.00"
                Modes "1280x720_60.00"
        EndSubSection
 EndSection
 
 Section "ServerLayout"
        Identifier      "Builtin Default Layout"                                
        Screen  "Builtin Default fbdev Screen 0"
 EndSection
```
 __Note:__  flip the "Modes" commented line depending on whether the monitor is 4:3 or 16:9.

* Edit the dashboard user's .xinitrc
 `.xinitrc`
```
 xrdb -merge .Xresources
 xloadimage -onroot -center -fit -fullscreen <background image of your choice> &
 xset s off
 xset -dpms
 xset s noblank 
 xmonad &
 /usr/bin/firefox -fullscreen
```
* Now issue `startx` as the `dashboard` user and configure Firefox to always open to the previously loaded tabs.
```
 startx
 <Configure Firefox through Edit -> Preferences>
```

* Congratulations, all done.

# Operations
## Kill Xmonad
Press \<LAlt\> + \<Shift\> + Q

## Open a Terminal
Press \<LAlt\> + \<Shift\> + \<Enter\>

## Reorganize Windows
Press \<LAlt\> + \<Space\>