# Migration Tool Structure

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose

This page describes the migration tools and how they are structured.

## Reader prerequisites

In this section it is really helpful with some basic Python skills. You should also be reasonable comfortable using Excel. SQL skills are not key but ability to log in to a database and run scripts you are provided is useful.

## Prepare file and metadata transfer structure

On my setup, I have created a directory transfer. I assume the file is under a directory on your computer, if say it is
```
/home/alfrondso/
```
you have all directories and files discussed in this section like
```
/home/alfrondso/transfer/
```
The home directory is wherever you have placed it.

The directory /home/alfrondso/ contains the following directories.

### Photo and album files copied directly from source system
| File | Description |
| ---- | ---- |
| **transfer/source/ALBUMS** | The directory of all ALBUM files |
| **transfer/source/PHOTOS** | The directory of all PIC files, that is the photos themselves |

These files are generated as explained in the example cases under [Export photos and albums at source](../wiki/ExportAtSource)

### Files generated from metadata in the source system

| File | Description |
| ---- | ---- |
| **transfer/source/Album.xlsx* | Metadata file for Albums - This will be generated in **[Export photos and albums at source](../wiki/ExportAtSource)** |
| **transfer/source/Pic.xlsx** |  Metadata file for Photos - This will be generated in **[Export photos and albums at source](../wiki/ExportAtSource)** |
| **transfer/source/References.xlsx** | Metadata file with sequence number describing order of which sub-photos and sub albums are listed. |

### Python scripts to generate metadata and data structures

| File | Description |
| ---- | ---- |
| **transfer/x-port.py** | Transforming script. Copying files from the source structure to a Piwigo structure. Also create some metadata|
| **transfer/addRefs.py** | Adding references. You may not need to create sequence of the order of sub-photos or sub-albums but here it is if needed|
| **transfer/checkPics.py** | Check pictures, gets rid of dead images with hardly any bytes|
| **transfer/getPiwigId.py** | Script to be executed after Piwigo have digested to map Piwigo ID with source ID. Required to be able to know which photo should have what metadata|
| **transfer/cols.py** | Description of coloumns in Album.xlsx and Pic.xlsx as well as some other common variables in the migration scripts|

### Files generated after photos are trasferred to Piwigo

| File | Description|
| ---- | ----|
| **transfer/source/images.xlsx** | An extract from the database file holding images|

Above is a set of files that will appear in the transfer directory after the files are transferred to Piwigo

### About hardware for migration

You can set this directory structure on your Piwigo server. I suggest you then use an USB disk with sufficient capacity.

To ensure that you have enough space to create the export directories, you need to have a certain idea of how much you need. If you have about 7 MB typical photo size and 500 MB typical video size. Then count the photo files and video files and calculate the amount of space required. Also, you should have a 20% margin to secure your material will fit.

## Back

**[Migration from other albums](../wiki/MigratingFromOtherAlbums)**