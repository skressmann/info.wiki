# Dev Computer Setup
If you need to setup your computer to host files on your local machine you can follow these guides. 

## Requirements
1. A MacBook Pro laptop (OSX 10.13+)
2. Admin access to your computer (ask your manager or IT to grant)
3. Comfortable with using Terminal

## Guides
Please **backup** your computer before running these guides. Make sure you are on a strong **wifi internet connection** as you may be prompted to install Apple Xcode/CLI tools. You should do these guides _in order_. Mac OSX 10.13 comes pre-installed with ```git```, ```python```& ```ruby``` in ```/user/bin``` so check first using ```$ which <appname>```.

### Dev Setup Part 1  ```5 Min```
**Installing Homebrew on macOS High Sierra 10.13, Package Manager for Linux Apps**  
OSX does not come with a package manager to easily install/uninstall Linux and open source software
https://coolestguidesontheplanet.com/installing-homebrew-on-macos-sierra-package-manager-for-unix-apps/
Common Installs  
```brew install node``` | ```brew install sass``` | ```brew install wget```
Note: If having node/npm update issues [see fix](https://gist.github.com/rcugut/c7abd2a425bb65da3c61d8341cd4b02d) or [see docs](https://nodejs.org/en/download/package-manager/#macos)
### Dev Setup Part 2  ```30 Min```
**Install Apache, MySQL, PHP (AMP Stack) on macOS High Sierra 10.13**  
OSX comes installed with Apache but you will need to config it and install MySQL  
https://coolestguidesontheplanet.com/install-apache-mysql-php-and-phpmyadmin-on-macos-high-sierra-10-13/

### Dev Setup Part 3   ```5 Min```
**Set up Virtual Hosts on macos High Sierra 10.13 in Apache**  
Once all 
https://coolestguidesontheplanet.com/set-up-virtual-hosts-in-apache-on-macos-high-sierra-10-13/

## Other Guides
Useful guides for installing useful dev tools like Docker

**Upgrade to PHP 7.1 or 7.2 on macOS High Sierra or on OSX 10.6 – 10.11**  
https://coolestguidesontheplanet.com/upgrade-php-on-osx/

**Install Docker on macOS – An Up and running guide**  
https://coolestguidesontheplanet.com/running-installation-docker-macos/

## Useful Mac Startup Commands
If your Mac has startup issues you can try holding these keys after the reboot chime.
* Manually restart: Power (⎋)
* Boot from CD/DVD: C
* Startup Manager: Option (⌥)
* Single-User Mode: Command (⌘)—S
* Target Disk Mode: T
* Verbose Mode: Command (⌘)—V
* Safe Mode: Shift (⇧)
* Recovery OS: Command (⌘)—R
* Internet Recovery OS: Command (⌘)—Option (⌥)—R
* Apple Hardware Test: D
* Apple Hardware Test over the Internet: Option (⌥)—D
* Boot from NetBoot server: N
* Boot from NetBoot server using the default image: Option (⌥)—N
* Eject removable media: Media Eject (￼), F12, mouse button or trackpad button
* OS X Startup Volume: X will start up your Mac from an OS X startup volume when it’d otherwise boot from a non-OS X volume, like a Windows partition
* Prevent Login Items from opening: To override your current settings and prevent Login Items and Finder windows from your last session from opening when you log in, hold down the Shift (⇧) key after clicking the Log In button in OS X’s login window until the desktop appears.
* Prevent automatic login: If you enabled the option to automatically log a specific OS X account every time your Mac starts up, you can override this setting by holding the left Shift (⇧) key after OS X’s boot progress indicator appears.
* Reset PRAM/NVRAM: Command (⌘)—Option (⌥)—P—R, then release the keys after you hear the startup sound for a second time
* Reset SMC: Shut down your Mac, and then press and hold the left-side Shift (⇧)—Control (⌃)—Option keys along with the Power (⎋) button, all at the same time, until the computer turns on. Now release the keys and then turn your Mac back on using the power button.