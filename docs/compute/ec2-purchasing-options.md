# EC2 Purchasing Options

## Overview

EC2 purchasing options determine how you pay for compute capacity. The main considerations are:

- Cost
- Long-term commitment
- Flexibility
- Workload predictability
- Availability requirements

The key is to select the purchasing option that best matches the workload.

---

## 1. On-Demand Instances

On-Demand Instances allow you to launch EC2 instances whenever you need them and pay for the compute capacity you use.

### Key characteristics

- No long-term commitment.
- No upfront payment required.
- Generally the highest standard per-unit compute price.
- Flexible: launch and terminate instances whenever needed.

### Suitable workloads

- Short-term workloads.
- Unpredictable workloads.
- Development and testing environments.
- Applications where usage is difficult to forecast.

### Example

A company needs a test server for a few days to test a new application. It does not know whether the server will be needed again next month.

On-Demand is suitable because there is no need to commit to long-term usage.

**Exam keywords:** No long-term commitment, unpredictable workload, pay for what you use.

---

## 2. Reserved Instances (RI)

Reserved Instances provide discounted EC2 pricing in exchange for committing to a specific usage configuration for a fixed period.

### Commitment periods

- 1 year.
- 3 years.

Generally, longer commitments and larger upfront payments can provide greater discounts.

### Payment options

| Payment option | Explanation |
|---|---|
| No Upfront | No upfront payment; pay over the commitment period |
| Partial Upfront | Pay part of the cost upfront and the remainder over time |
| All Upfront | Pay the full cost upfront |

### Types of Reserved Instances

#### Standard Reserved Instances

- Generally offer larger discounts than Convertible Reserved Instances.
- Less flexible.
- Can be modified within certain limits.
- Cannot be exchanged for a different instance family.

#### Convertible Reserved Instances

- Offer more flexibility.
- Can be exchanged for different instance configurations, including instance families, operating systems and tenancy, subject to AWS exchange rules.
- Generally offer smaller discounts than Standard Reserved Instances.

### Regional vs Zonal Reserved Instances

**Regional Reserved Instance**
- Provides a billing discount within a Region.
- Does not reserve capacity in a specific Availability Zone.

**Zonal Reserved Instance**
- Provides a billing discount.
- Reserves capacity in a specific Availability Zone.

### Suitable workloads

- Stable and predictable workloads.
- Databases running continuously.
- Applications with known long-term compute requirements.

**Exam keywords:** Predictable workload, continuous usage, 1-year or 3-year commitment.

---

## 3. Savings Plans

Savings Plans are similar to Reserved Instances because they provide discounted pricing in exchange for a long-term commitment.

The main difference is that Savings Plans are based on a commitment to a certain amount of usage per hour, rather than reserving a particular instance configuration.

### Example

A company commits to spending US$10 per hour on eligible compute usage for one or three years.

AWS applies discounted rates to eligible usage up to the commitment. Any usage beyond the commitment is billed at On-Demand rates.

### Types of Savings Plans

#### EC2 Instance Savings Plans

- Commitment to a specific EC2 instance family in a particular AWS Region.
- Flexible across instance sizes, operating systems and tenancy.
- Generally provide larger discounts than Compute Savings Plans.

Example: Commit to the M5 instance family in a particular Region. Different M5 instance sizes can be used while retaining the applicable discount.

#### Compute Savings Plans

- More flexible than EC2 Instance Savings Plans.
- Apply across EC2 instance families, sizes, Regions, operating systems and tenancy.
- Can also apply to eligible services such as AWS Fargate and AWS Lambda.

### Reserved Instances vs Savings Plans

| Feature | Reserved Instances | Savings Plans |
|---|---|---|
| Commitment | Specific usage attributes | Amount of usage per hour |
| Duration | 1 or 3 years | 1 or 3 years |
| Discounts | Yes | Yes |
| Flexibility | Depends on RI type | Depends on Savings Plan type |
| Best suited for | Predictable configurations | Predictable spend with flexibility |

### Suitable workloads

