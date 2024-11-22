# Linux Installation

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerc.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## SW install

This section assume you are using a Linux of the Deibian family like Ubuntu and many others. Red Hat and Suse has their own installation system.

Log in to your terminal and run the commands, either as root or using the sudo command. Most modern Linux installations require sudo to perform under admin privileges. If your system does not require this, for example requre you to use root account instead, all sudo on this page may be omitted. Yes, and everything here is done in the commando terminal.

To enter the server from a computer, go to the command window or terminal and type the command:
```
ssh alfrondso@album.local
```
You will be asked for a password and then you will be in. Then upgrade your server to latest & greatest software:
```
sudo apt update
sudo apt full-upgrade
```
Reply Yes to any question to upgrade your system to latest version. Then install software packages. Note all below is on the same block.
```
sudo apt-get install nginx php8.2-fpm php8.2-mbstring php8.2-mysql php8.2-curl php8.2-gd php8.2-curl php8.2-zip php8.2-xml vim mariadb-server imagemagick exiftool ffmpeg mediainfo poppler-utils mc hdparm wget python3-icecream sudo default-libmysqlclient-dev sudo libmariadb-dev
```
Copy the line above and paste on you Piwigo server. Respond Yes to any questions.

### Setting up the Web server

We start the web server:
```
sudo systemctl start nginx
```
You now have a running web server. In this setup we are using Nginx. For thiose of you in the know, you might ask why not Apache. That is a old and seasoned web server stable and excellent quality. Still, Nginx is faster and some of you might have slow hardware so Nginx it is.

A good guide is found at https://pimylifeup.com/raspberry-pi-nginx/

In case of trouble, you can check the log:
```
tail -50 /var/log/nginx/error.log
```
I trust you have the IP address of your server and you may now log in on something like http://album.local

### Defining the php environment

PHP is the programming language used by the Album. You need to execute a few steps to get it running. First open a configuration file:
```
sudo nano /etc/nginx/sites-enabled/default
```
If it does not exist there on your system. Have a look around or google to find its location. Then search the text
```
index index.html index.htm;
```
And replace with
```
index index.php index.html index.htm;
```
This to add php files as default files in the web server.

Next, you need to find this paragraph:
```
#location ~ \.php$ {
      #       include snippets/fastcgi-php.conf;
      #
      #       # With php5-cgi alone:
      #       fastcgi_pass 127.0.0.1:9000;
      #       # With php5-fpm:
      #       fastcgi_pass unix:/var/run/php5-fpm.sock;
      #}
```
And replace it with this:
```
location ~ \.php$ {
             include snippets/fastcgi-php.conf;
             fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
      }
```
Then you can restart the webserver:
```
sudo systemctl reload nginx
```
Make a small file in your HTTP directory. That could be under
```
/var/www/html/
```
Here you can create a simple test file with the command:
```
sudo pico /var/www/html/test.php
```
This file should contain
```
<?php phpinfo(); ?>
```
To close the file, press CTRL-x and answer Y to confirm saving the file. Now you check this in your browser: http://album.local/test.php

<img src="../blob/main/wikipics/Phpconfs.jpg?raw=true" alt="Some of PHP config file showing the location of php.ini" width="400px">

You now need to extend the file size of files you can upload. Asuming you have php.ini at the location indicted. Open the config file:
```
sudo pico /etc/php/8.2/fpm/php.ini
```
Change the following lines

* upload_max_filesize Increase to at least 1024MB for video or for photos only 20MB should suffice
* post_max_size should be the same

They are around line 855 and 703.

In album/include/config_default.inc.php, change to $conf['show_php_errors_on_frontend'] = false;

When done, delete the file test.php for ICT security. You expose lots of details on your server there.

### Database Configuration

The MariaDB database is started by
```
sudo mariadb -u root
```
You get a message that the database engine is started:
```
  Welcome to the MariaDB monitor.  Commands end with ; or \g.
  Your MariaDB connection id is 239
  Server version: 10.11.6-MariaDB-0+deb12u1 Debian 12
  
  Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
  
  Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

 MariaDB [(none)]>
```
Now you have to add a new database:
```
CREATE DATABASE IF NOT EXISTS album;
connect album;
```
That was setting up an empty database and enter it. Next is to create a user:
```
CREATE USER 'albumuser'@'localhost' IDENTIFIED BY 'secretPassword';
GRANT ALL PRIVILEGES ON album.* TO 'albumuser'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```
You also need to grant file privileges to a migrationuser:
```
CREATE USER 'migrationuser'@'localhost' IDENTIFIED BY 'secretPassword';
GRANT ALL PRIVILEGES ON album.* TO 'migrationuser'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
GRANT FILE ON *.* TO 'migrationuser'@'localhost';
FLUSH PRIVILEGES;
```
You should probably have a better password and keep it for the next session.

Log out of the server as we are done here.

Proceed to [Setting up Piwigo](../wiki/PiwigoSetup)

## Raspberry Pi stuff

### Setting up a Python environment

First, return to your home directory:
```
cd ~
```
You can have separate Python environments, that is version, module set etc. This performed on the Piwigo server by
```
sudo python3 -m venv album
```
Here, the environment is called album.

To start working in the album:
```
cd album
source bin/activate
```
Now you can see that you are in the album by the change of command line:
```
(album) alfrondso@album:~/album $
```
You can chose to have the python files in the album directory or chose to cd to where they are.

#### Python modules

You can install external modules within the environment. This is performed with the command pip3. An example is installing the module openpyxl allowing you to manipulate Excel files:
```
pip3 install openpyxl mysql mysql-connector-python datetime pandas
```
### Enable VNC from terminal

This little procedure makes it possible for you to prepare Raspberry Pi without ever connecting keyboard and mouse. Open raspi-config with the following line:
```
sudo raspi-config
```
Navigate to Interface Options. Press Enter to select.

Select VNC. Press Enter to select.

Under Would you like the VNC Server to be enabled?, highlight <Yes> and press Enter.

Press Enter to return to the menu. Press Esc to exit raspi-config.

## Back

[Computer Installation](../wiki/ComputerInstallation)
