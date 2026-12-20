# EC2 Placement Groups

## 1. Overview

EC2 Placement Groups control how EC2 instances are physically placed on AWS's underlying infrastructure.

The placement strategy affects:
- Network performance and latency.
- Availability and fault isolation.
- Workload scalability.

There are three placement strategies:
1. Cluster
2. Spread
3. Partition

## 2. Cluster Placement Group

A Cluster Placement Group places instances close together within a single Availability Zone (AZ).

### Advantages
- Very low network latency between instances.
- High network throughput.
- Excellent for workloads requiring fast communication between instances.
- With supported instance types and Enhanced Networking, very high network bandwidth is possible.

### Disadvantages
- Concentrating instances in one AZ increases the risk of correlated failures.
- An AZ or infrastructure failure may affect multiple instances.

### Use Cases
- High-performance computing (HPC).
- Big data processing jobs that need to complete quickly.
- Applications requiring extremely low latency and high network throughput.

**Exam clue:** Lowest latency and highest network performance between EC2 instances = Cluster Placement Group.

## 3. Spread Placement Group

A Spread Placement Group places instances across different underlying physical hardware.

### Advantages
- Reduces the risk of simultaneous hardware failure.
- Each instance is placed on separate physical hardware.
- Provides better fault isolation.
- Suitable for critical applications.

### Disadvantages
- Maximum of 7 running instances per AZ per Spread Placement Group.

### Use Cases
- Critical applications.
- Applications requiring high availability.
- Workloads where each instance failure must be isolated from other instances.

**Exam clue:** EC2 instances must run on separate physical hardware = Spread Placement Group.

## 4. Partition Placement Group

A Partition Placement Group distributes instances across multiple logical partitions. Each partition uses a separate set of racks.

### Characteristics
- Up to 7 partitions per AZ.
- Can support hundreds of EC2 instances in a placement group.
- Can span multiple AZs within the same AWS Region.
- Instances in different partitions do not share the same racks.
- A rack failure may affect instances in one partition without affecting other partitions.
- Instances can access partition information through metadata.

### Use Cases
- Hadoop.
- Apache Cassandra.
- Apache Kafka.
- Large distributed and big data applications.

**Exam clue:** Large distributed workloads involving hundreds of instances, Kafka, Cassandra or Hadoop = Partition Placement Group.

## 5. Comparison

| Feature | Cluster | Spread | Partition |
|---|---|---|---|
| Main objective | Performance | Fault isolation | Distributed scale and fault isolation |
| Placement | Close together | Separate hardware | Separate rack groups |
| Network performance | Very high | Not the primary goal | Not the primary goal |
| Maximum scale | Depends on capacity | 7 per AZ per group | Hundreds of instances |
| AZ support | Single AZ | Across AZs, subject to constraints | Multiple AZs in one Region |
| Use cases | HPC, low latency | Critical applications | Kafka, Cassandra, Hadoop |

## 6. Exam Revision

Remember the three strategies:

- **Cluster = Close together** → High performance and low latency.
- **Spread = Spread apart** → Hardware fault isolation.
- **Partition = Separate rack groups** → Large distributed workloads.

### Quick Exam Scenarios

| Scenario | Answer |
|---|---|
| Lowest latency and highest network throughput | Cluster |
| Instances on separate physical hardware | Spread |
| Individual instance failure isolation | Spread |
| Hundreds of instances in a distributed workload | Partition |
| Hadoop, Cassandra or Kafka | Partition |
| High-performance computing within one AZ | Cluster |