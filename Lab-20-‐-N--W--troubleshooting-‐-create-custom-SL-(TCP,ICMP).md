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


### Create Security Rules
1. In the public subnet's security tab click on newly added custom security list and navigate to Security rules section

<img width="1161" height="544" alt="image" src="https://github.com/user-attachments/assets/ed272969-18b6-4f73-a2bd-32155435aaf7" />

<img width="1141" height="464" alt="image" src="https://github.com/user-attachments/assets/5b364e9f-9959-478e-a966-be8602da1bdc" />

<img width="1112" height="289" alt="image" src="https://github.com/user-attachments/assets/cd59bdcc-8635-47a2-a290-6ce1536ef745" />

2. Now first we will create Ingress rule which allow remote login and ICMP from specific IP Address

<img width="1333" height="558" alt="image" src="https://github.com/user-attachments/assets/aaa4f328-6689-4a4d-afbf-e777d834a32e" />


<img width="1351" height="567" alt="image" src="https://github.com/user-attachments/assets/51227623-0ba9-4e1f-940e-c67a9b7bd210" />

3. Now we will create Egress rule which allow ICMP from specific IP Address

<img width="1353" height="561" alt="image" src="https://github.com/user-attachments/assets/06c776f2-07ee-4f5f-881e-dc535787ffdb" />


# Testing
Currently, I have only one instance (Bastion Server) running in my Public Subnet. Instead of creating another instance, I can test network connectivity in two ways:
1. Send packets from my instance to google.com.
2. Send packets from my computer to the instance using Command Prompt.


# Sending Packets to Instance
1. Open CMD in Windows

<img width="970" height="492" alt="image" src="https://github.com/user-attachments/assets/ea9896ad-d4ab-4c2f-83e3-174cfe8f2d2c" />

2. Run ping command with public IP of instance

<img width="1158" height="403" alt="image" src="https://github.com/user-attachments/assets/4bb22f0e-102d-4288-8869-e81cea8c4c96" />




