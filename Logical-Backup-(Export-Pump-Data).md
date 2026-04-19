# Logical Backup :

## In logical backup we are taking backup in SQL format. it can't be read becz., it store in binary format. in logical backup there is no redepository like Rman has in control file ( all information is there with control file like what and when backup is done). It is always be hot back no cold backup is there.

## user: when we make a user it is called a user 

## schema: when a user create a table or object it is called a schema.

## In logical Backup we can take a full backup, we can take the entire database backup ,we can take backup of single tablespace , even we can take backup of a single row by giving some queries.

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

## 4. * now we have to take logical backup for that we have to go to $prompt.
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
## say I want to take the back of those employees whose salary is less than 8000

## All the above mention 1-4 steps will be same .

## command for taking logical backup of query with condition for users :

## expdp system/oracle directory=exp1_backup dumpfile=exp1_query.dmp logfile=exp1query.log parallel=4 tables=hr.employees query='employees:"where salary < 8000"'

<img width="1500" height="600" alt="image" src="https://github.com/user-attachments/assets/f2f13f56-de43-4c16-8944-0378017bc541" />

## On 2nd terminal if I will see ls -l /u01/exp1backup/ I will get 2files this is my backup file one is dump file and another one is log file.

# Now suppose I want to take Backup of multiple query with the condition 
## say I want to take the back of those employees whose salary is less than 8000 and department
















## The HR.EMPLOYEES table was successfully exported using Oracle Data Pump with a query filter. The corrected syntax ensured proper execution and accurate extraction of only the required records, confirming a successful conditional backup.

<img width="890" height="499" alt="image" src="https://github.com/user-attachments/assets/18ad8598-bbce-4a50-92fc-b443a2929279" />

## The HR.EMPLOYEES and HR.DEPARTMENTS tables were successfully exported using Oracle Data Pump with query filters. The export job executed correctly with conditional data extraction (salary < 8000 for employees and department_id < 100 for departments). The dump file was created successfully at /u01/oraclebackup/oracle_multiquery.dmp, and the job completed without errors, confirming a successful filtered backup operation.

<img width="906" height="497" alt="image" src="https://github.com/user-attachments/assets/8a288958-7aa2-4f3c-bf5c-078e25c50d9d" />

## The HR.EMPLOYEES table was exported successfully using a parameter file (oracle.par) with a query filter. The export executed without errors, but 0 rows were exported due to the condition (first_name LIKE 'p%') not matching any records. The dump file was created at /u01/oraclebackup/par_query1.dmp, confirming successful execution of a conditional export.

<img width="910" height="22" alt="image" src="https://github.com/user-attachments/assets/0615ca1d-f870-4c86-915c-3095b9966215" />

<img width="911" height="502" alt="image" src="https://github.com/user-attachments/assets/2def069e-d73f-4f5e-8fd5-4376ba7806a7" />

<img width="918" height="490" alt="image" src="https://github.com/user-attachments/assets/4351cdd5-2ee2-4ad8-bd29-49085dcd4d06" />

## After switching to the first terminal,the /u01/oraclebackup directory was verified successfully using the ls -l command. It contains multiple Oracle Data Pump dump files (.dmp) and corresponding log files (.log) for full, schema, table, tablespace, and query-based backups. The presence of files like oracle_full.dmp, oracle_schema.dmp, oracle_multiquery.dmp, and par_query1.dmp confirms that various backup operations were executed successfully and stored in the designated directory.

<img width="893" height="316" alt="image" src="https://github.com/user-attachments/assets/7e4899cc-2e3b-4da1-aa3c-60eca68200d5" />








