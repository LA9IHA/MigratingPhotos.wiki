# Gallery Export

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Quick introduction to Gallery 1.4
This is an old web based gallery with metadata maintained in a proprietory format. It looks like JSON but it is certainly not. Still, it is humanly readable. All photo files are in a directory per album. All album directories are collected under a shared directory.

<img src="../blob/main/wikipics/Gallery_ex.png?raw=true" alt="Example of Gallery" width="600px">

You can download gallery at https://sourceforge.net/projects/gallery/ Current version is gallery 3 but it is no longer maintained.

We will here look at how to export this gallery to Piwigo to be able to keep the photos in an environment where it is maintained.

## Steps

# [[GalleryExport#Collect_all_the_files_from_the_source|Collect all the files from the source]]
# [[GalleryExport#Re-structure_metadata_to_a_useful_format|Re-structure metadata to a useful format]]
# Read the meta data from the data files to spread sheet
# Identify file root
# Copy the files to an export structure

== Collect all the files from the source ==

In order to do this, you need access to your Gallery album server. If you do not have it yourself, you could ask the ISP or the system admin who have access if he or she can help. If system admin is willing, you should ask how you can receive the files. You do need the original file structure, either as a raw structure or in a zip file or similar.

We assume a couple of things:

# You user name on the gallery server '''operating system''' (Linux) is afrondso
# You have sftp and ssh on your computer.
# Your gallery server has the url https://my.gallery.con
Usually such albums are on a Linux server and I will therefore solve this as a Linux problem:

=== Locating the file structure ===

If you are not familiar with the server you have to locate the where the album is hidden. When I log into my Gallery album on web, I first meet the file album.php so let us look for that. When logged into the terminal window of the server type the following:

 find / | grep album.php > ~/albumfile.txt

This may take some minutes but eventually, the cursor will come back and you can check it by

 pico ~/albumfile.txt

If you do not see album.php straight away, press Ctrl-W type album.php and press enter. Wou could then get something like

 /var/www/album/view_album.php

Now the first riddle is solved. In this system, album.php is located under /var/www/album/ and you go to the directory above:

 cd /var/www/

On my installation I have two directories, album and albums. The Gallery software is in album/ and all my photos and metadata is in albums, or to be more precise, I have all my photos in an album called CoolPics and that is located under 

 cd /var/www/albums/

There are all my sub-albums lined up. Let us check how much data we have:

 du -sh CoolPics/

We need to build the structure Piwigo wants and lots more so let us get to it.

=== Downloading all photos and metadata ===

Go back to your own computer and get ready to retrieve your old gallery album. Firstly, you need almost twice the amount of disk space your gallery consumes now. We will copy from the gallery structure to piwigo structure and that eats disk space. If this is a problem, get yourself and external USB disk.

Next is to copy the material to your own computer or external USB. In this example we assume you get to the USB disk by cd /Media/USBdisk. Use your file explorer to identify the correct path.

To download Gallery data use the command:

 cd /Media/USBdisk
 sftp alfrondso@album.local
 cd /var/www/
 get -r coolpics

If you have a couple of hundred photos, and the server is far away, a cup of coffee will not suffice. We are talking good night and good morning. You should however see progress when the files are transferred across.

== File structure for the migration ==

You need a file structure for a successful generation. It will be something like this

 /transfer
 + - Python files
 |
 +-- dest # Where ouput from Piwigo database is stored
 |
 +-- source --+-- ALBUMS # Source files for all Albums
              |
              +-- PHOTOS # Source files for all Photos
              | 
              +-- inject # SQL scripts for injecting data into Piwigo


== Re-structure metadata to a useful format ==

All this metadata work needs some scripts to do the job.

=== Metadata file for Album - Album.xlsx ===

You need to create the description files for Album and Pic, that is photos.

This is taking place on your transfer/source directory on your computer.

Run  the command

 python3 metadata_converter.py

This generates the files Album.xlsx and Pic.xlsx and place them under transfer/source/ directory on your computer.

=== Initiate the Excel files ===

The Album and Pic file lacks phase 2 to define source location of directories, add line numbers on Albums. Run this script to fix it by:

 python2 init.py

Next, phase 3 is executed to define source location of files, add line numbers on Photos. Thus, run:

 python3 init.py 1

All these scripts will send the output to the files Album.xlsx and Pic.xlsx. Also, the output of one step is input to the next. Therefore, this is an opportunity to check the output and see if it looks reasonable. If not, you need to attend to the code. If you chose to go to the next step you should then rename Album1.xlsx to Album.xlsx and Pic1.xlsx to Pic.xlsx between each step.

The other alternative is to exit the test mode and then xlsx files will be overwritten by each Python script. To do this, you need to make a small change in cols.py:

 pico cols.py

You will find the line

 self.testMode = True # Set to False if it is for a production run

I recommend to run in test mode until you find the Excel files correct and then re-run the scripts with testMode False.

=== Add paths and create directories on export disk ===

The export files will be copied to the direcotires defined in cols.py by the line

 self.treedir = self.homedir + "tree01/"

Next is to defining directories etc with

 python3 init.py 2

To set paths for Albums. Next is assigning directory for pictures by

 python3 init.py 3

There is a risk of inconsistency between path and file name. We fix this embarrassing issue with

 python3 init.py 4

In case of trouble, have you remembered to copy Album1.xlsx to Album.xlsx if you are still in test mode?

== Create the Export directory structure and meta data ==

Start this task by moving to the transfer top area:

 cd transfer

You can open tuhe file cols.py with the command:

 pico cols.py

And get lots of code. You really just need to focus on the linem shown below. They are within the first 20 lines.

 self.topParent = 'MyCoolPics'
 self.homedir = "/Volumes/T7Touch/gallery/transfer/"
 self.treedir = self.homedir + "holiday2023/"

The Top parent self.topParent is the Album from where you take out all sub-albums. The treedir self.treedir is the output directory where all the extracted photo files are copied to. When you check this after running the scripts in this paragraph, you will find the directories that is going to the Piwigo server.

It is recommended to store those on an external USB disk. Large file transfer will be very much faster then.

Now, let us start the export. First, export all the files to a structure used by Piwigo and fill the Album and Pic files with more metadata by running the command:

 python3 x-port.py

This will take some time. The resulting structure is now found in the directory transfer/tree/

If you like, you can read more about '''[[Gallery Meta Data]]'''

Well done, we have now got the raw data and next step is to proceed to '''[[Import photos and albums:|Import photos and albums]]'''

== Back ==

'''[[Export at Source:|Export photos and albums at source]]'''


## Back

[Export at Source](../wiki/ExportAtSource)