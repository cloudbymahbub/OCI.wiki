# Uploading Data to OCI Object Storage
In Oracle Cloud Infrastructure (OCI), we can upload data to an Object Storage bucket using either the Web Console or the Command Line Interface (CLI).

When uploading files from a Linux Compute Instance, compressing them before uploading can reduce storage usage and save long-term storage costs. However, compression requires additional CPU resources and processing time. Common compression algorithms include gzip and bzip2.

## Archiving vs. Compression

- tar (Tape Archive): It combines multiple files and directories into a single archive file while preserving file permissions, directory structure, and metadata. It does not compress files by itself.
- gzip / bzip2: These are compression tools that reduce file size. They generally compress a single input file and do not independently combine multiple files or directories into an archive.
How They Work Together
When we use tar -cvf, it combines multiple files and directories into one archive without reducing its size.

To compress the archive, we can use additional flags:
- -z: Compresses the archive using gzip.
- -j: Compresses the archive using bzip2.

Flag Summary:

-j: Process through bzip2
-v: Verbose output (show progress)
-f: Target file name follows immediately
-c: Create archive
-x: Extract archive
-z: Process through gzip


## Prepare the Linux files and archive
Step 1 — Connect to the server and create a directory

`sudo su - root
ls -lrth
mkdir scripts
ls -lrth`

<img width="548" height="118" alt="image" src="https://github.com/user-attachments/assets/4a2c2d0b-bac2-4714-a05f-3766d7fa0d86" />


Step 2 — Create an Empty Sample File
Navigate to the scripts directory and use the touch command to create an empty file named sample.txt. Then, run the ls -l command to check the directory contents. The output shows that the file has been created successfully with a size of 0 bytes. We will use this file to test the archiving process

`cd scripts
touch sample.txt
ls -lrth`

<img width="902" height="230" alt="image" src="https://github.com/user-attachments/assets/c4a1bb1c-ab2a-405e-a900-d5e200ac6fa5" />

Step 3 — Build a TAR Archive

Switch back to the /root directory and use the tar command to combine the complete scripts directory into a single archive named scripts22112026.tar. The number 22112026 is used as a date reference in the filename, making it easier to recognize and manage archive files later.

In this command, -c tells TAR to create an archive, -v prints the names of the files being processed, and -f defines the output archive name. After execution, the terminal lists scripts/ and scripts/sample.txt, indicating that the directory and its file have been added to the archive.




`cd
tar -cvf scripts22112026.tar scripts
ls -lrth`

The command used here generates a TAR archive, rather than a ZIP archive. The tar -cvf command collects files and directories into a single archive without applying compression.

<img width="627" height="406" alt="image" src="https://github.com/user-attachments/assets/8844a0bc-7765-4d3a-ba13-a2586a6e7525" />


Step 4 — Generate a Second TAR Archive

Repeat the same process for the scripts directory and save the new archive as scripts23112026.tar. The filenames represent 22 and 23 November 2026 as date labels. The terminal output confirms that both TAR archives are available. These are two archive files, not separate directories. In this lab, only scripts22112026.tar will be uploaded to Object Storage.

`tar -cvf scripts23112026.tar scripts
ls -lrth`

<img width="599" height="531" alt="image" src="https://github.com/user-attachments/assets/9233ff37-283f-496b-ab06-e6ce3487e6bd" />

### OCI CLI Installation and Setup
Step 5 — Check Whether OCI CLI Is Installed

When you execute the oci os object put command for the first time, the terminal displays -bash: oci: command not found. This indicates that the OCI CLI is either not installed or its executable path is not configured correctly.

This is an installation or PATH configuration problem, not a bucket permission issue. Before uploading files, you must install the OCI CLI, configure your credentials, and verify the required permissions.

`oci os object put -bn sample-bucket --file scripts22112026.tar`


<img width="840" height="530" alt="image" src="https://github.com/user-attachments/assets/5796061d-beaf-4705-83be-fca50e2847af" />


