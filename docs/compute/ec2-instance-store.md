# EC2 Instance Store

## 1. What is EC2 Instance Store?

EC2 Instance Store is temporary, high-performance storage physically attached to the underlying host computer that runs an EC2 instance.

Unlike EBS, which is network-attached storage, Instance Store uses storage physically located on the EC2 host.

Think of it this way:

- **EBS:** A network drive connected to your EC2 instance.
- **Instance Store:** A physical drive located inside the server hosting your EC2 instance.

## 2. Key Characteristics

| Characteristic | EC2 Instance Store |
|---|---|
| Storage location | Physically attached to EC2 host |
| Performance | Very high I/O performance |
| Persistence | Temporary / ephemeral |
| Data after stop | Lost |
| Hardware failure | Data may be lost |
| Backup | Your responsibility |
| Replication | Your responsibility |

The key point is that **Instance Store is not designed for data that must persist**.

If your instance stops, the data stored on Instance Store is lost. Hardware failure can also result in data loss.

## 3. When Should You Use Instance Store?

Instance Store is useful when an application needs extremely high read/write performance but does not need the stored data to persist.

Common use cases:

- **Cache:** Temporarily store frequently accessed data.
- **Buffer:** Hold data temporarily before processing.
- **Scratch data:** Store temporary files generated during computation.
- **Temporary content:** Store intermediate processing results.

### Example

Imagine an application processing a large dataset.

1. It downloads the dataset.
2. It performs calculations.
3. It creates temporary files during processing.
4. It finishes processing and sends the final results to persistent storage.

Instance Store can be suitable because it provides high-performance storage without requiring temporary files to survive after the workload ends.

## 4. EC2 Instance Store vs EBS

This is one of the most important comparisons for the AWS exam.

| Feature | EBS | Instance Store |
|---|---|---|
| Storage type | Network-attached block storage | Local physical storage |
| Performance | Depends on volume type | Very high I/O performance |
| Data persistence | Persists independently of instance lifecycle, subject to configuration | Ephemeral; lost when the instance stops or host storage is lost |
| Can detach and reattach? | Yes | No, not like EBS |
| Snapshots | Supported | No native EBS-style snapshots |
| Backup responsibility | AWS provides snapshot capabilities; you manage backups | You manage backups and replication |

### Key Differences

**EBS:**
- Suitable for persistent data.
- Can be detached and reattached to compatible EC2 instances.
- Supports snapshots for backups.
- Data can remain after an EC2 instance is stopped or terminated, depending on configuration.

**Instance Store:**
- Suitable for temporary data.
- Provides very high I/O performance.
- Data is ephemeral.
- Backups and replication are your responsibility.

## 5. Real-World Consideration

Never store your only copy of important data on Instance Store.

A sensible architecture might look like this:

1. Store important application data in EBS or another persistent storage service.
2. Use Instance Store for temporary processing files or cache.
3. Rebuild or retrieve temporary data when necessary.

This lets you benefit from Instance Store's performance without risking important data.

## 6. AWS Exam Tips

Remember these points:

- Instance Store is physically attached to the EC2 host.
- It provides very high I/O performance.
- It is suitable for buffer, cache, scratch data and temporary content.
- It is ephemeral storage.
- Data is lost when the instance stops.
- Hardware failure can also result in data loss.
- Backups and replication are your responsibility.

**Exam keyword:** Very high read IOPS or write IOPS, combined with temporary data requirements, should make you think of EC2 Instance Store.

If the question requires persistent storage, consider EBS instead.

## 7. Quick Revision

| Question | Answer |
|---|---|
| What type of storage is Instance Store? | Temporary, local storage |
| Where is it physically located? | On the EC2 host |
| Is it persistent? | No |
| What happens when an instance stops? | Instance Store data is lost |
| Who manages backups? | You |
| What is it best suited for? | Cache, buffer, scratch and temporary data |
| What is the persistent alternative? | EBS |

## 8. Knowledge Check

Before moving on, make sure you can explain:

- What EC2 Instance Store is.
- Why it can provide high I/O performance.
- Why it is considered ephemeral storage.
- The differences between Instance Store and EBS.
- When you would choose Instance Store over EBS.