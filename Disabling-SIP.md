# Disabling SIP
SIP is an additional protection measure introduced by Apple with OS X El Capitan. It prevents users or applications from editing `/System`, `/bin`, `/usr`, `/sbin`. The system appearance configuration files are located in `/System/Library/CoreServices` directory, meaning SIP needs to be disabled to change them.

## Disable SIP
1. Enter recovery mode. On intel machines, press and hold `⌘+R` while your computer is starting up. On Apple Silicon machines, shut your Mac down. Then, press and hold the power button until you see the boot picker. Select "Options", then click Next. 
(Note! On machines with Apple's T2 Security chip and Apple Silicon, you will be asked to select a volume to recover and enter an administrator's password)
2. In the menu bar, select "Utilities", and click "Terminal" (alternatively, press `⇧+⌘+T`)
3. Type the following:
```
csrutil disable
csrutil authenticated-root disable
reboot
```
4. Complete the desired changes. With AquaLickXV, reboot into macOS and [run the installer](installation).
## Re-enable SIP
It is strongly recommended to re-enable SIP after this. To do so, complete steps 1 & 2. Then type:
```
csrutil enable
csrutil authenticated-root enable
reboot
```

[Apple Developer | SIP](https://developer.apple.com/documentation/security/disabling-and-enabling-system-integrity-protection)