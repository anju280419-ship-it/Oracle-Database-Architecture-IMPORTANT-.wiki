

STEPS
<img width="1092" height="752" alt="image" src="https://github.com/user-attachments/assets/f0c86f7a-104c-420b-af6a-50b576189baf" />


<img width="1000" height="688" alt="image" src="https://github.com/user-attachments/assets/3bcedca8-ee4e-4314-b8a0-449bdff94f85" />

ENABLE THE NETWORK

<img width="462" height="516" alt="image" src="https://github.com/user-attachments/assets/8f914e5f-dc9a-4cc3-865a-02e87bc2555d" />

CLICK ON CONNECT AUTOMATICALY

<img width="1472" height="1034" alt="image" src="https://github.com/user-attachments/assets/aa085746-055f-444b-a22f-7e5525fa9f48" />

WE WILL CHECK NETWORK IS COMMING OR NOT 

<img width="1438" height="524" alt="image" src="https://github.com/user-attachments/assets/8f2d8e57-6410-405d-9fb3-c4fe127e1cef" />
Getting reply it means network is working

now we have to install the pre-requisites
before that we have to restart the server once
again login with root

# 1st pre-requisites
# yum install -y oracle-database-preinstall-19c.x86_64

<img width="3050" height="1414" alt="image" src="https://github.com/user-attachments/assets/795551c3-7c2a-46d6-b77c-3f6c85203721" />

<img width="3056" height="318" alt="image" src="https://github.com/user-attachments/assets/458a77b5-cfbf-4299-898b-6425efec91f3" />

# 2nd pre-requisites
# Now install pre-requisites for ASM 

# yum -y install oracleasm*

<img width="3062" height="1008" alt="image" src="https://github.com/user-attachments/assets/f46f5e25-a556-4efe-85bf-c37e4b076089" />

# 3rd pre-requisited

# yum -y install kmod-oracleasm*

<img width="3052" height="950" alt="image" src="https://github.com/user-attachments/assets/2784a0ae-9d39-4455-b4ac-88eaf1ad92b7" />

## sucessfully we have install pre-requisites

#  Now we have to create three user group

## we will give id(54327) if we don't give the group id the system generates automatically it will assign by its own.

## groupadd -g 54327 asmdba
## groupadd -g 54329 asmoper (operation)
## groupadd -g 54328 asmadmin

<img width="3060" height="152" alt="image" src="https://github.com/user-attachments/assets/ee511817-8ad1-4bdc-a3d9-9b25e12184e5" />

# now we have to assign this oracle user to asmdba group to modify the group the command is 

## usermod -a -G asmdba oracle

<img width="820" height="66" alt="image" src="https://github.com/user-attachments/assets/ff81a718-be31-4d30-b99f-8006d617ad74" />

adding additional group to this oracle user and we will set the passward for that

<img width="974" height="196" alt="image" src="https://github.com/user-attachments/assets/b5961475-4e5d-4a6b-b4d3-f43696434704" />

# We have to create one more user i.e grid user, the command is 

# useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

<img width="1494" height="78" alt="image" src="https://github.com/user-attachments/assets/6af38e1e-638c-4102-962a-c6cc371f1e4a" />

# Now we have to create some directory path 
## 1. oracle home location we will create 
## mkdir -p /u01/app/oracle/product/19.3.0/dbhome_1

<img width="986" height="70" alt="image" src="https://github.com/user-attachments/assets/4cdc8ac2-3217-425f-ab9e-c25fecc4ad8e" />

## 2. grid home location we will create 
## mkdir -p /u01/app/grid/product/19.3.0/grid_home

<img width="1004" height="66" alt="image" src="https://github.com/user-attachments/assets/4f3d817b-4750-4db1-b7f6-496dec60f92c" />

## To check the owner the command is 
## ls -l /home/

<img width="824" height="176" alt="image" src="https://github.com/user-attachments/assets/84313bbb-3e66-48a1-9bee-d80f9287f333" />

<img width="816" height="148" alt="image" src="https://github.com/user-attachments/assets/51db8138-55cb-4b1a-a875-14e28bac861e" />

now since grid and oracle are in under root we have to change the owner , for grid we will change root to grid and for oracle we will change root to oracle,the command is

chown -R grid:oinstall /u01/app/grid
chown -R oracle:oinstall /u01/app/oracle

<img width="876" height="70" alt="image" src="https://github.com/user-attachments/assets/4ce0223a-5f3c-4770-928a-b05e7e9205db" />

<img width="922" height="68" alt="image" src="https://github.com/user-attachments/assets/940efbcd-bd67-431f-9927-e5f7380bf734" />

