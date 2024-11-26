# Comments

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainc.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose

Maintain comments to the album or pictures

## Table Definition
```
`id` int(11) unsigned NOT NULL AUTO_INCREMENT,
`image_id` mediumint(8) unsigned NOT NULL DEFAULT 0,
`date` datetime NOT NULL DEFAULT '1970-01-01 00:00:00',
`author` varchar(255) DEFAULT NULL,
`email` varchar(255) DEFAULT NULL,
`author_id` mediumint(8) unsigned DEFAULT NULL,
`anonymous_id` varchar(45) NOT NULL,
`website_url` varchar(255) DEFAULT NULL,
`content` longtext DEFAULT NULL,
`validated` enum('true','false') NOT NULL DEFAULT 'false',
`validation_date` datetime DEFAULT NULL,
PRIMARY KEY (`id`),
KEY `comments_i2` (`validation_date`),
KEY `comments_i1` (`image_id`)
```

## Table content
| Column | Description |
| ---- | ---- |
| id | Comment ID |
| image_id | Reference to Photo in table ''images** |
| date | Date comment generated |
| author | User name, who provided comment |
| email | Email of person creating comment |
| author_id | User account id of author writing comment |
| anonymous_id | IP address of author |
| website_url | URL provided |
| content | The comment text |
| validated | True if comment validated, otherwise false |
| validation_date | Date time of validation |

## Back

**[Database Setup](../wiki/DatabaseSetup)**