- Long-term workloads with predictable compute spending.
- Companies that want discounts while retaining flexibility.
- Companies using multiple eligible compute services.

**Exam keywords:** Commit to a certain amount of compute usage per hour.

---

## 4. Spot Instances

Spot Instances allow you to use unused EC2 capacity at significantly discounted prices compared with On-Demand.

However, AWS can interrupt and reclaim Spot Instances when it needs the capacity back.

### Key characteristics

- Significantly cheaper than On-Demand.
- No long-term commitment.
- Can be interrupted by AWS.
- Requires applications to tolerate interruptions.

AWS generally provides a two-minute interruption notice before stopping or terminating a Spot Instance, where applicable.

### Suitable workloads

- Batch processing.
- Data analysis.
- Image processing.
- Distributed workloads.
- Background jobs that can be restarted.
- Workloads with flexible start and end times.

### Unsuitable workloads

- Critical databases.
- Applications requiring continuous availability.
- Workloads that cannot recover from interruptions.

### Example

A company needs to process one million images.

The workload can be divided into smaller batches and distributed across multiple EC2 instances.

If AWS interrupts one Spot Instance, the remaining instances can continue processing. The interrupted batch can be retried later.

This makes Spot Instances suitable for fault-tolerant workloads.

### Spot Fleet

Spot Fleet is a collection of Spot Instances and optionally On-Demand Instances.

It helps meet a requested compute capacity using multiple possible instance pools.

Your notes cover these allocation strategies:

| Strategy | Explanation |
|---|---|
| lowestPrice | Selects the pool with the lowest price |
| diversified | Distributes instances across multiple pools |
| capacityOptimised | Selects pools with optimal available capacity |
| priceCapacityOptimised | Prioritises pools with the highest available capacity, then considers price |

**Exam keywords:** Lowest cost, fault-tolerant, interruptible workload, flexible workload.

---

## 5. Dedicated Hosts

A Dedicated Host provides an entire physical server dedicated to your use.

Unlike normal EC2 instances, where multiple customers can share underlying physical hardware, a Dedicated Host provides visibility and control over the physical server and instance placement.

### Key characteristics

- Entire physical server dedicated to your use.
- Greater control over instance placement.
- Supports certain Bring Your Own License (BYOL) requirements.
- Useful for regulatory and compliance requirements.
- Can be purchased On-Demand or through a reservation.

### Why use Dedicated Hosts?

Some companies have existing software licences tied to physical hardware, such as licences charged based on the number of physical CPU sockets or cores.

Dedicated Hosts can help meet these licensing requirements because they provide visibility into the underlying physical server.

### Suitable workloads

- Existing server-bound software licences.
- Regulatory or compliance requirements.
- Workloads requiring visibility and control over physical hardware.

**Exam keywords:** Physical server, socket-based licensing, core-based licensing, BYOL, compliance.

---

## 6. Dedicated Instances

Dedicated Instances are EC2 instances that run on hardware dedicated to your AWS account.

### Key characteristics

- Instances run on hardware dedicated to your account.
- They may share physical hardware with other instances belonging to your account.
- You do not have the same control over physical server placement as with Dedicated Hosts.
- The underlying hardware may change after a Stop/Start operation.

### Dedicated Hosts vs Dedicated Instances

| Feature | Dedicated Hosts | Dedicated Instances |
|---|---|---|
| Dedicated hardware | Yes | Yes |
| Physical server visibility | Yes | No |
| Control over placement | Yes | No |
| BYOL socket/core licensing | Useful | More limited |
| Compliance use cases | Yes | Yes |

**Exam keywords:** Dedicated hardware, but no physical server visibility or placement control.

---

## 7. Capacity Reservations

Capacity Reservations allow you to reserve EC2 compute capacity in a specific Availability Zone.

The important distinction:

**Capacity Reservations guarantee capacity availability, not discounted pricing.**

### Key characteristics

- Reserve EC2 capacity in a specific Availability Zone.
- No long-term commitment.
- Can be created and cancelled at any time.
- No automatic billing discount.
- Charged at the applicable On-Demand rate whether the reserved capacity is used or not.
- Can be combined with eligible Reserved Instances or Savings Plans for billing discounts.

