# IAM Overview

## 📖 What is IAM?

AWS Identity and Access Management (IAM) is a global AWS service that allows you to securely manage authentication and authorization for your AWS account.

IAM determines:

- Who can access AWS resources.
- What actions they can perform.
- Which resources they can access.

---

## ⭐ Key Concepts

IAM provides:

- Users
- User Groups
- Roles
- Policies

These four building blocks form the foundation of access control in AWS.

---

## 🔐 Authentication vs Authorization

Authentication

"Who are you?"

Example:

Logging in with a username and password.

---

Authorization

"What are you allowed to do?"

Example:

Can this user start an EC2 instance?

---

## 🌍 Why is IAM Global?

IAM is a global service because identities should work consistently across all AWS Regions.

Once an IAM user is created, the same identity can be used to access resources in any Region, provided the required permissions are granted.

---

## 🎯 SAA-C03 Exam Tips

Remember:

IAM = Global

EC2 = Regional

S3 Bucket = Regional

CloudFront = Global

---

## ⚠️ Common Mistakes

❌ Confusing authentication with authorization.

❌ Thinking IAM is Regional.

❌ Giving every user AdministratorAccess.

---

## 🚀 30-Second Revision

✔ IAM manages identities.

✔ IAM manages permissions.

✔ IAM is Global.

✔ Authentication = Identity.

✔ Authorization = Permissions.