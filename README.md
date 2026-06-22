
# 🌐 Hosting a Static Website Using AWS S3

A step-by-step guide to hosting a static website using **Amazon S3 (Simple Storage Service)** — a scalable, secure, and cost-effective object storage service provided by AWS.

---

## 📖 Overview

Amazon S3 allows you to host static websites without managing any servers. This makes it ideal for:

* Personal portfolios
* Landing pages
* Documentation websites
* Company information pages
* Static web applications

---

## 🔍 What is Amazon S3?

**Amazon S3 (Simple Storage Service)** is AWS's object storage service that offers:

* High durability (99.999999999%)
* High availability
* Scalability
* Security
* Cost-effective storage

Because S3 is serverless and globally accessible, it is an excellent choice for hosting static websites.

![Amazon S3 Overview](https://github.com/user-attachments/assets/109f2653-3a5e-45d4-980e-76707de55d0e)

---

## 🚀 Prerequisites

Before starting, ensure you have:

* An AWS account
* Static website files (`index.html`, CSS, JavaScript, images, etc.)
* Permission to create and manage S3 buckets

---

# 🛠️ Setup Guide

## Step 1: Create an S3 Bucket

1. Sign in to the AWS Management Console.
2. Navigate to **Amazon S3**.
3. Click **Create bucket**.
4. Enter a globally unique bucket name.
5. Select the AWS Region closest to your users.

![Create Bucket](https://github.com/user-attachments/assets/dc1b2324-48d4-49a7-b4c1-2618be2e68f7)

### ⚠️ Disable Block Public Access

To allow public access to your website:

* Uncheck **Block all public access**.
* Acknowledge the warning message.

![Disable Public Access](https://github.com/user-attachments/assets/e4102ead-495c-4cdf-9872-e11df0861a03)

Click **Create bucket**.

---

## Step 2: Upload Website Files

1. Open the bucket you created.
2. Navigate to the **Objects** tab.
3. Click **Upload**.
4. Upload all website files.

![Upload Files](https://github.com/user-attachments/assets/7bba5898-4176-44a1-8eba-a8f936beb6e1)

### Required File

Make sure your project contains:

```text
index.html
```

This file serves as the default entry point of your website.

---

## Step 3: Configure Bucket Policy

To make the website publicly accessible:

1. Go to the **Permissions** tab.
2. Locate **Bucket Policy**.
3. Paste the following policy and replace `<BUCKET_NAME>` with your bucket name.

### Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<BUCKET_NAME>/*"
    }
  ]
}
```

💡 You can also generate policies using the AWS Policy Generator.

![Policy Generator](https://github.com/user-attachments/assets/d1b634c0-92bd-4a3b-94e9-23831a7ee8db)

Paste the policy and click **Save Changes**.

![Bucket Policy](https://github.com/user-attachments/assets/e2772a6c-daf9-4750-afb0-110ada5f7f71)

---

## Step 4: Enable Static Website Hosting

1. Open the **Properties** tab.
2. Scroll to **Static Website Hosting**.
3. Click **Edit**.

![Static Website Hosting](https://github.com/user-attachments/assets/74160959-e67a-471d-ad57-effefcbb48be)

### Configuration

* Enable **Static Website Hosting**
* Index Document:

  ```text
  index.html
  ```
* Error Document (Optional):

  ```text
  error.html
  ```

![Hosting Configuration](https://github.com/user-attachments/assets/66b2d43a-76df-4cc3-9d65-ef01f3d0450b)

Click **Save Changes**.

---

## Step 5: Access Your Website

After enabling static website hosting, AWS generates a website endpoint URL.

You can find it under:

```text
Bucket → Properties → Static Website Hosting
```

![Website Endpoint](https://github.com/user-attachments/assets/82568618-8a94-4ae2-96ee-5f921ae84f3f)

Open the endpoint URL in your browser to view your website.

---

## 🎉 Final Result

Your static website is now live on Amazon S3.

Benefits include:

✅ Serverless Hosting
✅ High Availability
✅ Low Cost
✅ Easy Deployment
✅ AWS Scalability

![Final Output](https://github.com/user-attachments/assets/62f7a44e-a338-4510-b43f-be5f79735760)

---

## 💡 Best Practices

### Use Version Control

Store your website source code in GitHub or another version control system.

### Enable CloudFront

Use Amazon CloudFront for:

* Faster global content delivery
* HTTPS support
* Improved performance

### Enable Logging

Turn on S3 access logging for monitoring and auditing.

### Configure Lifecycle Policies

Automatically archive or delete old files to reduce storage costs.

---

## 📂 Project Structure Example

```text
website/
├── index.html
├── error.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── images/
```

---

## 📚 Useful Resources

* AWS S3 Documentation
  https://docs.aws.amazon.com/s3/

* AWS Policy Generator
  https://awspolicygen.s3.amazonaws.com/policygen.html

* Static Website Hosting Guide
  https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html

---


