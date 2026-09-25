 # **Compartment in Cloud**

A compartment is a logical container used to organize and isolate cloud resources such as virtual machines, databases, networks, and storage.

 ## For example,
Separating environments like Dev, Test, and Production, Storage, Networking 

### Graphical Representation 
<img width="368" height="216" alt="image" src="https://github.com/user-attachments/assets/32644bdc-6b4e-4388-939e-758a03107de8" />

#### Simple idea:

Cloud → Tenancy → Compartments → Services


##### Steps to Create a Compartment
1.Login to OCI Console
2.Open the OCI Console and sign in.
3.Open Navigation Menu
4.Click the ☰ Navigation Menu.
5.Go to Identity & Security
6.Select Identity & Security → Compartments.
7.Choose Parent Compartment
8.Select the root compartment or another existing compartment where you want to create the new compartment.
9.Click "Create Compartment"
10.Enter Details
###### Example: Development
Description: Example: Compartment for development resources
Parent Compartment: Select the required parent.
Click Create
####### Final Structure
<img width="253" height="348" alt="image" src="https://github.com/user-attachments/assets/2d1b22b0-f7cf-44ea-ba5e-dfd46a24a54d" />

In short:
**OCI Console → Identity & Security → Compartments → Create Compartment → Enter details → Create**

Note: Creating a compartment requires the appropriate IAM permissions.