# EC2 IP Addresses: Public IP, Private IP and Elastic IP

## 1. Private IP Address

A Private IP address is used for communication within a private network, such as an AWS VPC.

### Key characteristics

- Used for communication within private networks.
- Not directly reachable from the public internet.
- The primary private IPv4 address remains associated with the instance's network interface throughout the instance's lifetime.
- Retained when an instance is stopped and started.

### Example

An application server communicates with a database server inside the same VPC using its private IP address.

---

## 2. Public IP Address

A Public IP address allows an EC2 instance to communicate with the internet.

### Key characteristics

- Used for communication over the public internet.
- Can be automatically assigned when an EC2 instance launches, depending on subnet configuration.
- An automatically assigned public IPv4 address is released when the instance is stopped or terminated.
- A new public IPv4 address may be assigned when the instance starts again.

### Important

Do not assume an automatically assigned public IP address remains the same after stopping and starting an EC2 instance.

---

## 3. Elastic IP Address (EIP)

An Elastic IP is a static public IPv4 address allocated to your AWS account.

Unlike an automatically assigned public IP address, an Elastic IP remains allocated to your account until you release it.

### Key characteristics

- Static public IPv4 address.
- Can be associated with one instance or network interface at a time.
- Can be reassociated with another instance or network interface.
- Helps maintain a consistent public IP address when replacing an instance.
- AWS accounts have an adjustable default quota for Elastic IP addresses.

### Example

A company hosts a website on an EC2 instance using an Elastic IP address.

If the instance fails, the company can associate the Elastic IP with a replacement EC2 instance.

The replacement server can then use the same public IP address.

### Alternatives to Elastic IP

AWS generally recommends avoiding unnecessary Elastic IP usage.

Alternatives include:
- Using DNS with a suitable DNS management service.
- Using an Elastic Load Balancer to distribute traffic across instances.

---

## 4. Comparison

| Feature | Private IP | Public IP | Elastic IP |
|---|---|---|---|
| Internet reachable directly | No | Yes | Yes |
| Static | Generally retained during instance lifetime | No | Yes |
| Changes after Stop/Start | No, for primary private IP | Usually changes | No |
| Can be reassigned | Through network interface management | Automatically assigned | Yes |
| Main purpose | Internal communication | Internet communication | Consistent public IPv4 address |

---

## 5. SAA-C03 Exam Tips

| Scenario | Likely answer |
|---|---|
| EC2 instances communicating internally within a VPC | Private IP |
| EC2 instance needs internet communication using a public IPv4 address | Public IP |
| Need a fixed public IPv4 address | Elastic IP |
| Need to retain the same public IP after replacing an EC2 instance | Elastic IP |
| Automatically assigned public IP changes after Stop/Start | Expected behaviour |

### Important distinctions

1. The primary private IP address is retained when an EC2 instance is stopped and started.
2. An automatically assigned public IP address is released when an instance is stopped.
3. An Elastic IP is a static public IPv4 address.
4. An Elastic IP can be reassociated with another EC2 instance.
5. DNS names and load balancers are often preferable to manually managing Elastic IP addresses.