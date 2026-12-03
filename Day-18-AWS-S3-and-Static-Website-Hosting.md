
# Day 18/77 – AWS S3 and Static Website Hosting

## Overview

Today, I learned about **Amazon S3 (Simple Storage Service)** and performed a hands-on lab to host a static website using an S3 bucket.

I explored S3 storage concepts, bucket configuration, versioning, encryption, access management, static website hosting, and AWS CLI commands.

**AWS Region:** `ap-south-1` (Asia Pacific – Mumbai)

---

## 1. Topics Covered

- Introduction to Amazon S3
- S3 Buckets, Objects and Object Keys
- S3 Storage Classes
- S3 Versioning
- S3 Encryption
- Bucket Policies and IAM Permissions
- Block Public Access
- Static Website Hosting
- Static vs Dynamic Websites
- AWS CLI commands for S3

---

## 2. Understanding Amazon S3

Amazon S3 is an object storage service provided by AWS. It allows us to store and retrieve data such as:

- Images and videos
- Documents and backup files
- Application logs
- Static website files
- Data used for analytics

### Important S3 Components

| Component | Description |
|---|---|
| Bucket | Container used to store objects |
| Object | File stored inside a bucket |
| Object Key | Unique name or path identifying an object |
| Region | AWS geographical location where the bucket is created |
| Versioning | Maintains multiple versions of an object |

---

## 3. S3 Storage Classes

Some commonly used S3 storage classes:

| Storage Class | Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing access patterns |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequently accessed, recreatable data |
| S3 Glacier Instant Retrieval | Archive data requiring immediate access |
| S3 Glacier Flexible Retrieval | Long-term archival |
| S3 Glacier Deep Archive | Long-term, rarely accessed archival |

---

## 4. Important S3 Features

### Versioning
- Maintains multiple versions of objects.
- Helps recover accidentally deleted or overwritten files.
- Can increase storage costs because previous versions are retained.

### Encryption
S3 supports encryption to protect stored data.

Examples:
- SSE-S3
- SSE-KMS
- SSE-C

### Block Public Access
- Helps prevent accidental public exposure of S3 data.
- Should remain enabled unless public access is intentionally required.

### Bucket Policy
Bucket policies are JSON-based resource policies used to control access to S3 buckets and their objects.

---

## 5. Hands-on Lab – Static Website Hosting

### Step 1: Create an S3 Bucket

- Open the AWS Management Console.
- Navigate to Amazon S3.
- Create a dedicated bucket.
- Select the Mumbai Region (`ap-south-1`).
- Complete bucket creation.

### Step 2: Enable Versioning

- Open the bucket.
- Navigate to Properties.
- Find Bucket Versioning.
- Enable versioning.

### Step 3: Create Website Files

Created two HTML files using Visual Studio Code.

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My AWS S3 Website</title>
</head>
<body>
    <h1>Welcome to My AWS S3 Static Website!</h1>
    <p>Hosted using Amazon S3.</p>
</body>
</html>
```

**error.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Error Page</title>
</head>
<body>
    <h1>404 - Page Not Found</h1>
    <p>The requested page could not be found.</p>
</body>
</html>
```

### Step 4: Upload Website Files

- Open the S3 bucket.
- Select Upload.
- Upload `index.html`.
- Upload `error.html`.

### Step 5: Enable Static Website Hosting

- Navigate to the Properties tab.
- Find Static Website Hosting.
- Select Enable.
- Choose Host a static website.
- Set the index document to `index.html`.
- Set the error document to `error.html`.
- Save the configuration.

### Step 6: Configure Public Access

For this dedicated learning lab:

- Reviewed Block Public Access settings.
- Configured the required public access settings.
- Applied a bucket policy allowing public read access to website objects.
- Tested the website using the S3 website endpoint.

**Important:** Public read access was used only for this learning exercise. Never expose sensitive files or production buckets publicly.

### Step 7: Test the Website

Opened the S3 static website endpoint in a browser and verified that the website loaded successfully.

---

## 6. AWS CLI Commands Practised

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

### List S3 Buckets

```bash
aws s3 ls
```

### Create an S3 Bucket

```bash
aws s3 mb s3://YOUR-UNIQUE-BUCKET-NAME --region ap-south-1
```

### Upload a File

```bash
aws s3 cp index.html s3://YOUR-UNIQUE-BUCKET-NAME/
```

### Synchronize Files

```bash
aws s3 sync ./website s3://YOUR-UNIQUE-BUCKET-NAME/
```

### Delete an Object

```bash
aws s3 rm s3://YOUR-UNIQUE-BUCKET-NAME/index.html
```

**Note:** Replace `YOUR-UNIQUE-BUCKET-NAME` with your actual bucket name before running these commands. AWS CLI must be installed and configured.

---

## 7. Static Website vs Dynamic Website

| Static Website | Dynamic Website |
|---|---|
| Displays fixed content | Content can change based on user interaction |
| Uses HTML, CSS and JavaScript | May use backend technologies |
| Can be hosted using S3 | Usually requires application hosting and backend services |
| No server-side processing in S3 website hosting | Supports server-side processing through backend services |

**Important:** S3 static website endpoints support HTTP, not HTTPS directly. CloudFront can be used in front of S3 to provide HTTPS.

---

## 8. Security and Cost Considerations

- Follow the principle of least privilege.
- Avoid unnecessary public bucket access.
- Enable appropriate encryption.
- Use versioning when recovery is required.
- Monitor storage and request costs.
- Remove unused lab resources.
- Remember that deleting an object in a versioned bucket may create a delete marker rather than permanently removing all versions.

---

## 9. Practical Checklist

- [x] Understood S3 buckets, objects and keys.
- [x] Explored S3 Storage Classes.
- [x] Understood S3 Versioning and Encryption.
- [x] Created a dedicated S3 bucket in `ap-south-1`.
- [x] Enabled bucket versioning.
- [x] Uploaded a test file.
- [x] Created `index.html` and `error.html`.
- [x] Uploaded both website files.
- [x] Enabled Static Website Hosting.
- [x] Configured public access and bucket policy for the lab.
- [x] Tested the website endpoint.
- [x] Practised AWS CLI S3 commands.
- [x] Reviewed S3 security and cost considerations.
- [x] Completed lab cleanup and restored public access settings.

---

## 10. Key Learnings

Through this practical session, I learned:

1. How Amazon S3 stores and manages objects.
2. How to configure an S3 bucket.
3. How versioning helps protect data.
4. How bucket policies control access.
5. How to host a static website using Amazon S3.
6. How to manage S3 resources using AWS CLI.
7. Why security and cost management are important in cloud environments.

---

## Learning Progress

| Detail | Status |
|---|---|
| Day | 18/77 |
| Topic | AWS S3 and Static Website Hosting |
| Practical Tasks | Completed |
| Knowledge Test | 10/10 |
| Overall Progress | 18/77 – 23.38% |
| Status | Completed |

## What's Next?

**Day 19 – AWS Load Balancer and Auto Scaling**

Next, I will explore how AWS distributes incoming traffic across multiple targets and automatically adjusts application capacity based on demand.

---

#DevOps #AWS #AmazonS3 #CloudComputing #AWSLearning #CloudEngineering #DevOpsJourney #100DaysOfDevOps
