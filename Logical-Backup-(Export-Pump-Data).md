# Logical Backup :

## In logical backup we are taking backup in SQL formate. it can't be read becz it store in binary formate. in logical backup there is no redepository like Rman has in control file ( all information is there wiith control file like what and when backup is done). It is always be hot back no cold backup is there.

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

* first we have to create directories where we are going to store this expdp backup.

## The directory /u01/oracle was created successfully using the mkdir command. After that, the ls -l command was used to verify the directory, and the output confirms that the directory exists and is currently empty in second terminal (Physcial directory)

<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/b6543201-6863-47d6-8146-2307412487ee" />

## In a second terminal session, I opened SQL*Plus, logged in as SYSDBA, and created a logical directory object named ORACLE_BACKUP pointing to the physical path /u01/oraclebackup for data export and import operations

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/e2d989a7-ee01-4759-ba39-cc6de25de694" />

## The DBA_DIRECTORIES view is used to check all directories available in the database, along with their names and physical paths.

<img width="1000" height="250" alt="image" src="https://github.com/user-attachments/assets/a0c74545-9892-4809-8af4-9d115f66ca28" />

<img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/2f4d65a1-0285-4318-b446-b97051df2e4f" />

## The SYSTEM user password was changed using the ALTER USER command, and read and write privileges on the directory ORACLE_BACKUP were successfully granted to the SYSTEM user.

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/5fe19775-9627-4333-ac04-157fc55cbb96" />

## A full database logical backup was performed using Oracle Data Pump (expdp). A directory was created and required permissions were granted. The expdp command with full=y was used to export all database objects into a dump file, along with a log file for tracking, and parallel processing was used to improve performance

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/d0dc3efe-aefa-4624-8d07-53b8f0382e05" />

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/165c832a-8e8d-45ce-91f2-4b99a16265a5" />

## After switching to the first terminal, the ls -l /u01/oraclebackup/ command was executed to verify the contents of the physical directory, confirming the presence of the export dump file and log file.

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/8e42c771-8f79-47c6-8b88-20ec4ea2280d" />

## This command was used to open and view the log file, allowing verification of the Data Pump export process and checking for any errors.

<img width="1430" height="60" alt="image" src="https://github.com/user-attachments/assets/9e6cde92-d6d5-493e-b96d-c036106ee13b" />

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/6a0daf5f-0da4-4782-8351-491c164b2c08" />

## The expdp command was executed to perform a schema-level logical backup of the HR schema, generating a dump file and log file with parallel processing enabled.

<img width="1500" height="500" alt="image" src="https://github.com/user-attachments/assets/7610b6dd-0f2c-4097-bfbb-7c36f46bd382" />

## After switching to the first terminal, this command was executed to verify the contents of the backup directory, and the output confirms that both full database and schema-level export dump files along with their respective log files were successfully created.

<img width="900" height="150" alt="image" src="https://github.com/user-attachments/assets/9708adac-1a69-4c58-b64e-f82ea8b2e7d0" />

## A single table backup was taken using the expdp utility by using the TABLES parameter, which exports only the required table into a dump file along with a log file for verification.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/a4bf23bc-3164-44a2-af15-286d30708cf1" />

## After switching to the first terminal, the backup directory /u01/oraclebackup/ is properly configured and contains successful Oracle Data Pump exports, including full database, schema-level, and table-level backups. Each export has its corresponding .dmp file (data backup) and .log file (execution details), confirming that all backup jobs were completed successfully with proper logging.

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/5a90dd5f-ab75-4737-9a5e-ab57dfc64743" />

## The USERS tablespace was successfully exported using Oracle Data Pump. Both dump and log files were created in the specified directory, confirming a successful and complete backup operation.

<img width="885" height="488" alt="image" src="https://github.com/user-attachments/assets/77b533ca-739b-48d0-b004-def9379653ab" />

## After switching to the first terminal,the Oracle Data Pump backup directory is properly configured and contains successful full, schema, table, and tablespace-level exports with corresponding log files, confirming proper backup management.

<img width="876" height="201" alt="image" src="https://github.com/user-attachments/assets/f79d4c03-2d2e-46f3-93b1-7d36d261521a" />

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








