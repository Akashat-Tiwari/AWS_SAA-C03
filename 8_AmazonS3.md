# Amazon S3 - Basics
- It is advertised as the "infinitely scalable" storage.
  
## Amazon S3 use cases
- NASDAQ: stores 7 years of data into S3 glacier
- SYSCO: run analytics on its data and gain business insights
- backup and hybrid cloud storage(on primesis storage plus extension to cloud storage)
- data lakes and big data analytics, application hosting, media hosting, static website hosting

## Amazon S3 buckets
- S3 allows user to store objects(files) in buckets(directories) within the cloud
- *S3 looks like a global service but buckets are created in a Region ie at regional level.*
- Naming:

      - shared global namespace: having a globally unique name(across all regions all accounts)
      - account regional namespace: allows for "re-use" of the bucket name across regions : account regional namespace suffix is added to make it unique
- Naming constraints:

      - no upper case, no underscore, not an IP, must start with lower case letter or number
      - MUST NOT start with the prefix "xn-" and MUST NOT end with the suffix "-s3alias"

## Amazon S3 objects
- objects(files) have a key, the key is the FULL path of the object within the bucket
- examples:

      - s3://my-bucket/my-file.txt -> my-file.txt is key for my-file.txt
      - s3://my-bucket/my-folder1/my-another-folder2/my-file.txt -> my-folder1/my-another-folder2/my-file.txt is the key for my-file.txt

- key is composed of "prefix" + "object name" like my-folder1/my-another-folder2/ as prefix and my-file.txt as object name
- *there's no concept of "directories" within buckets, although the UI will TRICK you*
  
## Amazon S3 objects(const.)
- object values are the content of the body
- *max object size is 50TB*
- if uploading more than 5GB, must use "multi-part upload" like if object size is 20GB must upload in 4 parts or segments.
- metadata: list of key-value pairs that indicates some elements about the file/object
- Tags: unicode key- value pair upto 10- for security, version ID (is versioning is enabled)

### you can view you own objects due to *S3 pre-signed URL*, why? because it contains the credentials/signature that i/owner am the one making request (public access is denied but owner can view). 

## Amazon S3 security
- user-based: IAM policies: which API calls should be allowed for a specific IAM user
- resource-based:

      - bucket policies: bucket wide rules from S3 console -allows cross account access
      - objects ACL (Access Control List): finer grain (can be disabled)
      - bucket ACL (Access Control List): less common (can be disabled)
- **NOTE: an IAM user can access a S3 object if: 1. The IAM permissions allow it OR the resource pollicy allows it, 2. and there is no explicit DENY**

## Bucket policies
### JSON based policies

    - resources: buckets/ objects
    - effect: Deny/Allow
    - actions: set of API to allow or deny
    - principal: the account or user to apply the policy to 
    
<img width="800" height="650" alt="WhatsApp Image 2026-12-08 at 22 26 06" src="https://github.com/user-attachments/assets/7df9e191-8308-4839-873a-d640cd8576e4" />

### use S3 bucket policy to

    - grant public access to the bucket or public read 
    - grant access to other account - cross account
    - force object to be encrypted at upload
    
- examples:

      - public access- use bucket policy: to an anonymous www website visitor: use bucket policy (apply to the bucket)
      - user access to S3 - use IAM policies: IAM user wants to access the bucket so assign the IAM permissions through the IAM policies to access the bucket
      - EC2 instance access- use IAM roles: EC2 instance role- IAM permissions
      - cross account access - use bucket policy: IAM user in other AWS account - S3 bucket policy allows cross account

