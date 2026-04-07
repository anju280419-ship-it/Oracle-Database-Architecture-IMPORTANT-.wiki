
# Restoring an RMAN Backup to a Different Server
## This document outlines the process of restoring an Oracle database backup onto a new (target) server. We will focus on the Shared Folder method to transfer backup files, though a direct server -to-server copy (vis IP address / SCP) is also an option.
# Step 1 : Prepare the shared storage
## To move the backup files from the source to the target servere, we use a centralized shared folder
* Access Requirements : Login as the root user to manage directories, as the oracle user may lack the necessary permissions to create or mount shared paths.
* Directory creation : Create a dedicated directory within the shared folder path to house the backup files.

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/ae9f6d5d-889e-4379-9023-dbfd2b0040a2" />

# Step copy Backup Files to the shared path
## Once the shared directory is ready, copy all relevant backup components from the source server:
* Autobackup : Copy all files from th autobackup directory to backup_ dbprod in the shared path.
* Backupsets : 

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/83d6f9ca-3445-4a43-a21b-d7cc61fe7d93" />





