# IP
IP - Internet Protocol An IP is used to identify or communicate with the device/ resources on a internet .

Example
10.0.0.10

Public IP
Accessible over internet

Private IP
Accessible inside the Private Network




# IP Subnetting 
IP Subnetting means dividing a large size of network in to smaller network
## Example 
192.168.1.0 /24 --- this is large network
Suppose in the  above network we have total 256 IP address
* 192.168.1.0/26
* 192.168.1.64/26
* 192.168.1.128/26
* 192.168.1.192/26



## RFC
Request For Comments - RFC is document tha defines standards, Protocols or Technical Specification on the Internet.

Example
RFC 1918 defines private IPV4 address range 10.0.0.0/8 - 10.255.255.255 172.16.0.0/12-172.31.255.255 192.168.0.0/16 - 192.168.255.255

Easy memory: IP = Address 📍 RFC = Technical standard/document 📄 RFC 1918 = Private IP ranges 🔐




## CIDR
CIDR means Classless Inter-Domain Routing CIDR represent IP network using IP address + Prefix Length 192.168.1.0/24 Where /24-Prefix Length /24 means in IP address 24 bits are for Networking and remaining 8 bits for Host

Number of IP address
Formula -2^(32-prefix Length)