# Multi-AZ VPC with Bastion Host Architecture

## Project Overview

This project demonstrates a production-grade AWS VPC architecture featuring public and private subnets across multiple Availability Zones, a Bastion Host for secure SSH access, and a NAT Instance for outbound internet connectivity from private resources — all built with **zero-cost optimization** using AWS Free Tier resources.

The architecture follows AWS best practices for defense-in-depth, implementing multiple layers of security including network isolation, security group chaining, and controlled access through a bastion jump box. Every resource was provisioned using AWS CLI, following an Infrastructure as Code approach.

---

## Architecture Diagram

```
                          INTERNET
                             |
                             v
                    +------------------+
                    | Internet Gateway  |
                    |  (multi-az-igw)   |
                    +--------+---------+
                             |
          +------------------+------------------+
          |                                     |
   +------v------+                      +------v------+
   | Public AZ-1 |                      | Public AZ-2 |
   | 10.0.1.0/24 |                      | 10.0.2.0/24 |
   |             |                      |             |
   | +---------+ |                      | +---------+ |
   | | Bastion  | |                      | |   NAT   | |
   | |   Host   | |                      | | Instance| |
   | |(EIP:SSH) | |                      | |(EIP:NAT)| |
   | +---------+ |                      | +---------+ |
   +------+------+                      +------^------+
          | (SSH via SG chaining)               |
          |                                     |
   +------v------+                      +------+------+
   | Private AZ-1|                      | Private AZ-2|
   | 10.0.3.0/24 |                      | 10.0.4.0/24 |
   |             |                      |             |
   | +---------+ |                      |  (Reserved) |
   | | Private | |                      |             |
   | |   Web   | |---- outbound ------->| via NAT     |
   | | Server  | |   internet access    |             |
   | +---------+ |                      |             |
   +-------------+                      +-------------+
```

---

## Key Architecture Concepts

### 1. Multi-AZ Deployment

Resources are distributed across two Availability Zones for high availability. If one AZ experiences an outage, resources in the other AZ continue operating independently. Public and private subnets exist in each AZ, providing defense-in-depth through network segmentation. This design pattern is fundamental to building resilient applications on AWS, as it eliminates single points of failure at the data center level.

### 2. Bastion Host (Jump Box)

The Bastion Host is the only entry point for SSH access to private subnet instances. Located in the public subnet with a restrictive security group that allows SSH from a specific IP address only, it acts as a controlled gateway. Private instances have no public IP addresses and are completely hidden from the internet. This pattern is widely used in enterprise environments where direct internet access to backend servers must be prevented.

### 3. Security Group Chaining

The private web server's Security Group allows inbound SSH only from the Bastion Host's Security Group, rather than from specific IP addresses. This is called Security Group chaining — instead of managing IP-based rules, the private server trusts any instance that belongs to the bastion-sg. If the bastion-sg is compromised or replaced, the chain automatically reflects the change. This implements the principle of least privilege by ensuring only bastion-originated traffic reaches private instances.

### 4. NAT Instance (Cost-Optimized)

Instead of using AWS NAT Gateway (which costs approximately $32/month), this architecture uses a NAT Instance built on Amazon Linux 2 with IP forwarding and iptables MASQUERADE rules. The Source/Destination check is disabled on the NAT Instance, allowing it to forward traffic on behalf of private instances. While NAT Gateway is the recommended production choice for its managed scalability and reliability, a NAT Instance is a valid cost-optimized alternative for development, testing, and learning environments.

### 5. Defense in Depth

The architecture implements multiple security layers. The Internet Gateway serves as the only entry point to the VPC. Route Tables control traffic flow between subnets, ensuring private subnets have no direct internet route. Security Groups provide stateful, instance-level firewalls with explicit allow rules. Private Subnets ensure instances have no public IP addresses, making them unreachable from the internet even if security group rules are misconfigured.

---

## AWS Resources Created

