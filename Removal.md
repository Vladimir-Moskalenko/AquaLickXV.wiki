# Removal
There are several ways to uninstall AquaLickXV, depending on whether or not you removed the AquaLickXV folder or the `bkup` folder inside.
## If you haven't removed the AquaLickXV folder
1. Make sure you have [disabled SIP](disabling-sip)!
2. Open Terminal. Type the following: (replace `/path/to/files` with the path to the AquaLickXV folder. Normally it'll be something like `~/Downloads/AquaLickXV-main`)
```
cd /path/to/files
./installer.sh
```
2. On the first prompt, type `2`. This will initiate the uninstallation.

## If you removed the AquaLickXV folder
For compatibility reasons, I do not include backup .car files in this repository. If you deleted the AquaLickXV folder or accidentally removed the `bkup` folder that was automatically generated during installation, the only way to revert is **reinstalling macOS**.
1. Enter recovery mode. On *intel* machines, press and hold `⌘+R` while your computer is starting up. On *Apple Silicon* machines, shut your Mac down. Then, press and hold the power button until you see the boot picker. Select "Options", then click Next. 
2. Select `Install macOS`. Follow the installer's steps.
3. When prompted to select the volume to install macOS, select "Macintosh HD" or whatever your HD name is.