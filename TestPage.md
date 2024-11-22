# Linux Commands

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerc.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Files and directories
| Command | Description |
|---|---|
| ls | List files |
| ls -l | List files and show size, privileges etc. Some variants <ul><li>ls -la: List also hidden files</li><li>ls -lst: List files in sequence starting with the youngest files</li></ul> |
| cd | Change directory, e.g. cd /var/www/html/ Some variants:<ul><li>cd ~  Change to home directory</li><li>cd ..  Change to one directory up</li><li>cd ./.secret Change to the hidden directory secret
| ls | List files. Some variants:<ul><li>ls -l List with all properties</li><li>ls -a || List all files including hidden</li><li>ls -l ./.* || Another way of listing hidden files in this directory</li></ul> |
| touch | Make a file, e.g. touch test.txt |
|| pwd | Print working directory |
| rm || Remove a file, eg rm sillyfile.txt removes sillyfile.txt Some varieties:<ul><li>rm -r ./* : Delete all files and sub directories under this directory</li><li>rm -r /var/www/html/album/* : Remove the files and sub directories under /var/www/html/album</li></ul> |

| rmdir | Remove a directory. Will only work if directory is clear of all files, including hidden ones.|

There are lots of Linux resources on the web. Still, if you want to get really good at it and want to spend a few hours a week during semester doing it, nothing beats the free course at Linux Foundation https://www.edx.org/learn/linux/the-linux-foundation-introduction-to-linux

## Back

[Home](../wiki/)