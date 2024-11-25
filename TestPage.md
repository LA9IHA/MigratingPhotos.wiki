# HighStage mapping

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous

**[Import photos and albums](../wiki/ImportPhotosAndAlbums)**

## Purpose

This chapter describes how to perform the mapping between the Highstage source data and Piwigo data.

## Add Piwigo id on Album and Pic files

You need to add the Piwigo id into the Album and Pic files using some Python. This is located in the directory above so we head off to the transfer directory where the python files are:
```
cd ../../
```
Then we can map the Piwigo id to our source metadata:
```
python3 getPiwigId.py
python3 metadataPic.py
```
## Create the injection SQL scripts

Now we can continue with migrating the meta data into Piwigo.

We run the script using the command below. Note it is run as root using sudo because it runs a number of SQL injections.
```
sudo python3 injectPicMetadata.py
```
When this is complete, you should have created a number of SQL and TXT files in the transfer/source/ directory : **[Populate metadata](../wiki/PopulateMetadata#generating-sql-scripts)**

== Back ==

**[Migration from other albums](../wiki/MigratingFromOtherAlbums)**
