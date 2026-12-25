# To create VCN manually nevigate 
`Navigation menu > Networking > Virtual Cloud Networks> Create`
1. Create VCN manually

<img width="1203" height="499" alt="image" src="https://github.com/user-attachments/assets/c7783386-319f-4144-a9cb-0a871b1c58c1" />

2. Provide Name and Compartment

<img width="751" height="218" alt="image" src="https://github.com/user-attachments/assets/d09a7926-64af-4398-82ca-ecf2f1076f26" />

3. Write IPv4 CIDR Block

<img width="645" height="243" alt="image" src="https://github.com/user-attachments/assets/f354263b-084a-498c-9041-6903fd68e9b0" />

4. Click on Create VCN

<img width="1342" height="622" alt="image" src="https://github.com/user-attachments/assets/6af926e1-8922-4da3-a407-886da8e1ae6e" />

<img width="1012" height="564" alt="image" src="https://github.com/user-attachments/assets/2405c3ef-8ef5-4f10-8838-5198cd547d84" />

## Create Public Subnet

1. Nevigate to Subnets and Click on create 

<img width="1351" height="542" alt="image" src="https://github.com/user-attachments/assets/705b1709-6d0f-4da4-bb12-3874bee8c2a8" />

<img width="1343" height="571" alt="image" src="https://github.com/user-attachments/assets/1f22c3ba-0899-4318-a205-d131d64b1550" />

2. Provide name and Compartment then Select the subnets type as it is 

<img width="991" height="307" alt="image" src="https://github.com/user-attachments/assets/0edd1031-4319-467f-8fc9-49cfa7fbf313" />

3. Provide the IPV4 CIDR

<img width="953" height="154" alt="image" src="https://github.com/user-attachments/assets/fc8e177a-05d8-4191-81e9-c4144cb2d7f2" />

4. OCI provide Default Route Table and Creating public subnets thats why I'm Selecting public subnets

<img width="1055" height="251" alt="image" src="https://github.com/user-attachments/assets/91f44c1e-5481-4daf-aa4f-8bfbb9577412" />

<img width="973" height="186" alt="image" src="https://github.com/user-attachments/assets/ea5e5038-3363-49d9-9179-49eb5abbca51" />

5. Then click on Create Subnet

<img width="1338" height="560" alt="image" src="https://github.com/user-attachments/assets/aceefa28-ec8f-4294-8833-54093a521014" />


## Create Private Subnets 

1. Nevigate Create Subnets provide Name and Compartment

<img width="1034" height="495" alt="image" src="https://github.com/user-attachments/assets/98f63972-e43b-4d6b-91d3-aaf225400295" />

2. I'm creating private subnets that's why I'm selecting private subnets instead of public subnets

<img width="953" height="606" alt="image" src="https://github.com/user-attachments/assets/19abcb4d-9e38-4dbc-ae39-d9749ebd1150" />

3. Click on Create Subnets

<img width="1346" height="613" alt="image" src="https://github.com/user-attachments/assets/b761d19a-6d1a-4806-90d7-e5bcf006fd03" />

<img width="1350" height="598" alt="image" src="https://github.com/user-attachments/assets/99e0c06a-db8b-4814-b756-4c1c3237aca2" />

## Create Security List for Public subnets 

1. Nevigate > Click on VCN > Security

<img width="1143" height="468" alt="image" src="https://github.com/user-attachments/assets/257e0668-2e0e-4eed-9e7c-1d737b6d369d" />

2. Click on create security list provide name and compartment

<img width="1353" height="508" alt="image" src="https://github.com/user-attachments/assets/cc511f4a-d387-4b2b-9e60-b948032feeb1" />

<img width="777" height="188" alt="image" src="https://github.com/user-attachments/assets/2b6b0701-314a-42ed-881f-97d074c1e3c6" />

3. Add Ingress Rule 

<img width="937" height="386" alt="image" src="https://github.com/user-attachments/assets/396b583b-7bd3-461d-ba45-9904aa1795e4" />

<img width="926" height="343" alt="image" src="https://github.com/user-attachments/assets/8b7337a0-01ae-4707-9934-6a451610bc9f" />

4. Add Egress Rule 

<img width="892" height="347" alt="image" src="https://github.com/user-attachments/assets/c751d361-d05b-4f75-b20a-c5be844163e1" />

<img width="916" height="341" alt="image" src="https://github.com/user-attachments/assets/07185284-eb83-47a5-8ad3-2885b75e0032" />

4. Click on Create security List 

<img width="1333" height="571" alt="image" src="https://github.com/user-attachments/assets/66d3de52-ded7-4976-be46-53706161cac5" />

<img width="1312" height="489" alt="image" src="https://github.com/user-attachments/assets/46a1102d-4524-41df-8142-2eeb96fae9de" />

## For Private Subnet

1. Click Create Security List

<img width="1188" height="332" alt="image" src="https://github.com/user-attachments/assets/f2904d28-5b0f-41b6-a7f3-a150d331eedf" />

2.Provide Name and Select compartment

<img width="779" height="189" alt="image" src="https://github.com/user-attachments/assets/6ca726ec-c218-4c5c-b7a3-5161a84e619f" />

3. Add Ingress Rule 

