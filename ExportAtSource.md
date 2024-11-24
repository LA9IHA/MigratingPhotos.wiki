# Export at Source

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose

This page outlines how to create a directory of photos and films to it can be ingested by Piwigo.

## About the Sources

Your existing photo album can be of many sources. Typical examples are:

* Mobile phone albums at the vendors site, like iPhone or Android albums. Use this app: https://www.piwigo.org/mobile-applications
* Photos from an old application, either on your computer or on an old web based system. Read on at this page

### What to collect from the sources

You want to gather all photos and videos. In addition, you will also move across metadata about the photos. That could be comments, descriptions, title, date created, date uploaded, who uploaded etc. There could also be other metadata that you do not consider worth taking forward. Examples could be number of views, votes etc.

The photos themself also carries a lot of metadata. Name, time of upload to the server. JPG files contain many EXIF data fields embedded in the file. That includes aperture, exposure time, camera manufacture and model and since about 2010-ish, GPS locations may be included.

All such embedded metadata will be automatically parsed by Piwigo so there is no need in transferring those.

Metadata provides context to your photos across the albums structures. You can look at photos taken within a period, or on particular locations or areas. Perhaps you want to find pictures of specific persons taken in a given year.

**[Read here about structures we will build](../wiki/TargetStructure)**

## Example cases

Sources for your albums may vary widely and therefore this is the most challenging part of the work as you may need to write Python scripts to collect all the information and the files itself in such a way as Piwigo require to ingest them. I will present two source cases here that you might use as an inspiration for your particular needs. Select the case below closest to your need.

If you are just browsing through and want to go straight to **[Import photos and albums](../wiki/ImportPhotosAndAlbums)** you may.

### Gallery 1.4

The export process and programs for Gallery is laid out in the **[Gallery Export Page](../wiki/GalleryExport)**.

### Highstage Album

The export process and programs for HighStage Albumis laid out in the **[HighStage Export Page](../wiki/HighstageExport)**.

## Back

[Migrating from other albums](../wiki/MigratingFromOtherAlbums)