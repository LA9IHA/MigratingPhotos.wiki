# Populate metadata

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous
**[Import photos and albums](../wiki/ImportPhotosAndAlbums)**

## Purpose

Metadata defined in Album.xlsx, Pic.xlsx and References xlsx must be injected into Piwigo. To do this, we need to know which photo or album id is linked to which Piwigo id. When this is known, we can create scripts for injecting data into the Piwigo database.

This chapter describes this process.

## Export the Piwigo data (on the Piwigo server)

### Environment

Before we start, if you are dependent on defined environment for Python as for Raspberry Pi, run this command first:
```
source album/bin/activate
```
Reminder from the **[Setup pages](../wiki/Linuxinstall#raspberry-pi-stuff)**

### Getting the script package

I have developed some migration tools to help the migration. Those are tailored specifically for the source. You may have to your adjust them to your particular needs.

**[Read more on migration tools LEGG TIL DENNE](../wiki/MigrationToolStructure)**

All data must be imported and synchronized at Piwigo at this time. To get the scripts for manipulating Piwigo scripts, log in to the Piwigo server with ssh and run the command
```
cd ~/Download
git clone https://github.com/LA9IHA/MigratingPhotos pwgxfer
```
And then, move to the directory with the server side scripts:
```
cd pwgxfer/PiwigoServer
```
Then run the extract script like this
```
python3 serverExtract.py
```
You can tidy up some files on on completing this script.
```
sudo rm -r /tmp/*.csv
```
The directory where csv files is defined in the python script and if you have made changes, you have to observe those here.

Then you can see a zip file with the Excel files on
```
ls -l ~/dbdump.zip
```
You should have a file in your list.

You now need to exit the Piwigo server and return to your computer. Usually Ctrl-D does the trick

## Map source metadata with Piwigo data (on your computer)

In this chapter we will add Piwigo ID's to the xlsx files we generated on the Piwigo server above. First we need to get them.

First, remember to activate your Python environment if your installation require this:
```
source album/bin/activate
```
### Collect xlsx zip fil on your computer
Log in to your computer and start a terminal. Give the commands:
```
cd transfer/source/inject
sftp alfrondso@album.local
get dbdump.zip
```
Then exit sftp with ctrl-D. You should have the zip file you can now unzip.
```
unzip dbdump.zip
```
There could still be some non-letter characters in the content of the xlsx files so it is good practice to try to open them and if Excel reports errors, accept the offer to fix it.

### Add Piwigo id on Album and Pic files

This step is about mapping Piwigo keys with your source album keys. Piwigo has unique numbers to identify each photo or album. Likewise, There must be some unique identifies at your source end. It can be anything from a code to the full image or album path.

The process have to map the source system so I will provide one for each of the case source systems here. You pick & choose the one or combination suiting you best.

* **[HighStage mapping LEGG TIL DENNE](../wiki/HighStageMapping)**
* **[Gallery 1.4 mapping LEGG TIL DENNE](../wiki/Gallery1_4StageMapping)**

## Generating SQL Scripts

On completing the tasks on the page above, you should have SQL and user list as shown in the table below.

### Generated Injection files
| File | Purpose |
| ---- | ---- |
| metadata.sql | All SQL scripts to update the Piwigo database |
| users.sql | An update script to add the user names from the source into Piwigo. Wait with this until you have updated the users. |
| users.txt | List of users from the source system you may wish to add to Piwigo |

### Upload injection files to Piwigo server

From your computer you can upload the files to the server with the commands:
```
sftp alfrondso@album.local
cd pwigoXport/SQL
mput *.sql
```
This is what is needed on the computer. Proceed by logging into your Piwigo server.

The interested reader can read more about how to **[Making Migration Scripts LEGG TIL DENNE](../wiki/Making MigrationScripts)**

## Writing Metadata to Piwigo system ( On the Piwigo server)

This simple task starts by logging into the Piwigo server:
```
ssh alfrondso@album.local
cd pwigoXport/SQL
```
The import the data to the database
```
sudo mariadb album < metadata.sql
```
You should now find the metadata along with the photos on your Piwigo album. Log in to http://album.local/album/ to see your photos with comments, correct names etc.

## Test

Well done, have a look at the album using your admin account and verify all is as intended. Some items to test are:

* Open Album.xlsx and Pic.xlsx and see that all lines you expect has a Piwigo reference
* Check some directories that they contain all expected sub-directories and images
* Find albums where sub-elements are sequenced and check they are in sequence as intended
* Check the non-sequenced are acceptable
* Verify comments and notes are as intended
* Verify recorded dates etc are correct

## Next

**[Go Live FULLFØR DENNE](../wiki/GoLive)**

## Back

**[Migration from other albums](../wiki/MigratingFromOtherAlbums)**