| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerc.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Some words on ICT security

I regret we have to discuss this issue but crocks and con-men are ripe these days. therefore you have to protect you album. Hare are a few points to consider:

* **Do you need the album available on the internet?** In the old days, you invited friends home to look through albums. For private images you do not NEED to have it available world wide 24/7. There are lots of bad guys out there so leave it home if you can.
* **How do you access the server?** If you are in the know or learn more about Linux, you will soon discover that you can do all sorts of stuff to make data more accessible. If you don't need it, then don't. If you get a ransom virus on your computer, don't let the file system of the album be connected to your computer so the album is compromised too. Stay with dedicated login with sftp or ssh and of course the web interface. That create a gap that may one day save your bacon
* **Who can do more stuff than looking at pictures?** You should give change and write access only to people you trust. Admin privileges only to a selected few. If you get ill or go on holiday, perhaps one more should have admin rights but certainly not the whole lot. That saves you from chaos.
* **Backup** You do need backup and recovery routines for your server. This is explained elsewhere.

Here are some pointers for servers with internet access.
* **Do you know what you are doing?** If you are not familiar with server security on the internet you should probably not do it. The pitfalls are many and deep. The consequences of contaminating your server and it is also accessible for the computers in the house, the result can be devastating.
* **How accessible is your server?** Your server is accessible through a combination of an IP address and port number. You have to read up on those. Enable a firewall to block all port numbers not needed. For example, port 22 - ssh should only be open from the IP addresses from where you administrate the album. Do not use http and port 80. It is open and easily compromised. Stick to https with a large key and port 443  only outside you LAN.
* **Two factor login** User name and password is not enough. You have to rise the bar with a two factor login using an App or SMS codes.
* **Strong passwords**, Make them long enough, at least eight letters and change regularly. Enforce the policy on all users. Admin password should be at least 12 characters long. All passwords should be hard to guess, no sequences and no names or anything you'll find in a dictionary.
* **Logging** You should have some automatic logging of your server so you can detect abnormal behaviour and take actions accordingly.

## Back

[Computer Installation](../wiki/ComputerInstallation)
