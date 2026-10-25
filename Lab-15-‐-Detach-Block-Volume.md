# To detach a block volume from an instance, follow these steps:
1. Make sure no applications are using the volume.
2. Unmount the filesystem using the umount command.
3. Open the /etc/fstab file using vi in PuTTY and comment out or remove the entry for that volume.
4. Run the iSCSI detach commands (now called Disconnect) 
5. Finally, detach the block volume from the instance using the OCI Console.
## Steps 
1. First, make sure no applications are using the volume. Before unmounting it, run lsblk and df -h to record the current state for comparison later.

<img width="615" height="262" alt="image" src="https://github.com/user-attachments/assets/5ffb818a-d02c-44b6-8fc7-d541dae21b02" />

<img width="611" height="213" alt="image" src="https://github.com/user-attachments/assets/3f1bf4f7-021d-485f-a8c5-760cc01c7708" />

2. Now we will either comment out the line or delete the line which refernces this volume in /etc/fstab file

sudo vi /etc/fstab

3. Now we run iSCSI Disconnect command which will show a successful message
`sudo iscsiadm -m node -T iqn.2015-12.com.oracleiaas:9171b6dd-e18f-4854-ad42-0c9fbde4053a -p 169.254.2.2:3260 -u
sudo iscsiadm -m node -o delete -T iqn.2015-12.com.oracleiaas:9171b6dd-e18f-4854-ad42-0c9fbde4053a -p 169.254.2.2:3260`


<img width="1074" height="491" alt="image" src="https://github.com/user-attachments/assets/5a822c7e-1f67-42e5-8aa5-67f86da1e9ff" />

<img width="740" height="131" alt="image" src="https://github.com/user-attachments/assets/d95f72ea-f26a-4da3-b102-9da556a65a27" />


4. Now we will verify if the volume is detached
lsblk

<img width="513" height="152" alt="image" src="https://github.com/user-attachments/assets/288caeb2-049e-41a2-a761-54b4ff203d5a" />

5. In OCI console navigate to storage details page of the instance and click the actions menu in the Attached block volumes section and click Detach volume

Navigation menu > Compute > Instances > the instance (bastion-server1) > Storage > Actions > Detach

<img width="1353" height="427" alt="image" src="https://github.com/user-attachments/assets/99b83a7e-7e1d-4cab-ad2f-297f03e3b4dc" />

<img width="1146" height="295" alt="image" src="https://github.com/user-attachments/assets/e8ecf007-5e19-421d-ac1f-2fa01f28e583" />

<img width="1136" height="245" alt="image" src="https://github.com/user-attachments/assets/4f8a0e85-4368-4623-8dda-bd89c9c73f85" />

<img width="403" height="229" alt="image" src="https://github.com/user-attachments/assets/e06548ab-a7e6-4ee4-bf9f-a1201f0c2511" />

<img width="1132" height="282" alt="image" src="https://github.com/user-attachments/assets/b2904089-2607-477f-a8e2-c7d89f7bbf06" />

<img width="1148" height="241" alt="image" src="https://github.com/user-attachments/assets/c791269f-e788-4102-920d-36013fcabda6" />

