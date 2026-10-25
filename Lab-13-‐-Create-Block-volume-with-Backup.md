# Block Volume in OCI
In OCI, a Block Volume is a high-performance, network-attached storage service that works like a virtual hard drive. It stores data persistently, even if the compute instance becomes inaccessible, and can be attached to another instance to access the data.
*  Storage capacity: 50 GB to 32 TB per volume.
*  Attachment: Up to 32 block volumes per instance.
*  Mount Point: In Linux, a directory where the block volume is mounted to access and manage its data.

## Creating Block Volume

Navigation menu > Storage > Block Volumes

<img width="1361" height="439" alt="image" src="https://github.com/user-attachments/assets/0c6eb070-cddf-47f1-afd4-0fec066e94a2" />

* Click on create block volume and select the name of block volume 

<img width="1358" height="157" alt="image" src="https://github.com/user-attachments/assets/4c9ab10c-34b3-492c-a20a-2563a97abcd8" />

* Select the compartment 

<img width="756" height="327" alt="image" src="https://github.com/user-attachments/assets/14587ea6-a7d3-4eb3-ae49-d4c0b5af1eda" />

* Select the same AD which is available in instancs

<img width="740" height="197" alt="image" src="https://github.com/user-attachments/assets/31fbb397-319a-4594-ae32-99b5506ab4b9" />

* Select the custom volume size which has range 50 GB to 32TB and based on the volume size performance will varries

<img width="950" height="200" alt="image" src="https://github.com/user-attachments/assets/054467d1-c116-4244-86f1-4ab01436612d" />

* Target Volume Performance: Measured in VPU (Volume Performance Units). Select a performance level from the VPU Type dropdown or enable Performance-Based Auto-Tune to automatically adjust performance between the default and maximum VPU levels.

<img width="856" height="462" alt="image" src="https://github.com/user-attachments/assets/8355e461-37a9-44aa-bc34-032f8af2cde0" />

* In the Backup Policies section, select the compartment and then choose a backup policy. Generally, Gold provides more frequent backups, while Bronze is suitable for testing and less critical data. Choose a policy based on your data protection needs.

<img width="727" height="95" alt="image" src="https://github.com/user-attachments/assets/d4ef1fc3-165f-4ff6-99c4-6943c7fdf7e2" />

1. Gold  : Take daily backup, Daily incremental backups at midnight. Retain 7 days. Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.

<img width="1055" height="195" alt="image" src="https://github.com/user-attachments/assets/26cdc2ba-9599-4e33-a334-8f31e3e6c2cc" />

2. Silver : Weekly incremental backups. at midnight sunday. Retain 4 weeks. Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 years.

<img width="1016" height="205" alt="image" src="https://github.com/user-attachments/assets/3597e6c1-b6d7-4f83-83a4-7231685e3cf2" />

3. Bronze : Monthly incremental backups. at midnight on the 1st of the month. Retain 12 months. Yearly incremental backups. During first part of january. Retain 5 year

<img width="835" height="186" alt="image" src="https://github.com/user-attachments/assets/01125f4c-a4c9-4baf-b7b2-e2f09ec1b416" />


* In the Cross-AD/Region Replication section, enable replication and select the target region, AD, replica name, and encryption settings. You need a compute instance in the target region/AD to access the replica. Replication helps with disaster recovery, migration, and business expansion. Cross-region replication requires access to the target region.

<img width="994" height="262" alt="image" src="https://github.com/user-attachments/assets/8eebed0b-ee99-4cfa-9a37-b3758418b329" />

<img width="862" height="158" alt="image" src="https://github.com/user-attachments/assets/6a32b068-5edc-4894-a98a-2bf8f174b065" />

* In the Volume Encryption section, we generally choose Encrypt using Oracle-managed keys. However, we can select Encrypt using customer-managed keys if required by the client.

<img width="852" height="275" alt="image" src="https://github.com/user-attachments/assets/4302120a-c420-4da9-9750-cf37228d4025" />

* Then Click on Create Block Volume 

<img width="476" height="84" alt="image" src="https://github.com/user-attachments/assets/d82c4035-733f-4492-b11f-4961a4e848aa" />