| Resource | Name | Details |
|----------|------|---------|
| VPC | multi-az-vpc | 10.0.0.0/16, DNS Hostnames enabled |
| Public Subnet AZ-1 | public-subnet-az1 | 10.0.1.0/24, Auto-assign Public IP enabled |
| Public Subnet AZ-2 | public-subnet-az2 | 10.0.2.0/24, Auto-assign Public IP enabled |
| Private Subnet AZ-1 | private-subnet-az1 | 10.0.3.0/24, No public IP |
| Private Subnet AZ-2 | private-subnet-az2 | 10.0.4.0/24, No public IP |
| Internet Gateway | multi-az-igw | Attached to VPC |
| Public Route Table | public-rt | 0.0.0.0/0 -> IGW |
| Private Route Table | private-rt | 0.0.0.0/0 -> NAT Instance |
| Security Group | bastion-sg | SSH(22) from specific IP only |
| Security Group | nat-sg | HTTP(80), HTTPS(443) from private subnets |
| Security Group | webserver-sg | SSH(22) from bastion-sg, HTTP(80) from VPC |
| Security Group | pingtest-sg | ICMP from VPC CIDR |
| NAT Instance | nat-instance | t3.micro, Amazon Linux 2, Elastic IP |
| Bastion Host | bastion-host | t3.micro, Amazon Linux 2, Elastic IP |
| Private Web Server | private-webserver-az1 | t3.micro, Apache httpd |
| Key Pair | vpc-project-key | RSA 2048-bit |

---

## Security Groups Configuration

```
bastion-sg (Bastion Host)
├── Inbound:  TCP 22 from <my-ip>/32
└── Outbound: All traffic to 0.0.0.0/0

nat-sg (NAT Instance)
├── Inbound:  TCP 80 from 10.0.3.0/24, 10.0.4.0/24
│            TCP 443 from 10.0.3.0/24, 10.0.4.0/24
└── Outbound: All traffic to 0.0.0.0/0

webserver-sg (Private Web Server)
├── Inbound:  TCP 22 from bastion-sg (Security Group Chaining)
│            TCP 80 from 10.0.0.0/16 (VPC CIDR)
└── Outbound: All traffic to 0.0.0.0/0

pingtest-sg (Diagnostic Ping Testing)
├── Inbound:  ICMP from 10.0.0.0/16 (VPC CIDR)
└── Outbound: All traffic to 0.0.0.0/0
```

---

## NAT Instance Configuration (User Data)

Since AWS deprecated the dedicated NAT AMI, the NAT Instance was configured using a standard Amazon Linux 2 AMI with the following user-data script:

```bash
#!/bin/bash
# Enable IP forwarding
sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf

# Configure iptables for NAT masquerading
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Save iptables rules across reboots
service iptables save
chkconfig iptables on
```

After launching the instance, the Source/Destination Check must be disabled:

```bash
aws ec2 modify-instance-attribute --instance-id <nat-instance-id> --no-source-dest-check
```

---

## Web Server Configuration (User Data)

```bash
#!/bin/bash
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Private Web Server Running!</h1><p>Server is in private subnet AZ-1</p>" > /var/www/html/index.html
```

---

## Testing and Verification

| Test | Command | Expected Result | Concept Verified |
|------|---------|----------------|------------------|
| SSH into Bastion | `ssh -i key.pem ec2-user@<bastion-eip>` | Successfully connected | IGW + Public Subnet + Security Group |
| SSH Bastion to Private | `ssh -i key.pem ec2-user@<private-ip>` | Successfully connected | Security Group Chaining + Bastion Pattern |
| NAT Outbound | `curl -I http://google.com` from private server | HTTP 301/200 response | NAT Instance + Private Route Table |
| Web Server Local | `curl http://localhost` from private server | HTML response with greeting | User-data automation + httpd |

All four tests passed successfully, confirming the complete architecture functions as designed.

---

## Cost Optimization Strategy

| Resource | Standard Cost | Our Cost | Savings |
|----------|--------------|----------|---------|
| NAT Gateway | ~$32/month | $0 (NAT Instance) | $32/month |
| Application Load Balancer | ~$16/month | $0 (skipped) | $16/month |
| Elastic IPs | $0 when running | Released when stopped | $7.20/month |
| EC2 Instances | $0 (Free Tier) | $0 | $0 |
| **Total** | **~$55/month** | **~$0/month** | **~$55/month** |

