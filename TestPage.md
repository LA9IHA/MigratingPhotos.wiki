# Target Structure

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

We have to separate photos and metadata migration in two tasks.

## Photo and video structure

Photos should be placed in a traditional tree structure like this:
```
Family album
  |
  +-- 2023 -+-- Summer holiday
  |         |
  |         +-- Winter break
  |         |
  |         +-- Clara Confirmation
  |        
  +-- 2022 -+-- Charles first swim
            |
            +-- Visit from grandparents
```
The structure above are the directories and the photos are located in the directory where they belong.

If your source file repository has a different structure, you should write or steal some code to convert from what you have to a structure like this.

Piwigo will convert this structure to a hierarchy of albums and extract the metadata available from this.

## Metadata structure

The metadata is placed in two spreadsheets, one for albums and one for photos.

### Spreadsheet

An example of such a spreadsheet is shown below

Album Spreadsheet

| ID | Album | Parent album ID | Title | Access group | Created date | Created by | Album image | Seq |
| --- | --- | --- | ---- | ---- | ---- | ---- | ---- | --- |
| 1 | Family photos | | The Giraldimo family | Loggedin | 12.3.2021 | Alfrondso | | 1 |
| 2| 2024| 1| 2024| Loggedin| 3.1.2024|Pernille|1| 12 |

The spreadsheet could contain more coloumns if you have more metadata you wish to migrate to Piwigo.

Column descriptions:

* '''ID''': Unique album id. For example a sequence number
* '''Album''': Directory name of this album
* '''Parent album ID''' Id of parent album in hierarchy
* '''Title''': Album title or name
* '''Access group''': Describing access, e.g all, logged in or similar
* '''Created date''': Date album was created
* '''Created by''': User name or id of creator
* '''Album image''': 1 if the thumbnail for this album is also thumbnail for the parent album
* '''Seq''': The order in which the album is presented

{| class="wikitable"
|+ PhotoSpreadsheet
|-
! ID !! File name!! Parent album ID !! Title!! Access group!!Seq!! Created date !! Created by!!Album image
|-
| 1 || 201123.jpg||3|| Charles dog - Bongo|| FAM||3||12.3.2021|| Alfrondso||
|-
| 2 || 201152.jpg||74|| || FAM||1||2.8.2023|| Alfrondso||
|-
| 3 || PIC2304.jpg||21||Football boys || All||12||13.9.2022|| Pernille||1
|-
|}

Column descriptions:

* '''ID''': Unique album id. For example a sequence number
* '''File name''': Directory name of this album
* '''Parent album ID''' Id of parent album in hierarchy
* '''Title''': Album title or name
* '''Access group''': Describing access, e.g all, logged in or similar
* '''Seq''': The order in which the photo is presented
* '''Created date''': Date album was created
* '''Created by''': User name or id of creator
* '''Album image''': 1 if the thumbnail for this album is also thumbnail for the parent album



## Back

[Export at Source](../wiki/ExportAtSource)