# Activity

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainc.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |


## Purpose

Describe completed activities on items in the album.

## Table Definition
```
`activity_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
`object` varchar(255) NOT NULL,
`object_id` int(11) unsigned NOT NULL,
`action` varchar(255) NOT NULL,
`performed_by` mediumint(8) unsigned NOT NULL,
`session_idx` varchar(255) NOT NULL,
`ip_address` varchar(50) DEFAULT NULL,
`occured_on` timestamp NULL DEFAULT current_timestamp(),
`details` varchar(255) DEFAULT NULL,
`user_agent` varchar(255) DEFAULT NULL,
PRIMARY KEY (`activity_id`)
```

## Activity Coloumns Descriptions
| Coloumn | Description |
| ---- | ---- |
| activity_id | |
| object | Distinct values: <ul><li>system<li>user<li>album<li>group<li>photo</ul> |
| object_id | |
|
| action | Distinct values:<ul><li><li>activate<li>install<li>login<li>add<li>edit<li>config<li>deactivate<li>logout<li>delete<li>restore<li>move<li>maintenance</ul>
|
| performed_by | |
| session_idx | |
| ip_address | |
| occured_on | |
| details | A JSON description of an event |
| user_agent | Describing the Tool used to access Piwigo. Web browser, operating system, Piwigo apps or others. |

## Back

**[Database Setup](../wiki/DatabaseSetup)**
