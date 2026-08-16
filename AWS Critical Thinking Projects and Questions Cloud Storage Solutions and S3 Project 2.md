# AWS Critical Thinking

## Cloud Storage Solutions and Amazon S3

**Student Name:** Samuel Adesanya

**Course:** DevOps / Cloud Computing

**Project:** AWS Critical Thinking

**Topic:** Cloud Storage Solutions and Amazon S3

**Date:** August 2026

---

# Table of Contents

1. Introduction to Cloud Storage
2. Types of Cloud Storage
3. Amazon S3
4. Key Features of Amazon S3
5. Amazon S3 vs Google Cloud Storage vs Azure Blob Storage
6. Benefits of Amazon S3
7. Integration with Other AWS Services
8. Amazon S3 Best Practices
9. Storage Solution for a Large E-Commerce Website
10. Security Strategy for 30 Internal Videos
11. Disaster Recovery Plan
12. Recommended Architecture
13. Screenshots
14. Conclusion
15. References

---

# 1. Introduction to Cloud Storage

Cloud storage is a method of storing data on remote servers that are managed by a cloud provider instead of storing everything on a local computer or physical server.

Cloud storage allows organizations to store, access, protect, and manage their data through the internet. It is useful because organizations do not have to purchase and maintain large amounts of physical storage hardware.

Cloud storage can also scale as the amount of data increases. This makes it useful for applications such as websites, e-commerce platforms, mobile applications, backups, video storage, and data analytics.

The three major types of cloud storage are:

* Block storage
* File storage
* Object storage

---

# 2. Types of Cloud Storage

## 2.1 Block Storage

Block storage divides data into blocks and stores the blocks separately. It is commonly used with virtual machines and databases because applications can access individual blocks quickly.

An example is Amazon Elastic Block Store (Amazon EBS).

Block storage is suitable for:

* Operating system disks
* Databases
* Virtual machines
* Applications that require low-latency storage

---

## 2.2 File Storage

File storage organizes data into files and directories. Users and applications can access the files through a file system.

Examples include Amazon Elastic File System (Amazon EFS) and Amazon FSx.

File storage is useful when several servers need to access the same files.

Examples include:

* Shared application files
* Content management systems
* Shared directories
* Applications requiring traditional file-system access

---

## 2.3 Object Storage

Object storage stores data as objects inside containers called buckets.

Each object contains:

* The actual data
* Metadata
* A unique identifier or key

Object storage is suitable for large amounts of unstructured data such as images, videos, documents, backups, and website assets.

Amazon S3 is an example of object storage. AWS describes S3 as a scalable object storage service designed to store and retrieve virtually any amount of data.

---

# 3. Amazon S3

Amazon Simple Storage Service, commonly called Amazon S3, is an object storage service provided by Amazon Web Services.

S3 allows users and applications to upload, store, retrieve, and manage objects through buckets.

For example, an e-commerce website could use an S3 bucket to store:

* Product images
* Product videos
* User-uploaded images
* Documents
* Backups
* Static website files

Amazon S3 is designed to provide high durability, availability, scalability, security, and performance.

---

# 4. Key Features of Amazon S3

## 4.1 Durability

Durability refers to how well a storage service protects data from being permanently lost.

Amazon S3 is designed for **99.999999999% durability**, commonly called "11 nines" of durability.

S3 Standard stores data redundantly across at least three Availability Zones within an AWS Region.

This makes S3 suitable for important business data.

---

## 4.2 Availability

Availability describes how accessible the stored data is when users need it.

S3 Standard is designed for **99.99% availability**.

For a website, this means that product images, documents, and other assets stored in S3 can remain highly available without the company managing physical storage servers.

---

## 4.3 Scalability

Amazon S3 can automatically scale as the amount of stored data and number of requests increase.

AWS documentation explains that applications can achieve thousands of requests per second and that S3 automatically scales to high request rates.

This is important for e-commerce websites because traffic can increase significantly during:

* Sales
* Promotions
* Holidays
* Product launches
* Special events

---

## 4.4 Security

