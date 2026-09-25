IAM stands for Identity and Access Management.

# Policy Levels — Graphical Representation
<img width="349" height="239" alt="image" src="https://github.com/user-attachments/assets/49f5bf54-ea6e-46de-93b8-e95676fd9626" />

## Tenancy-Level Policy

A policy created at the root/tenancy level can provide access across compartments, depending on what the policy statement allows.

Example:

Allow group NetworkAdmins to manage virtual-network-family in tenancy

### Compartment-Level Policy
A policy can target resources in a specific compartment.

Allow group Developers to manage instance-family
in compartment Development

#### Child Compartment Level
For this level We write policy which should be more specific .

##### Four Policy based on access Level
<img width="734" height="268" alt="image" src="https://github.com/user-attachments/assets/1dd02fb5-e165-46f6-b7c4-1d6704910ad4" />


