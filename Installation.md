# Installation
There are two ways to install AquaLickXV. One way is to use an automated `install.sh` script that will automatically install the theme. If you're afraid of running executables, you can manually install it.
## Automated Installation
1. Download & unzip the project files
2. Make sure you have [disabled SIP](disabling-sip)!
3. Open Terminal. Type the following: (replace `/path/to/files` with the path to the folder. Normally it'll be something like ~/Downloads/AquaLickXV-main. )
```
cd /path/to/files
chmod +x install.sh
./install.sh
```
4. On the first prompt, type `1`. This will initiate the installation.

**Important!** In case you are considering uninstalling AquaLickXV in the future, please do not remove the AquaLickXV folder or the `bkup` folder inside!

## Manual Installation
Make sure you're using a supported macOS version! Currently, only 15.5 and 12.7.4 are supported.
1. Download & unzip the project files
2. Make sure you have [disabled SIP](disabling-sip)!
3. In the terminal, get the output of `mount` and remember the disk ID (the /dev/disk?s?, without a possible second s? postfix) of the drive mounted on /. This will usually be the first output line.
4. Create a livemount folder: `mkdir ~/lvmnt`
5. Mount the disk as r/w: `sudo mount -o nobrowse -t apfs /dev/disk?s? ~/lvmnt`, where `/dev/disk?s?` is the disk ID from step 3
6. Copy all the .car files to `~/lvmnt/System/Library/CoreServices/SystemAppearance.bundle/Contents/Resources/`.
7. Create a bootable APFS snapshot:
  - For Intel: type `sudo bless --mount ~/lvmnt --bootefi --create-snapshot`
  - For Apple Silicon: type `sudo bless --mount "~/lvmnt/System/Library/CoreServices/" --setBoot --create-snapshot`
8. Reboot