### Attach Block Volume to an Instance in OCI

Navigation menu > Storage > Block volumes

<img width="1352" height="359" alt="image" src="https://github.com/user-attachments/assets/4d2dd27a-652c-4185-bdf6-e6ea006db871" />

1. Click on block volume 

<img width="1346" height="603" alt="image" src="https://github.com/user-attachments/assets/670da841-e6dc-4153-a158-3c77eefdf4b7" />

2. On new page click on Attached instances

<img width="1175" height="330" alt="image" src="https://github.com/user-attachments/assets/0508c957-851a-44c1-a234-dee79291ace2" />

3. Select Attachment type
* iSCSI: Requires manual setup but offers high performance. Supports Bare Metal and Virtual Machines.
* Paravirtualized: Easy to set up and offers good performance. Supports Virtual Machines only.

<img width="865" height="169" alt="image" src="https://github.com/user-attachments/assets/92cd405a-5b3c-44c6-a6f0-a45543f34f2c" />

4. Select Select Access type

<img width="949" height="158" alt="image" src="https://github.com/user-attachments/assets/4189e15a-92c2-45dd-877e-bd0175151542" />

5. Select instance 

<img width="1046" height="423" alt="image" src="https://github.com/user-attachments/assets/f7e12a22-ebab-42ca-94ae-3c6916f39867" />

6. Click Attach and run the provided iSCSI commands on your instance to connect the block volume.

<img width="272" height="45" alt="image" src="https://github.com/user-attachments/assets/b326737f-fa83-4e2b-9a8a-f14215c22469" />

<img width="401" height="160" alt="image" src="https://github.com/user-attachments/assets/cec29a81-8051-4fd4-bdbb-ec0d15cfb612" />

####  Attach Block Volume to an Instance via PuTTY

* Open PuTTY and run the lsblk command to view all available storage devices attached to the server
sda indicate that it is a disk inside which there are three partitions sda1, sda2, and sda3

<img width="663" height="406" alt="image" src="https://github.com/user-attachments/assets/3ee1f626-9f53-4e43-a161-1382933290b4" />

* To attach or detach a volume, run the iSCSI commands in PuTTY. To view these commands, go to Attached Instances, click the three-dot menu next to your instance, and select iSCSI IPv4 Commands & Information.

<img width="1175" height="307" alt="image" src="https://github.com/user-attachments/assets/a27a2ea3-cdc8-4a31-8af8-1b94d8a66029" />

<img width="1170" height="305" alt="image" src="https://github.com/user-attachments/assets/aff37353-fc11-4347-9c4d-0389bbe21d94" />


<img width="980" height="430" alt="image" src="https://github.com/user-attachments/assets/46479577-3a64-41c5-8fc9-8c77d342963e" />


* To attach a new block volume to an instance copy iSCSI attach command and paste into terminal and hit enter

<img width="1184" height="115" alt="image" src="https://github.com/user-attachments/assets/551a94ed-5bf9-4a86-a2e9-b534898d7be6" />

* Verify attachment using lsblk command and also run df -h to check if it's mounted and you will see it's not mounted

<img width="507" height="166" alt="image" src="https://github.com/user-attachments/assets/5a3d0d14-bad5-420c-91b3-2278f1874cf2" />

<img width="642" height="213" alt="image" src="https://github.com/user-attachments/assets/bced8d8c-1f33-4377-a74c-9e6ffc1805e8" />


<img width="788" height="397" alt="image" src="https://github.com/user-attachments/assets/d1a3b3ac-7137-4468-9715-ba53587f14c5" />

1. For create new partition
sudo -su root

fdisk /dev/sdb

<img width="554" height="193" alt="image" src="https://github.com/user-attachments/assets/5dfdcfb9-4acc-43fa-81bb-a473c9a3b9fd" />

<img width="447" height="584" alt="image" src="https://github.com/user-attachments/assets/e0938538-a11c-45ea-9573-4021bcc83d99" />


* Type n and press Enter to create a new partition. Press Enter to accept all default values. Once you see the message Created a new partition, type w and press Enter to save the changes.

<img width="688" height="244" alt="image" src="https://github.com/user-attachments/assets/bcee7c62-4e1b-4930-af8c-19c47f00ed27" />

