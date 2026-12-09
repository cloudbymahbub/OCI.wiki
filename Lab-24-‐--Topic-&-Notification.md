# Notifications
In Oracle Cloud Infrastructure (OCI), the Notifications service is a publish-subscribe (Pub/Sub) messaging service that allows you to send alerts and messages related to your cloud resources to multiple subscribers.

By using alarms, event rules, and connectors, you can receive notifications in an easy-to-understand format through supported channels such as email and SMS. You can also automate tasks by connecting Notifications to custom HTTPS endpoints and OCI Functions. Additionally, you can publish messages directly to a topic.

In simple words, the Notifications service helps you create communication channels using Topics and Subscriptions to send messages and alerts to different destinations.

## Navigate to Notifications Service in OCI
`Navigation menu > Developer Services > Notifications (under Application Integration)`

### Topics
A topic is a communication channel for sending messages to its subscriptions. A topic can have zero, one, or multiple subscriptions that are notified whenever a message is published to a topic.

Creating Topic
1. On the Notifications page navigate to Topics section and click Create topic

<img width="1230" height="477" alt="image" src="https://github.com/user-attachments/assets/1991556a-9d02-409d-9b79-40108f2e6ff7" />

2. After click On the Create topic page enter Topic Name & Description

<img width="1027" height="541" alt="image" src="https://github.com/user-attachments/assets/5704694f-1fb2-477e-b3d2-e446f2f90904" />

3. Then click on create button

<img width="333" height="143" alt="image" src="https://github.com/user-attachments/assets/1ad10c7c-d1e3-448c-bdd1-9e2dcd921e36" />

4. Topic has been created 

<img width="1277" height="389" alt="image" src="https://github.com/user-attachments/assets/509fb695-cb58-4a19-8aa9-a4447537bc7a" />

# Subscriptions

A subscription is an endpoint for a topic. Published messages are sent to each subscription for a topic.

## Creating Subscription

1. On the Notifications page navigate to Subscriptions section below topic and click Create subscription

<img width="1228" height="363" alt="image" src="https://github.com/user-attachments/assets/9d1ff42a-1070-4632-a988-953f95d61b35" />

2. On the Create subscription page select Subscription topic

<img width="1242" height="572" alt="image" src="https://github.com/user-attachments/assets/85b9e37e-119d-42e1-b2c6-4b24d5da1c84" />


3. After creating the subscription, you will be redirected to the Subscriptions page. Here, you can see your newly created subscription with the State showing as Pending. To activate it, open the confirmation email sent by Oracle and click the confirmation link. Once confirmed, the subscription State will change to Active.

<img width="1305" height="553" alt="image" src="https://github.com/user-attachments/assets/44cfb83a-ec58-4517-90b8-ccac0d6c58ed" />


<img width="447" height="486" alt="image" src="https://github.com/user-attachments/assets/0f6c66d2-9f80-4878-ac71-f0fc14eca95a" />


<img width="1239" height="434" alt="image" src="https://github.com/user-attachments/assets/3bb2ae78-bfda-4732-8fab-c4343c3a4e46" />




