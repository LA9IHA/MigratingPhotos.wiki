# Argon ONE v3/M.2 NVMe PCIe

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerc.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Initiating Argon on Raspberry Pi 5

Issue the commands while logged in to your Raspberry Pi through ssh or on VNC:
```
 curl https://download.argon40.com/argon-eeprom.sh | bash
```
Then reboot
```
 curl https://download.argon40.com/argon1.sh | bash
```
Then reboot

You can see the setup by issuing the command
```
 argon-config
```
## Installing NMVe

It all happens in terminal. First confirm which disks you have:
```
 lsblk
```
If you only get mmcblk0 and sub disks, you are using the Micro SSD only. 

If your NVMe disk is physically connected, enable it by:
```
 sudo nano /boot/firmware/config.txt
```
Go to the bottom of the file in the section starting with [all] and add the two lines at the end:
```
 dtparam=nvme
 dtparam=pciex1_get=2
```
Save and exit with Ctrl-X and Y as in yes. Then reboot:
```
 sudo reboot
```
When up again, run the command:
```
 lsblk
```
You should now get a disk like nvme0n1. If you like, you can measure the speed of the disk. To do that you need to install a new program using the command:
```
 sudo apt-get install hdparm
```
When that is in, you can test your disk by:
```
 sudo hdparm -t --direct /dev/nvme0n1
```
After some time you get the result. On my 2 TB Crucial P3 I got 850 MB/s. A touch below the max rated speed of 3500 MB/s. So to increase the speed, we upgrade to NVMe version 2. Again, we issue the command
```
 sudo nano /boot/firmware/config.txt
```
At the bottom we change the line to
```
 dtparam=pciex1_get=3
```
And reboot by
```
 sudo reboot
```
For prudence, check if the disk is still there:
```
 lsblk
```
OK? Good. Then speed test:
```
 sudo hdparm -t --direct /dev/nvme0n1
```
That should give a boost. I got 2554 MB/s, less than a GB below spec. That should be good. Others have seen that running PCIe should be stable.

### Booting from NVMe disk

Make sure you have performed a 
```
 sudo apt update
 sudo apt-get upgrade
```
Then check the EEPROM config file on the Paspberry Pi:
```
 sudo rpi-eeprom-config --edit
```
Verify that
* The line BOOT_ORDER=0xf416 actually ends with 6 and not 1.
* You have a line: PCIE_PROBE=1

Then reboot and when system is back up, log in with VNC and open the program SD Card Copier:

<img src="../blob/main/wikipics/Nvmebootable.jpg?raw=true" alt="Starting the Card Copier to make your SSD disk the boot disk" width="400px">

Then, simply copy from the Micro SD card (mmccblk0) to the NVMe disk as seen below.

<img src="../blob/main/wikipics/Cardcopier.jpg?raw=true" alt="Copy system from MicroSD to NVMe disk" width="400px">

When this is complete, turn your Raspberry Pi off. When it is powered off, disconnect the power cord and remove the MicroSD card and turn the power back on.

The computer should boot up again from the NVMe disk and you should have all the new space available.

It will take some time but then, run the command:
```
 df -h
```
And see how much space you have :)

## Back

[RPi page](../wiki/RPi)