- Bucket settings to Block Public Access: default ON ie block public access, created by AWS itself to provide additional security to company data leaks
- bucket ARN : Amazon Resource Name is used to provide a public access to bucket with a /* as suffix because *Actions* is applied to all objects but within bucket
- **explicit DENY in an IAM policy will take precedence over an S3 bucket policy**
  
## S3 website- Overview
### Static website hosting
- S3 can host static websites and have them accessible on internet
- the website URL depends upon the AWS region,

      - http://bucket-name.s3-website-or.aws-region.amazonaws.com
      - http://demo-bucket.s3-website-or.ap-south-1.amazonaws.com
- **NOTE: if you get a 403 Forbidden error, make sure the bucket policy allows public reads.**

## Amazon S3- VERSIONING
- can version your files in S3 bucket, it is enabled at bucket level
- *same key overwrite will change the version: 1,2,3,...*, uploading the updated file at the exact same location of the previous file
- use case: protect against un-intended deletes(ability to restore a previous version) and easy roll back to previous versions
- **NOTE**

      - suspending versioning does not delete the previous versions
      - any file (that is not versioned) prior to enabling versioning will have version "null"
<img width="500" height="700" alt="WhatsApp Image 2026-12-09 at 14 40 57" src="https://github.com/user-attachments/assets/1c7493b1-f99a-4084-b117-0a0b2813afad" />

## Amazon S3- Replication: CRR(Cross-Region Replication) & SRR(Same-Region Replication)
- must enable versioning in source and destination buckets (version ID will be same for destination as that of source)
- buckets can be in different AWS accounts
- copying is Asynchronous
- must give proper IAM permissions(read and write) to S3
- use cases:

      - CRR: lower latency access, replication across accounts 
      - SRR: replication between production and test accounts
  
- after you enable replication, only new objects are replicated
- optionally, you can replicate existing objects and objects that failed replication using *S3 Batch Replication.*
- for delete operations, can replicate delete markers(but default is OFF) but cannot replicate the deletions with a version ID (permanent delete they are)
- there is no **chaining of replication**: if bucket A has replication into bucket B, which has replication into bucket C, then objects created in bucket A are not replicated to bucket C.

## S3-storage classes: Overview (7 classes)
- General purpose, Infrequent Access(IA), one zone infrequent access
- glacier instant retrieval, glacier flexible retrieval, glacier deep archive
- intelligent tiering
- can move between classes manually or using S3 lifecycle configurations

### S3 durability and Availability
- durability: high durability (11 9's ie 99.999999999%) of objects across multi AZ, 1 object incur a loss out of 10^7 objects in S3, same for all storage classes.
- availability: measures how readily/much a service is available, ex: s3 standard GP has 99.99% availability, varies depending on storage classes.

### S3 standard- GP (normal bucket)
- 99.99% available, used for frequently accessed data, low latency high throughput
- use cases: big data analytics, mobile & gaming applications

### S3 Infrequent Access storage classes
- less frequently accessed data, but requires rapid access when needed, lower cost than S3 standard GP
- **S3 standard- IA(bucket with arrow)**: 99.9% availability, use cases: disaster recovery, backups
- **S3 One Zone- IA(bucket with location marker)**: 99.5% availability, 11 9's durability in a AZ, but data is lost when AZ is destroyed, use cases: secondary backups copies, or data you can re-create.

### S3 Glacier storage classes
- low cost object storage meant for archiving, price for storage + retrieval cost
- **S3 Glacier instant retrieval(bucket with glacier + thunderbolt): milli sec retrieval, great for data accessed once a quarter, min. storage duration is 90 days.**
- **S3 Glacier flexible retrieval(bucket with glacier): expedited(1-5 mins), standard(3-5 hours) and bulk(5-12 hours), min. storage duration is 90 days.**
- **S3 Glacier Deep Archive(bucket with two glaciers): standard(12 hours), bulk(48 hours), min. storage duration is 180 days.**

### S3- Intelligent Tiering (dollar bucket)
- small monthly monitoring and auto-tiering fee
- *move objects automatically between Access Tiers based on usage.*
- No retrieval charges in S3- intelligent tiering
- Access Tiers:

      - frequent access tier (automatic): default tier, day to day access
      - infrequent access tier (automatic): objects not accessed for 30 days
      - archive instant access tier(automatic): objects not accessed for 90 days
      - archive access tier (optional): configurable from 90 to 700+ days
      - deep archive access tier (optional): configurable from 180 to 700+ days

### Amazon S3 storage classes- COMPARISON 
- just see to understand- don't memorize
<img width="800" height="600" alt="WhatsApp Image 2026-12-14 at 16 36 23" src="https://github.com/user-attachments/assets/dd8a658b-fbbb-4051-98f5-a13297cdbd3e" />
### Lifecycle configurtions: using lifecycle rule configurations under bucket management, you can automate the movement of objects between tiers/storage classes.

## S3 Express One Zone: storage class (special one)
- extremely high performance, single AZ storage class
- objects stored in a directory bucket(bucket in a single AZ), normal bucket is in 3 AZs
- handles 10^6 requests per sec with a single digit millisec latency
- upto 10x better performance than S3 standard(50% lower cost)
- durability (11 9's) and availability (99.95%)
- use cases: latency-sensitive apps, data-intensive apps, AI & ML model training, HPC (High Performance Computing)
- best integrated with SageMaker Model training, Athena, EMR, Glue, etc
  
<img width="500" height="500" alt="WhatsApp Image 2026-12-14 at 17 00 15" src="https://github.com/user-attachments/assets/e91e4a15-fa5c-4adf-8370-03f4b3723b38" />

# Amazon S3 - Advanced
## Amazon S3- Moving between storage classes
- moving objects can be manual using edit storage class or automated using a lifecycle rules
<img width="910" height="720" alt="WhatsApp Image 2026-12-17 at 12 29 35" src="https://github.com/user-attachments/assets/01d27629-fecd-492c-bfdb-2965193f35d9" />

### Lifecycle Rules
- **Transition rules: configure objects to transition to another storage class after sometime, ex- move objects to Standard-IA class 60 days after creation.**
- **Expiration rules: configure objects to expire/delete after sometime, ex- access log files can be set to delete after 365 days.**

      - can be used to delete old versions of a file(if versioning is enabled)
      - can be used to delete incomplete multi- part uploads (after 2 weeks )

- rules can be created for certain prefix(ex- s3://my-bucket/mp3/*) and for certain objects Tags(ex- Department: Finance)

### Amazon S3- lifecycle rules: scenario- 1
- EC2 application creates thumbnails from images, these thumbnails can be easily re-created, and only need to kept for 60 days. The source images(uploaded on S3), should be immediately retrieved for these 60 days and afterwards user can wait up to 6 hours. design this!
- S3 source images: standard-GP, with lifecycle rules configuration to transition them to Glacier flexible retrieval after 60 days
- S3 thumbnails: one zone- IA, with lifecycle rules configuration to expire/delete them after 60 days

### Amazon S3- lifecycle rules: scenario- 2
- you should be able to recover your deleted S3 objects immediately for 30 days, although this happens rarely. After this time, up to 365 days, deleted objects should be recoverable within 48 hours
- *imp in order to get delete marker ie recoverability*: enable versioning: to have objects versions, so that "deleted objects" are hidden by a "delete marker" and can be recovered.
- transition the "non-current versions" of objects to Standard-IA
- transition these "non-current versions" of objects to Glacier Deep Archive

### Storage class analytics
- to improve lifecycle rules
- it helps you decide when to transition objects to the right storage class
- recommendations for Standard and Standard- IA(doesn't work for One-zone IA or glacier)
- .csv report is updated daily, 24-48 hours to start seeing data analysis

### *IMP* Amazon S3- REQUESTER PAYS
- In general, bucket owners pay for all storage cost and data transfer costs
- with *requester pays bucket*, the requester instead of the bucket owner pays the cost of the request ie network cost
- helpful when you want to share large datasets with other accounts
- **note:** the requester must be authenticated in AWS (for billing, its can't be anonymous)
<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/ce51ac3e-040e-4db3-8b31-d757840af831" />

### Amazon S3- EVENT NOTIFICATIONS
- S3: ObjectCreated, S3: ObjectRemoved, S3: ObjectRestore, S3: ObjectReplication
- object name filtering possible(*.jpg)
- use case: generate thumbnails of images in S3
- can create as many "S3 events" as desired
- s3 event notifications typically deliver events in seconds but can take 1 or minutes

# stateful web app: MyClothes.com
- shopping website with hundreads of users at the same time
- users should not loose their shopping cart, and have their details (address, etc) in database
- we need to scale, maintain horizontal scalability and keep our application website as stateless as possible
##
