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



