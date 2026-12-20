# Amazon EC2 Fundamentals

## 1. What is Amazon EC2?

**Amazon EC2 (Elastic Compute Cloud)** is an Infrastructure as a Service (IaaS) offering that allows you to rent virtual machines (instances) in the AWS Cloud.

Instead of purchasing and maintaining physical servers, you can launch EC2 instances and configure them according to your workload.

You can choose:
- Operating system (Linux, Windows, macOS)
- CPU
- Memory (RAM)
- Storage
- Network configuration
- Security settings

EC2 provides flexibility because you can scale your computing resources up or down based on your requirements.

## 2. Related AWS Services

EC2 is commonly used together with several other AWS services.

| Service | Purpose |
|---|---|
| Amazon EC2 | Provides virtual machines |
| Amazon EBS | Provides persistent block storage for EC2 |
| Elastic Load Balancing (ELB) | Distributes incoming traffic across multiple targets |
| Auto Scaling Groups (ASG) | Automatically adjusts the number of EC2 instances |

### How they work together

Imagine hosting a website:

1. EC2 instances run your website.
2. ELB distributes incoming user traffic across the instances.
3. ASG automatically increases or decreases the number of instances based on demand.
4. EBS provides persistent storage for the instances.

## 3. EC2 User Data

**EC2 User Data** allows you to run bootstrap scripts when an EC2 instance is launched.

It is commonly used to automate initial instance configuration, such as:
- Installing software
- Applying updates
- Downloading application files
- Configuring services
- Starting applications

### Important points

- User Data runs during the instance's first launch by default.
- On Linux instances, scripts normally run with root privileges.
- It helps automate instance setup instead of requiring manual configuration.
- It can contain shell scripts and other supported configuration formats.

### Example: Installing Apache

The following example installs and starts the Apache web server on an Amazon Linux instance:

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
```

**What each command does:**

| Command | Explanation |
|---|---|
| `#!/bin/bash` | Specifies the Bash interpreter |
| `yum update -y` | Updates installed packages |
| `yum install -y httpd` | Installs Apache |
| `systemctl start httpd` | Starts the Apache service |
| `systemctl enable httpd` | Configures Apache to start automatically during boot |

This is useful when launching multiple EC2 instances because each instance can automatically install and configure the required software.

## 4. EC2 Instance Types

EC2 instances come in different sizes and families to support different workloads.

An instance type determines the available computing resources, including CPU, memory, storage, and networking capabilities.

### Understanding instance naming

Example:

`m5.2xlarge`

| Component | Meaning |
|---|---|
| `m` | Instance family or class |
| `5` | Generation |
| `2xlarge` | Instance size |

The instance family indicates the workload the instance is designed for, while the size indicates its resource capacity.

### 4.1 General Purpose

Provides a balance of computing, memory, and networking resources.

**Suitable for:**
- Web servers
- Code repositories
- Development environments
- General-purpose applications

**Common families:** M, T, A

### 4.2 Compute Optimised

Designed for workloads that require high CPU performance.

**Suitable for:**
- Batch processing
- Media transcoding
- High-performance computing (HPC)
- Scientific modelling
- Machine learning workloads

**Common family:** C

### 4.3 Memory Optimised

Designed for workloads that process large datasets in memory.

**Suitable for:**
- Large databases
- In-memory caches
- Real-time data processing
- Applications requiring large amounts of RAM

**Common families:** R, X, z1d

### 4.4 Accelerated Computing

Uses specialised hardware accelerators, such as GPUs, to perform certain workloads more efficiently.

**Suitable for:**
- Machine learning
- Graphics processing
- Video processing
- High-performance computing

### 4.5 Storage Optimised

Designed for workloads that require high-speed local storage and high sequential read/write performance.

**Suitable for:**
- Online transaction processing (OLTP)
- Databases
- Data warehousing
- Distributed file systems

**Common families:** I, D, H

## 5. Choosing the Right EC2 Instance

The correct instance depends on the workload.

| Requirement | Recommended instance family |
|---|---|
| General-purpose website | General Purpose |
| CPU-intensive processing | Compute Optimised |
| Large in-memory database | Memory Optimised |
| GPU-intensive machine learning | Accelerated Computing |
| High-speed local storage | Storage Optimised |

Choosing a larger or more powerful instance is not always better. The objective is to select an instance that meets the application's requirements without unnecessary cost.

## 6. Key Takeaways

- EC2 provides virtual machines in AWS.
- EC2 is an IaaS service.
- EBS provides block storage.
- ELB distributes incoming traffic.
- ASG adjusts the number of EC2 instances.
- User Data automates initial instance configuration.
- Instance families are designed for different workloads.
- The instance type determines the resources available to an EC2 instance.

## 7. Quick Revision Questions

1. What does EC2 stand for?
2. What is the difference between EC2 and EBS?
3. What is the purpose of an Elastic Load Balancer?
4. What does an Auto Scaling Group do?
5. What is EC2 User Data used for?
6. In `m5.2xlarge`, what does the number `5` represent?
7. Which instance family is suitable for CPU-intensive workloads?
8. Which instance family is suitable for applications requiring large amounts of RAM?
9. What is the purpose of Accelerated Computing instances?
10. Which instance family is suitable for workloads requiring high-speed local storage?