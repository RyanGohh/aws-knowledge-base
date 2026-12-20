# EC2 Instance Types and Security Groups

## 1. Understanding EC2 Instance Types

EC2 instance types are designed for different workloads. Choosing the correct instance depends on the application's resource requirements.

| Instance Family | Main Strength | Common Use Cases |
|---|---|---|
| General Purpose | Balanced CPU, memory and networking | Web servers, code repositories |
| Compute Optimised | High CPU performance | Batch processing, video transcoding, HPC |
| Memory Optimised | Large memory capacity | In-memory databases, caching |
| Accelerated Computing | Specialised hardware such as GPUs | Machine learning, graphics processing |
| Storage Optimised | High-speed local storage | OLTP, data warehousing, distributed file systems |

### Choosing an Instance Family

- CPU-intensive workload → Compute Optimised
- Large in-memory dataset → Memory Optimised
- General-purpose application → General Purpose
- GPU-intensive workload → Accelerated Computing
- High-speed local storage requirement → Storage Optimised

### Instance Family vs Instance Size

Example: `m5.2xlarge`

- `m` = Instance family
- `5` = Generation
- `2xlarge` = Instance size

The instance family identifies the workload category, while the size determines the amount of resources available.

## 2. What is a Security Group?

A Security Group acts as a virtual firewall for an EC2 instance.

It controls incoming and outgoing network traffic.

Security Groups are associated with EC2 instances through their network interfaces.

### 2.1 Inbound Rules

Inbound rules control traffic entering an EC2 instance.

Example: Allow users to access a website through HTTP.

| Setting | Value |
|---|---|
| Type | HTTP |
| Protocol | TCP |
| Port | 80 |
| Source | `0.0.0.0/0` |

This allows HTTP traffic from all IPv4 addresses.

### 2.2 Outbound Rules

Outbound rules control traffic leaving an EC2 instance.

Example: An EC2 instance needs to download software updates from the internet.

The Security Group must allow the relevant outbound traffic.

By default:
- Newly created Security Groups deny all inbound traffic.
- Newly created Security Groups allow all outbound traffic.

## 3. Common Network Ports

| Port | Protocol | Service | Purpose |
|---:|---|---|---|
| 22 | TCP | SSH | Secure remote access to Linux |
| 21 | TCP | FTP | File Transfer Protocol |
| 22 | TCP | SFTP | Secure file transfer over SSH |
| 80 | TCP | HTTP | Unencrypted web traffic |
| 443 | TCP | HTTPS | Encrypted web traffic |
| 3389 | TCP | RDP | Remote Desktop access to Windows |
| 3306 | TCP | MySQL | MySQL database connections |
| 5432 | TCP | PostgreSQL | PostgreSQL database connections |
| 1433 | TCP | Microsoft SQL Server | SQL Server database connections |

### Important Ports to Remember

- SSH = 22
- HTTP = 80
- HTTPS = 443
- RDP = 3389
- MySQL = 3306

### Security Best Practice

Avoid exposing administrative ports such as SSH (22) and RDP (3389) to the entire internet.

Instead:
- Restrict access to trusted IP addresses.
- Use controlled remote access solutions.
- Allow only the ports required by the application.

## 4. Stateful vs Stateless

AWS has two important networking security components:

- Security Group = Stateful
- Network ACL (NACL) = Stateless

### 4.1 Security Group — Stateful

A Security Group remembers established connections.

If inbound traffic is allowed, the response traffic is automatically allowed.

Example:

1. A user sends an HTTP request to an EC2 instance.
2. The Security Group allows the inbound request.
3. The EC2 instance processes the request.
4. The response traffic is automatically allowed.

You do not need to create a separate outbound rule for the response traffic.

### 4.2 Network ACL — Stateless

A NACL does not remember established connections.

Inbound and outbound traffic are evaluated independently.

Example:

1. A user sends an HTTP request to an EC2 instance.
2. The NACL allows the inbound request.
3. The EC2 instance processes the request.
4. The NACL must also allow the appropriate outbound response traffic.

### 4.3 Security Group vs NACL

| Feature | Security Group | NACL |
|---|---|---|
| Operates at | Instance / network interface level | Subnet level |
| Stateful | Yes | No |
| Rules | Allow rules only | Allow and deny rules |
| Rule evaluation | All rules are evaluated | Rules evaluated in ascending rule number |
| Default behaviour | New SG blocks inbound and allows outbound | Default NACL allows all inbound and outbound; custom NACL blocks traffic until rules are added |

## 5. How Traffic Reaches an EC2 Instance

When a user accesses an application hosted on EC2:

1. The NACL checks whether the traffic is allowed into the subnet.
2. The Security Group checks whether the traffic is allowed to reach the EC2 instance.
3. The EC2 application processes the request.
4. Response traffic is evaluated by the NACL and Security Group according to their respective rules.

Both components can affect whether a connection succeeds.

## 6. Key Takeaways

- Instance families are designed for different workloads.
- Instance size determines the resources available.
- Security Groups act as virtual firewalls for EC2 instances.
- Inbound rules control incoming traffic.
- Outbound rules control outgoing traffic.
- Security Groups are stateful.
- NACLs are stateless.
- Security Groups support allow rules only.
- NACLs support both allow and deny rules.
- Restrict administrative ports to trusted sources.