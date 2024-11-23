# Setting up Piwigo

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupc.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose ##

This section covers the work to do from having an installed server until you have a working system. Here are the items to consider when getting your album ready.

## Reader prerequisites

You should be familiar with computers and not shy away from working in the terminal mode.

Readers knowing Python have an advantage but is is not mandatory.

## Download the Piwigo System install package

Go to https://piwigo.org/changelogs and download the version you wish. If you want to test out the bleeding edge, go for latest&greatest. Currently 14.4.0. If you desire more stability, try the latest of the previous branch, currently 13.8.0

## Install the package

### Copy the installation file to your server

Log in to the server with ssh and proceed to the Download directory:
```
cd ~/Downloads/
```
Download the piwigo package to the server.
```
wget -O piwigo.zip https://piwigo.org/download/dlcounter.php?code=latest
```
we need to remove the test.php site described under _[Linux, Debian, Ubuntu, Raspberry Pi install](../wiki/Linuxinstall)_. It is a security risk. Save the page on your computer for your own reference and type in
```
sudo rm /var/www/html/test.php
```
Then move the installation file to where the application should live :
```
sudo mv piwigo.zip /var/www/html
```
Then go to the directory and unpack it:
```
cd /var/www/html
sudo unzip piwigo.zip
```
Move the code to an album directory:
```
sudo mv piwigo album
```
Now, you have to hand over the ownership of the files to the web server:
```
sudo chown -R www-data:www-data ./*
```
Now you should be up and running.

### Setup Piwigo System

Now is the time to set up the Piwigo package you have installed. Start by opening a browser on your computer and go to http://album.local/album/

<img src="../blob/main/wikipics/Piwigoinit.jpg?raw=true" alt="Startupscreen of Piwigo. Set database, user and admin" width="600px">

In this form you define the database login credentials we defined under Database setup. We also set up an admin account. Please do not make it too easy for hackers. Names like root or admin is a bad idea. Another thing, use localhost as hostnname.

<img src="../blob/main/wikipics/Piwigocomplete.jpg?raw=true" alt="Piwigo is now installed" width="600px">

## Workaround for bugs

I am sorry to say that Piwigo also have their fair share of bugs. Here follows a list of known ones and their workaround.

### 14.4.0 Synchronize error

You get an error after synchronize a lot of files. To avoid this, follow this procedure:

* Log into your server using ssh and fetch the fix file:
```
wget https://raw.githubusercontent.com/Piwigo/Piwigo/14.x/include/functions_metadata.inc.php
```
* When file is downloaded, move it to the corrext location:
```
sudo mv functions_metadata.inc.php /var/www/html/album/include/
```
* And give the right ownership
```
sudo chown www-data:www-data /var/www/html/album/include/functions_metadata.inc.php
```
**Note!** In this example we assume your album program is located in /var/www/html/album/ If this is not correct, you have to use your path instead in the lines above.

When all done and successful, you are now ready to proceed to **[Migrating from other albums](../wiki/MigratingFromOtherAlbums)**

## Remaining notes

[Modules](../wiki/Modules)

Congratulations, you have now installed your Piwigo. There are now two routes forward:

1. Start adding photos
1. [Migrating from other albums](../wiki/MigratingFromOtherAlbums)

Album på https://piwigo.org/guides/install/manual

Plugins:
- Community
- VideoJS
- Physical Photo Move
- Rotate Image
- VideoJS

Plugin mods:
```
rotateImage:
```
I fil _/var/www/html/album/plugins/rotateImage/rotate_image.tpl_
```
{foreach from=$angles item=angle}
      <!-- option value="{$angle.value}" {if $saved_angle eq $angle.value}selected="selected"{/if}>{$angle.name}</option -->
      <option value="{$angle.value}">{$angle.name}</option>
```

## Back

[Hardware options](../wiki/)
