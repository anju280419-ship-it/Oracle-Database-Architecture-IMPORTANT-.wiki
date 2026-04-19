# what is Undo Retention
* Undo retention tells Oracle how long undo data should be kept
* it is always in seconds

# Example :
* Undo Retention = 900 means 15 Minutes
* Undo Retention for 30 Minutes = 1800 seconds

<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/6bf1f04a-b8db-464a-8504-80b207d0086c" />

## How to set undo retention 

<img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/a06c1252-dda4-4194-81ef-af7c83ee1952" />


# There are two ways to check undo retention policy :
## 1. Show parameter undo

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/bd78ab19-4d68-44d5-a525-48018f839128" />

## 2. select name,value from v$parameter where name like 'undo%';

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/43549c42-78aa-4422-8e33-ab66ad9036f8" />

# why undo retention is important
Undo is used for :
* Rollback (undoing transaction)
* Read consistency (old data for queries)
* flashback operations
## So, retention policy affects:
* How long old data is available
* Whether long queries fail with errors 

# We cannot change the parameter, if we are changing the parameter then we have to increase the undo tablespace size also
if retention policy is high and file sile is small then it will overwrite. One thing we can do that it should not overwrite my previous undo is -
Alter tablespace undotbs1(tablespace name) retention guarantee;

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/3c73dcf6-3547-47f7-a276-46c6b42b7dd4" />

## This is how we can change the policy of undo retention.

# Similarly there the certain policies of Rman, following is the list of Rman policy :

<img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/9afa8247-809d-4d1f-a47c-0f40b9d3d27e" />