S3 provides several security features, including:

* IAM permissions
* Bucket policies
* Encryption
* Access logging
* CloudTrail auditing
* Versioning
* Object Lock
* Block Public Access

S3 buckets can be controlled using IAM and resource-based bucket policies.

S3 also automatically encrypts new objects using server-side encryption with Amazon S3 managed keys (SSE-S3) by default.

---

# 5. Amazon S3 vs Google Cloud Storage vs Azure Blob Storage

Amazon S3, Google Cloud Storage, and Microsoft Azure Blob Storage are all object storage services.

| Feature              | Amazon S3               | Google Cloud Storage   | Azure Blob Storage      |
| -------------------- | ----------------------- | ---------------------- | ----------------------- |
| Cloud provider       | AWS                     | Google Cloud           | Microsoft Azure         |
| Storage type         | Object                  | Object                 | Object                  |
| Container            | Bucket                  | Bucket                 | Container               |
| Main use             | General object storage  | General object storage | Large unstructured data |
| Scalability          | Very high               | Very high              | Very high               |
| Encryption           | Supported by default    | Supported              | Supported               |
| Lifecycle management | Supported               | Supported              | Supported               |
| Versioning           | Supported               | Supported              | Supported               |
| CDN integration      | CloudFront              | Cloud CDN              | Azure CDN / Front Door  |
| IAM/security         | IAM and bucket policies | Google Cloud IAM       | Microsoft Entra ID/RBAC |

Google Cloud Storage stores objects in buckets and is designed as a scalable managed storage service.

Azure Blob Storage is Microsoft's object storage solution and is designed for massive amounts of unstructured data, including documents, images, videos, backups, and archives.

The biggest practical difference is the cloud ecosystem surrounding each service. Amazon S3 is especially convenient when the application already uses AWS services such as EC2, CloudFront, Lambda, IAM, CloudTrail, and AWS Backup.

---

# 6. Benefits of Using Amazon S3

## 6.1 Cost-Effectiveness

S3 uses a pay-as-you-go model. Instead of purchasing physical storage hardware, an organization pays for the storage and requests it uses.

S3 also provides different storage classes for different access patterns.

Examples include:

* S3 Standard
* S3 Intelligent-Tiering
* S3 Standard-IA
* S3 Glacier Instant Retrieval
* S3 Glacier Flexible Retrieval
* S3 Glacier Deep Archive

For example, S3 Standard is suitable for frequently accessed data, while Glacier storage classes can be used for long-term archival data.

---

## 6.2 Ease of Use

S3 can be managed through:

* AWS Management Console
* AWS CLI
* AWS SDKs
* APIs
* Infrastructure-as-Code tools

This makes it easy for developers and DevOps engineers to integrate storage into applications and deployment processes.

---

## 6.3 Flexibility

S3 can store many types of files and data.

Examples include:

* JPG images
* PNG images
* MP4 videos
* PDF documents
* ZIP files
* Application backups
* Logs
* Data lake files

This flexibility makes S3 useful for many different applications.

---

# 7. Integration with Other AWS Services

One major advantage of S3 is its integration with other AWS services.

## 7.1 IAM

AWS Identity and Access Management (IAM) controls who can access S3 resources.

For example, an EC2 application can be given an IAM role that allows it to upload product images to an S3 bucket without storing AWS access keys inside the application.

The principle of least privilege should be used so that applications receive only the permissions they actually need.

---

## 7.2 S3 Bucket Policies

Bucket policies are resource-based policies that control access to buckets and their objects.

For example, a bucket policy can allow a specific AWS service to access objects while denying access to everyone else.

AWS documents bucket policies as a method of granting or denying permissions to S3 resources.

---

## 7.3 Amazon EC2

Amazon EC2 provides virtual servers.

An EC2-based application can upload files to S3 or retrieve files from S3.

For example:

```text
Customer
   |
   v
EC2 Application
   |
   v
Amazon S3
   |
   v
Product Images / Videos
```

This allows application servers to focus on processing requests instead of storing large amounts of static data locally.

