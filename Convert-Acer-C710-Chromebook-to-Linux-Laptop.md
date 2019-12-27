# Overview
Chromebooks make excellent lightweight, low-power, portable computing machines.  Unfortunately while ChromeOS is nice it's not quite the same as a full Linux distribution running on a laptop.  To that end, we're going to take easily one of the most popular and moddable Chromebooks, the [Acer C710](http://us.acer.com/ac/en/US/content/model/NU.SH7AA.004), and convert it into a full blown laptop complete with Linux.

__Note:__  special thanks to [Sweetgrrl1222](https://sweetgrrl1222.github.io) for building the pilot system and putting the guide together.  The more up-to-date version of this guide will be located at [her wiki](https://github.com/sweetgrrl1222/sweetgrrl1222.github.io/wiki/Convert-Acer-C710-Chromebook-to-Linux-Laptop)

# Requirements
* Acer C710 Chromebook
* 4GB dual channel memory kit (such as Crucial's [here](http://www.crucial.com/store/mpartspecs.aspx?mtbpoid=A789F661A5CA7304))
* Compatible SSD drive (a list of known compatible drives can be found [here](http://normcf.net/~john/chromebook/Acer/acerC7ChromebookUpgrade.html))
* A ChromeOS Recovery USB Stick

## Create Recovery USB Stick
Before you begin, you must first create a recovery USB stick.  You can create it one of two ways: 

### Chromebook Method
* Type `chrome://imageburner` into the omnibox (browser's address bar).
* Run the tool and follow the instructions that appear on your screen.

### Google Download Method
* To use the Google method go to https://support.google.com/chromebook/answer/1080595?hl=en

__Note:__ when you make a recovery usb, be sure to use the correct model specifications.

# Installation
## Hardware
* Acer's guide to replacing RAM:  [http://acer.custhelp.com/app/answers/detail/a_id/19264/~/how-do-i-replace-the-ram-on-my-acer-aspire-one-756%3F](http://acer.custhelp.com/app/answers/detail/a_id/19264/~/how-do-i-replace-the-ram-on-my-acer-aspire-one-756%3F)
* First you'll need to upgrade the hardware.  To that end, flip the C710 over and remove the screws for the bottom plate, including the one under the "void warranty" sticker.
* Once the screws are removed, slide the bottom of the case off.
* Pull lightly on the clips retaining the stick of memory and it will automatically pop up at a 45 degree angle, allowing you to remove it.
* Place into both memory slots your two new replacement 2GB sticks of memory.  Be sure to press in securely and when folded down the metal retainers should snap into the cutouts on either side of each stick.
* Now that the memory is upgraded, it's time to do something about the disk.  There are several screws retaining the current disk in place as well as the caddy.  Remove all of them, including the two screws holding the caddy down through the ribbon cable.
* This will allow you to, very carefully, remove the entire caddy assembly and the disk.
* Once removed, remove the additional two side screws from the caddy.  
* The top portion that has holes to allows screws through the ribbon cable can now be safely replaced and the screws re-inserted.
* Open up your new SSD and test fitment.  Some SSDs will simply plug in and completely fill the available area.  If yours is one of these then great, you're done.  If it's too large you're going to have to open up the SSD's case and remove the board and connector, then place that in.  IF yours is one of those, you can feel free to re-use the caddy in the same way the old SSD was attached.
* Replace the panel to the bottom of the case and resecure with the screws.

## Software
### Reinstall Chrome Operating System
* Start the Chromebook.  It will boot into a screen that states “ChromeOS is missing or damaged.”
* Insert the Recovery USB stick and wait for the Chromebook to boot up from the flash drive.
* Follow the instructions onscreen to install ChromeOS.
* After successful installation, you will be prompted to remove the recovery usb.
* The Chromebook will automatically restart.

### Enable Developer Mode
After re-installing Chrome OS, you will need to enable developer mode.  Google provides developer mode instructions for all Chromebooks [here](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices).  For the Acer C710, Google provides some succinct instructions, located [here](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices/acer-c7-chromebook).  More detailed instructions are below:
* Turn Chromebook off
* Press the power button while simultaneously holding F3 and Esc keys.
* When Chromebook boots into Recovery mode, press *Ctrl + D* to move into developer mode.
* The Chromebook will reboot.  This will take several minutes (waits of up to 20 minutes are not uncommon).  
* Once the Chromebook has booted into developer mode, a screen will show that OS verification has been disabled.
* After loading in developer mode, connect to the internet via a wired or wireless network.  

__Note:__  do NOT log in.
* At the login screen, press *Ctrl + Alt + F2* simultaneously to bring up Developer Console command prompt.

### Installing Chrubuntu
Now that you are at the command prompt, Jay Lee has provided excellent instructions for installing Linux, aka Chrubuntu, located [here](http://chromeos-cr48.blogspot.com/2013/05/chrubuntu-one-script-to-rule-them-all_31.html).  If you follow the instructions from the website, you will begin on step 3 and follow them from there.  Please note that his instructions assume that you have not upgraded to a larger SSD.  

For ease of use the instructions are reprinted here.
* Login as user chronos
__Note:__  a password is not needed.
* Obtain the latest copy of the script:

`curl -L -O http://goo.gl/s9ryd; sudo bash s9ryd`

__Note:__  if you receive a “not found” error review the command to make sure that it has been entered correctly.  If it has been, check your connection to the Internet to make sure that you are connected.
* After the command has been run, you will be prompted to enter information about the Chromebook.  Press Enter to continue.  
* The script will repartition your hard drive to give ChrUbuntu room.  Depending on the size of the SSD that you have installed, you will have a different max number and max recommended number.  I chose the recommendation of 114gb, for the 120GB SSD I had installed.
* Once you have selected a size for the partition, your hard drive will be repartitioned.  It will reboot after some time (2 to 15 minutes or more) and then re-initialize (another 2 to 15 minutes or more).  
* The Chromebook will reboot.
* Go through the setup process until you get to the Google login page.  Ensure that you are connected to the Internet at this point.

__Note:__  do NOT log in.
* At the login screen, press *Ctrl + Alt + F2* simultaneously to bring up Developer Console command prompt.
* Login as user chronos
__Note:__  a password is not needed.

At this point, ChrUbuntu will be installed.  There are several versions you can use, as well as version options, listed in Jay Lee’s guide (http://chromeos-cr48.blogspot.com/2013/05/chrubuntu-one-script-to-rule-them-all_31.html); however, please be advised that Kubuntu does not appear to have good functionality with the Acer C-710 Chromebook due to the included X11 server.  The command listed below is the command that I used to install a fully functional version of Ubuntu 13.10 (Saucy Salamander) on the Acer C-710 which is much more functional.

* At the command prompt, run the following command:

`curl -L -O http://goo.gl/s9ryd; sudo bash s9ryd default latest`

* During the installation, which can take up to 30 minutes, you will be prompted to select encoding, locale, and language.  I went with the defaults by simply pressing Enter, but you can change these if you prefer.
* Ubuntu will continue to download, install, and configure files.  This can take up to 30 minutes.  When it is completed, you will be prompted to reboot.
* Upon reboot, ChrUbuntu will start up.  The default username is “user” and the default password is “user”.  Please change password as soon as possible.
* The default boot is still ChromeOS.  In order to make ChrUbuntu the default boot, enter the following command:

`sudo cgpt add -i 6 -P 5 -S 1 /dev/sda`

* If you choose to return to makeing ChromeOS the default, use the following command:

`sudo cgpt add -i 6 -P 0 -S 1 /dev/sda`

# Configuration
## Dual Booting
Following the instructions above allows you to dual boot both ChrUbuntu and ChromeOS.  In order to use this capability, I followed the guide from http://cr-48.wikispaces.com/Dual+Boot+Shortcuts.  I have placed the steps below as well.
* Boot into Ubuntu and navigate to the Home folder
* Press *Ctrl + H* and open the file .bashrc with your favorite editor, typically "vi" or "nano"
* Scroll to the bottom of the file and add this command: 

`alias chromeos=’sudo cgpt add -i 6 -P 0 -S 0 /dev/sda;sudo reboot’`

* Save the file and close it, then logout and login.
* In the terminal, type:  chromeos
* After entering your password, the computer should reboot into Chrome OS
* At the login screen, press *Ctrl + Alt + F2* simultaneously to bring up Developer Console command prompt.
* Login as user *chronos*.

__Note:__  a password is not needed.

* Run the following command:

`sudo vim .profile`

* Press the letter I to begin 'insert mode'
* Run the following command:

`alias ubuntu=’sudo cgpt add -i 6 -P 5 -S 1 /dev/sda;sudo reboot’`
* Press *shift + z* then *shift + z* again to save the file and return to the terminal
* Exit user *chronos*
* Login as user *chronos*

__Note:__  a password is not needed.

* run ‘ubuntu’.
* the Chromebook should reboot into ChrUbuntu.
