# **1. How to check SGA size**

**show parameter sga**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/be672f1b-05f1-418c-bc87-80452e2199ed" />

# **2. How to check database up/running**

**select status from v$instance**

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/917e0cd6-649b-4083-b5f5-47ad8e26edc0" />

**if status = OPEN then database is running**

# **3. How to check Processes up/running**

**show parameter processes**

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/dc8c053d-a6e6-4ad6-b166-c8ec6b198572" />

# **4. How to check Tablespace size**

**select sum(bytes)/1024/1024 "size in MB" from dba_data_files;**

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/20459d6d-fc8d-4118-a2d7-405d8c3c1976" />

# **5. How to resize datafile**

**alter database datafile '/u01/app/oracle/oradata/PROD/d.dbf' resize 10M**

<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/fc4dc467-7cb3-48b8-943c-afcb1c5261c8" />


# **6. How to offline datafile**

**alter tablespace sha offline;**

<img width="300" height="80" alt="image" src="https://github.com/user-attachments/assets/e09b2898-83b1-4ef7-8cd0-ef0bff33b3b6" />

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/b3784895-4493-45a3-b76c-8774f2b7b21b" />


# **7. How to change processes parameter value**

*** * select name,value,issys_modifiable from v$ parameter were lower (name) like control _files;
* path will show if issys_mode is false then we have to restart
* show parameter spfile
alter system set control_false = copy the path
* shut down and then startup
* * show parameter file **

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/ba124351-c627-4edb-a001-727d854d7f36" />

# **8. How to check archive location**

**select name, sequence# from v$archived_log**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/6c57a12c-b764-4e07-a2b6-a995ff429470" />

# **9. How to check datafile location**

**select file_id, file_name,tablespace_name from dba_data_files**

<img width="764" height="552" alt="image" src="https://github.com/user-attachments/assets/e2c7ff35-1c33-40ca-965f-9a8d6cb41e23" />


# **10. How to check controlfile location**

**Show parameter control_files;**

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/dd2a0b55-6186-4c98-bc61-030998ab3b82" />


# **11. How to check password file location**

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/eec40baa-7ddf-48fd-9540-b2729bd8d8c8" />

# **12. How to check alert log file location**

# **13. How to check redolog file location**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/f3a461fa-04cb-4038-b33e-801451de6320" />

# **14. How to drop tablespace**

**drop tablespace myprod including contents and datafiles;**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/841fa046-d126-4e9c-bd30-f8220ffa4e0a" />

# **15. How to drop datafile**

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/b66941b5-71e2-4998-9eab-326f9acb4215" />

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/36b91d8b-bc56-4fa2-a060-7e88cfde637e" />

# **16. How to create pfile from spfile**

**create pfile from spfile**

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/e1b65381-52e3-420c-9ec7-4dbb6dd681fd" />
<img width="200" height="100" alt="image" src="https://github.com/user-attachments/assets/0056007e-d275-466c-b721-36e1c4d7ea0c" />

**The file got created.

initora.ora**

# **17. How to create spfile from pfile**

**create spfile from pfile**

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/a3f11e0c-1641-4273-af1f-d1b12470ef7b" />

# **18. How to check maxsize of the datafile**

**select file_id,file_name,tablespace_name,bytes/1024/1024 "SIZE IN MB",maxbytes/1024/1024 "MAX MB" from dba_data_files;**

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/fb191302-356b-4c23-86dd-57dde078e13d" />


# **19. How to create bigfile Tablespace**

**create bigfile tablespace anjali datafile '/u01/app/oracle/oradata/PROD/anjali01.dbf' size 100M autoextend on;**

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/c545a947-6b5d-4de6-ab0d-a333e6aaf253" />


# **20. How to create temporary tablepsace**

**create temporary tablespace temp05 tempfile '/u01/app/oracle/oradata/PROD/temp05.dbf' size 200M;**

<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/9332cb75-12a0-4478-b0f9-2eb23a5c63ba" />

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/d3ef3fe8-4c60-4b4e-b3c7-b257b54a9dd6" />



# **21. How to create undo tablespace**

**create undo tablespace undotbs3 datafile'/u01/app/oracle/oradata/PROD/undotbs03.dbf'size 200M;**

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/fbccb09f-6681-4f3e-b6ba-08346d194279" />

# **22. How to start database nomount**

**startup nomount**

<img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/5a3ea598-8522-472d-a320-b9e6be21d6d0" />


# **23. How to start database mount**

**2 ways: 1 )  startup mount **

<img width="400" height="150" alt="image" src="https://github.com/user-attachments/assets/78f9143a-406c-4b7f-a258-c593f43a61f6" />

