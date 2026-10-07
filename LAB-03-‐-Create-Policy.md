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
Providing the inspect policy to the hub-group for the hub_compartment
Provide Name and Description and select hub_compartment from Compartment list

<img width="720" height="243" alt="image" src="https://github.com/user-attachments/assets/713ef1b8-577c-4697-82ff-685cf6e52275" />

<img width="1346" height="387" alt="image" src="https://github.com/user-attachments/assets/8e8e9457-c765-4682-83d2-955ed3b31fb8" />

#### Providing the read policy to the St_practice12_group for the hub2_compartment
First, I removed the inspect policy for the St_practice12_group because read is higher in the hierarchy, so it includes both inspect and read policies.

Provide Name and Description and select hub2_compartment from Compartment list

<img width="844" height="203" alt="image" src="https://github.com/user-attachments/assets/bed2ed22-66bf-4434-bc35-c0ee0a555916" />

<img width="881" height="271" alt="image" src="https://github.com/user-attachments/assets/390eea93-a7a7-48e7-b3ba-402d34c00957" />

##### Providing the use policy to the St_practice12_group for the hub2_compute_and_storage_compartment
Provide Name and Description and select hub2_compute_and_storage_compartment from Compartment list
<img width="615" height="203" alt="image" src="https://github.com/user-attachments/assets/248bdd7f-1d6c-4a30-9b6a-33fc9a3675da" />

###### Providing the manage policy to the St_practice12_group for the hub2_compute_and_storage_compartment
First, I removed the use policy for the St_practice12_group because manage is highest in the hierarchy, so it includes all inspect, read, and use policies.

Provide Name and Description and select hub2_compute_and__storage_compartment from Compartment list

<img width="737" height="205" alt="image" src="https://github.com/user-attachments/assets/f622d6c7-d777-48db-987b-24f1c095380a" />
<img width="686" height="255" alt="image" src="https://github.com/user-attachments/assets/51ff1950-f270-467e-a2c9-9a3effd95d23" />







