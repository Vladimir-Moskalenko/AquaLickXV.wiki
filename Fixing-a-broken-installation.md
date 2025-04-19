# Reverting from a broken OS

If you installed the .car files and bypassed the OS check, there is a chance that your OS will break. In that occasion, your system or user applications may stop functioning properly and you won't be able to revert your OS using the installer.
The following tutorial is on how to revert in that case.

## If you do not have another installed bootable macOS

### Method 1: Copy the .car files
WIP; As of now, use Method 2

### Method 2: Reinstall macOS
1. Enter recovery mode. On intel machines, press and hold `⌘+R` while your computer is starting up. On Apple Silicon machines, shut your Mac down. Then, press and hold the power button until you see the boot picker. Select "Options", then click Next. 
2. Select `Install macOS`. Follow the installer steps.
3. When prompted to select the volume to install macOS, select "Macintosh HD" or whatever your HD name is.


## If you do have installed another bootable macOS
1. Reboot into the other macOS version
2. Download AquaLickXV, create a folder named `bkup`, copy the `bkup` from the broken OS to the newly created folder.
3. Open Terminal. Type the following: (replace `/path/to/files` with the path to the folder. Normally it'll be something like ~/Downloads/AquaLickXV-main. )`
```
cd /path/to/files
chmod +x install.sh
./install.sh
```
4. On the first prompt, type `3`. This will initiate the uninstallation. Everything *should* be fine after that.