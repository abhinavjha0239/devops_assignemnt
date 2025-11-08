# Lecture 2 — AWS & Linux Fundamentals

## 1. AWS Regions & Availability Zones

### Region
A geographic location containing multiple AZs.
Provides:
- Data sovereignty
- Fault isolation
- Low latency

Example: ap-south-1

---

### Availability Zone (AZ)
- Separate datacenter
- Connected with low latency
- Used for redundancy

Best practice: deploy across multiple AZs.

---

## 2. VPC (Virtual Private Cloud)
An isolated virtual network in AWS.

You define:
- CIDR ranges
- Subnets
- Route tables
- Internet gateways
- Security groups

---

## 3. Subnets
A subnet is a segment of a VPC.

Types:
- Public → Internet access
- Private → Internal only
- Isolated → No internet

Best Practices:
- Use multi-AZ
- Plan CIDR for scaling
- Use NAT gateway for private subnets

---

## 4. EC2 Configuration Fields

### AMI
OS image for instance.
Examples:
- Amazon Linux
- Ubuntu
- Windows

---

### Instance Type
Defines CPU, RAM, network.
Examples:
- t3.micro (small workloads)
- m5.large (bigger workloads)

---

### Key Pair
Used for SSH login.
Without it, access becomes difficult.

---

### Security Groups
Virtual firewall.
Controls inbound/outbound traffic.

---

### Storage
EBS volumes:
- gp3 (general purpose)
- io1/io2 (high IOPS)

Options:
- Encryption
- Delete on termination
- Size & IOPS config

---

## 5. Linux Basics

### Linux Kernel
Manages:
- CPU
- Memory
- Filesystems
- Devices
- Networking

---

### Shell
Command-line interface.
Examples:
- bash
- zsh
- fish

Why learn shell?
- Automation
- DevOps scripting
- Debugging