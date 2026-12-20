# EBS Snapshots

## 1. What Is an EBS Snapshot?

An **EBS Snapshot** is a point-in-time backup of an EBS volume.

It captures the data on the volume at the time the snapshot is taken.

You can later use the snapshot to create a new EBS volume containing the backed-up data.

### Key Characteristics

- You do not have to detach an EBS volume to take a snapshot.
- AWS recommends pausing writes or unmounting the volume when appropriate if you need a consistent backup.
- Snapshots are managed by AWS and stored using Amazon S3 infrastructure.
- You cannot access snapshots as ordinary objects through the S3 console.
- Snapshot data is replicated across Availability Zones within its Region.
- AWS does not automatically back up EBS volumes. You must create snapshots or configure a backup service.

## 2. Incremental Snapshots

EBS snapshots are incremental after the first snapshot.

- The first snapshot captures all data blocks written to the volume.
- Subsequent snapshots capture only new or changed blocks since the previous snapshot.

### Example

Imagine an EBS volume with the following snapshot history:

| Snapshot | Data captured |
|---|---|
| Snapshot A | 100 GB – initial snapshot |
| Snapshot B | 20 GB – changed or new blocks |
| Snapshot C | 10 GB – changed or new blocks |

The illustrative total stored data is 130 GB.

Although Snapshot B and C only store changes, each snapshot represents a complete point-in-time view of the volume when restored.

AWS tracks the blocks required to reconstruct each snapshot.

### Important

Deleting an older snapshot does not necessarily delete the data needed by newer snapshots.

AWS preserves blocks that are referenced by other snapshots.

Therefore, deleting a snapshot does not always reduce storage costs by the apparent size of that snapshot.

**Exam clue:** Saving storage costs by backing up only changed data = Incremental EBS Snapshots.

## 3. Copying Snapshots Across AZs and Regions

EBS volumes are Availability Zone-specific.

Snapshots allow you to create volumes in different Availability Zones and copy backup data across AWS Regions.

Example:

1. An EBS volume exists in Singapore Region, AZ A.
2. Create a snapshot of the volume.
3. Create a new EBS volume from the snapshot in AZ B.

You can also copy a snapshot to another AWS Region, such as Tokyo, to support disaster recovery or regional migration.

### Remember

- To create a volume in another AZ within the same Region, create a new volume from the snapshot in the target AZ.
- To move backup data to another Region, copy the snapshot to that Region first.
- A snapshot is not itself an EBS volume. You create a volume from it when you need usable block storage.

## 4. EBS Snapshot Archive

**EBS Snapshot Archive** is a lower-cost storage tier designed for snapshots that are rarely accessed and retained for long periods.

### Key Characteristics

- Can offer up to 75% lower storage costs compared with the standard tier.
- Intended for long-term retention, typically 90 days or longer.
- Archived snapshots are stored as full snapshots.
- Restoring an archived snapshot to the standard tier can take up to 72 hours.
- You must restore it to the standard tier before creating an EBS volume from it.
- There is a minimum archive storage period of 90 days.

### Standard vs Archive

| Standard Tier | Archive Tier |
|---|---|
| Normal snapshot storage | Lower-cost storage |
| Suitable for backups that may need more readily available restoration | Suitable for rarely accessed, long-term backups |
| Incremental snapshots | Archived snapshots are full snapshots |

**Exam clue:** Long-term snapshot retention, rarely accessed backups and lower storage costs = Snapshot Archive.

## 5. EBS Snapshot Recycle Bin

**EBS Snapshot Recycle Bin** protects against accidental deletion of snapshots.

You configure retention rules that specify which snapshots should be retained when deleted and for how long.

### Key Characteristics

- Protects against accidental deletion.
- Deleted snapshots can be restored before their retention period expires.
- Retention periods can be configured from 1 day to 1 year.
- When the retention period expires, the snapshot is permanently deleted if it has not been recovered.
- Recycle Bin also supports EBS volumes and EBS-backed AMIs.

