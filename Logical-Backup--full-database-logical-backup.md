1. In Logical back we cannot create clone of a database.
2. Tablespace must be availabe in the destination database then only we can restore the contain of a tablespace into that database.from impt from dump file.
3. in rman it create everything
4. when we take schema backup there is a role where we  restoring is not available,


first we have created one tablespace
second we have created a user
thirdly we have created a role to mgr
fourth we have grant create session, create table to mgr
fifth grand mgr to user
then we have conneted to user
after that we have created a table say t3
then we have insert values in a table t3
and atlast we have commit

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/2c61256c-74a0-4018-b7c0-d5bf86a2ff47" />

<img width="600" height="700" alt="image" src="https://github.com/user-attachments/assets/d9430300-e6c0-40b7-aac3-8958d37e3902" />

# Now we will do full database logical backup
expdp system/oracle directory=exp1_backup dumpfile=full.dmp logfile=test.log full=y parallel=4

<img width="1500" height="650" alt="image" src="https://github.com/user-attachments/assets/5bc77616-637d-4f68-bdad-5dd876656dcf" />
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/6b965d7a-4c64-4ee8-8f00-977d7af5015e" />
<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/37ff003f-7f8f-4c7d-b123-dd5c17803abc" />
<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/cfb28a3d-8ede-4509-bbff-0a34653dc7fb" />

In this way full backup is done .
<img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/8e37b260-86b4-4842-a573-dbc2c6e5a6d3" />

now we will restore this full backup in another machine.









