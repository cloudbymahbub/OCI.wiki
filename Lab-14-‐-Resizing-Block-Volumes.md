# Resizing Block Volumes
In OCI, we cannot directly reduce or shrink the size of a block volume. We can only increase its size.

In OCI, compute shapes and block storage are managed separately. So, we do not need to select a Flex shape to resize a block volume.

To resize a block volume, we first increase its size in the OCI Console and then update it using the PuTTY terminal.

Steps:

1. In the OCI Console, navigate to the Block Volume that you want to resize.

Navigation menu > Storage > Block Volumes (under Block Storage)

<img width="1366" height="484" alt="image" src="https://github.com/user-attachments/assets/8dcee17f-5c3e-432b-bc56-2b8dc5b70af9" />

2. Click on the particular Block Volume name (oci_block_volume) and click Edit

<img width="1178" height="95" alt="image" src="https://github.com/user-attachments/assets/c24c12da-c76a-4b94-9a6c-b1d351385d05" />

3. On the Edit block volume page increase the size and click Update

<img width="837" height="193" alt="image" src="https://github.com/user-attachments/assets/fbc4b2d8-44c9-419a-9c35-41bf7e132302" />

<img width="1074" height="573" alt="image" src="https://github.com/user-attachments/assets/6e5555ab-8bac-41b9-bcb4-8425ea5623c5" />

4. After clicking Update a notice will appear from there copy rescan commands

`sudo dd iflag=direct if=/dev/oracleoci/oraclevd<paste device suffix here> of=/dev/null count=1
echo "1" | sudo tee /sys/class/block/`readlink /dev/oracleoci/oraclevd<paste device suffix here> | cut -d'/' -f 2`/device/rescan`

<img width="396" height="232" alt="image" src="https://github.com/user-attachments/assets/b16a5dc5-4903-4d0c-9fec-820238c4bf7b" />

5. Login to instance in PuTTY and run lsblk command to check if volume size is updated but you will see only the physical volume's size is updated

<img width="474" height="234" alt="image" src="https://github.com/user-attachments/assets/58c4f765-41be-4787-937b-ba572bcd1eb0" />

6. Paste the above rescan commands
<img width="612" height="95" alt="image" src="https://github.com/user-attachments/assets/c9e874d9-e1d0-4350-92b6-cd9c392e8b11" />

7. Again run lsblk command to check for modifications but you will see change in only block volume not in partition and logical volume

<img width="607" height="182" alt="image" src="https://github.com/user-attachments/assets/4e1400cc-f130-4aa5-9b2e-944434e3f999" />

8. We cannot see any changes in the partition size yet. To view detailed information about the partition table of a storage device (e.g., /dev/sdb), run the command below.

It will show 53.7 GB instead of 50 GB because OCI uses GiB (binary units), while the Linux parted utility displays sizes in GB (decimal units).

<img width="619" height="158" alt="image" src="https://github.com/user-attachments/assets/f6751a5a-07fc-4ce0-8f04-8bef9adf0d09" />

9.We need to extend Partition 1 to use all the remaining unallocated space on the volume.

<img width="724" height="50" alt="image" src="https://github.com/user-attachments/assets/2875d322-eab0-497f-bc1c-71b1eebff642" />

10.We can verify the change using parted print or lsblk

sudo parted /dev/sdb print
or
lsblk

<img width="612" height="185" alt="image" src="https://github.com/user-attachments/assets/a449d92f-789f-4595-8a41-2c063f781b62" />

11.Now we need to resize physical volume

sudo pvresize /dev/sdb1

<img width="623" height="49" alt="image" src="https://github.com/user-attachments/assets/90d99691-3826-4750-bf79-7fc76652c9c6" />

12. To verify the change we run pvdisplay

sudo pvdisplay /dev/sdb1

<img width="601" height="188" alt="image" src="https://github.com/user-attachments/assets/12ddc26e-ec43-4a5a-8cbb-3afe719f7bd8" />

13. When we run pvdisplay, we can see that the size has increased, but the Allocated PE remains the same. So, we check the Volume Group details and see that Free PE is 2560, which equals 10 GiB.

sudo vgdisplay vg_01

<img width="614" height="367" alt="image" src="https://github.com/user-attachments/assets/25592a03-37b4-44c1-8ebe-509477fcc3f1" />

14. We need to expand logical volume to consume all the remaining unallocated free space available in its parent Volume Group

sudo lvextend -l +100%FREE /dev/mapper/vg_01-lv_01

<img width="753" height="69" alt="image" src="https://github.com/user-attachments/assets/19454621-975b-454a-a746-3ac95eef3277" />


15. We need to verify using lsblk which will show us that Logical Volume is resized but when we run df -h we still see the same so we need to resize filesystem so that it recognizes and utilizes newly added storage space on a logical volume

sudo resize2fs /dev/mapper/vg_01-lv_01

<img width="748" height="109" alt="image" src="https://github.com/user-attachments/assets/dbbee294-a84e-477d-8477-47062b894060" />


16.Now if we verify using df -h it we show us the resized filesystem
df -h

<img width="612" height="223" alt="image" src="https://github.com/user-attachments/assets/79087668-76ef-4f5f-90d9-25ee71b8f762" />