---

## 7.4 Amazon CloudFront

Amazon CloudFront can distribute files stored in S3 through a content delivery network.

Instead of every customer requesting files directly from S3, CloudFront can cache frequently requested content closer to users.

This is useful for:

* Product images
* Videos
* CSS files
* JavaScript files
* Static website content

AWS also supports restricting S3 access so that content is accessed through CloudFront using Origin Access Control.

---

## 7.5 AWS Lambda

AWS Lambda can respond to S3 events.

For example:

```text
User uploads image
       |
       v
Amazon S3
       |
       v
S3 Event
       |
       v
AWS Lambda
       |
       v
Image Processing
```

A Lambda function could automatically resize a product image after it is uploaded.

This can reduce the need to manually process files.

---

# 8. Amazon S3 Best Practices

## 8.1 Enable Encryption

Sensitive data should be encrypted at rest.

S3 provides server-side encryption automatically for new object uploads. For more sensitive workloads, organizations can also use AWS Key Management Service (AWS KMS) with customer-managed keys.

---

## 8.2 Use Least-Privilege Access

Users and applications should only receive the permissions they need.

For example, an application that only uploads product images should not automatically receive permission to delete the entire bucket.

---

## 8.3 Block Unnecessary Public Access

S3 buckets should remain private unless there is a clear business reason to make content public.

For an e-commerce website, a better architecture is often:

```text
Customer
   |
   v
CloudFront
   |
   v
Private S3 Bucket
```

This prevents customers from directly accessing the S3 bucket.

---

## 8.4 Enable Versioning

Versioning keeps previous versions of objects.

If an important file is accidentally deleted or overwritten, an earlier version can be recovered.

AWS recommends S3 Versioning as one of the mechanisms for recovering from unintended actions and application failures.

---

## 8.5 Use Lifecycle Policies

Lifecycle policies automatically move or delete objects based on rules.

For example:

```text
0–30 days       → S3 Standard
31–90 days      → S3 Standard-IA
91+ days        → Glacier
```

This can reduce storage costs for data that is no longer accessed frequently.

---

## 8.6 Monitor and Audit Access

Amazon CloudTrail can record S3 API activity, while other AWS monitoring tools can be used to monitor the environment.

Monitoring helps identify:

* Unauthorized access
* Unusual activity
* Failed requests
* Accidental deletions
* Configuration changes

---

# 9. Storage Solution for a Large E-Commerce Website

## Problem

Imagine an e-commerce website with thousands of products.

Each product may contain:

* Multiple images
* Product videos
* User manuals
* Marketing documents
* Promotional banners

If these large assets are stored directly on the application server, the server can run out of disk space.

Large files can also increase the workload on the application server and affect website performance.

---

# Recommended Solution

I recommend using **Amazon S3 for object storage combined with Amazon CloudFront for content delivery**.

The proposed architecture is:

```text
                         Customers
                             |
                             v
                      Amazon CloudFront
                             |
                             v
                     Private S3 Bucket
                       /     |      \
                      /      |       \
                 Images    Videos   Documents
                             |
                             v
                       Storage Classes
```

---

## Why S3?

### Scalability

S3 can automatically scale with the amount of data and number of requests.

This means the business does not need to continuously purchase larger disks when the number of products increases.

### Performance

CloudFront can cache frequently accessed content closer to customers.

This reduces repeated requests to the origin storage and improves content delivery.

### Cost

The company pays for the storage and requests it actually uses.

Older and less frequently accessed assets can be moved to cheaper storage classes using lifecycle policies.

### Ease of Management

The application servers do not need to manage large collections of product images and videos.

The storage system is separated from the application infrastructure.

---

# 10. Security Strategy for 30 Internal Videos

Suppose a company has 30 internal training videos that should only be available to authorized employees.

The videos should not be publicly accessible.

## 10.1 Storage Design

Create a private S3 bucket:

```text
internal-training-videos
        |
        ├── video-01.mp4
        ├── video-02.mp4
        ├── video-03.mp4
        ├── ...
        └── video-30.mp4
```