---

## AWS CLI Commands Used

All resources were provisioned using AWS CLI, following an Infrastructure as Code approach:

- `aws ec2 create-vpc` — VPC creation with DNS hostnames
- `aws ec2 create-subnet` — Subnet creation across multiple AZs
- `aws ec2 modify-subnet-attribute` — Enable auto-assign public IP on public subnets
- `aws ec2 create-internet-gateway` — IGW for internet connectivity
- `aws ec2 attach-internet-gateway` — Attach IGW to VPC
- `aws ec2 create-route-table` — Route table configuration
- `aws ec2 create-route` — Route entries (IGW and NAT)
- `aws ec2 associate-route-table` — Subnet-route table associations
- `aws ec2 create-security-group` — Firewall rule groups
- `aws ec2 authorize-security-group-ingress` — Inbound rules
- `aws ec2 run-instances` — EC2 instance provisioning with user-data
- `aws ec2 allocate-address` — Elastic IP allocation
- `aws ec2 associate-address` — Elastic IP association
- `aws ec2 modify-instance-attribute` — Disable source/dest check on NAT
- `aws ec2 create-key-pair` — SSH key pair generation

---

## Interview Questions This Project Answers

**1. How do you secure private resources in AWS?**
Place them in private subnets with no public IP addresses, accessible only through a Bastion Host. The private route table has no IGW route, making the resources unreachable from the internet.

**2. What is Security Group chaining?**
Referencing one security group in another security group's inbound rules. Instead of managing IP addresses, the private server trusts traffic originating from the bastion-sg. This enables dynamic access control — if the bastion instance changes, the chain automatically updates.

**3. NAT Instance vs NAT Gateway?**
NAT Gateway is a fully managed AWS service that scales automatically and costs approximately $32/month. NAT Instance is a self-managed EC2 instance configured with IP forwarding and iptables, eligible for the free tier. NAT Gateway is recommended for production; NAT Instance works well for development and learning.

**4. How does a private instance access the internet?**
The private route table directs 0.0.0.0/0 traffic to the NAT Instance in the public subnet. The NAT Instance forwards the request to the Internet Gateway, which sends it to the internet. Return traffic follows the reverse path back to the private instance.

**5. Why disable Source/Dest check on NAT Instance?**
By default, EC2 instances check that the source and destination of network traffic matches their own IP. A NAT instance must forward traffic on behalf of other instances, so the traffic's source IP is not the NAT's own IP. Disabling this check allows the NAT to properly forward packets.

**6. What is the purpose of a Bastion Host?**
A Bastion Host (jump box) is a secure entry point in the public subnet that provides controlled SSH access to private instances. It implements defense-in-depth by ensuring private instances are never directly exposed to the internet, and all access is logged and auditable through the bastion.

**7. How do you achieve high availability in AWS?**
Distribute resources across multiple Availability Zones. Each AZ is an isolated data center with independent power, cooling, and networking. If one AZ fails, resources in other AZs continue operating. This architecture uses two AZs as the foundation for HA.

---

## Cleanup

To avoid charges when not actively using the project:

```bash
# Terminate instances (also deletes root EBS volumes)
aws ec2 terminate-instances --instance-ids <instance-id> --region us-east-1

# Release Elastic IPs
aws ec2 disassociate-address --association-id <assoc-id> --region us-east-1
aws ec2 release-address --allocation-id <alloc-id> --region us-east-1
```

The following resources incur no cost and can remain: VPC, Subnets, Internet Gateway, Route Tables, Security Groups, and Key Pairs.

---

## Technologies and Services

- **Amazon VPC** — Virtual network isolation and segmentation
- **Amazon EC2** — Compute instances (Bastion, NAT, Web Server)
- **Internet Gateway** — VPC internet connectivity
- **Route Tables** — Network traffic routing and access control
- **Security Groups** — Stateful instance-level firewalls
- **Elastic IP** — Static public IP addresses
- **User Data** — Instance boot-time automation scripts
- **AWS CLI** — Infrastructure as Code approach

---

Built by [Ritesh Morage](https://github.com/riteshmorage) | AWS Cloud Infrastructure Project
