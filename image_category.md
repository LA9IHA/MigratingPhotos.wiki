# Image category

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainc.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose

Describe sequence of images in an album

## Table Definition
```
`image_id` mediumint(8) unsigned NOT NULL DEFAULT 0,
`category_id` smallint(5) unsigned NOT NULL DEFAULT 0,
`rank` mediumint(8) unsigned DEFAULT NULL,
 PRIMARY KEY (`image_id`,`category_id`),
```
## Table content
| Coloumn | Description |
| ---- | ---- |
| image_id | Photo ID, Id from table [images](../wiki/images) |
| category_id | Album ID, id from table [categories](../wiki/categories) |
| rank | Order in which the pictures are shown |

## Back

**[Database Setup](../wiki/DatabaseSetup)**