Public access should be blocked.

---

## 10.2 Encryption at Rest

Enable server-side encryption.

For a sensitive internal-video environment, I would use **SSE-KMS** so that encryption keys can be managed through AWS KMS.

This provides additional control over key usage and permissions.

---

## 10.3 Encryption in Transit

All communication with S3 should use HTTPS/TLS.

AWS recommends enforcing encrypted communication when accessing S3.

---

## 10.4 IAM Access Control

Create an IAM role for the application that provides only the required permissions.

For example:

```text
Video Application
       |
       v
IAM Role
       |
       v
S3 Bucket
       |
       v
Internal Videos
```

The role should not have unnecessary permissions such as deleting the entire bucket.

---

## 10.5 Bucket Policy

The S3 bucket policy should deny unauthorized access.

The bucket should not allow anonymous public access.

Only approved users, roles, or services should be able to retrieve the videos.

---

## 10.6 CloudFront

CloudFront can be placed in front of the S3 bucket.

The S3 bucket can remain private while CloudFront delivers the videos to authorized users.

AWS supports using Origin Access Control to restrict an S3 origin so that it can be accessed through the CloudFront distribution.

---

## 10.7 Monitoring

Monitoring should be enabled to detect suspicious activity.

The company should monitor:

* Successful downloads
* Failed access attempts
* Permission changes
* Bucket policy changes
* Unusual access patterns
* Object deletions

CloudTrail can record S3 API activity for auditing.

---

## 10.8 Versioning and Recovery

S3 Versioning should be enabled.

If a video is accidentally deleted or replaced, an earlier version can be recovered.

For highly sensitive videos, additional protection such as S3 Object Lock can also be considered.

---

# 11. Disaster Recovery Plan

A disaster recovery plan describes how an organization restores its application and data after a major failure.

Possible disasters include:

* Hardware failure
* Application failure
* Cyberattack
* Accidental deletion
* Data corruption
* Availability Zone failure
* Regional disaster
* Natural disaster

---

# 11.1 Define RPO and RTO

Two important disaster recovery measurements are:

### RPO – Recovery Point Objective

RPO defines how much data loss the organization can tolerate.

For example:

> RPO = 1 hour

This means the organization is prepared to potentially lose up to one hour of data.

### RTO – Recovery Time Objective

RTO defines how quickly the application needs to be restored.

For example:

> RTO = 2 hours

This means the application should be restored within approximately two hours.

AWS recommends defining recovery objectives before selecting a disaster recovery strategy.

---

# 11.2 Backup Strategy

Important data should be backed up regularly.

For example:

```text
Production Data
      |
      +----> Daily Backup
      |
      +----> Weekly Backup
      |
      +----> Cross-Region Backup
```

AWS Backup can be used to centrally manage backups and can copy backups across Regions for additional resilience.

---

# 11.3 Data Redundancy

The application should avoid depending on a single server.

A recommended design is:

```text
              Load Balancer
                   |
          +--------+--------+
          |                 |
          v                 v
       EC2-A              EC2-B
      AZ-1                 AZ-2
          |                 |
          +--------+--------+
                   |
                   v
              Amazon S3
```

Using multiple Availability Zones can protect an application from failures affecting one Availability Zone.

---

# 11.4 Cross-Region Recovery

For protection against a regional disaster, a second AWS Region can be used.

Example:

```text
                 Primary Region
                      |
              Production System
                      |
                Replication
                      |
                      v
                 DR Region
                      |
              Backup / Standby
```

AWS identifies several multi-Region disaster recovery strategies, including backup and restore, pilot light, warm standby, and active-active architectures.

---

# 11.5 Failover Procedure

If the primary Region becomes unavailable:

1. Detect the failure.
2. Confirm that the disaster is real.
3. Activate the recovery environment.
4. Restore or promote required data.
5. Redirect application traffic to the recovery environment.
6. Test the application.
7. Confirm that users can access the application.
8. Continue monitoring the recovery environment.
9. Restore the primary environment when it is safe.
10. Document the incident and improve the DR plan.