**and 2) if the database is started with nomount than alter database mount**

<img width="200" height="100" alt="image" src="https://github.com/user-attachments/assets/938f6696-f27a-489b-a9f7-36b8302c3056" />

# **24. How to switch logfile**

**To perform manual log swithc we use - **

**alter system swithc logfile;**

<img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/019fd7f4-db94-44ab-a423-cb1bf9344963" />

# **25. Create tablespace myprod and datafile myprod01.dbf**

**create tablespace myprod datafile '/u01/app/oracle/oradata/PROD/myprod01.dbf' size 200M autoextend on maxsize 500M**

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/591c3f5e-ca85-4d3a-a493-90133686bdf6" />

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ca1c7a3f-2284-43eb-ba02-4a9809e10d1c" />
<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/6afea23a-6f93-4403-8c4f-c0852d18f445" />

# **26. Create user SHA**

**create user sha identified by welcome;**

<img width="1000" height="100" alt="image" src="https://github.com/user-attachments/assets/a40d3120-2a58-4b53-bd08-906ca63353a9" />

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/76020366-e1f7-413a-b559-ec7cd99e203c" />

# **27. Give quota 2GB to user SHA**

**alter user sha quota 2G on shadata;**

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/1756e5a3-42db-43d7-914c-0354995191ac" />

# **28. Increase the quota size 2GB to 5GB**

<img width="460" height="106" alt="image" src="https://github.com/user-attachments/assets/48be37b2-f9aa-42fd-8dd2-e3b154857877" />

# **29. Give system permission to user SHA**

**grant create session,create table, create view to sha;**

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/c3ff6b94-bfb2-4814-a504-59b5f8be909e" />

# **30. Drop the user SHA**

**drop user anjali cascade;**

<img width="300" height="80" alt="image" src="https://github.com/user-attachments/assets/2b6c5186-25af-49ec-8de0-eafcbe9e206e" />

# **31. Create another user with your first name and Set myprod as default tablespace**

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/d2f08ac6-2817-4c51-af02-09851d61267a" />
<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/65cb0200-b3fc-4cc3-b458-cf49f2c9f1e2" />


# **32. Give system privileges permission to user**

**grant create session, create table, create view to sha;**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/f505ee91-d770-4da5-af9f-c3a234871e2e" />


# **33. Give select, Insert privileges of Employees table to your name user**

**grant select,insert,update,delete on hr.employees to anjali;**

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/b7eccb1b-4108-4d40-b762-a130b222bbfb" />

# **34. Change the password of your name user**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/84f7ef05-9a5c-457c-b41d-afa90dfc9d06" />

# **35. How to unlock user**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/aec71bcf-2c7e-49c0-93d7-e1634a4c008c" />

# **36. How to check user login time**

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/313b9728-4911-4054-ae6b-5526e0537d17" />

# **37. how to check user last login time**

<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/313b9728-4911-4054-ae6b-5526e0537d17" />

# **38. How to check users object privileges**

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/5d2a6958-8c9a-4ef2-b27f-53aee25521d9" />

# **39. How to check users system privileges**

**select grantee,privilege from dba_sys_privs where grantee like 'ANJALI';**

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/181deac1-9111-48f9-a3e7-4bfe5def812f" />

# **40. How to check active and inactive session**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/fa60a0d7-328a-4f2a-a75c-9643b5bb8091" />

# **41. How to check how many user in database**

<img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/7d2bd65b-9ed5-40c8-83d8-3d1db792cc31" />

# **42. Create a synonym for hr.employees table**
**To create synonym we have to conn with sysdba command is - **

**create synonym employee for hr.employees;**

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/9dc0d5f9-f527-409d-8f9d-2b1307656589" />

# **43. Write a script to grant all privileges of hr user to your name user**

# **44. create a role rolename like Role_1**

<img width="250" height="100" alt="image" src="https://github.com/user-attachments/assets/e9837e5f-c860-475e-bce2-5e5e122df756" />

# **45. How to give system privileges to role_1**

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/ddd72930-dbb9-455f-a02f-886c6f4bf93d" />

# **46. How to give object privileges to role_1**

<img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/b942a351-3b54-41ef-8b83-b1e3b341e50a" />

# **47. How to give role_1 privileges to new role**

<img width="400" height="100" alt="image" src="https://github.com/user-attachments/assets/e7d6156d-c10d-44ed-b6e5-5de455c06cf5" />


# **48. How to drop role**

<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/cf8c7bc4-65c2-4f12-a24b-72fd9c5a608c" />









