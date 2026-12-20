# Amazon Machine Images (AMI)

## 1. What Is an AMI?

An **Amazon Machine Image (AMI)** is a template used to launch EC2 instances.

It contains the information needed to launch an instance, such as:
- Operating system.
- Software and applications.
- Configuration settings.
- Root volume configuration.
- Block device mappings.

Think of an AMI as a prepared server template.

### Example

Imagine your team needs to deploy five Linux servers, each running:
- The same Linux operating system.
- Java runtime.
- Apache web server.
- Monitoring agent.
- Required application configuration.

Without an AMI, you may need to install and configure everything manually on all five servers.

With an AMI:

1. Launch one EC2 instance.
2. Install and configure everything.
3. Create an AMI from that instance.
4. Launch five EC2 instances using the AMI.

All five instances start from the same prepared template.

**Main benefit:** Faster and more consistent EC2 deployments.

## 2. What Does an AMI Contain?

An AMI includes the information AWS needs to launch an EC2 instance.

| Component | Explanation |
|---|---|
| Root volume template | Operating system and root-volume contents |
| Launch permissions | Who is allowed to use the AMI |
| Block device mappings | Which EBS volumes or instance store devices should be attached and how they are configured |

An AMI does not capture every aspect of a running server.

For example, it does not preserve the live RAM state of an instance.

## 3. Types of AMIs

AWS provides several ways to obtain an AMI.

### 1. Public AMI

AMIs provided by AWS or other publishers and made publicly available.

Example: Amazon Linux AMI.

### 2. Your Own AMI

An AMI that you create and maintain yourself.

Example: A customised company Linux server with approved software and security configurations.

### 3. AWS Marketplace AMI

AMIs published by third-party vendors through AWS Marketplace.

Some may be free, while others require additional software licensing or subscription fees.

## 4. Creating Your Own AMI

The typical process:

1. **Launch an EC2 instance:** Start with an existing AMI and launch an EC2 instance.
2. **Customise the instance:** Install software, configure the operating system, set up monitoring and apply required configurations.
3. **Stop the instance (recommended):** Stop the instance before creating the AMI to help ensure data consistency, particularly for applications with ongoing writes.
4. **Create the AMI:** AWS creates the image and takes the necessary EBS snapshots in the background.
5. **Launch new instances:** Use the new AMI to launch additional EC2 instances with the same prepared configuration.

### Why Does Creating an AMI Also Create EBS Snapshots?

When you create an AMI from an EBS-backed EC2 instance, AWS creates snapshots of the EBS volumes associated with the image.

These snapshots provide the storage data needed to launch instances from the AMI.

Remember:

- **AMI:** The template used to launch an EC2 instance.
- **EBS Snapshot:** The underlying backup of EBS volume data.

They work together, but they are not the same thing.

## 5. AMIs Are Region-Specific

An AMI is specific to the AWS Region in which it is created.

Example:

- Create an AMI in Singapore (`ap-southeast-1`).
- You want to launch an EC2 instance using that AMI in Tokyo (`ap-northeast-1`).
- You must copy the AMI to the Tokyo Region first.

### Important Points

- AMIs are Region-specific.
- You can copy AMIs to other Regions.
- AMI copying also copies the associated backing snapshots.
- The copied AMI is a separate AMI in the destination Region.

### Common Use Cases

- Disaster recovery.
- Deploying applications across multiple Regions.
- Regional infrastructure standardisation.

## 6. Launching EC2 Instances from an AMI

Once your AMI is available, you can use it to launch multiple EC2 instances.

For example, one company AMI can be used to create:
- Development servers.
- Testing servers.
- Production application servers.

However, launching an AMI does not automatically make every aspect of the instances identical forever.

Each instance can subsequently have its own:
- IP addresses.
- Instance type.
- Security groups.
- Attached storage configuration.
- Runtime application state.

The AMI provides the common starting point, while launch settings determine the instance's deployment configuration.

## 7. AMI vs EBS Snapshot

| Feature | AMI | EBS Snapshot |
|---|---|---|
| Main purpose | Launch EC2 instances | Back up EBS volume data |
| Contains | Launch configuration and references to storage snapshots | Point-in-time volume data |
| Can launch an EC2 instance directly? | Yes | No, a volume or image workflow is needed |
| Region-specific? | Yes | Yes; can be copied across Regions |
| Common use | Standardised server deployments | Backup and recovery |

A simple way to remember:

**AMI = Complete EC2 launch template.**

**Snapshot = Backup of an EBS volume.**

## 8. Real-World Infrastructure Scenario

Imagine your infrastructure team needs to deploy 20 application servers for a new project.

Instead of configuring each server manually:

1. Create a standard Linux EC2 instance.
2. Install the required runtime, monitoring tools and security agents.
3. Apply the organisation's approved configurations.
4. Create a custom AMI.
5. Use the AMI to launch all 20 servers.

### Advantages

- **Consistency:** Servers start from the same baseline.
- **Efficiency:** Less repetitive manual configuration.
- **Scalability:** Easier to deploy multiple servers.
- **Maintainability:** Update the image and use the newer version for future deployments.

This concept is also important when studying Auto Scaling Groups, which can automatically launch EC2 instances from a specified AMI.

## 9. Key Exam Takeaways

| Exam Clue | Think Of |
|---|---|
| Reusable EC2 template | AMI |
| Launch multiple identical servers | Custom AMI |
| Pre-installed software and configurations | Custom AMI |
| Create AMI from an EC2 instance | EBS snapshots are created for EBS-backed storage |
| Deploy an AMI in another Region | Copy the AMI |
| AWS-provided operating system image | Public AMI |
| Third-party vendor image | AWS Marketplace AMI |
| Back up an EBS volume | EBS Snapshot, not AMI |

## 10. Quick Knowledge Check

1. What is an Amazon Machine Image?
2. What are the three main types of AMIs?
3. Why should you stop an EC2 instance before creating an AMI?
4. What happens to EBS volumes when creating an AMI from an EBS-backed instance?
5. Can an AMI created in Singapore be directly used in Tokyo?
6. What is the difference between an AMI and an EBS Snapshot?
7. How can an AMI help an infrastructure team deploy multiple identical servers?

---

## References

- [AWS Documentation – Amazon Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [AWS Documentation – Create an Amazon EBS-backed AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html)
- [AWS Documentation – Copy an AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/CopyingAMIs.html)