# Performance Monitoring of Instance

Navigate to Alarm Creation via Observability & Management menu

Navigation menu > Observability & Management > Alarm Definitions (under Monitoring) > Create alarm

<img width="1262" height="482" alt="image" src="https://github.com/user-attachments/assets/2449260e-cf78-464e-9f15-c3e1cc826be1" />

. Navigate to Alarm Creation via Compute menu

Navigation menu > Compute > Instances > instance details (eg. bastion-server1) > Monitoring > CPU/Memory Utilization > Actions

<img width="1250" height="583" alt="image" src="https://github.com/user-attachments/assets/c15eaffa-9192-408a-9aa7-f41542ceaa5c" />

<img width="1021" height="562" alt="image" src="https://github.com/user-attachments/assets/83902f32-3884-40b6-94a1-bc01210d2451" />


## Creating Alarm for CPU Utilization 

. Write Alarm name and Alarm summary

<img width="970" height="561" alt="image" src="https://github.com/user-attachments/assets/8c2d16d9-eb3d-48c2-ba1e-a174b4d01cc2" />

. In Metric description select Compute compartment & Interval

<img width="731" height="414" alt="image" src="https://github.com/user-attachments/assets/3c0aaccd-7eae-419b-9ccf-2be417f6ab21" />

. In Trigger rule select Operator, Value, Trigger delay minutes, Alarm severity, and Alarm body

<img width="1038" height="430" alt="image" src="https://github.com/user-attachments/assets/50965c88-e0c2-4576-9fa8-eb77a07990d4" />

. On the Define alarm notifications page in the Destination section select Destination service, Compartment (where topic is present), and write Notification subject

<img width="925" height="485" alt="image" src="https://github.com/user-attachments/assets/098acf59-146d-46d9-a0fe-add5042602c2" />

. If you select Group notifications across metric streams, you will receive only one notification, even if multiple metric streams trigger alarms at the same time.

<img width="414" height="148" alt="image" src="https://github.com/user-attachments/assets/0944afcc-5948-4542-b633-035e0e62d1dc" />

<img width="350" height="136" alt="image" src="https://github.com/user-attachments/assets/7497ecca-d31a-4227-8e7b-f8735b7692b2" />

. Enable alarm and click Next

<img width="501" height="83" alt="image" src="https://github.com/user-attachments/assets/8804d971-148f-4851-8bc3-6db4f5454b7b" />

<img width="249" height="94" alt="image" src="https://github.com/user-attachments/assets/c20986f7-27d0-46c5-a3ee-bd9a401acc4c" />

. Review the details and click Create

<img width="279" height="81" alt="image" src="https://github.com/user-attachments/assets/e4f6043e-d3d0-4377-a0ea-f90f2bfba71c" />


## Creating Alarm for Memory Utilization(threshold 85 %)

.Alarm name and alram summary

<img width="1018" height="395" alt="image" src="https://github.com/user-attachments/assets/f1dd97ad-edcb-40ff-a567-e3f459a64da9" />

. Metric Description

<img width="774" height="448" alt="image" src="https://github.com/user-attachments/assets/77150c58-3b38-4c84-99ae-faf6f71addaa" />

. Trigger rule

<img width="923" height="350" alt="image" src="https://github.com/user-attachments/assets/dbdc1dc6-0594-47d5-b19f-4321c4870c9e" />

. Click on next 

<img width="283" height="59" alt="image" src="https://github.com/user-attachments/assets/63b54436-282e-4cc5-b776-73e24d08e68d" />


<img width="866" height="445" alt="image" src="https://github.com/user-attachments/assets/29c6746c-9b33-4221-8218-0c1998d6615a" />


<img width="281" height="148" alt="image" src="https://github.com/user-attachments/assets/b20725b6-da32-4d06-9549-14181580c179" />


<img width="385" height="159" alt="image" src="https://github.com/user-attachments/assets/7e2499fb-28c7-41c2-bb83-ab71dc51b066" />

. Enable alarm

<img width="424" height="90" alt="image" src="https://github.com/user-attachments/assets/d348e53a-7d22-4e93-96ae-6fc8d6365b91" />


. Click on next button

<img width="197" height="68" alt="image" src="https://github.com/user-attachments/assets/bc22e574-9266-4011-831b-9a3ad5adcf31" />


. Click on create 

<img width="263" height="49" alt="image" src="https://github.com/user-attachments/assets/d29c1fbd-b1c4-4647-bb2b-e49f281a4d07" />