### Example

Your organisation configures a rule to retain deleted snapshots for 30 days.

An administrator accidentally deletes an important snapshot.

Instead of losing it immediately, the snapshot enters the Recycle Bin and can be restored within the 30-day retention period.

**Exam clue:** Recover accidentally deleted EBS snapshots = Recycle Bin.

## 6. Fast Snapshot Restore (FSR)

**Fast Snapshot Restore (FSR)** allows you to create an EBS volume from a snapshot that is fully initialised at creation.

Without FSR, a restored volume may experience latency when blocks are accessed for the first time because they need to be initialised.

FSR eliminates this first-use initialisation latency so the volume can immediately deliver its provisioned performance, subject to AWS volume creation credit limits.

### Key Characteristics

- Disabled by default.
- Must be enabled for a specific snapshot in specific Availability Zones.
- Incurs additional charges while enabled.
- Useful when fast volume restoration and predictable initial performance are important.

### Example

An application needs to launch many EC2 instances quickly.

Each instance needs an EBS volume restored from a snapshot.

Without FSR, first access to some blocks may experience additional latency.

With FSR, the restored volumes can deliver their provisioned performance immediately.

**Exam clue:** Eliminate initialisation latency when creating a volume from a snapshot = Fast Snapshot Restore.

## 7. Comparing Snapshot Features

| Feature | Main Purpose | Key Phrase |
|---|---|---|
| EBS Snapshot | Point-in-time backup | Backup and recovery |
| Incremental Snapshot | Save only changed blocks | Storage efficiency |
| Snapshot Copy | Move backup across Regions | Disaster recovery |
| Snapshot Archive | Reduce long-term storage costs | Rarely accessed |
| Recycle Bin | Recover deleted snapshots | Accidental deletion |
| Fast Snapshot Restore | Avoid first-use initialisation latency | Immediate performance |

## 8. Key Exam Takeaways

1. EBS snapshots are point-in-time backups of EBS volumes.
2. You do not need to detach an EBS volume to take a snapshot.
3. The first snapshot captures all written data blocks.
4. Subsequent snapshots are incremental and capture only changed or new blocks.
5. Snapshots can be used to create volumes in different AZs.
6. Snapshots can be copied across AWS Regions for disaster recovery.
7. Snapshot Archive provides lower-cost storage for rarely accessed, long-term snapshots.
8. Archived snapshots are full snapshots and can take up to 72 hours to restore.
9. Snapshot Archive has a minimum storage period of 90 days.
10. Recycle Bin protects against accidental deletion and allows recovery within the retention period.
11. Fast Snapshot Restore eliminates first-use initialisation latency when creating volumes from enabled snapshots.
12. FSR must be enabled for specific snapshots and Availability Zones and incurs additional charges.

## 9. Quick Knowledge Check

1. What is an EBS Snapshot?
2. Do you need to detach an EBS volume before taking a snapshot?
3. What is an incremental snapshot?
4. How can you create an EBS volume in another Availability Zone?
5. Which feature is suitable for long-term storage of rarely accessed snapshots?
6. What is the minimum archive storage period?
7. Which feature helps recover accidentally deleted snapshots?
8. Which feature eliminates initialisation latency when creating a volume from a snapshot?
9. Is Fast Snapshot Restore enabled by default?
10. Does AWS automatically create EBS snapshots for your volumes?

---

## References

- [AWS Documentation – Amazon EBS Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [AWS Documentation – How EBS Snapshots Work](https://docs.aws.amazon.com/ebs/latest/userguide/how_snapshots_work.html)
- [AWS Documentation – Snapshot Archive](https://docs.aws.amazon.com/ebs/latest/userguide/snapshot-archive.html)
- [AWS Documentation – Recycle Bin](https://docs.aws.amazon.com/ebs/latest/userguide/recycle-bin.html)
- [AWS Documentation – Fast Snapshot Restore](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-fast-snapshot-restore.html)