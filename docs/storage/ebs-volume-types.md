# EBS Volume Types

## 1. Overview

Amazon EBS provides different volume types designed for different workloads.

EBS volume types are divided into two main categories:

- **SSD (Solid State Drive):** Best for workloads requiring fast, frequent or random read/write operations.
- **HDD (Hard Disk Drive):** Best for workloads processing large amounts of data sequentially, where throughput matters more than low latency.

### EBS Volume Types

| Category | Volume Type | Main Purpose |
|---|---|---|
| General Purpose SSD | gp2 | General-purpose storage |
| General Purpose SSD | gp3 | General-purpose storage with flexible performance configuration |
| Provisioned IOPS SSD | io1 | High-performance, I/O-intensive workloads |
| Provisioned IOPS SSD | io2 | High-performance workloads with improved durability |
| Throughput Optimized HDD | st1 | Frequently accessed, throughput-intensive workloads |
| Cold HDD | sc1 | Infrequently accessed, low-cost storage |

## 2. General Purpose SSD – gp2 and gp3

General Purpose SSD provides a balance between price and performance.

Common use cases:
- EC2 boot volumes.
- Development and testing environments.
- Virtual desktops.
- General-purpose applications.
- Small to medium databases.

### gp2

- Performance is tied to volume size.
- Larger volumes generally provide more baseline IOPS.
- Uses a burst mechanism for additional performance.

### gp3

- Allows IOPS and throughput to be configured independently of volume size, within supported limits.
- Includes a baseline of 3,000 IOPS and 125 MiB/s throughput.
- Additional IOPS and throughput can be provisioned when required.

### Important Difference

| gp2 | gp3 |
|---|---|
| Performance is more closely tied to volume size | Performance can be configured independently of volume size |
| Uses burst performance | Provides a baseline of 3,000 IOPS and 125 MiB/s |
| Older generation | Newer generation |

Example:

An application requires more IOPS but does not need additional storage capacity.

With gp3, you can increase the provisioned IOPS without increasing the volume size.

## 3. Provisioned IOPS SSD – io1 and io2

Provisioned IOPS SSD is designed for applications requiring high and consistent I/O performance.

You can provision a specific IOPS level for your workload.

Common use cases:
- High-performance relational databases.
- Business-critical databases.
- Applications with intensive read/write operations.
- Workloads requiring predictable I/O performance.

### io1 vs io2

- Both are Provisioned IOPS SSD volume types.
- io2 is the newer generation, designed for higher durability and performance.
- io2 Block Express offers very high IOPS and throughput for demanding workloads.

**Exam clue:** If a question mentions a mission-critical database requiring consistently high IOPS, consider io2 or Provisioned IOPS SSD.

## 4. Throughput Optimized HDD – st1

st1 is an HDD volume designed for workloads requiring high throughput rather than extremely high IOPS.

It is suitable for large, sequential read/write operations.

Common use cases:
- Big data processing.
- Data warehouses.
- Log processing.
- Frequently accessed large datasets.

Example:

A system processes several large log files by reading large chunks of data sequentially.

This is a suitable use case for st1.

## 5. Cold HDD – sc1

sc1 is designed for infrequently accessed data.

It is the lowest-cost EBS HDD option, but it also provides lower performance.

Common use cases:
- Infrequently accessed datasets.
- Large amounts of cold data.
- Workloads where storage cost matters more than performance.

Example:

An application stores historical records that are rarely accessed.

You do not need expensive, high-performance storage for data that is hardly used. sc1 may be suitable.

## 6. SSD vs HDD

| Characteristic | SSD | HDD |
|---|---|---|
| Performance focus | IOPS and low latency | Throughput |
| Data access | Random and sequential | Mainly sequential |
| Typical workload | Databases and boot volumes | Large data processing |
| EBS types | gp2, gp3, io1, io2 | st1, sc1 |

### Important Terminology

- **IOPS:** Input/Output Operations Per Second. Measures how many read/write operations can be performed per second.
- **Throughput:** Measures how much data can be transferred per second.
- **Latency:** Measures how long an operation takes to complete.

## 7. EBS Boot Volume Compatibility

Only the following EBS volume types can be used as boot volumes:

- gp2
- gp3
- io1
- io2

The HDD volume types **st1 and sc1 cannot be used as boot volumes**.

## 8. Choosing the Correct EBS Volume Type

| Scenario | Suitable Volume |
|---|---|
| General-purpose EC2 boot volume | gp3 |
| General-purpose application storage | gp3 |
| Database requiring high IOPS | io2 |
| Large-scale sequential log processing | st1 |
| Infrequently accessed historical data | sc1 |
| Older general-purpose SSD workload | gp2 |

## 9. Key Exam Takeaways

1. EBS volume types are divided into SSD and HDD.
2. SSD is generally suitable for IOPS-intensive and low-latency workloads.
3. HDD is generally suitable for throughput-intensive, sequential workloads.
4. gp2 performance is tied more closely to volume size.
5. gp3 allows IOPS and throughput to be configured independently of volume size.
6. io1 and io2 are designed for provisioned, high-performance IOPS workloads.
7. st1 is suitable for throughput-intensive workloads such as big data and log processing.
8. sc1 is suitable for infrequently accessed data and cost-sensitive workloads.
9. Only gp2, gp3, io1 and io2 can be used as boot volumes.
10. st1 and sc1 cannot be used as boot volumes.

## 10. Quick Knowledge Check

1. Which EBS volume type is a good default for general-purpose workloads?
2. What is the main difference between gp2 and gp3?
3. Which volume type is suitable for a high-performance database requiring consistent IOPS?
4. Which volume type is suitable for large-scale sequential log processing?
5. Which volume type is designed for infrequently accessed data?
6. Can st1 and sc1 be used as boot volumes?
7. What is the difference between IOPS and throughput?

---

## References

- [AWS Documentation – Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [AWS Documentation – General Purpose SSD Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [AWS Documentation – Provisioned IOPS SSD Volumes](https://docs.aws.amazon.com/ebs/latest/userguide/provisioned-iops.html)
