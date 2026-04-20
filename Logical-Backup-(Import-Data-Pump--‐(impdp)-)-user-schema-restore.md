
# Whatever backup we have taken by expdp, now if I want to restore a backup to a database then we have to use a impdp (Import Data Pump)
## In this also we have to follow all the same steps like we have done in expdP.
## In this we have to make a directory then 
## assign a user, who is responsible for restoring and we need only the dumb file from the backup, because dumb file contains the backup of database. No log file is needed.

## now we have all the below mention backup file (.dmp file) .

<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/d8231447-eb37-45dd-afd2-b4f573a57dfb" />

## now we are going to restore for hr user for this again we have to create one more physical and logical directory. 

## command is - mkdir /u01/impbackup

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/cc331594-6525-4c23-bcde-9ad7f8b54a9f" />

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/3e2a8b20-e218-424b-a9d1-6951001ff562" />

## As in image 2 we can see noting is there in that directory
## now in this directory (mkdir /u01/impbackup) we have to keep this file exp_schema.dmp for that -
## we have to copy the file from cp /u01/exp1backup/exp1_schema.dmp and we need to restore in /u01/impbackup/ 

<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/fe2480e3-1212-4690-b964-b8d3ff67555e" />

on 2nd terminal if we will check 

<img width="750" height="150" alt="image" src="https://github.com/user-attachments/assets/6679de3a-3385-4e0f-94f2-ee531b9f3a64" />

## now again I have to go to sql and create a logical directory for impdp backup , if say sometime it may happen that directory already exist in that case we have to use (replace or skip or append or truncate) any one we can use here iI am using replace.

## command is -
## create or replace directory imp_backup(directory name) as '/u01/impbackup'(this is a directory path we have to give).

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/f9b5fa2d-d307-4be1-a7ab-c406391827e4" />

now we will give previlge to system user of read and write on directory imp_backup to system.
grant read,write on directory imp_backup to system;

<img width="900" height="200" alt="image" src="https://github.com/user-attachments/assets/34d45ae4-33b1-49cc-9919-cf5021ec775e" />

## here we will do one more thing - we have a user called HR delete that user by -
drop user hr cascade; 

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/62762d77-c5d3-4239-933b-98a4eaa6e9b1" />

## So now there will be no HR user , we will check  say -
## select username from dba_users;

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/c2dc17f7-ae10-41eb-8a41-09edfef3b8be" />
<img width="900" height="550" alt="image" src="https://github.com/user-attachments/assets/3bec8345-6322-4806-944e-ae70d88ee085" />

## so now I want to restore HR user from my logical backup.

## so again impdp system/oracle(user name and password) directory=imp_backup(directory name) then dumpfile=exp1_schema.dmp(dumpfile name which we have copy)then logfile=sha.log(any name we can give) then schemas='hr'

## impdp system/oracle directory=imp_backup dumpfile=exp1_schema.dmp logfile=sha.log schemas=hr

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/5e3f50cb-4a65-4c1e-b87e-78e8f5a4a0f5" />
<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/48b838a0-3f7a-409a-80ef-ffc8ea563d5f" />

## so now there is HR user
## select username from dba_users;

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/7e65b7fd-702c-4f55-8c44-eebfd0565933" />

## Now HR user is already there now I want to restore this HR user backup into another user. Say scott is one user and I want to restore my hr schema into scott. for that -

## we have to create a user Scott identified by oracle and quota unlimited on  users;

<img width="750" height="175" alt="image" src="https://github.com/user-attachments/assets/1ce2773c-a9e3-4d68-bf4f-90f9843cfc57" />
now  Scott user is created and I want this HR backup to store inside this Scott user.

## impdp system/oracle(username and password because we have giver permission to user) directory=imp_backup(directoryname) then dumpfile=exp1_schema.dmp then logfile=sha1.log since i am not restoring the user with the same name I am restoring user in a different name so we have to use remap_schema=hr:scott(we have to give original name and then : to restore into scott).

## impdp system/oracle directory=imp_backup dumpfile=exp1_schema.dmp logfile=sha1.log remap_schema=hr:scott

<img width="1500" height="600" alt="image" src="https://github.com/user-attachments/assets/cef07dc1-a384-4216-b6bd-c620b76457c7" />

<img width="1200" height="350" alt="image" src="https://github.com/user-attachments/assets/86fcf4d8-73c9-48f3-b553-ff4df281cccf" />

## I was not having the user HR_NEW but after restore I can see the user

<img width="2884" height="1350" alt="image" src="https://github.com/user-attachments/assets/5c801eba-b411-4d0f-9e6e-b01f5da97bf1" />

But I want to know in which tablespace it is created then 

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/1a48676f-88a3-4a2e-9860-35673f980249" />
 it is created under sysaux tablespace under its original user.




















 

