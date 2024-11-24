# Import photos and albums

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous
**[Export at Source](../wiki/ExportAtSource)**

## Purpose

Import files for albums and photos to the new Piwigo album.

We assume you have downloaded the files to an USB disk to easily transport it to the Piwigo server. If you have a piwigo virtual server accessible through internet yu have to use sftp or rsync to transfer the files.

== Transfering directory of photos to Album ==

=== Moving files to the piwigo server with an external USB disk ===

When you plug in your USB disk to the serverit should appear as shown below.

[[File:importFiles.jpg|600px|thumb|center|Collecting the exported photos to Piwigo]]

The USB disk shojuld appear on the desktop and you can click it to open it and see the content. Open a terminal window and move to the transfer location on the disk. The path may vary depending on the disk you have. In this example it is

 cd /media/alfrondso/T7Touch/album/transfer/

To move the exported images, you can move the images across with

 sudo mv tree* /var/www/html/album/galleries/

In this example, all tree directories will be moved across, tree5, tree6 and tree7 Also, moving the files liøke this means it is removed from the USB disk.

When all done, disconnect the disk with

 sudo umount /media/ottar/T7Touch 

And now, it can be removed.

=== Moving files to the piwigo server without USB disk ===

This paragraph assumes you have downloaded the files from the source to your own computer. You are also expected to have an scp program. That is a part of Linux or Mac installations, and also works on my Windows. Anyhow, you need to use the command line.

From your own computer. Go to the directory where your files are. Then run the command

  scp -r tree alfrondso@album.local:/home/alfrondso

Give your password on your Piwigo server on request. This copies the directories and files from your computer to your Piwigo server.

You could also have copied over the directories and photos directly to your Piwigo server and placed those in your home directory or on an external disk. Log in to the album server.

  ssh afrondso@albu.local

Now, the uploaded files needs to be muved to where Piwigo can digest it. This will be done with the right privileges, often by using sudo. Then move the structure across to the album:

  sudo mv tree /var/www/html/album/galleries/

Note the tree was created by the python script, copied to your server and now moved to the album directory. The directory name tree will be the top level of your album hierarchy.

'''Do not delete files in the tree/ structure after completing this section.''' That will ruin the structure in the album.

=== Granting technical ownership to the files ===

You then need to hand over the ownership of the file directories to an account that is accessible by the Web server like this:

  sudo chown -R www-data:www-data /var/www/html/album/galleries/

== Receiving the photos in the Piwigo Album, Synchronize ==

At last, time to open Piwigo on your server. With your browser, open http://album.local/album/index.php

Click to add photos and get the page shown below.

[[File:syncInit.jpg|600px|thumb|center|Start synchronization to populate your album with photos]]

Open the piwigo admin:

[[File:firstsync.jpg|600px|thumb|center|Preparing Synchronization to upload album]]

To synchronize the data from the file tree to the Piwigo system, fill in the parameters on your page that fits your requirements. Some items to consider are

* synchronise file structure with database
* synchronise database photos with file metadata


[[File:synctest.jpg|600px|thumb|center|Testing synchronization]]

Clisck Synchronize to test if it is OK. If there are errors, fix them. Her is an example of such errors.

[[File:syncerr.jpg|600px|thumb|center|Synchronization error example]]

When all is well, uncheck the checkbox synchronise database photos with file metadata


=== Computing Checksums ===

The ingestion at the last step takes a bit of time. When ingested, they need to be synchronized and that takes more time. It will also tax your computer quite a bit.

You will notice on completing the synchronization an alert appearing on the synchronize page:

[[File:checksums.jpg|400px|thumb|center|Checksum calculation missing]]

Click on the blue alert to start the calculations as shown below.

[[File:comChecksums.jpg|600px|thumb|center|Running checksums ]]

You can just as well run checksums on all pictures. Depending on your volume it is likely to take a fair amount of time.

When done, you can look at the pictures, click Visit in the top right corner or just go straight to http://album.local/album/

I hope it is still working. When all is well, continue to next step: '''[[Populate metadata:|Populate metadata]]'''

== Back ==

[[migration:|Migration from other albums]]

## Back

[Gallery Export](../wiki/GalleryExport)