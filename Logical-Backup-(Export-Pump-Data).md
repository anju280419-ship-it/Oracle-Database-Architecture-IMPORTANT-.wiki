# Logical Backup :

## In logical backup we are taking backup which convert in SQL format in a dump file and there is no record with control file. It can't be read becz., it store in binary format. In logical backup there is no redepository like Rman has in control file ( all information is there with control file like what and when backup is done). In Rman we can take backup as well as we can restore also. but, in logical we take the backup with expdp and restore with impdp. Logical  is always be hot back no cold backup is there.

## user: when we make a user it is called a user 

## schema: when a user create a table or object it is called a schema.

## In Rman we can take full database back, data file backup, individual data file back, Archive log file back , tablespace backup. But, we can not take backup of particular user backup, particular table backup, particular location backup like - whose salary is more with rman we cant not the backup.

## In logical Backup we can take a full backup, we can take individual user or multipal user backup, schema level backup, we can take the entire database backup ,individual table backup, we can take backup of single tablespace , even we can take backup of a single row by giving some queries or condition.

## In oracle 9i it was used as exp and imp for taking backup, but from oracle 10g onward oracle has introduce a DP. DP stands for Data Pump. It is a high speed of logical backup and migration utility include from oracle 10g. 

# Why data pump  feature is added :
* It is faster then traditional expdp or impdp
* It runs parallel features
* we can use a backup of specific object and will have to create data pump in that or a dump file in expdp and impdp to support dump file.
* it allows filtering like we can filter while export or import also

# First Steps for logical backup is to create a directory.

## 1. * first we have to create directories where we are going to store this expdp backup.($ mkdir /u01/exp1backup -This is physical directory )

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/fd69a645-2532-4b5f-b5f8-908364de4a12" />

The directory /u01/exp1backup was created successfully using the mkdir command. After that, the ls -l command was used to verify the directory, and the output confirms that the directory exists and is currently empty.
### This is physical directory which we have created.

## 2. * As well as we have to create logical director also by using DDL statement.(sql> create directory  exp1_backup (directory name) as '/u01/exp1backup(the path of physical directory)

## In a second terminal session, I opened SQL*Plus, logged in as SYSDBA, and created a logical directory object named exp1_back pointing to the physical path /u01/exp1backup for data export and import operations.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ae81b587-4db8-4243-a2d4-b0fedc4e2673" />

## If I want to see what all directories are there  in my database along with their names and physical paths for that there is a view - 
## desc dba_directories 

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/0b81c554-38cd-4256-ad22-4976b13137db" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d3bb4067-2f7e-4ecd-87b3-8dda4c8c307c" />
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/4f973707-134f-46b8-88bc-01e84a3b3a79" />

## 3. * After creating directory now we have to grant read and write permission to the directory now we will take as system user for expdp or impdp. so, to change the password we use -
## alter user system identified by oracle;

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/5d99d9b4-8a00-4879-a5f6-c0f6f9d1e7c6" />

## now give the grant permission of read and write to the logical directory (exp1_backup) which we have created.
## grant read,write on directory exp1_backup to system;

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/c28448a1-44d4-443d-ad03-4ac76fb94340" />

## 4. * now we have to take logical backup for that we have to go to $prompt & open expdp tool in open database.
## In $prompt we have to write expdp then user name and password(system/oracle) then directory = logical directory name (exp1_backup) and then we have to create a dumpfile = and we have to give a name of dumpfile ( say I am giving exp1_full.dmp) then we have to create a log file (if there is any error that error will be stored in logfile) = and we have to give log file name (say exp1log.log) and what type of backup we have to take that we have mention. suppose I want to take full backup then we have to use full=y. And I can faster the backup I can use parallel=4 and start the backup.

## command for taking logical backup of full database:

## expdp system/oracle directory=exp1_backup dumpfile=exp1_full.dmp logfile=exp1log.log full=y parallel=4

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/8b995caa-ae68-4f61-bf70-a12b2b7645fc" />
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/17a257a5-9c79-44f1-886d-5362453d19d7" />
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6513bf60-38dd-4c61-afb5-7730ca1dc9d0" />
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/b4a42546-16d8-4934-bf7c-8a69be2c0cbe" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="900" height="200" alt="image" src="https://github.com/user-attachments/assets/9ddb4e2b-f017-460b-bb1e-0fea1c515e2c" />

