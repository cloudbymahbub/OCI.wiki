# CIDR (Classless Inter-Domain Routing)
CIDR is a method used to divide and manage IP addresses efficiently. It tells us which part of an IP address represents the network and which part represents the devices (hosts).

For example:
10.0.0.0/8
1.  10.0.0.0 → Network address
2. /8 → The first 8 bits are fixed for the Network ID
3. The remaining 24 bits are available for Host IDs
4. Network ID = identifies the network (like a building)
5. Host ID = identifies individual devices inside that network (like rooms/devices)
The /8 is called CIDR notation. It tells routers how much of the IP address belongs to the network and therefore how large the network is
## Conclusion
In the past, IP addresses were divided into fixed classes (Class A, B, and C). Each class provided a fixed number of IP addresses, so you often received more addresses than you actually needed, which caused a lot of IP wastage.
### In Simple Word
Classful addressing = Fixed-size networks → More IP wastage
CIDR + Subnetting = Flexible network sizes → Efficient use of IP addresses
#### IP Subnetting
Subnetting is the process of dividing a large IP network into smaller networks called subnets. It allows us to use IP addresses efficiently based on how many addresses are actually needed.
Subnet Masking
Subnet masking is used to determine which part of an IP address represents the Network ID and which part represents the Host ID.
For example, in 10.0.0.0/8, the /8 means the first 8 bits are fixed for the network, while the remaining 24 bits can be changed to create different host IP addresses.

##### IP Subnetting with MXToolbox
Open this website in a new tab [MXToolbox](https://mxtoolbox.com/subnetcalculator.aspx)
Provide a RFC 1918 Private IP eg. 10.0.0.0
<img width="919" height="322" alt="image" src="https://github.com/user-attachments/assets/bc19d92c-7575-4392-bf3c-67c24121e08e" />

Click on drop down menu
<img width="271" height="539" alt="image" src="https://github.com/user-attachments/assets/dff568c8-a829-485e-a565-6a1122f3dc31" />

This tell you,how many IPs you need select CIDR suffix for that like I want 16 of it
<img width="194" height="439" alt="image" src="https://github.com/user-attachments/assets/d4a6735d-954b-408f-b7db-6852ed8955b8" />

This is the Output Details 
<img width="883" height="379" alt="image" src="https://github.com/user-attachments/assets/9c11e0d7-29ca-4e84-a0c3-4356455cb508" />

###### Creating separate networks out of single network (splitting subnet into subnets)
suppose to divide a network into two networks having equal ammount of IPs eg. 10.0.0.0/16 into two 256 IPs
first network we choose 10.0.0.0/24
<img width="854" height="379" alt="image" src="https://github.com/user-attachments/assets/358f262e-dd86-4de0-9fb2-fe8f810e70c1" />
We choose second network
<img width="816" height="375" alt="image" src="https://github.com/user-attachments/assets/759a1983-7d2d-4297-9e58-ccc64081eba7" />




