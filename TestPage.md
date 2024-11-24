# Gallery Meta Data

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Metadata from Gallery

Before we conclude this chapter we should have a look at which metadata we have generated.

## Metadata, Photos

| Title | Description | How to handle | Destination table and coloumn |
| ---- | ---- | ---- | ---- |
| Item | Photo reference from source system |  | |
 
|-
| Description || Photo name in source system || Allready added to title || 
|-
| Workspace || User access description ||  || 
|-
| EventTime || Time and date last modified || ||
|-
| EditBy || Author performing last edit ||  || 
|-
| Note || Additional comments ||  || 
|-
| Alias || Not in use || || 
|-
| Note2 || Not in use || || 
|-
| Date2 || Not in use || || 
|-
| Date3 || Not in use || || 
|-
| EXIF || EXIF data || Ignore, Piwigo extract their own || 
|-
| Initdate || Creation date in source system ||  || 
|-
| Parent Doc || Parent Album ||  || [[categories|categories]] / id_uppercat
|-
| FileName || Photo file name || Do nothing, already implemented in Piwigo || 
|-
| Name || Photo reference without revision || Do nothing || 
|}

{| class="wikitable"
|+ 
=== Metadata needed in Pic.xlsx for reference, Photos ===
|-
! Piwigo data !! Description !! Required action
|-
| Piwigo ID || Id from database  || Collect from SQL
|}

## Back

[Gallery Export](../wiki/GalleryExport)