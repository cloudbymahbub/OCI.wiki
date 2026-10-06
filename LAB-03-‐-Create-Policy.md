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

