# EC2 Hibernate

## 1. What is EC2 Hibernate?

Normally, when you stop an EC2 instance, its operating system shuts down and its in-memory state (RAM) is lost.

**EC2 Hibernate** allows you to preserve the instance's RAM state before shutting it down.

When you start the instance again, AWS restores the saved RAM contents so the operating system and applications can resume from their previous state.

Think of it like putting your laptop into hibernation:

- **Normal shutdown:** Applications close, and you start fresh next time.
- **Hibernate:** Your current session is saved, allowing you to resume where you left off.

### Main purpose

- Preserve the in-memory RAM state.
- Resume applications without starting from scratch.
- Reduce the time needed to initialise applications and services.

---

## 2. How Does EC2 Hibernate Work?

The important part is understanding what happens to RAM.

When you hibernate an EC2 instance:

1. AWS saves the instance's RAM contents to a file on its root EBS volume.
2. The instance enters the hibernated state and shuts down.
3. Its compute resources are released.
4. When the instance starts again, AWS restores the saved RAM contents.
5. The operating system and applications can resume from their previous state.

### Simplified process

```text
Before Hibernation:

EC2 Instance Running
       |
       |
       v
  RAM contains
  active session
       |
       |
       v
Save RAM contents
to root EBS volume
       |
       |
       v
Instance Hibernates
       |
       |
       v
When started again:
Restore RAM contents
       |
       |
       v
Resume previous session
```

**Important:** The RAM state is stored on the root EBS volume, not in the instance's physical RAM while the instance is stopped.

---

## 3. Requirements for EC2 Hibernate

This is particularly important for the AWS SAA-C03 exam.

| Requirement | Explanation |
|---|---|
| Encrypted root EBS volume | The root EBS volume must be encrypted. |
| Sufficient EBS storage | The root EBS volume must have enough space to store the RAM contents. |
| Supported instance | The EC2 instance type must support hibernation. |
| Supported operating system | The operating system must support hibernation. |
| Hibernation enabled | Hibernation must be enabled when launching the instance. |

**Important:** EC2 Hibernate is not supported by every instance type or operating system. There are also RAM-size and hibernation-duration limits.

Always check AWS documentation for the latest supported configurations.

---

## 4. When Should You Use EC2 Hibernate?

Consider these scenarios:

### Scenario A: Long-running processing

You have an application performing a lengthy calculation.

You want to pause the instance and resume the processing later without losing its in-memory state.

### Scenario B: Services That Take a Long Time to Initialise

You run an application that takes several minutes to initialise because it loads large datasets into memory.

Hibernation can help avoid repeating the entire initialisation process.

### Scenario C: Preserving RAM State

You have a workload with important information held in memory.

You want to preserve that state while the instance is not running.

---

## 5. EC2 Stop vs Hibernate vs Terminate

This is one of the most important comparisons to understand.

| Feature | Stop | Hibernate | Terminate |
|---|---|---|---|
| Instance status | Stopped | Stopped after hibernation | Terminated |
| RAM state | Lost | Saved to root EBS | Lost |
| OS shutdown | Normal shutdown | Hibernation | Normal shutdown, unless terminated unexpectedly |
| Can start again? | Yes | Yes, to resume if supported | No |
| EBS data | Normally retained | Retained | Depends on Delete on Termination |

### Important differences

**Stop:**
- The instance shuts down normally.
- RAM contents are lost.
- The instance can be started again.
- EBS volumes are normally retained.

**Hibernate:**
- RAM contents are saved to the root EBS volume.
- The instance shuts down.
- The instance can be started again to resume its previous state.
- EBS volumes are retained.

**Terminate:**
- The instance is permanently deleted.
- RAM contents are lost.
- The instance cannot be started again.
- EBS volumes may also be deleted depending on their Delete on Termination settings.

### Billing considerations

- You do not pay for EC2 compute capacity while an instance is stopped or hibernated.
- You may still pay for EBS storage and other retained resources.
- Terminating an instance stops its compute charges, but retained resources may continue to incur charges.

---

## 6. Key Exam Takeaways

Remember these points for the AWS SAA-C03 exam:

1. EC2 Hibernate preserves the in-memory RAM state.
2. RAM contents are written to a file on the root EBS volume.
3. The root EBS volume must be encrypted.
4. The root EBS volume must have sufficient space to store the RAM contents.
5. Hibernation allows an instance to resume its previous session rather than booting from scratch.
6. Not all EC2 instance types and operating systems support hibernation.
7. Normal stopping does not preserve RAM contents.

### Common Exam Clues

| Exam question mentions... | Think of... |
|---|---|
| Preserve RAM state | EC2 Hibernate |
| Resume an application from its previous in-memory state | EC2 Hibernate |
| Save RAM contents to the root EBS volume | EC2 Hibernate |
| Root EBS volume must be encrypted | EC2 Hibernate requirement |
| Root EBS volume needs enough space for RAM | EC2 Hibernate requirement |
| Permanently delete an EC2 instance | Terminate |
| Stop an instance but lose its RAM state | Stop |

---

## 7. Quick Knowledge Check

Before moving on, make sure you can answer these questions:

1. What is EC2 Hibernate?
2. What happens to the RAM state when an EC2 instance is hibernated?
3. Where does AWS save the RAM contents?
4. Why must the root EBS volume be encrypted?
5. Why does the root EBS volume need sufficient storage?
6. What is the difference between Stop and Hibernate?
7. What happens to an EC2 instance when it is terminated?

If you can explain these concepts without referring to your notes, you are ready to move on.

---

## 8. References

- [AWS Documentation – Hibernate Your Amazon EC2 Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Hibernate.html)
- [AWS Documentation – EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)