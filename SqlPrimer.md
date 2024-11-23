# SQL Primer

| <a href= "../wiki/ComputerInstallation"><img src="../blob/main/wikipics/Computerbw.svg?raw=true" alt="Computer installation" width="50%"></a> | <a href= "../wiki/PiwigoSetup"><img src="../blob/main/wikipics/Setupbw.svg?raw=true" alt="Setting up Piwigo" width="50%"></a> |<a href="../wiki/MigratingFromOtherAlbums"><img src="../blob/main/wikipics/Migratec.svg?raw=true" alt="Migrating from other albums" width="50%"></a> | <a href= "../wiki/Maintenance"><img src="../blob/main/wikipics/Maintainbw.svg?raw=true" alt="Maintaining albums and photos" width="50%"></a> | 
|-----|-----|-----|-----|
| [Computer Installation](../wiki/ComputerInstallation) | [Setting up Piwigo](../wiki/PiwigoSetup) | [Migrating from other albums](../wiki/MigratingFromOtherAlbums) | [Maintaining albums and photos](../wiki/Maintenance) |

## SQL for beginners

SQL - Structured Query Language is a way to inject and retrieve data from a database. It assumes the precence of a data model where data is organized in a number of tables, and each having a number of coloumns.

Each coloumn holds data of a specific type like tekst, integer, real etc.

A database holds a number of tables with related data.

This primer will use the MariaDB database, see https://www.mariadb.org

When MariaDB is installed, it can be started with
```
sudo mariadb
```
### Create a database

To run this primer, we need to create a database:
```
CREATE DATABASE IF NOT EXISTS ornithology;
connect ornithology;
```
Now you have created the database and connected to it.

### Create user

Then we need a user:
```
CREATE USER 'twitcher'@'localhost' IDENTIFIED BY 'birdwatcher';
GRANT ALL PRIVILEGES ON ornithology.* TO 'twitcher'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
```
So we have a user twitcher with password birdwatcher to the database ornithology.

Exit from the database root account and proceed with the twitcher account just created. Type Ctre-D to exit. From terminal, the user can connect to the database with
```
mariadb -u twitcher -p ornithology
```
You will be asked for a password and then you are in.

### Create tables

Here are a few scripts for creating some tables. Copy them and paste into your mariadb environment.
```
CREATE TABLE families (
  family VARCHAR(20),
  fam_latin VARCHAR(25),
  PRIMARY KEY (family)
);
```
When done and no errors, you can see how the table definition is in the database by
```
desc families;
```
This table has two coloumns and one primary key. The primary key is unique and used to access the data in this table. It will be demonstrated later.
```
CREATE TABLE birds (
  bird_id INT AUTO_INCREMENT,
  bird VARCHAR(20),
  family VARCHAR(20),
  bird_latin VARCHAR(25),
  expectedlifespan REAL(4,1),
  PRIMARY KEY (bird_id),
  FOREIGN KEY (family) REFERENCES families(family)
);
```
This table also have a foreign key. If you try to add a row where there is no matching foreign key, that is no family recorded, the insert will fail.
```
CREATE TABLE observer (
  id INT AUTO_INCREMENT,
  name VARCHAR(50),
  address VARCHAR(120),
  country ENUM('NO', 'UK', 'DK', 'SE', 'NL'),
  email VARCHAR(80),
  sms VARCHAR(12),
  PRIMARY KEY (id)
);
```
The enum type is a list of legal values.
```
CREATE TABLE observations (
  obs INT,
  bird INT,
  date DATETIME,
  location VARCHAR(60),
  comments VARCHAR(500),
  PRIMARY KEY (obs, bird, date),
  FOREIGN KEY (obs) REFERENCES observer(id),
  FOREIGN KEY (bird) REFERENCES birds(bird_id)
);
```
In this case we have multiple foreign keys. All must be satisfied for the insert to succeed.

It is a bit unpopular among developers to have foreign keys. Things takes more time then because the data must be correct and have the integrity. Still, the benefit is great when the data is correct, agree?

### Adding data

#### Families
We can start by adding data to the table Families. Start up Mariadb and run the lines here, one by one to see what is happening.
```
insert into families (family, fam_latin) values ('Seagulls', 'Laridae');
```
This SQL command instruct to insert some values into the table families. It will populate the coloumns family and fam_latin with the values provided.

Here are a couple more:
```
insert into families (family, fam_latin) values ('Sparrows', 'Passeridae');
insert into families (family, fam_latin) values ('Eagles', 'Accipitridae');
```
To see what you have inserted, run the sql command:
```
select * from families;
```
You are reading all coloumns from the table families. You could also decide which coloumns to read::
```
select family, fam_latin from families;
```
Let us try to insert another one
```
insert into families (family, fam_latin) values ('Eagles', 'Cool birds');
```
This failed because you tried to insert two rows with the same Primary Key field: Eagles. The database ensures that all primary keys are unique.

#### Birds
Let us insert some data into another table:
```
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Herring gull', 'Seagulls', 'Laridae argentatus', 20.0 );
```
Now we can try to insert another funny bird into the table
```
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Pileated woodpecker', 'Woodpeckers', 'Dryocopus pileatus', 12.9 );
```
As you noticed, this failed. The failure is not because it was an American bird, we love American birds. It was just not recorded in the family table. This is how Foreign keys work. You can implement some business rules in the database with foreign keys. There are also other mechanisms for managing data integrity. Those are however out of the scope for this primer.

