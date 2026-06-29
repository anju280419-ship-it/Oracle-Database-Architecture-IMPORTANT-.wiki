Primary Database and Physical Standby Database Configuration as below -

Primary Database Dtails-

DB_NAME=Primary

DB_UNIQUE_NAME=primary

IP ADDRESS=192.168.122.10

Primary Database manually install from database software ./dbca complited.

Physical Standby Database Details -
DB_NAME=Primary

DB_UNIQUE_NAME=Standby

IP ADDRESS=192.168.122.20

Physical standby database install from Rman tool utility from Network.

# Configuration for Primary Database -

Primary DB manually install from ./dbca.

# Create Listenser At primary DB-

<img width="1906" height="844" alt="image" src="https://github.com/user-attachments/assets/a6b562fc-63bd-4d4c-aa2f-cf0b03004988" />

<img width="2186" height="824" alt="image" src="https://github.com/user-attachments/assets/f61d79a5-7fe5-42d5-bbb7-6225ae02fb02" />

<img width="1004" height="606" alt="image" src="https://github.com/user-attachments/assets/f7a82bb2-fcad-472a-a5de-dc65e17252f7" />

# DISABLE the FIREWALL for the PRIMARY DB -

Screenshot 2026-06-28 100446

Start the LISTENER created for the PRIMARY DB -

Screenshot 2026-06-28 100604

Check tnsping status -

Screenshot 2026-06-28 100806

Check TNSPING for PRIMARY DB and STANDBY DB -

At Primary Database-

Screenshot 2026-06-28 102052

Remember that to check the TNSPING for both, Primary DB and Standby DB, LISTENER and TNSNAMES.ORA files should be created in both the DBs and LISTENER should be STARTED in both the DBs.

Primary database set parameters as below -

At Standby Database -

Screenshot 2026-06-28 102131

Check Priamry database archivelog mod and read write mode -

Screenshot 2026-06-28 103304

If archivelog mode not enable database then enable archivelog mode it.

Here Primary database already archivelog mode enable.

ENABLE FORCE LOGGING for Primary DB -

Screenshot 2026-06-28 103655

Check DB_NAME and DB_UNIQUE_NAME for the Primary DB -

Screenshot 2026-06-28 103904

Set LOG_ARCHIVE_CONFIG parameter for Primary DB -

Screenshot 2026-06-28 104107

Set the LOG_ARCHIVE_DEST parameter for the Primary DB -

Screenshot 2026-06-28 104514 Screenshot 2026-06-28 104523

Set the LOG_ARCHIVE_DEST_STATE parameter to ENABLE for the Primary DB -

Screenshot 2026-06-28 104706

Set the REMOTE_LOGIN_PASSWORDFILE parameter to EXCLUSIVE for the Primary

Screenshot 2026-06-28 104842

Alreay Exclusive enable if Exclusive not INCLUSIVE then below command run -

Screenshot 2026-06-28 105020

Set the FAL_SERVER parameter for the Primary DB -

Screenshot 2026-06-28 105337 Screenshot 2026-06-28 105314

Set the STANDBY_FILE_MANAGEMENT parameter to MANUAL for Primary DB -

Screenshot 2026-06-28 105509

If STANDBY_FILE_MANAGEMENT parameter to auto then set it manualy as below command run -

Screenshot 2026-06-28 105626

Parameter Values

AUTO (Recommended) -

Automatically creates and deletes datafiles on the physical standby when corresponding changes occur on the primary.

Required for most Oracle Data Guard environments.

MANUAL -

Oracle does not automatically create or remove datafiles on the standby.

The DBA must manually manage datafiles.

Check the existing REDO LOG FILES in Primary DB -

Screenshot 2026-06-28 110203

CONFIGURATION FOR STANDBY DATABASE -

Make entry in ORATAB FILE before restoring Standby DB -

Screenshot 2026-06-28 101154 Screenshot 2026-06-28 101139

create initstandy file for standby database -

Screenshot 2026-06-28 101323 Screenshot 2026-06-28 101256

Create password file and password same as primary Database -

Screenshot 2026-06-28 101422

Create LISTENER for STANDBY DB and start the LISTENER by DISABLING FIREWALL -

Screenshot 2026-06-28 101714 Screenshot 2026-06-28 102002 Screenshot 2026-06-28 111141 Screenshot 2026-06-28 111255

Start the LISTENER created for the STANDBY DB -

Screenshot 2026-06-28 102015

check TNSPING for PRIMARY DB and STANDBY DB -

Screenshot 2026-06-28 102052

Remember that to check the TNSPING for both, Primary DB and Standby DB, LISTENER and TNSNAMES.ORA files should be created in both the DBs and LISTENER should be STARTED in both the DBs.

Set the ENVIRONMENT of Standby DB and startup nomount mode -

Screenshot 2026-06-28 111858

create required DIRECTORIES -

Screenshot 2026-06-28 114251

Connect to AUXILIARY DB using RMAN PROMPT -

Screenshot 2026-06-28 112431

RUN the SCRIPT in RMAN PROMPT to CLONE the Primary DB to Standby DB -

Screenshot 2026-06-28 114712

++++++ OUTPUT OF SCRIPT ++++++

Screenshot 2026-06-28 123606 Screenshot 2026-06-28 123643 Screenshot 2026-06-28 123657 Screenshot 2026-06-28 123711 Screenshot 2026-06-28 123735 Screenshot 2026-06-28 123746 Screenshot 2026-06-28 123757 Screenshot 2026-06-28 123812 Screenshot 2026-06-28 123822

Hence the PRIMARY DB has been successfully duplicated as STANDBY DB

STARTUP the DB -

Screenshot 2026-06-28 125054

Check Some Parameters in standby database -

Screenshot 2026-06-28 125237 Screenshot 2026-06-28 125403 Screenshot 2026-06-28 125450 Screenshot 2026-06-28 125606

Add new SRLs to the Primary DB -

To add Redo Log files to the Primary DB, it is always necessary to first set the STANDBY_FILE_MANAGEMENT parameter to MANUAL and then add SRL’s to the DB.

Screenshot 2026-06-28 130221 Screenshot 2026-06-28 130306 Screenshot 2026-06-28 130335 Screenshot 2026-06-28 130922

Add new SRLs to the Standby DB -

To add Redo Log files to the Standby DB, it is always necessary to first set the STANDBY_FILE_MANAGEMENT parameter to MANUAL and then add SRL’s to the 
DB.
Screenshot 2026-06-28 130654 Screenshot 2026-06-28 130836

Check the Current Protection Level -

To see both the configured mode and the actual protection level currently in effect:

At Primary DB -

Screenshot 2026-06-28 131703

At syandby DB -

Screenshot 2026-06-28 131742






Check Complete Data Guard Status -