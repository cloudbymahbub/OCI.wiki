The Default Security List in OCI allows SSH access to an instance through TCP Port 22. During cleanup, we kept this ingress rule but wanted to restrict access to prevent unauthorized logins.

To improve security, we should allow TCP traffic on Port 22 only from specific trusted Public IP addresses instead of allowing access from All Sources (0.0.0.0/0).

Your Public IP is assigned by your ISP. If you have a Dynamic IP, it may change after a router restart, power outage, or network refresh. Therefore, update your Public IP in the OCI Security List whenever it changes to ensure secure and uninterrupted SSH access

## First, delete the Ingress Rule that allows TCP traffic in the Default SL to see what happens.
1. Click the three-dot Actions menu on the TCP rule.
2. Select Remove to delete the rule.

<img width="1121" height="534" alt="image" src="https://github.com/user-attachments/assets/2db7ba8e-9390-4b39-9f1d-b19f0baa5b13" />


### Now try to login and it is showing an error 

<img width="710" height="292" alt="image" src="https://github.com/user-attachments/assets/ddfacb62-a22f-416b-96f3-af3dab743023" />


### Now, let's allow TCP traffic on Port 22 only from our Public IP Address.

To find your Public IP, visit [What Is My IP Address](https://whatismyipaddress.com/?utm_source=chatgpt.com) and copy the IP address displayed on the website

<img width="788" height="412" alt="image" src="https://github.com/user-attachments/assets/45c615c1-e499-4a13-8837-d14be8a889ac" />

1. Review and edit the Ingress Rules

<img width="1142" height="570" alt="image" src="https://github.com/user-attachments/assets/439c02d4-194d-442f-9741-ef23f1c8d642" />

<img width="1152" height="568" alt="image" src="https://github.com/user-attachments/assets/b96e250c-e573-4342-965c-287e617cab7b" />

### If you want to log in from multiple IPs you can do it simply by clicking Another Ingress Rule and add same rule for that IP

<img width="1353" height="579" alt="image" src="https://github.com/user-attachments/assets/2b96ecc1-7697-44e5-87bb-40edc7699cf1" />


2. Connect bastion_server1 to public subnet

<img width="1139" height="497" alt="image" src="https://github.com/user-attachments/assets/0830460e-61d4-4e68-9dc0-564cfae52586" />


#### Now let's login 

<img width="651" height="406" alt="image" src="https://github.com/user-attachments/assets/845b2c89-826d-47b0-8f18-bf96c35b8a12" />

### Checking TCP Port Connectivity Using Telnet and Ping

Ping checks network reachability using ICMP, while telnet <IP> <port> checks whether a particular TCP port can be accessed. Even if Ping works successfully, it does not guarantee that TCP port 22 is accessible.
Scenario 1 — Ping Works but Telnet Fails
Initially, the bastion server allows SSH connections on TCP port 22 only from the client's current public IP address. Additionally, an ingress rule for ICMP is configured to allow Ping traffic

1.Review the ingress rules shown in the console.

<img width="1128" height="374" alt="image" src="https://github.com/user-attachments/assets/35f1180e-de82-4929-a641-e30b18d2a791" />


2. Step 2. Open PuTTY and connect to bastion1 using the instance's public IP address and SSH port 22. After connecting, switch to the root user. Then, run the Ping command from the bastion server to reach the Amazon server at 10.0.0.210.

<img width="651" height="406" alt="image" src="https://github.com/user-attachments/assets/845b2c89-826d-47b0-8f18-bf96c35b8a12" />

<img width="1296" height="417" alt="image" src="https://github.com/user-attachments/assets/2641abb7-ace2-4e93-b475-0411ad4da232" />

Observed result: The server at 10.0.0.210 responds successfully to the Ping requests


3. Step 3. From the bastion server, use Telnet to test the connection to the Amazon server on port 22.

`telnet 10.0.0.210`

<img width="1312" height="411" alt="image" src="https://github.com/user-attachments/assets/70e01c7e-48ec-4b53-b8fa-125d541d4402" />


If the command is unavailable on Linux, install the Telnet client before interpreting this as a network failure.

Step 4. Install or verify the Telnet client using one of the commands below:

yum install telnet
# or
sudo dnf install -y telnet













