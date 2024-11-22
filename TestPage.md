# Raspberry Pi

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerc.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## What to get

You need to purchase or get hold of the following the following:

* Raspberry Pi model 4 or 5
* Case
* Power supply
* HDMI cable
* Mouse
* Keyboard
* Monitor
* Memory card, Micro SD to hold all your pictures
* Download Raspberry Pi Imager from https://www.raspberrypi.com/software/

If you expect to have a few thousand photos you probably need more disk place than a SD card can provide. Your additional shopping list is then:

* You have to select the Raspberry 5, 4GB RAM is enough
* NVMe HAT for the Raspberry Pi
* NVMe disk large enough to fit your need for the next ten years

We will discuss backup shopping under maintenance

<div style="text-align: center;">
   <img src="../blob/main/wikipics/Rpi.jpg?raw=true" alt="Raspberry Pi in a box" width="400px">
</div>

### Making the System Disk on the SD card

Download and start up your Raspberry Pi Imager on your working computer. Select the parameters similar to the ones shown below. Click Next.

<img src="../blob/main/wikipics/Rpiimager.jpg?raw=true" alt="Raspberry Pi Imager with parameters selected" width="400px">

Select Edit Settings in the dialogue

<img src="../blob/main/wikipics/Rpiimagersettings.jpg?raw=true" alt="Edit settings" width="400px">

Define the settings. Her you name the little server, get a login name for admin user - and password. You can also select WiFi LAN.

<img src="../blob/main/wikipics/Rpimagerparams.jpg?raw=true" alt="Define parameters" width="400px">

You also need to go to the services tab and enable remote login from the terminal so You do not need monitor, mouse and keyboard for the Pi.

<img src="../blob/main/wikipics/Sshserv.jpg?raw=true" alt="Enable remote login service" width="400px">

When done, click SAVE and answer YES to continue.

<img src="../blob/main/wikipics/Rpiimagercreate.jpg?raw=true" alt="Define parameters" width="400px">

When you are told to remove the SD card from your computer you put it into the tiny slot under the Raspberry Pi. DO NOT HAVE POWER ON THE RASPBERRY PI YET.

### Booting up Raspberry Pi first time

When the SD card is installed, you can chose to log in in the command window or onto the windows service on the Pi.

You can chose between using monitor, keyboard and mouse to have a windows like experience. The other alternative is to log in using commands in your terminal window on you mac or Linux computer or CMD on a Windows computer.

Windows is easy I guess, so here I will discuss the terminal login as most people find thast most trouble some. The advantage is that it is less clutter on your desk.

### Command line login

After booting it will take a couple of minutes before the system has started up first time. You can check if is ready by sending the command:
```
 ping album.local
```
When this returns a message: Unknown host - you should wait a bit. At some point it will return IP addresses like:
```
 64 bytes from 192.168.2.199: icmp_seq=1 ttl=64 time=5.320 ms
```
Then Pi is ready and you can log in by typing this command in your command window:
```
 ssh alfrondso@album.local
```
Note the computer is called album.local as you defined when you produced your SD card above. If you have called yourself some other name than alfrondso, use that.

If you have re-installed the system, you could get an error as shown below:
```
  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
  @    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
  IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
  Someone could be eavesdropping on you right now (man-in-the-middle attack)!
  It is also possible that a host key has just been changed.
  The fingerprint for the ED25519 key sent by the remote host is
  SHA256:FBo5bWkAS0SxjN7oElIjpndgfsZsG4a0LfgX9mYnQ1w.
  Please contact your system administrator.
  Add correct host key in /Users/alfrondso/.ssh/known_hosts to get rid of this message.
  Offending ECDSA key in /Users/alfrondso/.ssh/known_hosts:46
  Host key for album.local has changed and you have requested strict checking.
  Host key verification failed.
```
The error is thrown because your login before re-install generated digital keys and they no longer match. To fix this, delete the line in the file presented above:
```
  Offending ECDSA key in /Users/alfrondso/.ssh/known_hosts:46
```
If all goes well, type inn the password on request and you are in your new server.

I have provided a list of [Linux commands](../wiki/Linuxcommands) if you want to learn more.

#### Remote Windows Login

Raspberry Pi has a windows system we can log into with our own computer. You can access this using the process after you have entered your server on SSH:

1. Give the command
```
 sudo raspi-config
```
2. Select
```
 Interface Options.
```
3. Select
```
 VNC
```
4. Select 
```
 Yes
```
5. Select
```
 Ok
```
6. Select
```
 Finish.
```

Now, you can install a VNC viewer on your computer. It can be downloaded from https://www.realvnc.com/en/connect/download/viewer/

Rumors suggest this is no longer available. If so, check https://sourceforge.net/projects/tigervnc/

Start it up and set up a new connection with VNC server with VNC server album.local and give it name Album. Input user name and password on the Pi and connect.

<img src="../blob/main/wikipics/Vncprop.jpg?raw=true" alt="VNC properties for album.local" width="400px">

When set up, connect to album.local using the VNC program. You will then enter the Window environment. It is a bit different from Mac and Microsoft but should not be too difficult.

#### Windows login

Connect mouse and keyboard to the large USB ports and the monitor to a HDMI port. You may need a converter to mini HDMI. Connect the power.

<img src="../blob/main/wikipics/Rpistartup.jpg?raw=true" alt="Raspberry Pi is starting up" width="400px">

When the system is up and running, click the raspberry at the top and select config as shown:

<img src="../blob/main/wikipics/Piconfig.jpg?raw=true" alt="Configure you Pi" width="400px">

Switch on the VNC service.

<img src="../blob/main/wikipics/Configinterfaces.jpg?raw=true" alt="Switch on the VNC" width="400px">

### Remote Login

To adjust the screen size on the VNC display you have to change the resolution on the remote display. Find where the resolution is set.

<img src="../blob/main/wikipics/Navscreen.jpg?raw=true" alt="Start changing the screen resolution" width="400px">

Then alter it to your preferences.

<img src="../blob/main/wikipics/ScreenRes.jpg?raw=true" alt="Select your preferred resolution" width="400px">

## Large capacity Pi

If you desire a Pi based system with more disk space and faster operation, you could consider adding an NMVe SSD disk. This solid state disk is fast, no moving parts and reasonable priced up to say 500 GB. If you are happy to fork out a bit more, you can easily find a quality device at 2 TB. Larger units are also available but they come at a higher cost. If that is what you need, perhaps you should condsier your hardware choice first.

Still, there are some suitable advice on the internet for those using a Pi 5:

* [Install a disk onto a HAT drive](https://www.youtube.com/watch?v=B9OwWnAftb4)
* [Installing using the Argon case for a more enclosed system](https://www.youtube.com/watch?v=5Su4u4G-VIk)
* [Example of a case with NMVe support](https://argon40.com/en-gb/products/argon-neo-5-m-2-nvme-for-raspberry-pi-5)
    * [My Argon setup, including an NVMe SSD disk](../wiki/ArgonONEv3M.2NVMe)
* [About the Raspberry orignial NVMe accessory](https://www.raspberrypi.com/products/m2-hat-plus/)

## Next task

Now you can proceed to the next task: [Linux, Debian, Ubuntu, Raspberry Pi install](../wiki/Linuxinstall)

## Back

[Linux, Debian, Ubuntu, Raspberry Pi install](../wiki/Linuxinstall)