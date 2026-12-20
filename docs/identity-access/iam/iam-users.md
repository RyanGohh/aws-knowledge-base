# IAM Users

## 📖 Definition

An **IAM User** represents an individual person or application that needs to interact with AWS resources.

Each IAM User has its own set of credentials and permissions.

AWS recommends creating **one IAM User per person**, rather than sharing accounts.

---

## ⭐ Key Facts

- Represents a single identity.
- Has unique credentials.
- Can authenticate using:
  - Username & Password (AWS Management Console)
  - Access Keys (CLI / SDK)
- Can belong to multiple IAM Groups.
- Can have permissions attached directly or inherited from Groups.

---

## 🏗 Example

Company

```
AWS Account
│
├── Ryan (IAM User)
├── Alice (IAM User)
├── John (IAM User)
└── Sarah (IAM User)
```

Each employee has their own IAM User.

This allows AWS to identify exactly who performed each action.

---

## 💡 Why It Matters

Using individual IAM Users provides:

- Accountability
- Better auditing
- Improved security
- Easier permission management

If everyone shares the same account, AWS CloudTrail cannot accurately identify who performed an action.

---

## 🌍 Real-World Example

Imagine your company has five cloud engineers.

❌ Bad Practice

Everyone logs in using the same account.

Problems:

- No accountability
- Difficult auditing
- Security risk
- Shared passwords

✅ Best Practice

Each engineer receives their own IAM User.

Permissions are assigned based on job responsibilities.

---

## 🎯 SAA-C03 Exam Tips

Remember:

One Person

↓

One IAM User

Groups are used to manage permissions for multiple users.

---

## ⚠️ Common Mistakes

❌ Sharing IAM User accounts.

❌ Giving AdministratorAccess to every IAM User.

❌ Creating multiple IAM Users for the same person.

---

## 🧠 Interview Insight

**Question**

Why shouldn't multiple employees share the same IAM User?

**Answer**

Because AWS auditing services such as CloudTrail record actions performed by an IAM User. Sharing accounts makes it impossible to determine who performed a specific action.

---

## 🔗 Knowledge Connections

This topic connects to:

- IAM Groups
- IAM Policies
- CloudTrail
- MFA

---

## 🚀 30-Second Revision

✔ One IAM User per person.

✔ Unique credentials.

✔ Can belong to multiple Groups.

✔ Can have direct or inherited permissions.

✔ Never share IAM User accounts.

---

## 📝 Ryan's Notes

(Add your own reminders here.)