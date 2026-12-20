# Amazon EBS – Fundamentals

## 1. What is Amazon EBS?

**Amazon Elastic Block Store (EBS)** provides block-level storage volumes that can be attached to EC2 instances.

Think of an EBS volume as a virtual hard drive for an EC2 instance.

An EC2 instance provides computing resources:
- **CPU:** Processes instructions.
- **RAM:** Temporarily holds data while applications run.
- **EBS:** Stores data persistently, such as operating system files, application files and databases.

EBS allows EC2 instances to store data independently of the physical EC2 host.

## 2. EBS is a Network Drive

EBS volumes are network-attached storage, not physical disks installed directly inside the EC2 host.

The EC2 instance communicates with the EBS volume through AWS network infrastructure.

Key characteristics:
- There can be some network-related latency.
- EBS volumes can be detached from one EC2 instance and attached to another compatible instance.
- Storage is separate from the EC2 instance's physical host.

**Analogy:** Think of EBS as a network-based USB drive that can be disconnected from one compatible computer and connected to another.

## 3. EBS Volumes Are Availability Zone-Specific

An EBS volume is created in a specific **Availability Zone (AZ)**.

It can only be attached to an EC2 instance in the same AZ.

Example:
- EC2 instance in AZ A + EBS volume in AZ A = Can attach.
- EC2 instance in AZ B + EBS volume in AZ A = Cannot attach directly.

### What if we need to move data to another AZ?

Create an **EBS Snapshot** and use it to create a new EBS volume in the other AZ.

Remember:
- EBS volume = AZ-specific.
- EBS Snapshot = Can be copied across AZs and Regions.

## 4. EBS Data Persists Independently of EC2

EBS is persistent storage. Its data can remain even when the EC2 instance is stopped or terminated.

| EC2 action | What happens to EBS data? |
|---|---|
| Stop | Data remains |
| Start | Data is still available |
| Terminate | Depends on the Delete on Termination setting |

## 5. Delete on Termination Attribute

The **Delete on Termination** attribute controls whether an EBS volume is deleted when its attached EC2 instance is terminated.

Default behaviour:

| Volume type | Default behaviour on termination |
|---|---|
| Root EBS volume | Deleted |
| Additional EBS volume | Retained |

Example:

An EC2 instance has:
- Root EBS volume: 30 GB, containing the operating system.
- Additional EBS volume: 100 GB, containing application data.

When the EC2 instance is terminated:
- The 30 GB root volume is deleted by default.
- The 100 GB additional volume is retained by default.

You can change the Delete on Termination setting to preserve the root volume or delete an additional volume when the instance terminates.

This is useful when you need to preserve data after replacing or terminating an EC2 instance.

## 6. EBS Has Provisioned Capacity

When creating an EBS volume, you specify its storage capacity.

Examples:
- 20 GB
- 100 GB
- 500 GB
- 1 TB

You are charged based on provisioned storage capacity and applicable volume configuration, rather than simply the amount of data currently stored.

Example:

If you provision a 500 GB volume but only store 100 GB of data, you generally pay for the provisioned 500 GB.

You can increase EBS volume capacity over time without recreating the entire EC2 instance. The exact modification options depend on the volume type.

## 7. EBS Volume Characteristics

EBS volumes are commonly described by three characteristics:

| Characteristic | Meaning |
|---|---|
| Size | How much data the volume can store |
| IOPS | Input/Output Operations Per Second – how many read/write operations it can handle per second |
| Throughput | How much data can be transferred per second |

These characteristics will be explored further when studying EBS volume types.

## 8. EBS vs EC2 Instance Store

EC2 Instance Store is another type of storage available for certain EC2 instances.

| Feature | EBS | EC2 Instance Store |
|---|---|---|
| Storage location | Network-attached | Physical storage on EC2 host |
| Persistence | Persists independently of EC2 instance | Ephemeral; data can be lost when instance stops or underlying hardware fails |
| Detachable | Yes, subject to compatibility | No, tied to the host |
| Typical use | OS, applications, databases, persistent data | Temporary data, cache, scratch files |

Instance Store will be covered in a separate lesson.

## 9. Real-World Scenario

Imagine your team runs an application on an EC2 instance.

You have:
- One root EBS volume for Linux.
- One additional EBS volume for application logs.
- One additional EBS volume for application data.

Your EC2 instance encounters an issue and needs to be replaced.

Instead of losing your application data, you can:

1. Preserve the additional EBS volumes.
2. Launch a replacement EC2 instance in the same AZ.
3. Attach the existing EBS volumes to the replacement instance.
4. Mount the volumes and restore access to the stored data.

This demonstrates why separating compute and storage is useful: you can replace the compute instance without necessarily losing persistent storage.

## 10. Key Exam Takeaways

- EBS is a network-attached block storage service for EC2.
- EBS volumes are persistent and can survive EC2 stop and termination, depending on the deletion setting.
- EBS volumes are AZ-specific.
- Snapshots can be used to create volumes in another AZ or Region.
- EBS is billed based on provisioned capacity and applicable configuration.
- By default, the root EBS volume is deleted on termination, while additional EBS volumes are retained.
- EBS volumes can be detached and attached to another compatible EC2 instance in the same AZ.

## 11. Knowledge Check

1. What type of storage does Amazon EBS provide?
2. Can an EBS volume created in AZ A be directly attached to an EC2 instance in AZ B?
3. What is the default behaviour of the root EBS volume when an EC2 instance is terminated?
4. What is the difference between EBS and EC2 Instance Store?
5. Which three characteristics are commonly used to describe EBS volumes?

---

## References

- [Amazon EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Attach an Amazon EBS volume to an EC2 instance](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-attaching-volume.html)
- [Modify the Delete on Termination attribute](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html)
