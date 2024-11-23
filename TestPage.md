# Migrating from Other Albums

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Purpose

For the reader who has an existing album on disk, in another application, web app or similar, the pictures must be moved from where they are to Piwigo. When at some future point in time you may wish to extract pictures from Piwigo to another storage for a number of reasons, another migration is called for.

Migration is about moving all data from an existing album to Piwigo. You may have supporting data like comments, names etc you wish to maintain. Moving those along with the images can be a significant job.

This section describes how such migrations might be carried out.

## Migration Plan

This is the phase where lots of times may be spent. The scope of your migration is as large or as small as you like. The inconvenient truth is that after you have migrated and started adding new photos to your new album, there is no going back. You just cannot do a second migration without loosing new items added after your migration. You may try to recall what was added but it gets in-manageable as time goes on, and if there is more than one person adding photos, the grace period - if it ever existed is very short. Maybe, if you are lucky, you may be able to add some forgotten data. Don't hope for anything more.

So, you need a plan.

There are several elements to the plan you need to consider:

* Are there any hard time constraint? Is your current provider cutting you off, has your old system broken, are there new circumstances or is the time window non-critical
* What do you want to migrate, everything, are there metadata you no longer need, are there sub-albums you can axe
* Is the structure of your current solution known to you and accessible or do you need to do some reverse engineering or purchase a backup or download package
* Do you have the technical knowledge now to solve all this or do you need help
* What do you need to change in the scripts and structure provided in this Wiki

When you understand what you want and how to get it, it is then a job.

Also, do not expect to do the migration in one swoosh and done. You have to test the scripts, very likely adapt them to your need and re-run. If you have a suitable server you can re-do it multiple times, test and see how it looks like before the final migration. If you have not got anything to do a test run on, I have benefited from a [Raspberry Pi](../wiki/RPi). I have a model 5 but a 4 or perhaps even a 3 should do. Put on an external USB disk if you need to play with lots of data. I usually set up a new Raspberry Pi in 15 - 20 minutes. Use the [Master Checklist](../wiki/MasterChecklist), they also have sub-checklists if you need to redo the exercise.

When you are prepared and have performed all the tests, then run your migration. Depending on your setup and volume, it could be done in less then an hour or perhaps for large chunks of data across the internet, it could be a whole weekend where your input may be 30 minutes so it is plenty of time to go out and play.

## Migration Workflow

Each task may be implemented by functions in the source system or Piwigo or there could be Python or SQL scripts to be executed. This will be explained in the pages describing each workflow item below the illustration under. The exact scripts are of course determined by your source system. You should therefore expect to adjust your system and tweak it a bit. Therefore you may run this process multiple times before you are totally happy.

<img src="../blob/main/wikipics/MigrationPhases.png?raw=true" alt="Workflow items and tasks in the migration phase" width="400px">

First, get the Python scripts you need to perform migration tasks. Se chapter below.

Now, you should proceed through the workflow items in sequence:

* [Export photos and albums at source](../wiki/ExportAtSource)
* [Import photos and albums](../wiki/ImportPhotosAlbums)
* [Populate metadata](../wiki/PopulateMetadata)
* [Go Live](../wiki/GoLive)

## Migrating Photos Package

I have prepared a number of scripts for you. Some Python and some SQL for the database. They are available for download at _https://github.com/LA9IHA/MigratingPhotos/tree/main_

The migration files should be downloaded to your computer, not the server as we are about to extract your source data.

The easiest way of getting them is to press the green code button and download the zip file as shown below.

<img src="../blob/main/wikipics/ithubdownload.jpg?raw=true" alt="Downloading the Python scripts for migration" width="600px">

When opening the zip file you are provided three directories, one for the HighStage album and another one for an old Gallery album. In addition there is one that is intended for your Piwigo server. You may want to explore both Highstage and Gallery directories. Feel free to study the Python scripts. If they are illegible, get a bit up to speed on [Python Primer](../wiki/PythonPrimer).

There are so many source systems, I simply cannot cover them all. I encourage you to find the example fitting best to your need. You may have to steal a bit from both. Then, I hope you will help to share them here and we will make another migration page for your source to the benefit of future readers.

I recommend you to select the most suitable migration directory, whether that is Gallery or Highstage. Your chosen directory should be renamed **transfer**. Then you can delete the other two directories for tidiness.

When done, we will proceed with collecting the source files and their meta data. This is a bit of a job and require some work under the hood. Do not feel intimidated but lets bravely forward to **[Export photos and albums at source](../wiki/ExportAtSource)**

## Back

[Home](../wiki/)
