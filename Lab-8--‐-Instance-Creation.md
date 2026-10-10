# Instance
In OCI (Oracle Cloud Infrastructure), an Instance is a virtual machine that runs on Oracle's cloud servers. It acts like a virtual server where we can deploy and run applications, websites, and databases.

* Click on -
Navigation menu > Compute > Instances

* Creation
On the Instances page click Create instance

<img width="1357" height="579" alt="image" src="https://github.com/user-attachments/assets/21d7edfc-c1e5-4af1-a69c-95458cfcf3a7" />

* Select Compartment and mention name for instance 

<img width="1326" height="565" alt="image" src="https://github.com/user-attachments/assets/9cecb1d8-fe20-4c1e-9900-b1cc553be69d" />

* In this section choose any availability Domain

<img width="1332" height="473" alt="image" src="https://github.com/user-attachments/assets/c7c38d94-4e4f-443d-b3d0-8f12063f8d76" />

* Click **Advanced Options** and select the preferred **Capacity Type**.

 **Industry Preference: On-Demand Capacity** – We pay only for the resources and services we actually use.

<img width="1309" height="522" alt="image" src="https://github.com/user-attachments/assets/4af42f1a-711c-4fd8-b92e-95334f33f8c7" />

* Select Fault domain

<img width="655" height="219" alt="image" src="https://github.com/user-attachments/assets/35b18631-f6ea-4ec4-9b88-17393262e894" />


* Image and Shape 

<img width="854" height="327" alt="image" src="https://github.com/user-attachments/assets/6778259a-59b3-4b39-b39f-53b7c10a6eb5" />


* On the **Select an image** page, choose the required **OS and version**. The **second-latest version** is recommended for better stability, then click **Select image**.

<img width="1077" height="573" alt="image" src="https://github.com/user-attachments/assets/561d7ec7-200d-447a-a0e8-12d63cee9160" />

<img width="1072" height="349" alt="image" src="https://github.com/user-attachments/assets/e0e8cff4-34dd-4979-acff-393c8d236e6f" />


* Click Change shape

<img width="960" height="322" alt="image" src="https://github.com/user-attachments/assets/0179bd59-a71c-446a-bbb4-24989fe4e21b" />

* On Browse all shapes page select Instance type and Shape series

<img width="917" height="331" alt="image" src="https://github.com/user-attachments/assets/5055d76d-6a96-4c02-9626-eb192d68f3f0" />


* Configure hardware resources
<img width="876" height="554" alt="image" src="https://github.com/user-attachments/assets/dcf3ad2d-003b-4c85-b221-bf6adee34857" />

* Click on Next Button 

<img width="1348" height="608" alt="image" src="https://github.com/user-attachments/assets/ae2b6c14-c36a-49aa-8e8f-34065733b63a" />

* Click on Next 

<img width="1329" height="555" alt="image" src="https://github.com/user-attachments/assets/defa0e75-bdb7-4264-a292-54cc2636a9f4" />

* On Networking page under Primary network choose Select existing virtual cloud network and inside Virtual cloud network compartment select network service compartment it will automatically select VCN from that network service compartment

<img width="598" height="152" alt="image" src="https://github.com/user-attachments/assets/d1cfef73-1963-48d7-818c-325ae77d7688" />

* For Subnet, select the Network Service Compartment under Subnet Compartment. Then, from the Subnet dropdown, select Public Subnet.

Bastion: It is used to securely connect to private resources without exposing them directly to the internet.

<img width="591" height="127" alt="image" src="https://github.com/user-attachments/assets/567ea2a5-f8d8-4e94-b354-365897862a3b" />

* Inside Private IPv4 address assignment select Automatically assign

<img width="1085" height="466" alt="image" src="https://github.com/user-attachments/assets/3b5db96d-21c2-475e-918f-3533231327f5" />

* Add SSH Keys

To connect to an instance, we use an SSH key pair consisting of a public key and a private key. These are asymmetric keys because they are different from each other.
When creating the instance, generate the key pair and download the private key in .pem format.
For PuTTY, the private key needs to be converted to .ppk format before logging in.

<img width="974" height="295" alt="image" src="https://github.com/user-attachments/assets/0768f16e-1398-4017-a2f8-a7ebcb67223b" />

* next time while creating instance we can use same key pair by choosing second option

<img width="800" height="296" alt="image" src="https://github.com/user-attachments/assets/71bd4983-e238-4d6c-ac68-b22fef6f58ca" />

* click Next

* On Storage page we usually do nothing click Next
Boot volume: A [boot volume](https://docs.cloud.oracle.com/iaas/Content/Block/Concepts/bootvolumes.htm) is a detachable device that contains the image used to boot the compute instance.

<img width="1331" height="566" alt="image" src="https://github.com/user-attachments/assets/3ca4c832-be20-43d9-9bc5-2a2af2e7d623" />

* Review all the details and click Create
<img width="1366" height="561" alt="image" src="https://github.com/user-attachments/assets/b1342154-a30a-4d49-83b7-6d7811782f00" />

<img width="1343" height="521" alt="image" src="https://github.com/user-attachments/assets/b26e8a22-52ec-44df-b4cd-7fb1d0b13a21" />


<img width="1360" height="557" alt="image" src="https://github.com/user-attachments/assets/171547ea-fe0d-4279-aa87-96c6bb87c794" />