### Example

A company is preparing to launch an important application for a major event.

The application must run in a particular Availability Zone because of its architecture.

The company is concerned that AWS might not have sufficient EC2 capacity available when the event starts.

It can create a Capacity Reservation in advance to ensure that the required EC2 capacity is available.

### Suitable workloads

- Workloads requiring guaranteed EC2 capacity.
- Applications that must run in a specific Availability Zone.
- Short-term workloads requiring uninterrupted access to capacity.

**Exam keywords:** Guaranteed EC2 capacity, specific Availability Zone, pay On-Demand even if unused.

---

## 8. Summary: Choosing the Right Purchasing Option

| Purchasing option | Main purpose | Commitment |
|---|---|---|
| On-Demand | Flexibility and unpredictable usage | None |
| Reserved Instances | Discount for predictable EC2 usage | 1 or 3 years |
| Savings Plans | Discount through hourly usage commitment | 1 or 3 years |
| Spot Instances | Lowest cost for interruptible workloads | No long-term commitment |
| Dedicated Hosts | Dedicated physical server and licensing control | On-Demand or reservation |
| Dedicated Instances | EC2 instances on hardware dedicated to your account | No equivalent RI commitment required |
| Capacity Reservations | Guaranteed capacity in a specific AZ | No long-term commitment |

---

## 9. Hotel Analogy

| AWS option | Hotel analogy |
|---|---|
| On-Demand | Walk into a hotel whenever you want and pay the normal price |
| Reserved Instances | Book a room for one or three years to receive a discount |
| Savings Plans | Commit to spending a certain amount per hour, with flexibility over eligible room types |
| Spot Instances | Get a cheaper room when the hotel has spare capacity, but you may be asked to leave |
| Dedicated Hosts | Book the entire hotel building for yourself |
| Dedicated Instances | Book a room in a section of the hotel reserved for your account |
| Capacity Reservations | Reserve a room in advance and pay even if you do not stay |

---

## 10. SAA-C03 Exam Tips

Pay particular attention to these scenario-to-answer relationships:

| Scenario in question | Likely answer |
|---|---|
| Unpredictable workload with no commitment | On-Demand |
| Stable workload running continuously for 1 or 3 years | Reserved Instances |
| Commit to a specific hourly amount of compute usage | Savings Plans |
| Fault-tolerant batch processing requiring the lowest cost | Spot Instances |
| Existing software licences based on physical CPU sockets or cores | Dedicated Hosts |
| Dedicated hardware without physical server control | Dedicated Instances |
| Guaranteed EC2 capacity in a specific Availability Zone | Capacity Reservations |

### Important distinctions

1. Reserved Instances and Savings Plans provide billing discounts through commitments.
2. Capacity Reservations reserve capacity but do not automatically provide billing discounts.
3. Spot Instances are cheap but can be interrupted.
4. Dedicated Hosts provide physical server visibility and control.
5. Dedicated Instances provide dedicated hardware without the same level of physical server control.
6. Compute Savings Plans are more flexible than EC2 Instance Savings Plans.

---

## 11. Quick Revision Questions

Try answering these without referring to the notes.

1. A company has a predictable workload that will run continuously for three years. Which purchasing option should it consider?
2. A company needs the cheapest EC2 instances for fault-tolerant batch processing. Which option is suitable?
3. A company commits to spending US$10 per hour on eligible compute usage for three years. Which option is this?
4. A company needs guaranteed EC2 capacity in a specific Availability Zone but does not want a long-term commitment. Which option should it use?
5. A company has software licences based on physical CPU sockets and needs control over the underlying physical server. Which option is most suitable?
6. What is the key difference between Dedicated Hosts and Dedicated Instances?
7. Does a Capacity Reservation automatically provide a billing discount?

**Learning checkpoint:** Make sure you can explain the difference between Reserved Instances, Savings Plans, Spot Instances and Capacity Reservations. These are particularly important for scenario-based exam questions.