# Boot Volume
A Boot Volume is a storage device that contains the operating system required to start a compute instance.
In Linux, everything is treated as a file, directory, or device file. To start a Linux operating system, these files and directories must be organized properly.
The Filesystem Hierarchy Standard (FHS) defines how files, directories, and device files are organized in Linux and other UNIX-like operating systems.

* File System Hierarchy

<img width="623" height="548" alt="image" src="https://github.com/user-attachments/assets/999a3c92-c9a9-4f05-a3c0-0d3ac4df11b3" />


* Important directories to remember

<img width="482" height="389" alt="image" src="https://github.com/user-attachments/assets/9453a883-fe89-4156-8438-61b5dcd1fc36" />

## Linux File System

* / – This is the root directory, the top-level directory in Linux. All other files and directories are organized under it. The root user has special privileges to modify system files and directories, but regular users have limited permissions.

<img width="654" height="177" alt="image" src="https://github.com/user-attachments/assets/b7611cbb-d84b-4570-bdda-5fa713342732" />

* /root: This is the home directory for root user which is inaccessible to non-root users.

<img width="651" height="150" alt="image" src="https://github.com/user-attachments/assets/df2d0818-de5b-4586-88a6-4fa5c2937a3c" />

<img width="650" height="160" alt="image" src="https://github.com/user-attachments/assets/08b4150d-9a08-479d-8362-6a56b83a0322" />

* /home: This directory stores the personal files and directories of all regular users (non-root users). Each user usually has a separate subdirectory inside /home, which can be accessed by the user who owns it and the root user, depending on permissions.
Note: /home is a directory, not a block volume.

<img width="658" height="158" alt="image" src="https://github.com/user-attachments/assets/1dc734f8-91bf-453a-8266-fcc0cba0c99a" />


<img width="657" height="241" alt="image" src="https://github.com/user-attachments/assets/fbf76f10-b1ab-4f82-9487-f8481fa2b2f6" />

* /bin (linked to /usr/bin on many modern Linux systems): This directory contains executable commands that users need to perform common tasks. These commands are generally available to all users.


<img width="492" height="273" alt="image" src="https://github.com/user-attachments/assets/42633299-4e84-4c4e-9e66-ac7a87ec7c9e" />

* /sbin (linked to /usr/sbin on many modern Linux systems): This stands for system binaries. It contains commands used to manage, configure, and troubleshoot the operating system. These commands often require root or administrator privileges, although some can also be run by regular users.

<img width="448" height="410" alt="image" src="https://github.com/user-attachments/assets/7a95bdf3-02e8-48b1-a408-5401d5236422" />

* /proc: This stands for process information. It is a virtual filesystem created by the Linux kernel in memory (RAM), not a physical directory on disk. It contains information about running processes, the kernel, and system hardware. Each running process has a directory named after its Process ID (PID). The information in /proc is temporary and changes as the system runs.

<img width="643" height="419" alt="image" src="https://github.com/user-attachments/assets/4edfac52-b608-4aad-8ac0-22c6588236ef" />

* /mnt: This is mount directory where system administrator manually mount temporary filesystem like physical or virtual data storage device.

* /media: This is a directory where OS dynamically mount the removal data storage device temporarily and unmount when removed.

* /etc: This directory contains system-wide editable text configuration files responsible for managing the system.

<img width="649" height="431" alt="image" src="https://github.com/user-attachments/assets/2bcd1834-1074-42a5-a69f-339035d05d39" />

* /etc/passwd: It keeps essential information(users and their default shells) about all user accounts on the system

### Maintenance of File System
From the above File System we can only do maintenance operations in below file systems:

* /tmp 

<img width="658" height="386" alt="image" src="https://github.com/user-attachments/assets/008de631-1522-48c4-9969-814656dc7221" />


<img width="645" height="223" alt="image" src="https://github.com/user-attachments/assets/eaaf390e-c599-4bdc-98b6-f58d26779f56" />

* /var: we only do maintenance of log & tmp file
<img width="728" height="597" alt="image" src="https://github.com/user-attachments/assets/750f7c86-7685-4c69-bac2-a65f6152ff80" />






