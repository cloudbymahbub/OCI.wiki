# Navigation

1. Create Security List

Navigation menu > Networking > Virtual cloud networks > VCN (hub-vcn) > Security

<img width="1331" height="524" alt="image" src="https://github.com/user-attachments/assets/cf7c422a-cbe7-4bac-872a-39cb0a5abb40" />

2.Steps to add Security list

`Navigation menu > Networking > Virtual cloud networks > VCN (hub-vcn) > Subnets > public subnet (public subnet-hub-vcn) > Security > `

<img width="1360" height="469" alt="image" src="https://github.com/user-attachments/assets/51c6112f-d4fc-4f0c-872a-0da13741b8d2" />

## Default(Stateful Egress)

When we create a VCN and Subnet, OCI automatically creates a default Security List. It allows us to connect to the instance remotely using SSH, but it does not allow ICMP Type 8 and Type 0 traffic. Because of this, the ping command will not work by default. To make ping work, we need to add an Ingress Rule to the Security List that allows ICMP traffic. This will enable us to send and receive ping requests.

<img width="1345" height="467" alt="image" src="https://github.com/user-attachments/assets/15f242dd-7ae6-4066-b827-520b60e1a573" />

<img width="1332" height="449" alt="image" src="https://github.com/user-attachments/assets/58e07f75-d5f1-41c2-8ece-49874ee3897e" />

<img width="1110" height="281" alt="image" src="https://github.com/user-attachments/assets/295ae630-e3ea-4696-a9c1-cd77b097d8de" />

## Steps -1

First, log in to both instances and run the following command to get their private IP addresses. We will use these IP addresses to establish a connection between the two instances.

`hostname -i`

This command displays the private IP address assigned to the instance.

<img width="1317" height="418" alt="image" src="https://github.com/user-attachments/assets/6d81721b-fd88-417f-9b92-aede5068ad27" />


<img width="1150" height="297" alt="image" src="https://github.com/user-attachments/assets/7e332a48-4e59-42db-9370-f920cc57e123" />

# Enable Stateless in default Egress Rules for ICMP

When we enable Stateless for the default Egress Rule, the ping command will stop working, even if we run it from both terminals.

Steps to enable Stateless:
1. Click the Actions menu (three dots) next to the Egress Rule you want to modify.
2. Select Edit.
3. Enable the Stateless option.
4. Click Save Changes to apply the changes.

<img width="1114" height="275" alt="image" src="https://github.com/user-attachments/assets/830aa737-0cc6-4e5a-af53-3d336eb73031" />


<img width="998" height="493" alt="image" src="https://github.com/user-attachments/assets/8fe9a5bb-7ae4-4bd7-bd38-8bdf33cc93ac" />

<img width="1075" height="553" alt="image" src="https://github.com/user-attachments/assets/5f6fe44b-6fa6-4142-af37-bba22fc5f8d9" />

<img width="1108" height="279" alt="image" src="https://github.com/user-attachments/assets/d25cf762-8a03-4701-8f87-b806ae90ddb3" />


## Ingress Rule

1. After that add Ingress Rule

<img width="1120" height="596" alt="image" src="https://github.com/user-attachments/assets/7ae090b6-78c2-4031-be7b-ce4788ad0306" />

2. Then Click on add ingress rule button

<img width="1363" height="564" alt="image" src="https://github.com/user-attachments/assets/9d067dec-2802-428a-96d9-75b7e6895540" />


### Egress Rules

1. Now lets add the egress rule, Enable Stateless, provide public subnet CIDR in Destination CIDR, select ICMP, provide relevant Description, and click Add Egress Rules

<img width="1245" height="518" alt="image" src="https://github.com/user-attachments/assets/8db5a0a4-2403-4e43-9044-ca394744c4a3" />

2. Then Click on add ingress rule button

<img width="1348" height="575" alt="image" src="https://github.com/user-attachments/assets/aedd0fe9-da65-4910-8930-21652c806c36" />

## Steps -2

Now, run the ping command from bastion_server_1 to test_server. The packet is sent successfully because the Egress Rule allows all outgoing traffic. However, when the packet reaches test_server, its Ingress Rule blocks it because ICMP traffic is not allowed. Due to this, the ping fails.
<img width="1323" height="422" alt="image" src="https://github.com/user-attachments/assets/1159566b-9468-430c-b943-a5955d3304bf" />


<img width="1323" height="415" alt="image" src="https://github.com/user-attachments/assets/0765f1f9-8597-427d-86cb-e8c80072a8f2" />


To fix this issue, we need to add an Ingress Rule in the Security List of test_server to allow ICMP traffic from bastion_server_1. This will allow the two instances to communicate using the ping command.

<img width="1232" height="304" alt="image" src="https://github.com/user-attachments/assets/dfe33138-88c7-4036-9d87-bd1f3ecb83aa" />





