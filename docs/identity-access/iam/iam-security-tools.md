# IAM Security Tools

## 📖 Overview

AWS IAM provides tools to help administrators review user credentials, examine permissions, and identify opportunities to improve account security.

Two important tools are:

- **IAM Credentials Report**
- **IAM Access Advisor**

---

## 1. IAM Credentials Report

### Definition

The IAM Credentials Report is an **account-level report** that lists the users in an AWS account and the status of their various credentials.

### What It Helps You Review

The report can help administrators audit credentials and identify potential security issues.

Examples include reviewing:

- Whether users have console passwords.
- Whether access keys exist and their status.
- Credential rotation and age information.
- Whether MFA is enabled for users.

### When to Use It

Use the Credentials Report when you want to review credential-related security information across the account.

**Exam keyword:** Account-level credential audit.

---

## 2. IAM Access Advisor

### Definition

IAM Access Advisor shows the AWS services for which an IAM identity has permissions and when those services were last accessed.

### What It Helps You Review

Access Advisor helps administrators understand service access activity and identify permissions that may no longer be needed.

For example, a user may have permissions for EC2, S3, and DynamoDB but have not accessed DynamoDB for a long time.

An administrator can investigate whether the DynamoDB permissions are still required before making any changes.

### When to Use It

Use Access Advisor when reviewing an identity's service permissions and access activity to help apply the Principle of Least Privilege.

**Exam keyword:** Service permissions and last-accessed information.

---

## ⚖️ Credentials Report vs Access Advisor

| Feature | Credentials Report | Access Advisor |
|---|---|---|
| Scope | Account-level | User/identity-level review |
| Main focus | Credential status | Service permissions and access activity |
| Helps answer | What is the status of users' credentials? | Which services have permissions, and when were they last accessed? |
| Security benefit | Supports credential auditing | Helps identify potentially unnecessary permissions |

---

## 🎯 SAA-C03 Exam Tips

- **Account-wide credential audit** → IAM Credentials Report.
- **Review services an identity can access and last-accessed information** → IAM Access Advisor.
- Access Advisor can support the Principle of Least Privilege.
- Do not assume that a permission has been used just because it has been granted.

---

## ⚠️ Common Mistakes

### ❌ Confusing the two tools

The Credentials Report focuses on credential status. Access Advisor focuses on service permissions and access activity.

### ❌ Automatically removing unused permissions

Before removing permissions, verify that they are genuinely unnecessary. A service may be accessed infrequently but still be required for a critical task.

---

## 🧠 Interview Insight

**Question:** How would you identify IAM permissions that may no longer be needed?

**Answer:** I would review the identity's permissions and use IAM Access Advisor's last-accessed information to identify potentially unused service permissions. I would validate the business requirements before removing anything.

---

## 🔗 Knowledge Connections

- IAM Users
- IAM Policies
- Principle of Least Privilege
- IAM Credentials Report
- IAM Access Advisor

---

## 🚀 30-Second Revision

- Credentials Report = account-level credential audit.
- Access Advisor = service permissions and last-accessed information.
- Access Advisor helps identify potentially unnecessary permissions.
- Always validate before removing permissions.

---

## 📝 Personal Notes

- Remember: **Credentials Report = credentials; Access Advisor = access.**
- Use both tools as part of an IAM security review.