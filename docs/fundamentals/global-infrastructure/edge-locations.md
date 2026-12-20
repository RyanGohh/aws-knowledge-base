# Edge Locations

## 📖 Definition

**Edge Locations** are sites distributed around the world that cache content closer to end users, reducing latency and improving application performance.

Unlike AWS Regions, Edge Locations are **not used to host your primary application resources**. Instead, they are used by AWS services to deliver content more efficiently.

---

## ⭐ Key Facts

- Edge Locations are globally distributed.
- They are separate from AWS Regions.
- Used primarily for content caching and acceleration.
- Help reduce latency for end users.
- Frequently used with Amazon CloudFront.

---

## 🏗 Architecture Example

                User (Singapore)
                       │
                       ▼
          Edge Location (Singapore)
                       │
          Cached Content Returned
                       │
             (Cache Miss Only)
                       ▼
         AWS Region (Tokyo / Sydney)

---

## 💡 Why It Matters

Without Edge Locations:

User → AWS Region

With Edge Locations:

User → Nearby Edge Location → AWS Region (if required)

This reduces:

- Response time
- Network latency
- Load on the origin server

---

## 🎯 SAA-C03 Exam Tips

Remember this association:

- **CloudFront → Edge Locations**
- **EC2 → Region**
- **IAM → Global**
- **S3 Bucket → Region**

If an exam question mentions:

- Global users
- Faster content delivery
- Lower latency

Think:

> Amazon CloudFront + Edge Locations

---

## ⚠️ Common Mistakes

❌ Edge Locations are **not** Regions.

❌ Edge Locations do **not** replace Availability Zones.

❌ You cannot launch EC2 instances inside an Edge Location.

---

## 🔗 Knowledge Connections

This topic connects to:

- Amazon CloudFront
- Route 53
- AWS Global Accelerator
- Amazon S3

---

## 🚀 30-Second Revision

✔ Used by CloudFront

✔ Cache content near users

✔ Reduce latency

✔ Separate from Regions

✔ Improve global performance

---

## 📝 Personal Notes

(Add your own reminders here.)