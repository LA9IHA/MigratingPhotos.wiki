# Gallery1.4 Stage Mapping

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous

**[Import photos and albums](../wiki/ImportPhotosAndAlbums)**

## Purpose

This chapter describes how to perform the mapping between the Highstage source data and Piwigo data.

## Piwigo references for albums with sub-albums

Unfortunately, there is a special case for Gallery 1.4. Where there are albums with sub-albums, the extract scripts is unable to extract the inter-album relationships. It is therefore necessary to do a tedious manual process on the Pic.xlsx:

### Manual updating Pic.xlsx

1. Open Pic.xlsx in Excel and place a filter on the top row. Filter out all lines with blank Description.
1. For each row in the spreadsheet:
   1.  Copy the content of the Parent Doc cell
   1.  Put this in the URL in Gallery: album='''PARENT DOC'''
   1.  Open all sub galleries in separate tabs in your browser
   1.  Copy the gallery names from the URL
   1.  Past the gallery name into the Item cell in the spread sheet

You can save the file as interAlbum.xlsx and move the Item number across on the next python script.

== Adding Piwigo references to the sub-albums ==

You can now add the Piwigo id into the Album and Pic files using some Python. This is located in the directory above so we head off to the transfer directory where the python files are:

 cd ../../

=== Add references between albums ===

As mentioned above, the pic.xlsx has a number of albums recorded and if you have followed the process, then you have connected the parent and child albums. If you have used the file interAlbum.xlsx and removed all lines with the description you can run the script below:

 python3 missingItems.py

'''Note''' This scrips worsk only if you have not changed the order of lines in Pic.xlsx. You can remove lines that have bot ParentDoc annd Item but not change the order of the lines there.

=== Adding Piwigo ID's ===

Then we can map the Piwigo id to our source metadata:

 python3 getPiwigId.py A

Will add Piwigo keyst into Album.xlsx. Alternatively 

 python3 getPiwigId.py P

to add Piwigo keys to Pic.xlsx.

When all is good, both tasks may be performed without parameter, that is

 python3 getPiwigId.py

== Create SQL scripts ==

To create the SQL scripts, run

 python3 metadata.py

== Create the injection SQL scripts ==

Now we can continue with migrating the meta data into Piwigo.

We run the script using the command below. Note it is run as root using sudo because it runs a number of SQL injections.

  sudo python3 injectPicMetadata.py

When this is complete, you should have created a number of SQL and TXT files in the transfer/source/ directory : '''[[Populate_metadata:#Generating_SQL_Scripts|Create SQLs]]'''

== Back ==

'''[[migration:|Migration from other albums]]'''

## Back

**[Migration from other albums](../wiki/MigratingFromOtherAlbums)**
