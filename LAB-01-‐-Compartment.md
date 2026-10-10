# Compartment
Compartment is a logical separation of services within a OCI Tenancy
## Navigation
To navigate to the compartment inside OCI tenancy

Navigation menu > Identity & Security > Compartments
<img width="1343" height="585" alt="image" src="https://github.com/user-attachments/assets/8e252098-33da-4c1c-8044-6351db114586" />

<img width="1349" height="570" alt="image" src="https://github.com/user-attachments/assets/84e827d1-f87f-4b03-b8c8-5919f0dc1446" />
<img width="1339" height="597" alt="image" src="https://github.com/user-attachments/assets/a9bec9ff-e1e7-4967-9937-ff5e518c952a" />

### Compartment hierarchy
1. root compartment
2. application compartment
3. service compartment
#### Root compartment
Root compartment is the first compartment. When tenancy is created, a root compartment with the same tenancy name is automatically created. In my case **ociconnect(root)** is the root compartment.

<img width="1348" height="588" alt="image" src="https://github.com/user-attachments/assets/5bc6ca70-c269-4daf-941f-ea5f90addd09" />


#### Application compartment

Application compartment is the second layer of compartment. It is created to separate each application by its name and for ease of access to services related to a particular application. In my case hub2_compartment is the application compartment inside root compartment.

<img width="1333" height="514" alt="image" src="https://github.com/user-attachments/assets/9b7b0df3-b7f2-4f08-8e9d-0fe5e0a67684" />

Child of St_practice12

<img width="1338" height="607" alt="image" src="https://github.com/user-attachments/assets/cbb6fd6c-124f-4f9c-bdc3-6ebcf0d95aa8" />


##### Service compartment
Service compartment is the third layer of compartment. It is created to separate different services for an application based on the service type. In my case hub_compute_and_storage_compartment and hub_network_compartment are service compartments inside application compartment.
<img width="1347" height="610" alt="image" src="https://github.com/user-attachments/assets/c18b6160-532e-4719-a870-353ad7a91fe1" />

<img width="1338" height="605" alt="image" src="https://github.com/user-attachments/assets/35ded892-77c1-4814-a9dd-bf865a56c690" />




