# Details 

In OCI, we create a VCN to allow instances, load balancers, and other resources to communicate with each other and the internet.

Inside a VCN, we create two types of subnets: Public Subnet and Private Subnet for security and traffic management.

Backend servers are deployed in a Private Subnet so they cannot be accessed directly from the internet. Since they have only a Private IP, we use a Bastion (Jump) Server deployed in the Public Subnet.

First, the administrator logs in to the Bastion Server using its Public IP and Private SSH Key. Then, they connect to the private backend server using its Private IP. This provides secure access without exposing backend servers to the internet.

##  Security List

By default, OCI follows a Default Deny rule, which means all incoming (Ingress) and outgoing (Egress) traffic is blocked unless we explicitly allow it. This applies to both local and internet traffic.

Security List acts as a virtual firewall that controls incoming and outgoing traffic for instances. It is created at the Subnet Level, so all instances within that subnet inherit its rules. However, traffic is filtered at the individual VNIC Level.

Therefore, instances cannot communicate with each other or the internet unless the required traffic is allowed through the Security List.

### Parameters of Security List
1. Direction of Traffic
- Ingress Rule: Controls incoming traffic to instances.
- Egress Rule: Controls outgoing traffic from instances.

2. Protocols and Ports
- IP Protocol: Defines how data travels, such as TCP, UDP, and ICMP.
- Destination Port Range: Specifies the receiving port (e.g., 22 for SSH and 443 for HTTPS).
- Source Port Range: Specifies the port from which traffic originates. Usually set to All.
- ICMP Type and Code: Defines the type of ICMP message, such as 0 (Echo Reply) or 3 (Destination Unreachable). ICMP does not use ports.