Let us make some more legal birds:
```
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Great Black Gull', 'Seagulls', 'Larus marinus ', 18.0 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Iceland Gull', 'Seagulls', 'Larus glaucoides ', 8.5 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('House sparrow', 'Sparrows', 'Passer domesticus', 4 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Tree sparrow', 'Sparrows', 'Passer montanus', 4.5 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Great sparrow', 'Sparrows', 'Passer motitensis', 6.0 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Osprey', 'Eagles', 'Pandion haliaetus ', 15.0 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('Golden Eagle', 'Eagles', 'Aquila chrysaetos ', 25.0 );
insert into birds (bird, family, bird_latin, expectedlifespan) values ('White tailed eagle', 'Eagles', 'Haliaeetus albicilla ', 22.5 );
```
#### Observer
Let us make a couple of observers:
```
insert into observer (name, address, country, email, sms) values ('Alfrondso','Skraugaskåret 5, Bergen', 'NO', 'alfrondso@photomaster.con', '892243' );
 insert into observer (name, address, country, email, sms) values ('Betatrice','Skraugaskåret 6, Bergen', 'NO', 'beatrice@mysweetlife.con', '895537' );
 insert into observer (name, address, country, email, sms) values ('Ron','Hogwarth', 'UK', 'ron@justmagic.con', 'rat only' );
```
#### Observations

And finally some observations:
```
insert into observations (obs, bird, date, location, comments) values (1, 5, '2024-03-12', 'Askøy', 'Lovely bird, by the lake washing, grooming and drinking');
```
We could also do another one where the date is right now:
```
insert into observations (obs, bird, date, location, comments) values (1, 16, now(), 'Lofoten', 'First bird of the morning');
```
Note, the last observation now() is a timestamp of just now.

And a few others:
```
insert into observations (obs, bird, date, location, comments) values (1, 16, '2021-10-21', 'Regestranden', 'Two juveniles, males');
insert into observations (obs, bird, date, location, comments) values (1, 17, '2023-01-01', 'Lysebton', 'Wow, such a start of the new year');
insert into observations (obs, bird, date, location, comments) values (1, 5, '2023-07-15', 'Lutsivatnet', 'Busy chap, got a trout!');
insert into observations (obs, bird, date, location, comments) values (2, 8, '2024-03-23', 'City center', 'Graceful flying bird');
```
Well, it is a bit cumbersome to remember the id codes from observer and birds. This trick shows how to make easier SQL injections by looking up other tables:
```
insert into observations (date, location, comments, obs, bird )
values ('2024-03-23', 'City center', 'Graceful flying bird',
   (select id from observer where name = 'Alfrondso'),
   (select bird_id from birds where bird = 'Iceland Gull'));
```
### Searching data

With four tables we can perform some searches.

#### Find all the the dates an observer has spotted a bird

We will join the two tables observations and observer and print all the lines in the combined set where obs from observations equals id from observer. The script is:
```
select observations.date, observer.name as 'Bird watcher'
from observer, observations
where observations.obs = observer.id;
```
The select clause defines the coloumns to list. Note you can rename the TABLE.COLOUMN format presented on the output to a name you determine yourself with TABLE.COLOUMN  as NEWNAME

The from clause lists the tables

The where clause define the conditions for the union between the tables

#### List the observations from oldest to newest
```
select observations.date, observer.name as 'Bird watcher'
from observer, observations
where observations.obs = observer.id
order by date ASC;
```
To reverse the order you use order by DESC

#### List the age of the observations

We can put in some calculations like this script where we present the age in months of each observation.
```
select PERIOD_DIFF(EXTRACT(YEAR_MONTH FROM NOW()), EXTRACT(YEAR_MONTH FROM observations.date)) as Age,
observer.name as 'Bird watcher'
from observer, observations
where observations.obs = observer.id;
```
We are using functions within mariadb to help here. See the link at the bottom for more info.

#### Find all observer who has made at least one observation

You can make a small modification to the script above to see all the observers who has actually made an observation by the group by statement shown below
```
select observations.date, observer.name as 'Bird watcher'  from observer, observations  where observations.obs = observer.id group by observer.name;
```
#### Find how many observations each observer has made

For this task, one needs to join the tables, count the rows and group by the observer names like this:
```
SELECT observer.name, COUNT(*) AS Observations
FROM observations
JOIN observer ON observations.obs = observer.id
GROUP BY observer.name;
```
## Deleting data

Deletion is an easy job. The SQL command is delete. To get rid of Ron who has not made any observation we can achieve this by:
```
delete from observer where name = 'Ron';
```
## Adding coloumns

You can add a new coloumn if needed. You have to have an account permitting this. If you have a user login on somebody else's server, that may be lacking.

Here is how to do it for those with the force:
```
alter table birds add species_status varchar(10);
```
Then check with
```
desc birds;
```
Now you can set a default value for all:
```
update birds set species_status = 'Not critical';
```
and see the values by
```
select * from birds;
```
## Removing coloumns

Removing the coloumn is simply
```
alter table birds drop column species_status;
```
Then you can check the result by:
```
select * from birds;
```
## Removing a database

This is scaringly simple:
```
drop database ornithology
```
This is the reason you should have one account to read and write into the database and another for manipulating the structure or database schema. You really do not want to delete a whole database. It cannot be un-done!

## Learning more

This is a large topic handled rather briefly here. You should be able to navigate in the code in the scripts provided. If you wish to learn more, there is an excellent free course at: '''https://www.w3schools.com/sql/default.asp'''

## Back

[Home](../wiki/)