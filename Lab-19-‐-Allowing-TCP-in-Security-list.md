The Default Security List in OCI allows SSH access to an instance through TCP Port 22. During cleanup, we kept this ingress rule but wanted to restrict access to prevent unauthorized logins.

To improve security, we should allow TCP traffic on Port 22 only from specific trusted Public IP addresses instead of allowing access from All Sources (0.0.0.0/0).

Your Public IP is assigned by your ISP. If you have a Dynamic IP, it may change after a router restart, power outage, or network refresh. Therefore, update your Public IP in the OCI Security List whenever it changes to ensure secure and uninterrupted SSH access

## First, delete the Ingress Rule that allows TCP traffic in the Default SL to see what happens.
1. Click the three-dot Actions menu on the TCP rule.
2. Select Remove to delete the rule.

<img width="853" height="416" alt="image" src="https://github.com/user-attachments/assets/840dc0c6-9c18-4a6d-81f6-4e5f2b441d1b" />

### Now try to login and it is showing an error 

<img width="710" height="292" alt="image" src="https://github.com/user-attachments/assets/ddfacb62-a22f-416b-96f3-af3dab743023" />


### Now, let's allow TCP traffic on Port 22 only from our Public IP Address.

To find your Public IP, visit [What Is My IP Address](https://whatismyipaddress.com/?utm_source=chatgpt.com) and copy the IP address displayed on the website

<img width="788" height="412" alt="image" src="https://github.com/user-attachments/assets/45c615c1-e499-4a13-8837-d14be8a889ac" />


<img width="1124" height="324" alt="image" src="https://github.com/user-attachments/assets/be8851d1-8977-4217-93ea-80240a00809d" />

<img width="1003" height="379" alt="image" src="https://github.com/user-attachments/assets/94822b3f-0c73-47ef-9371-6c62ace391e7" />


### If you want to log in from multiple IPs you can do it simply by clicking Another Ingress Rule and add same rule for that IP

<img width="1353" height="579" alt="image" src="https://github.com/user-attachments/assets/2b96ecc1-7697-44e5-87bb-40edc7699cf1" />


#### Now let's login 

<img width="604" height="408" alt="image" src="https://github.com/user-attachments/assets/d7403f43-b789-41f3-bd8a-50c86124d340" />