## we can not open the dump file because it is a binary file and it not readable & 
## If we will open this log file **vi /u01/exp1backup/exp1log.log** we will able to see whatever backup we have taken.

<img width="1500" height="700" alt="image" src="https://github.com/user-attachments/assets/bdc4b95e-e295-4213-b7b9-d451b19f83bd" />
<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/912673f5-240b-4f99-9fe2-d874bd38801c" />

## And now we have successfully completed the logical backup of full database.

# In same way We can take the backup of particular schema:

## All the above mention 1-4 steps will be same .

## command for taking logical backup of Schema for hr user:

## expdp system/oracle directory=exp1_backup dumpfile=exp1_schema.dmp logfile=exp1schema.log parallel=4 schemas=hr;

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/ac36e80f-f073-4f4c-9f26-e49ea1488b95" />
<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/dc253eb4-37aa-49fd-9698-f83d0c2cfabd" />

## backup of all the hr tables, profile schema profile roll, privelages everything taken in the backup.

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/0be2afea-6312-4fe9-9767-e1ae79143a3a" />

## In this way we have successfully completed the logical backup for Schema.

# Now if want to take the backup of a single table & as well as for multiple table then:

## All the above mention 1-4 steps will be same .

## command for taking logical backup of single & multiple table for hr.employees, hr.departments:

## expdp system/oracle directory=exp1_backup dumpfile=exp1_table.dmp logfile=exp1table.log parallel=4 tables=hr.employees,hr.departments

<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/4ffbc968-e289-44a4-8c7f-0fc477e17cbf" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/c073cf5f-6931-4f7d-9b2b-0c4adccb0776" />

## In this way we have successfully completed the logical backup for both the table.

# Now say if I want to take the backup of tablespace for users,so

## All the above mention 1-4 steps will be same .

## command for taking logical backup of tablespace for users :

## expdp system/oracle directory=exp1_backup dumpfile=exp1_tablespace.dmp logfile=exp1tablespace.log parallel=4 tablespaces=users

<img width="1500" height="450" alt="image" src="https://github.com/user-attachments/assets/c9b530f1-1a6f-4be0-944c-ad2c007e57e7" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/50b99094-40b9-4e86-b68b-20ac0e17bb05" />

## This is how we have successfully completed the logical backup of tablespace for users.

# Now say I want to take back of any query with the condition :
## * say I want to take the back of those employees whose salary is less than 8000

## All the above mention 1-4 steps will be same .

## command for taking logical backup of query with condition for users :

## expdp system/oracle directory=exp1_backup dumpfile=exp1_query.dmp logfile=exp1query.log parallel=4 tables=hr.employees query='employees:"where salary < 8000"'

<img width="1500" height="600" alt="image" src="https://github.com/user-attachments/assets/f2f13f56-de43-4c16-8944-0378017bc541" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/96103850-a215-4291-950c-077e698c6ed2" />
 
## This is how we have successfully completed the logical backup of any query with the condition.

# Now suppose I want to take Backup of multiple query with the condition 
## * say I want to take the back of those employees whose salary is less than 8000 and department less then 100.

## All the above mention 1-4 steps will be same .

## command for taking logical backup of multipal query with condition for users :

## expdp system/oracle directory=exp1_backup dumpfile=exp1_multiquery.dmp logfile=exp1query.log tables=hr.employees,hr.departments query='employees:"where salary < 8000"' query='departments:"where department_id < 100"'

<img width="1500" height="700" alt="image" src="https://github.com/user-attachments/assets/abd71074-9b8f-45ad-81e6-8bdde2fc52fd" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/31d361da-a687-4ee6-ac93-e3eba06e0b89" />

## now we have successfully completed the logical backup of multiple query with the condition.

# Now we can make one file of all the above backups which we have taken and keep that file , and we can run that files. 
## This file is called as PAR FILE.
## Suppose I am creating Vi exp.par

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/25d940a0-7231-4b55-8528-90d9a089deca" />

## If I want to execute this Par File then - expdp system/oracle parfile=exp.par

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/d8efb51b-4fad-4da5-a960-b51e88bdc43c" />

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/31d361da-a687-4ee6-ac93-e3eba06e0b89" />

## This is how we have created our all backups.

If we want to keep keep all our log files or if we don't want to keep we can remove by rm /u01/exp1backup/*.log

