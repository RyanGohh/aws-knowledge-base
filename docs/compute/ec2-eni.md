# Elastic Network Interfaces (ENI)

## 1. What is an ENI?

An **Elastic Network Interface (ENI)** is a logical networking component in an Amazon VPC that represents a virtual network card.

It provides network connectivity to an EC2 instance.

Think of an ENI as the network card in your physical computer:

- Your computer needs a network card to connect to a network.
- An EC2 instance needs an ENI to communicate through a VPC.

Every EC2 instance launched in a VPC has a primary network interface.

### Key purposes

- Provides network connectivity to EC2 instances.
- Holds private IP addresses and network configurations.
- Associates security groups with network interfaces.
- Can be moved between compatible EC2 instances for failover scenarios.

---

## 2. ENI Attributes

An ENI can contain several networking attributes.

| Attribute | Explanation |
|---|---|
| Primary Private IPv4 | Main private IPv4 address assigned to the ENI. |
| Secondary Private IPv4 | Additional private IPv4 addresses assigned to the ENI. |
| Elastic IP | One Elastic IP can be associated with each private IPv4 address. |
| Security Groups | One or more security groups can be attached to the ENI. |
| MAC Address | Unique hardware-like network identifier assigned to the ENI. |

Other attributes can include public IPv4 addresses, IPv6 addresses, a description and a source/destination check setting.

### Example ENI configuration

Imagine an EC2 instance running a web server:

```text
EC2 Instance: Web Server

ENI:
├── Primary Private IP: 10.0.1.10
├── Secondary Private IP: 10.0.1.11
├── Elastic IP: 54.x.x.x
├── Security Group: Web-SG
└── MAC Address: 02:AB:CD:12:34:56
```

The ENI holds the network configuration that allows the EC2 instance to communicate with other resources.

---

## 3. Moving an ENI Between EC2 Instances

One important feature of an ENI is that it can be created independently and attached to an EC2 instance.

A secondary ENI can also be detached from one instance and attached to another compatible instance.

This is useful for **failover scenarios**.

### Example: EC2 failover

Imagine you have two EC2 instances:

- EC2 A: Primary instance.
- EC2 B: Standby instance.

An additional ENI is initially attached to EC2 A.

```text
Before Failover:

EC2 A (Primary)       EC2 B (Standby)
       |
       |
      ENI
```

If EC2 A experiences a failure, you can:

1. Detach the secondary ENI from EC2 A.
2. Attach the ENI to EC2 B.
3. EC2 B can now use the ENI's network configuration.

```text
After Failover:

EC2 A (Failed)        EC2 B (Active)
                            |
                            |
                           ENI
```

### Why is this useful?

The ENI retains its network attributes when moved to another instance.

This includes:
- Private IP addresses.
- Elastic IP associations.
- Security groups.
- MAC address.

When the ENI is attached to another instance, network traffic can be redirected to the new instance.

This helps reduce recovery time during an instance failure.

**Important:** An ENI does not contain the application's data or running processes. It transfers network identity and configuration, not the EC2 instance itself.

### Primary ENI vs Secondary ENI

An EC2 instance has a primary network interface, commonly identified as `eth0`.

- Primary ENI: Cannot be detached from the instance.
- Secondary ENI: Can be detached and attached to another compatible instance.

Therefore, when considering ENI movement for failover, remember that it is the **secondary ENI** that can be moved.

---

## 4. ENI Availability Zone Limitation

An ENI is associated with a specific subnet.

Since every subnet belongs to one Availability Zone (AZ), the ENI is also tied to that AZ.

**An ENI can only be attached to an EC2 instance in the same Availability Zone.**

### Example

| Resource | Availability Zone |
|---|---|
| ENI | ap-southeast-1a |
| EC2 A | ap-southeast-1a |
| EC2 B | ap-southeast-1b |

In this scenario:

- ENI can be attached to EC2 A.
- ENI cannot be attached to EC2 B because EC2 B is in a different AZ.

This is an important limitation to remember when designing high-availability and failover solutions.

---

## 5. ENI vs Elastic IP

These two concepts can be confusing because both can help maintain network identity.

| Feature | ENI | Elastic IP |
|---|---|---|
| What is it? | Virtual network interface | Static public IPv4 address |
| Holds private IP? | Yes | No, it associates with a private IPv4 address |
| Holds security groups? | Yes | No |
| Can move between instances? | Yes, subject to AZ and instance compatibility | Yes, by reassociation |
| Main purpose | Network connectivity and configuration | Retain a fixed public IPv4 address |

### Remember

- **ENI:** Transfers a network interface and its configuration.
- **Elastic IP:** Retains a static public IPv4 address.

---

## 6. Key Exam Takeaways

Remember these five points for the AWS SAA-C03 exam:

1. ENI is a virtual network card for an EC2 instance.
2. It can contain private IPv4 addresses, Elastic IP associations, security groups and a MAC address.
3. Secondary ENIs can be detached and attached to another compatible EC2 instance.
4. Moving an ENI is useful for failover because its network attributes follow it.
5. An ENI is tied to a specific Availability Zone and cannot be attached to an instance in another AZ.

### Common Exam Clues

| Exam question mentions... | Think of... |
|---|---|
| Virtual network card for EC2 | ENI |
| Move network configuration to another EC2 instance | ENI |
| Preserve private IP and security group configuration during failover | ENI |
| Network interface must be in the same AZ as the EC2 instance | ENI AZ limitation |
| Static public IPv4 address | Elastic IP |

---

## 7. Quick Knowledge Check

Before moving on, make sure you can answer these questions:

1. What is an ENI and what is its purpose?
2. What are the main attributes of an ENI?
3. How can an ENI help with EC2 failover?
4. Can you detach the primary ENI from an EC2 instance?
5. Can you attach an ENI created in `ap-southeast-1a` to an EC2 instance in `ap-southeast-1b`?
6. What is the difference between an ENI and an Elastic IP?

If you can explain these concepts without referring to your notes, you are ready to move on.

---

## 8. References

- [AWS Documentation – Elastic Network Interfaces](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html)
- [AWS Documentation – Network Interface Attachments](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/network-interface-attachments.html)