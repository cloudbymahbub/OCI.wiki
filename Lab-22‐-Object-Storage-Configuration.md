# Structured Data vs Unstructured Data
There are two main types of data:

1. Structured Data: Data stored in a fixed, predefined format with specific fields. Examples include CRM forms, online transactions, and stock records.

2. Unstructured Data: Data that has no fixed format. Examples include images, videos, audio files, and documents. It is harder to search and manage because its content is not stored in a predefined structure. It makes up around 80% of an organization's data.

Object Storage
Storing large amounts of unstructured data in Block Storage can be expensive. Object Storage is a cost-effective and scalable cloud storage solution mainly used for unstructured data.

Stores data as objects inside containers called buckets.

Offers flexible and scalable storage at a lower cost.

Commonly used for backups, archiving, images, videos, and old records.

Best suited for data that does not need frequent updates.

Example: Storing old patient records for future research.

Cost Comparison
Block Storage: More expensive, mainly used for high-performance applications and frequently accessed data.

<img width="1333" height="195" alt="image" src="https://github.com/user-attachments/assets/de3aaa09-a21b-492a-8836-2cd293602938" />


Object Storage: More affordable, suitable for storing large amounts of unstructured data.

<img width="1317" height="167" alt="image" src="https://github.com/user-attachments/assets/39ff362e-9624-4e28-b44d-f289a45c3563" />

# Bucket Creation

1. `Navigation menu > Storage > Object Storage & Archive Storage > Buckets`

<img width="1363" height="369" alt="image" src="https://github.com/user-attachments/assets/904b4891-03c4-4024-a75c-4343906492f5" />

2. Create bucket

<img width="1172" height="346" alt="image" src="https://github.com/user-attachments/assets/cb7684f6-806a-4b8b-a0b2-bbd9e0de948c" />

3. On create bucket page fill the bucket name 

<img width="759" height="115" alt="image" src="https://github.com/user-attachments/assets/0c9a62d8-2132-470e-894c-9989a9aa311f" />

4. Select bucket scope

<img width="612" height="180" alt="image" src="https://github.com/user-attachments/assets/482bb1c0-f9e9-42e2-9dec-769b2e438d81" />

-Namespace: The default value is NAMESPACE. It means the bucket name must be unique only within your own tenancy. Other tenancies can use the same bucket name. You can find your namespace under Tenancy Details → Object Storage Namespace.

- Region: If the bucket scope is set to REGION, the bucket name must be unique across the entire region. No other tenancy in that region can use the same bucket name.

5. Select Default storage tier

<img width="605" height="146" alt="image" src="https://github.com/user-attachments/assets/aa667bdc-2670-4a37-919c-943c4ac26b19" />

Standard: Hot storage used for data that needs frequent and fast access.

- Archive: Cold storage used for data that is rarely accessed but needs to be stored for long-term retention.


6. If Standard is selected in Default storage tier then Enable auto-tiering option appears enable that for automatically moving infrequently accessed objects from the Standard tier to less expensive storage.

<img width="633" height="115" alt="image" src="https://github.com/user-attachments/assets/0e3df3dd-73e0-48c3-8c20-7e2eb926b033" />

<img width="627" height="68" alt="image" src="https://github.com/user-attachments/assets/4fc45fcd-c4a2-4401-9b89-59b3c872ceda" />

7. Enable Object Versioning to keep different versions of an object whenever it is uploaded, overwritten, or deleted.
<img width="551" height="72" alt="image" src="https://github.com/user-attachments/assets/2d21dc85-dedf-4256-9472-2900a7319cad" />

8. Enable Emit Object Events to trigger automatic actions whenever an object's state changes using the Events Service.

<img width="334" height="69" alt="image" src="https://github.com/user-attachments/assets/45209a0b-b67e-4443-8d33-10ea9c861953" />


9. Enable Uncommitted multipart uploads cleanup for creating a lifecycle rule to automatically delete uncommitted multipart uploads (uploading large files in chunks) older than 7 days
 
<img width="480" height="77" alt="image" src="https://github.com/user-attachments/assets/9fe8481f-9a6e-4179-9192-3ec928b0697c" />

10.Select Encryption

<img width="615" height="107" alt="image" src="https://github.com/user-attachments/assets/f89b211f-c27a-45df-b2a1-3cbf52c26e15" />

11. Click Create bucket at the bottom right

<img width="238" height="80" alt="image" src="https://github.com/user-attachments/assets/fda8dfb0-7320-4cd5-8f44-c57e2e0c0999" />

12. You will see that bucket is successfully created

<img width="1159" height="350" alt="image" src="https://github.com/user-attachments/assets/bfef74c0-b022-484d-b5e9-035d3ea9d67c" />


## Uploading Objects

Bucket details (bucket-storage) > Objects

<img width="1151" height="523" alt="image" src="https://github.com/user-attachments/assets/26dd1301-786a-4e79-9ac9-1c178fdcd41a" />

2. Click Upload objects

<img width="894" height="413" alt="image" src="https://github.com/user-attachments/assets/f86b9e1c-a4a0-4ae5-b75d-a9e3027e4a12" />

3. On Upload objects page provide Object name prefix for more accessibility but this field is not required

<img width="712" height="189" alt="image" src="https://github.com/user-attachments/assets/a3093282-edae-4e2e-b529-3530a96c2085" />

4. Select Storage tier

<img width="738" height="309" alt="image" src="https://github.com/user-attachments/assets/c269c5c9-6739-4470-ac17-df94ee43dd63" />

Standard: "hot" storage used for data that you need to access quickly, immediately, and frequently.

Infrequent access: "cool" storage used for data that you access infrequently, but that must be available immediately when needed.

