# Chapter Review - AWS Global Infrastructure

## 🎯 Learning Objectives

After completing this chapter, you should be able to:

- Explain what an AWS Region is.
- Explain what an Availability Zone (AZ) is.
- Describe the purpose of Edge Locations.
- Choose an appropriate AWS Region based on business requirements.
- Differentiate between Multi-AZ and Multi-Region architectures.

---

# 📌 Key Takeaways

## AWS Region

- A geographically isolated location.
- Contains multiple Availability Zones.
- Resources are generally Regional.
- Pricing differs between Regions.

---

## Availability Zone

- One or more physically separate data centers.
- Independent power, cooling and networking.
- Connected by low-latency private networking.
- Used for High Availability.

---

## Edge Location

- Used for content caching.
- Helps reduce latency.
- Commonly used by CloudFront.

---

## Choosing a Region

Consider:

1. Compliance
2. Latency
3. Service Availability
4. Cost

---

# ⚠️ Common Exam Traps

### Trap 1

High Availability

Answer:

✅ Multi-AZ

NOT Multi-Region

---

### Trap 2

Disaster Recovery after an entire Region fails

Answer:

✅ Multi-Region

NOT Multi-AZ

---

### Trap 3

Low latency for global users

Think:

✅ CloudFront

✅ Edge Locations

---

### Trap 4

Managing permissions

Think:

✅ IAM

IAM is Global.

---

# 🧠 Memory Tricks

Region
↓

Multiple AZs

↓

Multiple Data Centers

---

CloudFront

↓

Edge Locations

↓

Lower Latency

---

Multi-AZ

↓

High Availability

---

Multi-Region

↓

Disaster Recovery

---

# 🚀 One-Minute Revision

✔ Region = Geographic location

✔ AZ = One or more data centers

✔ Edge Location = Content delivery

✔ Multi-AZ = High Availability

✔ Multi-Region = Disaster Recovery

✔ CloudFront uses Edge Locations

✔ IAM is Global

---

# 📝 Things I Want to Remember

(Add your own notes here.)

Example:

- I always confuse Multi-AZ and Multi-Region.
- Remember: AZ failure ≠ Region failure.