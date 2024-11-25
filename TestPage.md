# Add Position

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratebw.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainc.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Adding position to old photographs

Where there are no GPS data or EXIF data in the photo, Geolocation data may be added retrospectively. You need collect the positioning info from openstreetmap, on example is here: https://www.openstreetmap.org/#map=15/58.8769/5.7929&layers=N Here is the process for how to store it.

* Right click the map on the location where the photo is taken and center the map.
* Save the URL of the map

In the example above, you find the URS:
```
  https://www.openstreetmap.org/#map=15/58.8769/5.7929&layers=N
```
Pick out the location: 
```
58.8769/5.7929  
```
Where Latitude is 58.8769. To convert it to minutes and seconds:
```
mins = (58.8769 - 58) * 60 = 52.61450 or 52 minutes
```
Next is seconds
```
secs = (52.61450 - 52) * 60 = 36.8400 seconds
```

## Back

**[Maintaining albums and Photos](../wiki/Maintenance)**
