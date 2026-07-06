# 🚀 Static Website Hosting on AWS S3

Host a static website using **Amazon S3 Static Website Hosting** with public access.

---

# 📌 Project Overview

This project demonstrates how to deploy a static website using **Amazon S3 Static Website Hosting**. The website consists of **HTML, CSS, and JavaScript** files and is publicly accessible through the S3 Website Endpoint.

---

# 📐 Architecture

```text
             User
               │
               ▼
         Web Browser
               │
               ▼
     Amazon S3 Bucket
 (Static Website Hosting)
               │
      ├── index.html
      ├── style.css
      └── script.js
```
![Create Bucket](architecture.png)
---

# 🛠 AWS Services Used

* Amazon S3
* AWS IAM
* AWS Management Console

---

# 📂 Project Structure

```text
Static-Website-Hosting-on-AWS-S3/
│
├── website/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── screenshots/
│   ├── 01-create-bucket.png
│   ├── 02-upload-files.png
│   ├── 03-enable-static-hosting.png
│   ├── 04-bucket-policy.png
│   ├── 05-public-access.png
│   ├── 06-website-endpoint.png
│   └── 07-output.png
│
├── architecture.png
├── README.md
```

---

# 📋 Prerequisites

* AWS Account
* IAM User
* Basic HTML
* Basic CSS
* Basic JavaScript
* Internet Connection

---

# 🚀 Step 1 - Login to AWS

1. Login to your AWS Console.
2. Search for **Amazon S3**.
3. Open the Amazon S3 Dashboard.

**Screenshot**


![Create Bucket](screenshots/bucket-dashboard.png)


---

# 🚀 Step 2 - Create an S3 Bucket

Click **Create Bucket** and configure the following settings:

| Setting             | Value                                     |
| ------------------- | ----------------------------------------- |
| Bucket Name         | mahesh-static-website-124               |
| Region              | Asia Pacific (Mumbai) - ap-south-1        |
| Object Ownership    | ACLs Disabled                             |
| Block Public Access | Disable (Uncheck Block All Public Access) |

Click **Create Bucket**.

**Screenshot**

![Create Bucket](screenshots/create-bucket1.png)
#
![Create Bucket](screenshots/create-bucket.png)

---

# 🚀 Step 3 - Upload Website Files

Open your bucket.

Click **Upload**.

Upload the following files:

* index.html
* style.css
* script.js

Click **Upload**.

**Screenshot**

![Upload Files](screenshots/upload-files.png)

---

# 🚀 Step 4 - Enable Static Website Hosting

Go to:

**Properties → Static Website Hosting → Edit**

Configure:

* Enable
* Host a static website
* Index document: **index.html**
* Error document: **error.html** (Optional)

Click **Save Changes**.

**Screenshot**

![Enable Static Website Hosting](screenshots/enable-static-hosting.png)

---

# 🚀 Step 5 - Configure Bucket Policy

Go to:

**Permissions → Bucket Policy → Edit**

Paste the following policy:

```json
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"PublicRead",
      "Effect":"Allow",
      "Principal":"*",
      "Action":"s3:GetObject",
      "Resource":"arn:aws:s3:::mahesh-static-website-124"
    }
  ]
}
```

Replace **YOUR-BUCKET-NAME** with your bucket name.

Click **Save Changes**.

**Screenshot**

![Bucket Policy](screenshots/bucket-policy.png)

---

# 🚀 Step 6 - Verify Public Access

Go to:

**Permissions**

Verify:

* Block Public Access = OFF
* Bucket Policy Added Successfully

**Screenshot**

![Public Access](screenshots/public-access.png)

---

# 🚀 Step 7 - Website Endpoint

Go to:

**Properties → Static Website Hosting**

Copy the Website Endpoint.

Example:

```text
http://mahesh-static-website-124.s3-website.ap-south-1.amazonaws.com
```

Open the URL in your browser.

**Screenshot**

![Website Endpoint](screenshots/website-endpoint.png)

---

# 🚀 Step 8 - Verify Website

Verify the following:

* ✅ Home Page Loads Successfully
* ✅ CSS Applied Successfully
* ✅ JavaScript Working
* ✅ Website Accessible Publicly

**Screenshot**

![Website Output](screenshots/output.png)
##
![Website Output](screenshots/output1.png)

---

# ✅ Verification Checklist

* ✅ S3 Bucket Created
* ✅ Website Files Uploaded
* ✅ Static Website Hosting Enabled
* ✅ Bucket Policy Configured
* ✅ Public Access Enabled
* ✅ Website Accessible
* ✅ CSS Working
* ✅ JavaScript Working

---

# 🎯 Skills Learned

* Amazon S3 Bucket Creation
* Static Website Hosting
* Object Upload
* Bucket Policy Configuration
* Public Access Management
* Website Deployment
* AWS IAM Basics
* AWS Security Basics

---

# 📄 Resume Point

Hosted a static website on Amazon S3 using Static Website Hosting, configured bucket policies for secure public access, deployed HTML, CSS, and JavaScript assets, and verified website accessibility through the S3 Website Endpoint.

---

# 👨‍💻 Author

**Mahesh Suryavanshi**


GitHub: https://github.com/maheshsuryavanshi24

LinkedIn: https://www.linkedin.com/in/mahesh-suryavanshi-840629383/

