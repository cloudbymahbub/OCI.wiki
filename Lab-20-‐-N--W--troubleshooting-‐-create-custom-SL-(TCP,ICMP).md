It is recommended to remove the Default Security List from the subnet after creating and attaching a Custom Security List. First, we create a new Security List in OCI and then associate it with the required subnet.

# Create a Security List
`Navigation menu > Networking > Virtual cloud networks > VCN Name (hub-vcn) > Security > Create Security List
`

<img width="1142" height="493" alt="image" src="https://github.com/user-attachments/assets/b62a6e60-6b5d-4bb4-b8a6-d1a6dac24a04" />

## Give it a Name, select network compartment, and click Create Security List

<img width="1340" height="553" alt="image" src="https://github.com/user-attachments/assets/20a6c85b-be67-4777-87e1-7df1f2eb7a70" />


# Add Security List to Subnet
`Navigation menu > Networking > Virtual cloud networks > VCN Name (hub-vcn) > Subnets > Public Subnet > Security > Add Security List`


## Select network compartment in compartment, select custom_SL-public_subnet-TCP-ICMP in Security List, and click Add Security List

<img width="1337" height="603" alt="image" src="https://github.com/user-attachments/assets/833ca561-1141-4a8e-b25a-b707ad3a7ec2" />

