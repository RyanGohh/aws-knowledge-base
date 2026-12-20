# IAM Policies

## 📖 Definition

An **IAM Policy** is a JSON document that defines permissions for AWS resources.

A policy specifies what actions are allowed or denied and under what conditions.

Policies are used to control access to AWS resources.

---

## ⭐ Key Facts

- IAM policies are written in JSON.
- Policies define permissions.
- Policies can explicitly **Allow** or **Deny** actions.
- Policies can be attached to IAM identities such as:
  - Users
  - Groups
  - Roles
- Policies can also be attached directly to certain AWS resources through resource-based policies.
- AWS recommends following the **Principle of Least Privilege**.

---

# 🧩 Policy Structure

A typical IAM policy contains:

```text
Policy
│
├── Version
├── Id                (Optional)
└── Statement
      │
      ├── Sid         (Optional)
      ├── Effect
      ├── Principal   (Resource-based policies)
      ├── Action
      ├── Resource
      └── Condition   (Optional)
```

---

## `Version`

Specifies the version of the policy language.

For standard IAM policies, you will commonly see:

```json
"Version": "2012-10-17"
```

---

## `Id`

An optional identifier for the policy.

```json
"Id": "ExamplePolicy"
```

---

## `Statement`

Contains one or more individual permission statements.

This is the main component of the policy.

```json
"Statement": [
    {
        ...
    }
]
```

---

## `Sid`

An optional identifier for an individual statement.

```json
"Sid": "AllowS3Read"
```

It can make individual statements easier to identify.

---

## `Effect`

Specifies whether the statement allows or denies an action.

Possible values:

```text
Allow
Deny
```

Example:

```json
"Effect": "Allow"
```

---

## `Principal`

Specifies **who** is allowed or denied access.

`Principal` is primarily used in **resource-based policies**.

Example:

```json
"Principal": {
    "AWS": "arn:aws:iam::123456789012:user/Ryan"
}
```

---

## `Action`

Specifies the AWS API actions that the policy allows or denies.

Example:

```json
"Action": [
    "s3:GetObject",
    "s3:PutObject"
]
```

Think:

> **Action = What can they do?**

---

## `Resource`

Specifies the AWS resources to which the policy applies.

Example:

```json
"Resource": "arn:aws:s3:::my-bucket/*"
```

Think:

> **Resource = What can they do it to?**

---

## `Condition`

An optional section that specifies conditions under which the policy applies.

Example conditions can restrict access based on factors such as:

- Source IP
- Requested Region
- MFA status
- Resource tags

Think:

> **Condition = Under what circumstances?**

---

# 🏗 Example Policy

The following policy allows a user to list an S3 bucket:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowS3List",
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::my-bucket"
        }
    ]
}
```

Read it from left to right:

```text
Effect
  ↓
Allow

Action
  ↓
s3:ListBucket

Resource
  ↓
my-bucket
```

In other words:

> Allow the specified action on the specified resource.

---

# 🔐 Principle of Least Privilege

AWS recommends granting only the permissions required to perform a task.

### ❌ Poor Practice

Give a developer:

```text
AdministratorAccess
```

when they only need to read objects from one S3 bucket.

### ✅ Better Practice

Grant only:

```text
s3:GetObject
```

on the required bucket/object resources.

The goal is:

> **Minimum permissions required to perform the required task.**

---

# 📎 Policy Types

## Identity-Based Policies

Policies attached to IAM identities.

Examples:

```text
IAM User
IAM Group
IAM Role
```

These policies define what the identity can do.

---

## Resource-Based Policies

Policies attached directly to supported AWS resources.

Examples include:

```text
S3 Bucket Policy
SNS Topic Policy
SQS Queue Policy
Lambda Resource Policy
```

These policies can specify a `Principal`.

We'll cover resource-based policies in more detail later.

---

# 📌 Inline vs Managed Policies

## Inline Policy

A policy embedded directly into a single identity.

```text
IAM User
   │
   └── Inline Policy
```

The policy has a one-to-one relationship with that identity.

---

## Managed Policy

A standalone policy that can be attached to multiple identities.

```text
          Managed Policy
          /     |      \
         /      |       \
      User    Group    Role
```

Managed policies are generally easier to reuse and manage at scale.

---

# 🎯 SAA-C03 Exam Tips

Remember these relationships:

```text
User
Group
Role
  ↓
Identity-Based Policy
  ↓
What can this identity do?
```

And:

```text
AWS Resource
      ↓
Resource-Based Policy
      ↓
Principal
      ↓
Who can access this resource?
```

### Policy evaluation

A key rule to remember:

> **An explicit Deny overrides an Allow.**

For example:

```text
Allow S3 access
       +
Explicit Deny S3 access
       ↓
      DENY
```

This becomes particularly important when you start studying more advanced IAM scenarios.

---

# ⚠️ Common Mistakes

❌ Thinking `Principal` is required in every IAM policy.

❌ Thinking an `Allow` always grants access.

An explicit `Deny` takes precedence.

❌ Giving users more permissions than necessary.

❌ Confusing `Action` and `Resource`.

Remember:

```text
Action   = What can I do?
Resource = What can I do it to?
```

---

# 🧠 Interview Insight

**Question:**

What is the Principle of Least Privilege?

**Answer:**

It means granting an identity only the permissions required to perform its intended tasks, rather than granting broad permissions that are unnecessary.

---

# 🔗 Knowledge Connections

IAM Policies connect directly to:

- IAM Users
- IAM Groups
- IAM Roles
- Resource-Based Policies
- IAM Conditions
- S3 Bucket Policies
- AWS Organizations SCPs

---

# 🚀 30-Second Revision

```text
Policy = Permission document

Effect    → Allow / Deny
Action    → What?
Resource  → What resource?
Principal → Who? (resource-based)
Condition → Under what circumstances?
```

Remember:

> **Explicit Deny > Allow**

And:

> **Least Privilege = Only give the permissions that are actually required.**

---

# 📝 Ryan's Notes

- `Action` = what the identity can do.
- `Resource` = what the action applies to.
- `Principal` = who gets access in a resource-based policy.
- Explicit Deny overrides Allow.
- Don't confuse inline policies with managed policies.