---

# 11.6 Disaster Recovery Strategy

For a medium-sized application, I recommend a **warm standby** strategy when the business requires faster recovery but cannot justify the cost of a fully active-active environment.

AWS describes warm standby as maintaining a scaled-down but functional version of the workload in a recovery Region.

This provides a balance between:

* Cost
* Recovery speed
* Complexity
* Availability

---

# 12. Recommended Overall Architecture

The complete architecture for the proposed solution is:

```text
                         USERS
                           |
                           v
                    Amazon CloudFront
                           |
                           v
                    Application Layer
                           |
                    Application Load
                        Balancer
                           |
             +-------------+-------------+
             |                           |
             v                           v
          EC2-A                       EC2-B
          AZ-1                        AZ-2
             |                           |
             +-------------+-------------+
                           |
                           v
                      Amazon S3
                           |
             +-------------+-------------+
             |                           |
             v                           v
       Product Assets              Internal Videos
             |                           |
             v                           v
      S3 Lifecycle                 SSE-KMS
             |                           |
             v                           v
       Archive Classes              CloudTrail
             |
             v
       AWS Backup / Replication
             |
             v
        DR Region
```

This architecture separates application computing from object storage.

It also provides:

* Scalability
* High durability
* Security
* Performance
* Cost optimization
* Disaster recovery
* Easier management

---

# 13. Screenshots

Screenshots should be added to the GitHub project to show practical evidence of the work.

## Screenshot 1 – AWS S3 Console

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/ae3c747c-063d-4d7c-a85b-69eb52766c25" />

---

## Screenshot 2 – S3 Bucket Permissions

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/936caa12-8c1e-4e52-bee3-d1fa4ccf813c" />

---

## Screenshot 3 – S3 Encryption

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/c1ce39bd-1ab2-4e1b-8b90-d547b8a4b939" />

---

## Screenshot 4 – S3 Lifecycle Configuration

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/547a7fa5-896f-4bdf-99ce-9548bd7e3354" />

---

## Screenshot 5 – AWS Architecture

<img width="1536" height="1024" alt="u" src="https://github.com/user-attachments/assets/9ab59c16-27ac-4982-863c-fe0020bf384e" />

---

# 14. Conclusion

Amazon S3 is a powerful object storage service that can be used to store large amounts of data without requiring an organization to manage physical storage infrastructure.

For a large e-commerce website, I recommend using Amazon S3 to store product images, videos, documents, and other large assets. Amazon CloudFront can then be used to deliver frequently accessed content efficiently to customers.

For the 30 internal videos, the S3 bucket should remain private and should use encryption, IAM permissions, bucket policies, HTTPS, monitoring, and versioning. For additional protection, CloudFront and AWS KMS can be used.

For disaster recovery, the application should use regular backups, redundancy across Availability Zones, and cross-Region recovery where required. The recovery design should be based on the organization's RPO, RTO, budget, and business requirements.

Overall, Amazon S3 provides a scalable, flexible, secure, and cost-effective solution for cloud storage.

---

# 15. References

1. Amazon Web Services. **Amazon S3 FAQs**.
   https://aws.amazon.com/s3/faqs/

2. Amazon Web Services. **Amazon S3 User Guide**.
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/

3. Amazon Web Services. **Data Protection in Amazon S3**.
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.html

4. Amazon Web Services. **Amazon S3 Performance Optimization**.
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html

5. Amazon Web Services. **Bucket Policies for Amazon S3**.
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html

6. Amazon Web Services. **Security Best Practices for Amazon S3**.
   https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html

7. Google Cloud. **Cloud Storage Overview**.
   https://docs.cloud.google.com/storage/docs/introduction

8. Microsoft. **Introduction to Azure Blob Storage**.
   https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction

9. Amazon Web Services. **AWS Well-Architected Framework – Disaster Recovery**.
   https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html

10. Amazon Web Services. **AWS Backup Resilience**.
    https://docs.aws.amazon.com/aws-backup/latest/devguide/disaster-recovery-resiliency.html