<img width="966" height="401" alt="image" src="https://github.com/user-attachments/assets/67c14d95-a13d-4f09-a35c-0c75ded47c9a" />

4. Add Ingress Rule 

<img width="927" height="361" alt="image" src="https://github.com/user-attachments/assets/a83395e7-d3ce-4697-92d6-9daeffff8ddf" />

<img width="1350" height="563" alt="image" src="https://github.com/user-attachments/assets/a9a44a34-515b-485c-a73e-449aae079291" />

<img width="1062" height="472" alt="image" src="https://github.com/user-attachments/assets/b2dbf51d-7b57-4b45-8837-ff6f282ed0e1" />

## Add Security Lists
To Public Subnet
Navigation

1. Navigation menu > Networking > Virtual Cloud Networks > VCN (specific vcn) > Subnets > public_subnet > Security > Add Security List

<img width="1099" height="462" alt="image" src="https://github.com/user-attachments/assets/fd90bd8e-93b4-4485-a2a0-4d826912ac51" />

2. First click on add security List then select the compartment , select the security list from the drop down list

<img width="1337" height="573" alt="image" src="https://github.com/user-attachments/assets/96c0a2e9-fde5-456f-9dd2-470ba8c7a344" />

3. Remove Default security list 

<img width="1148" height="494" alt="image" src="https://github.com/user-attachments/assets/d6f4ac03-88f1-4a9e-b3b0-ef2f11447788" />

<img width="444" height="159" alt="image" src="https://github.com/user-attachments/assets/b20050ae-0a32-4711-b5f6-e19c7b9da76c" />


## To Private Subnet
Navigation

1. Navigation menu > Networking > Virtual Cloud Networks > VCN (specific vcn) > Subnets > private_subnet > Securit

<img width="1149" height="486" alt="image" src="https://github.com/user-attachments/assets/0164f5cd-d8b1-410e-a0c2-aa34b45e5e14" />

2. Select correct compartment , security list from drop down box

<img width="1334" height="568" alt="image" src="https://github.com/user-attachments/assets/538ff53e-acef-4df6-bcae-74ad84f883df" />

3.Remove default security list 

<img width="1148" height="449" alt="image" src="https://github.com/user-attachments/assets/0c74d431-32dc-425e-b421-de343687acb8" />

<img width="444" height="164" alt="image" src="https://github.com/user-attachments/assets/74775d6f-ab04-4afd-9861-c8003c9e133d" />



<img width="1128" height="504" alt="image" src="https://github.com/user-attachments/assets/79b5a855-f905-4ecb-a343-42ebe3e679ee" />

## Create Route Table
Navigation

1. Navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn-manual) > Routing > Create Route Table

<img width="1137" height="468" alt="image" src="https://github.com/user-attachments/assets/36720cd1-3325-4011-a660-d9662c42a52a" />

2. Click on create route table 

<img width="1342" height="571" alt="image" src="https://github.com/user-attachments/assets/1a8a0b2e-7f96-4f2d-b51a-24403e3f7809" />

3. Click on public_subnets and right side corner click on action button then edit

<img width="1131" height="468" alt="image" src="https://github.com/user-attachments/assets/50350571-de98-4e96-86a4-65d9424a5df2" />

4. After click on Edit select the correct route table name from drop down box and then save changes 

Navigation menu > Networking > Virtual Cloud Networks > VCN (hub_vcn-manual) > Subnets > public_subnet > Actions > Edit

<img width="1059" height="555" alt="image" src="https://github.com/user-attachments/assets/b41505d1-0734-4883-8654-bfee8cf20769" />

<img width="1073" height="574" alt="image" src="https://github.com/user-attachments/assets/fb7a4b94-4040-427e-ae69-8223d147956e" />

## Create Gateway 

1. Click on VCN > GateWay> Create Internet gateway

<img width="1125" height="344" alt="image" src="https://github.com/user-attachments/assets/a0b9fa05-8499-412b-9619-4b34db085d24" />

2. after click on create gateway provide the gateway name and select the correct compartment 

<img width="1335" height="545" alt="image" src="https://github.com/user-attachments/assets/e8a4132b-eb46-4c5e-8efa-d7bd102d7f89" />

## Route Rule

1. To create route rule nevigate
VCN> select routing> add route rule

<img width="1157" height="518" alt="image" src="https://github.com/user-attachments/assets/9b337fd1-a15f-45e3-8d5d-10bd19d4d4ff" />

2. Click on add Route Rule and then select target type 

<img width="1336" height="573" alt="image" src="https://github.com/user-attachments/assets/627a939d-8c19-4c8a-bdae-6db7899ee985" />

3. Provide Destination CIDR Block as 0.0.0.0/0, select Compartment, and select Target Internet Gateway

<img width="1331" height="566" alt="image" src="https://github.com/user-attachments/assets/33b902eb-e71d-4578-9301-1b90efbe2782" />

<img width="1129" height="496" alt="image" src="https://github.com/user-attachments/assets/6baf3750-0837-4947-bd24-15e6299cf9fc" />

<img width="903" height="558" alt="image" src="https://github.com/user-attachments/assets/e3f8961a-634c-4002-a1ff-62190e15bc68" />
















