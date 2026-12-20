# IAM Roles

## 📖 Definition

An **IAM Role** is an identity that provides temporary permissions to whoever or whatever assumes the role.

Unlike an IAM User, a role is not permanently associated with a specific person.

Roles are commonly used to give **AWS services** permission to perform actions on your behalf.

---

## ⭐ Key Facts

- Roles do not have permanent credentials such as a username and password.
- A role is **assumed** by an entity that needs its permissions.
- Roles provide temporary security credentials.
- AWS services can assume roles to access other AWS services.
- Roles can be assumed by:
  - AWS services
  - IAM Users
  - Applications
  - Other AWS accounts

---

## 🏗 Example: EC2 Accessing S3

Imagine an EC2 instance needs to read files from an S3 bucket.

### ❌ Poor Approach

Store an IAM User's access keys inside the EC2 instance.

```text
EC2
 │
 └── IAM User Access Keys
             │
             ▼
        Amazon S3
```

### ✅ Better Approach

Attach an IAM Role to the EC2 instance.

```text
EC2 Instance
      │
      ▼
   IAM Role
      │
      ▼
   IAM Policy
      │
      ▼
  Amazon S3
```

---

## 🔐 Role Components

An IAM Role is associated with two important concepts:

```text
IAM Role
   │
   ├── Trust Policy
   │      └── Who can assume the role?
   │
   └── Permissions Policy
          └── What can the role do?
```

---

## 💡 Why It Matters

IAM Roles allow applications and AWS services to access resources without embedding long-term credentials in application code or configuration files.

This improves:
- Security
- Credential management
- Automation
- Scalability

---

## ☁️ Common AWS Service Roles

AWS services commonly use IAM Roles to access other AWS resources.

Example 1: An EC2 instance can assume a role to access services such as
- Amazon S3
- Amazon DynamoDB
- CloudWatch

Example 2: A Lambda function can assume a role to access other AWS services
- CloudWatch Logs
- DynamoDB

Example 3: CloudFormation can use an IAM Role to obtain the permissions required to create and manage AWS resources.

---

## 🎯 SAA-C03 Exam Tips

Remember the fundamental distinction:

-----------------------------
IAM User
    ↓
Long-term identity
    ↓
Usually represents a person
-----------------------------
IAM Role
    ↓
Assumed identity
    ↓
Provides temporary credentials
------------------------------

If an exam question says:
- "An application running on EC2 needs access to S3 without storing access keys."
Think:
- IAM Role attached to the EC2 instance

---

## ⚠️ Common Mistakes

❌ Storing IAM User access keys in EC2
    - Avoid using long-term IAM User credentials for applications running on AWS.
    - Use an IAM Role instead.

❌ Thinking a Role belongs permanently to one person
    - A role can be assumed by different trusted entities depending on its trust policy.

❌ Confusing Trust Policy and Permissions Policy

---

## 🧠 Interview Insight

**Question:**

Why would you use an IAM Role instead of storing AWS access keys in an EC2 instance?

**Answer:**

An IAM Role provides temporary credentials to the EC2 instance, avoiding the need to store long-term access keys on the instance. This reduces credential-management and security risks.

---

## 🔗 Knowledge Connections

IAM Roles connect directly to:

- IAM Policies
- EC2
- Lambda
- CloudFormation
- STS
- Cross-account access
- Temporary credentials

---

## 🚀 30-Second Revision

✔ Role = Identity that can be assumed.

✔ Roles provide temporary credentials.

✔ AWS services commonly assume roles.

✔ EC2 → IAM Role → S3 is a common pattern.

✔ Trust Policy = Who can assume the role?

✔ Permissions Policy = What can the role do?

✔ Prefer roles over storing long-term access keys in applications.

---

## 📝 Ryan's Notes

- Think: User = who I am; Role = identity I assume.
- For AWS services accessing other AWS services, think IAM Role.
- EC2 + S3 access → IAM Role.