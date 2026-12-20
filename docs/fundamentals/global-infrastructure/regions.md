# AWS Regions

## 📖 Definition

An AWS Region is a **geographically isolated location** where AWS hosts its cloud infrastructure.

Each Region consists of multiple isolated **Availability Zones (AZs)** connected by high-bandwidth, low-latency networking.

Regions operate independently from one another, allowing customers to deploy applications closer to users, meet regulatory requirements, and build disaster recovery solutions.

---

## ⭐ Key Facts

- Every Region is geographically separated from other Regions.
- A Region contains **multiple Availability Zones (AZs)**.
- AWS services are generally deployed within a specific Region.
- Service availability may differ between Regions.
- Pricing may vary between Regions.

---

## 🏗 Example

```text
AWS Global Infrastructure

├── ap-southeast-1 (Singapore)
│   ├── AZ-a
│   ├── AZ-b
│   └── AZ-c
│
├── ap-northeast-1 (Tokyo)
│   ├── AZ-a
│   ├── AZ-b
│   └── AZ-c
│
└── us-east-1 (N. Virginia)
    ├── AZ-a
    ├── AZ-b
    └── AZ-c
```

---

## 💡 Why It Matters

Choosing the right AWS Region affects:

- Application latency
- Data residency and compliance
- Service availability
- Cost
- Disaster recovery planning

---

## 🎯 SAA-C03 Exam Tips

- High Availability within a Region → Use multiple Availability Zones.
- Disaster Recovery across Regions → Use multiple Regions.
- Not every AWS service is available in every Region.
- Always evaluate compliance and service availability before selecting a Region.

---

## ⚠️ Common Mistakes

❌ Thinking a Region contains only one Availability Zone.

❌ Assuming all AWS services are available in every Region.

❌ Choosing a Region based only on proximity to users.

---

## 🔗 Related Concepts

- Availability Zones
- Edge Locations
- Amazon CloudFront
- Route 53
- AWS Global Infrastructure

---

## 🚀 30-Second Revision

- Region = Geographic location.
- One Region contains multiple AZs.
- Regions are isolated from each other.
- Choose a Region based on latency, compliance, pricing, and service availability.
- Multi-AZ = High Availability.
- Multi-Region = Disaster Recovery.

---

## 📝 Ryan's Notes

- Remember that **IAM is a global service**, while services like EC2 are regional.
- Service availability and pricing can differ across Regions.
- Latency
    - Synchronous applications such as gaming, telephony, WebSockets, and IoT are significantly affected by high latency
    - Asynchronous workloads such as ecommerce applications can also suffer from user connectiivty delays
- Region-scope
    - Only need to select Region that you want to use. If you are not asked to specify an individual AZ to deploy, it's an indicator that the service operates on a Region-scope level.
    - AWS automatically performs actions to increase data durability and availability. Else, you are often responsible for increasing the data durability and high availability of these resources.
    - Best practice for cloud architecture is to use Region-scope, mananged services