<img width="406" height="103" alt="image" src="https://github.com/user-attachments/assets/282366b4-3034-454c-bcf5-3692e2e482f5" />


2. Create a Physical Volume (PV)

* Create PV using pvcreate /dev/sdb1

pvcreate /dev/sdb1

<img width="456" height="58" alt="image" src="https://github.com/user-attachments/assets/27e2acb5-f21c-4d97-b4a0-e282cbc93d3d" />

* Verify using pvdisplay /dev/sdb1

pvdisplay /dev/sdb1

<img width="529" height="226" alt="image" src="https://github.com/user-attachments/assets/7cc9f6ba-e9a2-43d2-b718-3b66f6b8202c" />

3. Create a Volume Group (VG)

* Create VG using vgcreate vg_01 /dev/sdb1

vgcreate vg_01 /dev/sdb1

<img width="473" height="61" alt="image" src="https://github.com/user-attachments/assets/b210a1ae-c7db-425c-8861-9e2829ebd57a" />

* Verify VG creation using vgdisplay vg_01 which also display number of Physical Extent (PE)

vgdisplay vg_01

<img width="628" height="353" alt="image" src="https://github.com/user-attachments/assets/7a4b6551-cbaf-4d32-8835-63952ca57c3c" />

4. Create a Logical Volume (LV) and map it to our Volume Group (VG)

lvcreate -l 12799 -n lv_01 vg_01

* -l 12799: Specifies the size of the logical volume in Logical Extents (LE)
* -n lv_01: The name flag
<img width="442" height="39" alt="image" src="https://github.com/user-attachments/assets/4d7e7e6d-c603-4fd7-a707-f5f8f0cc7cb8" />

* Here the number 12799 represent the number of Physical Extent (PE) in vg_01. Each extent is typically 4MB, so this coluld create a LV of approximately 49.99GB (12799 extents * 4MB per extent).
* To check the size of created LV run lsblk

<img width="527" height="181" alt="image" src="https://github.com/user-attachments/assets/17511950-8153-4a8f-85b4-59e10410f060" />

* ls -l /dev/mapper/vg_01-lv_01
<img width="626" height="42" alt="image" src="https://github.com/user-attachments/assets/ae85001c-a8d4-4682-84ce-58aaaceb703a" />

* Logical volume is created inside our volume group.
5. Format this LV using a file system

mkfs.ext4 /dev/mapper/vg_01-lv_01

<img width="648" height="220" alt="image" src="https://github.com/user-attachments/assets/e664ab27-1e87-46cd-832d-bc3f69a46ffe" />

6. Create a directory and mount the ext4 file system LV

mkdir /u01
lsblk


<img width="594" height="196" alt="image" src="https://github.com/user-attachments/assets/db9ffdef-9b8b-4eaa-a7e1-522e1bf63c22" />

* mount -t ext4 /dev/mapper/vg_u01-lv_u01 /u01
df -h

<img width="629" height="227" alt="image" src="https://github.com/user-attachments/assets/579b6586-ad11-4857-809b-81865e0ba2a2" />

Here we can see the LV is mounted at newly created mount point /01

### Mounting Block Volumes Permanently

It is important to permanently mount a volume in /etc/fstab or else after server reebot the temporarily mounted volume will be unmounted

vi /etc/fstab

<img width="973" height="726" alt="image" src="https://github.com/user-attachments/assets/4ac8b370-4843-41a8-b5e4-c59e4c9501d1" />


* Here add /dev/mapper/vg_01-lv_01 /01 ext4 defaults,_netdev,nofail 0 2 after the last line of fstab file and to write & quit type :wq
/dev/mapper/vg_u01-lv_01 /01 ext4 defaults,_netdev,nofail 0 2
:wq

* Use mount -a command (or mount --all) to mount all filesystems defined in the system's filesystem table (/etc/fstab) that are not already mounted. To verify reboot the server and use df -h command and see if the BV is automatically mounted or not.

<img width="626" height="244" alt="image" src="https://github.com/user-attachments/assets/041474cc-3e88-4e79-ba38-b205afb9dc31" />





















