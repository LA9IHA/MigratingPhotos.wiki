# Migration Checklist

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

Previous: **[Piwigo Install Checklist](../wiki/PiwigoInstallChecklist)**

| Item | Description | Status |
|----|----|----|
| [Python](../wiki/MigratingFromOtherAlbums) | Collect Migration Photos package from Github, download, unzip and put in place |  |
| Transfer directory | Set up transfer directory | |
| [Metadata Album](../wiki/ExportAtSource]) | Create metadata for album, put in place | |
| Metadata Pics| Create metadata for photos, put in place | |
| Album source| Copy albums from source to the transfer directory if appropriate | |
| Pics source| Copy photos from source to the transfer directory | |
| Adjust scripts| Adjust the Python scripts to fit your need | |
| init.py | Run script init.py, 1 - 3 to prepare export. (Gallery only) | |
| x-port.py | Run script x-port.py to create destination directories structure. Check log and fix errors | |
| checkPics.py | Check photo files are good, otherwise leave an error message in the Pics or Album files. Check OK in xlsx files | |
| addRefs.py | Run script addRefs.py to record reference sequences between HighStage pictures and albums| |
| [Source Files](../wiki/ImportPhotosAndAlbums]) | Copy exported files from transfer directory to Piwigo server | |
| Test sync | Run a test synchronization on the Piwigo Web admin page. Fix any error | |
| Synch | Run proper live synch. Verify all is OK. | |
| [Populate metadata](../wiki/pwg_albumXtract.sql]) | Run script in SQL on Piwigo server, copy files to computer | |
| getPiwigId.py | Populate Album.xlsx and Pic.xlsx with Piwigo ID  | |
| getPiwigoRefs.py | Not used ? | |
| metadataPic.py | Generate the injection SQL for photos | |


Next: **[Go-live checklist](../wiki/MigrationChecklist)**

## Back

[Master Checklist](../wiki/MasterChecklist)