to see the changes is done or not

<img width="798" height="150" alt="image" src="https://github.com/user-attachments/assets/f3f21337-c67a-4a5d-88ed-21727935fc93" />

# 2nd step is configure oracle ASM the command is 
## oracleasm configure -i

<img width="1112" height="284" alt="image" src="https://github.com/user-attachments/assets/207b1c9a-8560-45f9-b543-93425805fd70" />

## 1st Default user to own the driver interface will be  []: grid

<img width="1112" height="284" alt="image" src="https://github.com/user-attachments/assets/f29fbe84-25b3-42db-bf13-3288b2f570e5" />

## Default group to own the driver interface []: dba

<img width="826" height="68" alt="image" src="https://github.com/user-attachments/assets/09262e93-9c74-4dc0-8a4a-9a134cb6a641" />

ASM Library and Disk will be y
## Start Oracle ASM library driver on boot (y/n) [n]: y

## Scan for Oracle ASM disks on boot (y/n) [y]: y

<img width="814" height="120" alt="image" src="https://github.com/user-attachments/assets/2b52b510-5011-426a-88d2-27ba36540bd7" />

in this way we have complete the 2nd step i.e configuretion completed.

## Now we will start the asm to check the change is done or not the command is oracleasm init to start the ASM

<img width="946" height="180" alt="image" src="https://github.com/user-attachments/assets/53d55551-50af-4842-8dc6-468ba78f9057" />

## what ever changes is done is created under ASM file system dev , in this only we will create disk also.

## before that now we will shout down the server by  - init 0

# Now we have to add storage 

After that we have to go to the virtual machine , then right click and go to setting and click on storage and click controller sata click on + button

<img width="2578" height="1820" alt="image" src="https://github.com/user-attachments/assets/62f2b4ec-a64b-45e8-9bfe-1954cd5841d9" />

Then we will click on create tice on pre allocate full size and make it to 30.00 GB and click on finish.

start the machin with root
we will set the password for  grid

# for partition the command is 

# fdisk /dev/sdb

now we will create the partion of this disk in to 2 15gb each

<img width="1972" height="1108" alt="image" src="https://github.com/user-attachments/assets/994b667f-b8d7-4a80-970f-8f3eb1e400e6" />

<img width="1962" height="908" alt="image" src="https://github.com/user-attachments/assets/0addd92f-f0b5-4b06-b987-4b54fc22c8d4" />

# To save the partition thw command is - w

<img width="998" height="116" alt="image" src="https://github.com/user-attachments/assets/b82bf9b3-d832-4a09-bf77-a014599e4a8c" />


#  Now we have to give the name to the partition 
for 1st partition we are giving the name as DATA1

<img width="1334" height="218" alt="image" src="https://github.com/user-attachments/assets/6e6744be-0451-4601-9daa-3991d1431ba9" />

# for 2nd partition we are giving the name as FRA1

<img width="1286" height="218" alt="image" src="https://github.com/user-attachments/assets/f307f5cf-e1b0-4e14-bcc8-c30e862f1dde" />

# To check weather this has been created or not the command is

# oracleasm listdisks

<img width="1052" height="222" alt="image" src="https://github.com/user-attachments/assets/e047e0f8-3341-4812-8e5a-512bc638e64b" />

There is one more way to check Another way to check is 
ls -rtl /dev/oracleasm/disks

<img width="1204" height="262" alt="image" src="https://github.com/user-attachments/assets/4495aa92-c19a-4f21-8e42-6060cfee4993" />

now we have to change to bash profile for this we have to switch to grid user
su grid

<img width="946" height="212" alt="image" src="https://github.com/user-attachments/assets/3fb05a7e-bf6d-4edf-987a-4941e2fe2b92" />

# Before that first we need to copy this gird if suppose this get  currept we will not get this back we have to copy in my home location. To copy the command is - 

## cp .bash_profile .bash_profile_orig

<img width="954" height="308" alt="image" src="https://github.com/user-attachments/assets/0958f833-b105-4238-9887-04249fb1f089" />

<img width="1290" height="120" alt="image" src="https://github.com/user-attachments/assets/000c159b-7c05-4ac9-8a02-c984364d48c5" />

Then we have to go to the bash profile the command is - vi .bash_profile

Here we will set the environment 

<img width="2006" height="1518" alt="image" src="https://github.com/user-attachments/assets/c762e07d-1efc-4319-84be-8fc5f75ca0d3" />

now we will check the script is running or not the command is 
env | grep ORA

again we will go root su - root

to unzip the file

cd /u01/app/grid/product/19.3.0/grid_home/


































