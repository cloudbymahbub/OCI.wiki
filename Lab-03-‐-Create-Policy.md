# Policy Creation
When creating policies, remember that policies are inherited from parent compartments to their child compartments, but not in the reverse direction.
For example:

If you grant the Inspect policy to Compartment A, its child compartments A1 and A2 will automatically inherit the policy.

If you grant the Inspect policy to A1 or A2, the parent Compartment A will not inherit the policy.

## Navigation

Navigate to Policies
Navigation menu > Identity & Security > Policies

### On the policies page click Create Policy
<img width="427" height="268" alt="image" src="https://github.com/user-attachments/assets/546ed8ca-1b2c-4a8b-9d1d-ba86bd071b8b" />

Compartment level
Providing the inspect policy to the network_group for the hub_compartment
Provide Name and Description and select hub_compartment from Compartment list

<img width="1346" height="616" alt="image" src="https://github.com/user-attachments/assets/bfe1954e-fefd-4a41-9ffe-a48af13221a1" />

<img width="1342" height="589" alt="image" src="https://github.com/user-attachments/assets/600f65dc-3d43-465e-b4d5-88c44ea5f99a" />
<img width="1360" height="508" alt="image" src="https://github.com/user-attachments/assets/2acd4cc6-4197-49d0-a6ce-5de91411909e" />



#### Providing the read policy to the network_group for the hub_compartment
First, I removed the inspect policy for the network_group because read is higher in the hierarchy, so it includes both inspect and read policies.

Provide Name and Description and select hub_compartment from Compartment list

<img width="1344" height="612" alt="image" src="https://github.com/user-attachments/assets/3612a595-f8e4-41f6-9554-03b9a2fdf5a1" />

<img width="1333" height="613" alt="image" src="https://github.com/user-attachments/assets/95472a5c-8a43-4fd0-a567-2576af41d531" />

<img width="1366" height="600" alt="image" src="https://github.com/user-attachments/assets/226e497a-7c72-47cd-b82e-bdb7b2b913c8" />


##### Providing the use policy to the network_group for the hub_compute_and_storage_compartment
Provide Name and Description and select hub_compute_and_storage_compartment from Compartment list

<img width="1348" height="615" alt="image" src="https://github.com/user-attachments/assets/c39c4a9b-eddd-4c78-bda2-441db767cef4" />

<img width="1341" height="503" alt="image" src="https://github.com/user-attachments/assets/202c818f-f2cd-41a2-aaf8-7239652afa02" />

<img width="1363" height="606" alt="image" src="https://github.com/user-attachments/assets/d1666524-8da9-466f-93e7-9c4078927c8f" />




###### Providing the manage policy to the network_group for the hub_compute_and_storage_compartment
First, I removed the use policy for the network_group because manage is highest in the hierarchy, so it includes all inspect, read, and use policies.

Provide Name and Description and select hub_compute_and__storage_compartment from Compartment list

<img width="1345" height="602" alt="image" src="https://github.com/user-attachments/assets/eda789e7-3165-4706-8368-674be9acbcd5" />

<img width="1326" height="523" alt="image" src="https://github.com/user-attachments/assets/cdba76d2-b617-4c38-adb7-61fd751f053c" />

<img width="1366" height="613" alt="image" src="https://github.com/user-attachments/assets/e0e35952-74c6-4bfa-afcf-1ff902ac1b7c" />
