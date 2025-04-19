# Removal
If you want to revert your OS to the default look, you can do the following:
## If you haven't removed the AquaLickXV folder:
1. Make sure you have disabled SIP
2. Open Terminal. Type the following: (replace `/path/to/files` with the path to the AquaLickXV folder. Normally it'll be something like `~/Downloads/AquaLickXV-main`)
```
cd /path/to/files
./installer.sh
```
2. On the first prompt, type `2`. This will initiate the uninstallation.

## If you removed the AquaLickXV folder:
For compatibility reasons, I do not include backup .car files in this repository. If you deleted the AquaLickXV folder, or accidentally removed the `bkup` folder that was automatically generated during installation, the only way of reverting is **reinstalling macOS**.
1. Enter recovery mode. On intel machines, press and hold `⌘+R` while your computer is starting up. On Apple Silicon machines, shut your Mac down. Then, press and hold the power button untill you see the boot picker. Select "Options", then click Next. 
2. Select `Install macOS`. Follow the installer steps.
3. When promted to select the volume to install macOS, select "Macintosh HD" or whatever your HD name is.