Archive: "cold" storage used for data seldom or rarely access, but that must be retained and preserved for long periods of time.

5. Choose Files from your Computer (you can choose multiple files) and click Next

<img width="665" height="373" alt="image" src="https://github.com/user-attachments/assets/29591280-e5ae-4d83-ba82-b755df03927b" />

6. Review your inputs and click Upload objects

<img width="1016" height="451" alt="image" src="https://github.com/user-attachments/assets/03307e01-272e-4451-9e00-ed8ffc0f6f44" />

7. Once you see your files are done uploading click Close

<img width="1022" height="246" alt="image" src="https://github.com/user-attachments/assets/47616083-0552-4ccd-8991-261d0ad14e8c" />

8. Now you will be able to see your uploads inside the bucket also you can notice the prefix is added before the object name

<img width="1136" height="459" alt="image" src="https://github.com/user-attachments/assets/7c4898d0-1aad-49d2-a86e-0e5b1e34f43a" />


### Creating pre-authenticated request
Navigation

From bucket details page switch to Management section

<img width="1123" height="425" alt="image" src="https://github.com/user-attachments/assets/78c8df1a-6e29-4063-96c6-0f5e4afe8efa" />

2. Click Create pre-authenticated request

<img width="1107" height="300" alt="image" src="https://github.com/user-attachments/assets/9c407f7e-b26a-4de7-a86b-d64ed92acfed" />

3. On Create pre-authenticated request page fill the Name

<img width="636" height="125" alt="image" src="https://github.com/user-attachments/assets/90d80d19-481c-48c2-8943-b0c2ce8839bd" />

4. Select Pre-authenticated request target if you select Object it will ask you to provide the particular object name

<img width="947" height="206" alt="image" src="https://github.com/user-attachments/assets/5b2fb33f-984d-4680-8b6a-2d1f39d4f5e1" />


5. Select Access type and Expiration

<img width="735" height="174" alt="image" src="https://github.com/user-attachments/assets/287a29ae-3f08-4716-aa1f-24bbda394a0f" />


6. Click Create pre-authenticated request

<img width="303" height="88" alt="image" src="https://github.com/user-attachments/assets/5d689098-2f60-4f3b-8f6f-e0d83264d696" />


7.Pre-authenticated request details page will now show up from there copy Pre-authenticated request URL for your records. It will not be shown again and click Close


<img width="1073" height="567" alt="image" src="https://github.com/user-attachments/assets/9fb90e93-850c-430e-97d5-0ba6396fa9d0" />


8. Now you can paste that URL in browser and it will open that object

<img width="1232" height="637" alt="image" src="https://github.com/user-attachments/assets/342032d8-14be-40cd-a036-2a085c8232a7" />

### Creating Lifecycle Policy Rules
Navigation

1. From bucket details page switch to Policies section

<img width="1115" height="432" alt="image" src="https://github.com/user-attachments/assets/35ad12dc-4ff9-46a4-82e6-7cf83dc40815" />

2. Under Lifecycle policy rules click Create rule

<img width="1128" height="295" alt="image" src="https://github.com/user-attachments/assets/5ba16230-d657-48f4-9aad-1fe8d6046333" />

<img width="1093" height="502" alt="image" src="https://github.com/user-attachments/assets/e94b14ef-2e23-43d4-abba-5fc13e775088" />

3. Later if you want to edit/disable/delete rule you can do it by clicking on Actions/three dot and then Edit rule

<img width="1161" height="317" alt="image" src="https://github.com/user-attachments/assets/9d67997f-52db-4705-b6b2-f47a3e7c8bba" />


#### Creating Retention Rules

If you have active retention rules, you can’t update, overwrite, or delete objects and their metadata, or delete buckets, until the retention duration expires, or the retention rule is deleted.

Note: If bucket has versioning enabled (BucketVersioningEnabled) you cannot create retention rule. To suspend Object versioning head over to bucket details page and click on Suspend. If you need you can re-enable it from the same place.

<img width="1115" height="516" alt="image" src="https://github.com/user-attachments/assets/ae67dfc6-35b5-4ae4-af2a-9e22194ae0bb" />


2. Navigation

From bucket details page switch to Policies section

<img width="1130" height="485" alt="image" src="https://github.com/user-attachments/assets/9d9e4cf7-5352-4a33-a99c-70a9d80b709f" />


3. Click on Create rule

<img width="1099" height="287" alt="image" src="https://github.com/user-attachments/assets/4e3b0a73-56a2-47e7-8671-8161c69575f4" />

4.Select retention rule type 

<img width="962" height="134" alt="image" src="https://github.com/user-attachments/assets/12dfd352-5fab-4d6c-9123-59ce9c0c6ff7" />

Time-bound: Object modification is prevented for the retention duration you specify.
Indefinite: Object modification is prevented until you delete the retention rule.


5. If selected Time-bound then specify Retention duration (Days/Years)

<img width="663" height="203" alt="image" src="https://github.com/user-attachments/assets/9549b0a6-1d87-4fc6-bfc3-66cc7fbac034" />


6.  While enabling retention rule lock be very carefull because when a rule is locked, only an increase in the retention duration is allowed and the rule can only be deleted by deleting the bucket. A bucket must be empty to be deleted. And to empty a bucket you will need to wait untill the retention period expires.

<img width="711" height="121" alt="image" src="https://github.com/user-attachments/assets/bdef6a40-7fdc-4ddc-8904-21328646fa89" />


7. Click Create rule
<img width="238" height="101" alt="image" src="https://github.com/user-attachments/assets/4d2d7d71-a4b1-4460-ae7f-b9b8eba26e60" />















