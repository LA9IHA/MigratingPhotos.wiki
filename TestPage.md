# Highstage Export

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous
**[Export at Source](../wiki/ExportAtSource)**

This is a Danish PLM system with a very powerful document module. It is a commercial system available at https://www.highstage.net/ You can have the system on prem or in the cloud. For this particular case, it was not found cost efficient to have the photos in the document management structure so I needed to export them.

All photo files are in a directory structure. I could also easily set up reports to extract all required metadata for albums and photos. I did not need to access the SQL server residing on the server. I simply saved the meta data report as Excel files.

Still, we needed copy the photos to a directory structure acceptable for Piwigo.

<img src="../blob/main/wikipics/Hs_ex.png?raw=true" alt="Example of Highstage" width="600px">

## Steps

* Prepare file and metadata transfer structure
* Create a metadata extract page
* Read the meta data from the data files to spread sheet
* Identify file root
* Copy the files to an export structure

## Create a metadata extract page

### Metadata file for Album - Album.xlsx

This metadata file must be stored as **transfer/source/Album.xlsx**

In HighStage, all metadata is stored in the database and provided the user in configurable reports. No admin privileges are required.

Her is an example of an Album page with metadata and functions

<img src="../blob/main/wikipics/Albumpage.png?raw=true" alt="Example of an album" width="600px">

Note the album has the two sub-albums shown. Each has an album image displayed above. The metadata is also shown on the form.

There is also a form available for exporting meta data. I have used an URL with the parameters needed to obtain this extract:

https://myhighstagepage/ts/ts/search.aspx?&t=doc&_max=%2A&_columns=item%3Bdescription%3Bworkspace%3Beventtime%3Beditby%3Bnote%3Binitdate%3Bparentdoc%3Bfilename%3Bname&_order=item&item=album%20%26%26%20%21JUNK

With some good will we may define the URL as humanly readible.

<img src="../blob/main/wikipics/Hsexport.png?raw=true" alt="Example of an album metadata export" width="600px">

To create the Excel file with Album data, click the Export button in the  Options section.

You should name the Excel file Album.xlsx and move it to transfer/source/ If you do this work from the Piwigo server, use the command:
```
mv Album.xlsx transfer/source/
```
### Metadata file for Photos, Pic.xlsx

This metadata file must be stored as **transfer/source/Pic.xlsx**

There is a similar list of photos extracted with this URL:

https://myhighstagepage/ts/ts/search.aspx?&t=doc&_max=%2A&_columns=item%3Bdescription%3Bworkspace%3Beventtime%3Beditby%3Bnote%3Balias%3Bnote2%3Bdate2%3Bdate3%3Bexif%3Binitdate%3Bparentdoc%3Bfilename%3Bname&_order=item&item=pic

It is as shown below.

<img src="../blob/main/wikipics/Photolist.png?raw=true" alt="Example of photo metadata export" width="600px">

You should click the Export button and name the Excel file Pic.xlsx and move it to transfer/source/ If you do this work from the Piwigo server, use the command:
```
mv Pic.xlsx transfer/source/
```
### Metadata file for References and sequence numbers, References.xlsx

This metadata file must be stored as **transfer/source/References.xlsx**

There is a similar list of photos extracted with this URL:

https://myhighstagepage//ts/ts/search.aspx?&t=ts_ref&_max=%2A&_columns=%2B%3Bseq&parent=album&child=album%20%7C%7C%20PIC&seq=%3E1

It is as shown below.

<img src="../blob/main/wikipics/HsReferences.png?raw=true" alt="Example of photo and album references" width="600px">

You should click the Export button and name the Excel file References.xlsx and move it to transfer/source/ If you do this work from the Piwigo server, use the command:
```

mv References.xlsx transfer/source/
```

## Copying the files to your computer

You should now copy all the photo and video files to your computer. I have installed Cygwin on the Highstage server and can log in with sftp from Linux using that. Highstage required Windoes Server. If you do not have sufficient privileges to access the server file system, you need assistance to extract all directories and the content for document type PIC and ALBUM.

If you use your Piwigo server to download the HighStage data, you might find yourself needing an external USB disk. This could also second for a future backup disk.

### Copying Albums

On my setup, I ran these commands. First moving to where I wanted to copy across the data:
```
cd transfer/source
mkdir ALBUMS
cd ALBUMS
```
Next is to copy all album data from the source system. In highstage using Cygwin on Highstage Windows server. I can use sftp from my Piwigo server:
```
sftp HIGHSTAGEUSER@HIGHSTAGESERVER
```
Now I am in but I have to move to where the files are. That is on C:\Filestorage\PROJS\ALBUM so I go in there using Cygwin terminology:
```
cd /cygdrive/c/FileStorage/PROJS/ALBUM
```
Now you can download all the files:
```
get -r *
```
Highstage has different Workspaces and they have a directory each under /cygdrive/c/FileStorage/ You have to copy them all across to your computer.

When finished, stop sftp to come back to the operating system.

### Copying Photos

On my setup, I ran these commands. First moving to where I wanted to copy across the data:
```
cd transfer/source
mkdir PHOTOS
cd PHOTOS
```
Next is to copy all photo files and data from the source system. In highstage using Cygwin on Highstage Windows server. I can use sftp from my Piwigo server:
```
sftp HIGHSTAGEUSER@HIGHSTAGESERVER
```
Now I am in but I have to move to where the files are. That is on C:\Filestorage\PROJS\PIC so I go in there using Cygwin terminology:
```
cd /cygdrive/c/FileStorage/PROJS/PIC
```
Now you can download all the files:
```
get -r *
```
As for Albums, you need to retrieve the photos from all Workspaces.

## Create the Export directory structure and meta data

Start this task by moving to the transfer top area:
```
cd transfer
```
You can open tuhe file cols.py with the command:
```
pico cols.py
```
And get lots of code. You really just need to focus on the linem shown below. They are within the first 20 lines.
```
self.topParent = 'SPC1064-1A'
self.homedir = "/Volumes/T7Touch/album/transfer/"
self.treedir = self.homedir + "holiday2023/"
```
The Top parent self.topParent is the Album from where you take out all sub-albums. The treedir self.treedir is the output directory where all the extracted photo files are copied to. When you check this after running the scripts in this paragraph, you will find the directories that is going to the Piwigo server.

It is recommended to store those on an external USB disk. Large file transfer will be very much faster then.

Now, let us start the export. First, export all the files to a structure used by Piwigo and fill the Album and Pic files with more metadata by running the command:
```
python3 x-port.py
```
This will take some time. The resulting structure is now found in the directory transfer/tree/

Next, add references to Album and Pic with the command:
```
python3 addRefs.py
```
If you like, you can read more about **[Highstage Meta Data](../wiki/HighstageMetaData)**

Well done, we have now got the raw data and next step is to proceed to **[Import Photos And Albums](../wiki/ImportPhotosAndAlbums)**

## Back

[Export at Source](../wiki/ExportAtSource)