# What is an IP Address?
An IP (Internet Protocol) address is a unique address assigned to a device on a network. IPv4 addresses are 32 bits, divided into four octets.

Example:
192.168.1.10

* Binary Representation

11000000.10101000.00000001.00001010

* Each octet contains 8 bits, so:
8+8+8+8 = 32 bits

## What is a Subnet?
A subnet is a smaller network created by dividing a larger IP network into multiple smaller networks.
For example:
192.168.1.0/24
* can be divided into smaller subnets such as:
192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26

### CIDR Notation
CIDR tells us how many bits are used for the network portion.
192.168.1.0/24
             ↑
       24 network bits

Therefore 
Network bits = 24
Host bits    = 32 - 24 = 8

* Number of Total Addresses

2⁸ = 256