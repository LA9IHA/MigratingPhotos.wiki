# Go Live

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## Previous

**[Populate metadata](../wiki/PopulateMetadata)**

## Purpose

At this point, all data is installed, metadata injected and the album is ready to use. You need to define users and groups and define access privileges for them. This is the content of this chapter.

## Users and Groups

If possible, you should add users and groups manually to this system.

Users are assigned to one or more groups and best practice is to assign privileges to the group, not the individual user. This section takes you through the entire workflow.

### How to control access

There are several ways in controlling who may see the photos. You should determine the strategy for how you wish to control access based on the options available:

#### Access type

For each album, you can set the access type to public or private under the Permissions tab. You find this on the system administrator page under Albums / Manage and click the Permissions tab.

<img src="../blob/main/wikipics/Access_type.jpg?raw=true" alt="Selecting access type for an album" width="500px">

Note that you can check of the box to apply the access type to all sub-albums.

The access type you chose will regulate the access to images.

#### Privacy levels

In Piwigo, privacy levels provide a simplified security model for system administrators who prefer not to manage user groups extensively. Here’s how it works:

Privacy Levels:

1. Each album (or image) is assigned a privacy level.
1. There are five privacy levels:
   1. None: No restrictions.
   1. Contacts: Limited access.
   1. Friends: Higher than contacts.
   1. Family: Higher than friends.
   1. Admins: Highest level, surpassing all others12.

You can set privacy levels for albums or individual images.

If you want to restrict access to specific images within an otherwise accessible album, use privacy levels.

Alternatively, you can focus solely on user groups for managing access to albums.

Remember that you don’t have to use privacy levels if they don’t align with your needs

#### User groups

Keep the default Everybody privacy level, make albums private, give groups access to albums, assign users to groups. Forget privacy level unless you want to use it to restrict access to individual images even within an otherwise accessible album. If you want you can give groups or single users a higher privacy level to access those, but you don't have to use it at all.

### Creating Groups

The groups are intended for access management. You assign privileges to a group, not user. The process is simple:

### Creating users

In Piwigo a user is managed by the system administrator you defined under [[Setup:#Setup_Piwigo_System|Piwigo installation]] so you log in with those credentials, in this example, user name picmaster. Then go to admin as shown in the top banner

<img src="../blob/main/wikipics/Adminbanner.jpg?raw=true" alt="Piwigo Admin banner" width="600px">

Click Admin and open the User section to the left. There you click Manage to get up the list of users. For the initial startup, you will only have the system admin, in this case picmaster.

You can add a user by clicking Add a user button. You only need to provide user name and password. It is good manner to use easy user names, initials are often good if the users knows each other. Otherwise, you may have to use full names.

<img src="../blob/main/wikipics/Userdef.jpg?raw=true" alt="User configuration page" width="600px">

This is where you define user status and privacy level if used. Alternatively, assign the user to one of the available groups. You will also see there are a few other items to fill in as well.

If you are using user groups, you add the group to the user in this form.

Go to http://album.local and chose users.

You need to add user accounts for each user known at your source system. The adventurous system administrator may want to assign Photo and Album ownership to the users based on source data. This will not be covered in these instructions unless there are requests.

Use the generated users list. Create user accounts for each of the users on the list. Use the Admin form on your Piwigo installation for this task.

### User Groups


### Inject SQL script for users

When done, log in to your ppiwigo server terminal and make the SQL list with the command
```
genUsersAccess.py
```
You will then have a new SQL file users.sql. Inject this into your Piwigo installation by:
```
sudo mariadb album < users.sql
```
## User Access

Default, the user has very limited access. They are only admitted view privileges. The following steps are required to assign user privileges to upload images, create albums, delete work, add comments etc.

Depending on your access policy, go to whichever is most relevant for you:

* '''[[AccessAll|Anyone can read and write all over your piwigo site]]'''
* '''[[AccessRead|Anyone can read and only administrator can write your piwigo site]]'''
* '''[[AccessSubAlbums|Only people with access to a sub-album can view pictures in a sub-album]]'''

== Modules ==

There are lots of modules available for Piwigo, and they are easy to install. It is tempting to go wild on them but I propose some sanity in the beginning. As you may have noticed, we have so far used a vanilla system with no adaptations. For each new module or skin installed, you add complexity and we want to have the system as clean as possible to make it easier to debug. A sound practice is to test the modules out on your test system before putting them in production.

There are however some modules that are worth installing early on.

=== Community ===

This module lets non-admin users upload photos and create new albums.

== Install complete ==

This is it, you're done. Your users can now start using your Piwigo installation. Of course there are tweaks and improvements that can be done but your old photos are now migrated across. You have a new base line for all your memories.

This is a good time for backup. You can read about this and lots of more hints & tricks on '''[[maintaining:|Maintaining Albums and Photos]]'''

== Back ==

'''[[migration:|Migration from other albums]]'''

## Back

**[Migration from other albums](../wiki/MigratingFromOtherAlbums)**
