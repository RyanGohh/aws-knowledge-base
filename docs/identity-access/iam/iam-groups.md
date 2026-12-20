# IAM Groups

## 📖 Definition

An **IAM Group** is a collection of IAM Users that allows permissions to be managed for multiple users at once.

Instead of attaching the same permissions individually to every user, permissions can be assigned to a group. Users who belong to that group inherit the group's permissions.

---

## ⭐ Key Facts

- Groups contain **IAM Users**.
- Groups **cannot contain other groups**.
- A user does not have to belong to a group.
- A user can belong to **multiple groups**.
- Permissions can be assigned to a group using IAM policies.
- Users in a group receive the permissions granted by the group's policies.

---

## 🏗 Example

```text
AWS Account
│
├── Developers Group
│   ├── Ryan
│   ├── Alice
│   └── John
│
└── Operations Group
    ├── Sarah
    └── David
```

For example, the `Developers` group could have permissions to:

- Launch and manage EC2 instances
- Read objects from specific S3 buckets
- View CloudWatch metrics

All users in the `Developers` group receive those permissions.

---

## 💡 Why Use Groups?

Groups make permission management easier.

### Without Groups

```text
Ryan   → EC2 permissions
Alice  → EC2 permissions
John   → EC2 permissions
Sarah  → EC2 permissions
```

If the permission needs to change, each user may need to be updated individually.

### With Groups

```text
Developers Group
       │
       ├── Ryan
       ├── Alice
       └── John

       ↓

   EC2 Permissions
```

The permission can be managed at the group level.

---

## 👥 Users Can Belong to Multiple Groups

A user can belong to more than one group.

For example:

```text
Ryan
 │
 ├── Developers
 │      └── EC2 permissions
 │
 └── Security
        └── Security-related permissions
```

Ryan receives permissions from both groups.

This allows groups to represent different job responsibilities or permission sets.

---

## ⚠️ Important Limitation

Groups can contain **users only**.

```text
Group
├── User ✅
├── User ✅
└── Group ❌
```

You cannot create nested IAM Groups.

---

## 🎯 SAA-C03 Exam Tips

Remember:

> **User → Group → Policy → Permissions**

If multiple IAM Users require the same permissions, think about using an **IAM Group** rather than attaching identical policies individually to every user.

Also remember:

- One user → multiple groups ✅
- One group → multiple users ✅
- Group → another group ❌

---

## ⚠️ Common Mistakes

❌ Thinking a group is an identity.

A group is a collection of users used for permission management.

❌ Thinking users must belong to a group.

Users can exist without belonging to any group.

❌ Thinking groups can contain other groups.

IAM Groups cannot be nested.

---

## 🧠 Interview Insight

**Question:** Why would you use an IAM Group instead of attaching policies directly to each user?

**Answer:** Groups simplify permission management. Users with similar responsibilities can be placed into the same group, and permissions can then be managed centrally through the group's policies.

---

## 🔗 Knowledge Connections

This topic connects to:

- IAM Users
- IAM Policies
- IAM Roles
- IAM Best Practices
- Least Privilege

---

## 🚀 30-Second Revision

✔ Group = Collection of IAM Users.

✔ Groups contain users only.

✔ Groups cannot contain other groups.

✔ A user can belong to multiple groups.

✔ A user does not have to belong to a group.

✔ Assign common permissions to groups instead of managing each user individually.

---

## 📝 Ryan's Notes

> **My mental model:**
>
> Groups are mainly a way to organize users and simplify permission management.
>
> `Users → Groups → Policies → Permissions`