# Users in Cloud (OCI)

In Oracle Cloud Infrastructure (OCI), a user is an identity that can log in to OCI and access cloud resources based on the permissions assigned to them.

## Graphical Representation
<img width="342" height="274" alt="image" src="https://github.com/user-attachments/assets/c491f12f-52ac-46c3-b843-4edbf7ad4b65" />

### How Users Get Access

OCI commonly uses IAM policies to control what users can do.

User → Group → Policy → Services → Compartment (GPSC)

#### For example:

Developer → Developers Group → Policy → VM  → Development Compartment

##### Note: 
Policy will be assign on group level, Group Can Consist the one Users also.