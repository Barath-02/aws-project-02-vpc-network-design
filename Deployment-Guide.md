#  🚀 Deployment Guide

## Project Overview

This guide provides step-by-step instructions to deploy the production-style AWS Virtual Private Cloud (VPC) architecture created for this project.

The deployment follows AWS networking best practices and demonstrates the implementation of a highly available network across multiple Availability Zones.

---

# Prerequisites

Before starting, ensure you have:

- An active AWS Account
- IAM User with VPC permissions
- AWS Management Console access
- Region set to **ap-south-1 (Mumbai)**

---

# Step 1: Create the VPC

1. Open the AWS Management Console.
2. Navigate to **VPC Dashboard**.
3. Select **Create VPC**.
4. Configure:

| Property | Value |
|----------|-------|
| Name | Phoenix-VPC |
| CIDR | 10.0.0.0/16 |

5. Click **Create VPC**.

---

# Step 2: Create Public Subnets

Create two public subnets.

| Subnet | CIDR | Availability Zone |
|---------|------|-------------------|
| Public Subnet A | 10.0.1.0/24 | ap-south-1a |
| Public Subnet B | 10.0.2.0/24 | ap-south-1b |

---

# Step 3: Create Private Application Subnets

| Subnet | CIDR | Availability Zone |
|---------|------|-------------------|
| Private App A | 10.0.11.0/24 | ap-south-1a |
| Private App B | 10.0.12.0/24 | ap-south-1b |

---

# Step 4: Create Private Database Subnets

| Subnet | CIDR | Availability Zone |
|---------|------|-------------------|
| Private DB A | 10.0.21.0/24 | ap-south-1a |
| Private DB B | 10.0.22.0/24 | ap-south-1b |

---

# Step 5: Create an Internet Gateway

1. Navigate to **Internet Gateways**.
2. Create a new Internet Gateway.
3. Name it **Phoenix-IGW**.
4. Attach it to **Phoenix-VPC**.

---

# Step 6: Configure the Public Route Table

Create a Public Route Table.

Add the following routes:

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Associate:

- Public Subnet A
- Public Subnet B

---

# Step 7: Allocate an Elastic IP

Navigate to **Elastic IPs**.

Allocate a new Elastic IP for the NAT Gateway.

---

# Step 8: Create the NAT Gateway

1. Select **NAT Gateways**.
2. Create a new NAT Gateway.
3. Place it in **Public Subnet A**.
4. Associate the allocated Elastic IP.

Wait until the NAT Gateway status becomes **Available**.

---

# Step 9: Configure the Private Route Table

Create a Private Route Table.

Add:

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

Associate:

- Private App A
- Private App B
- Private DB A
- Private DB B

---

# Step 10: Verify the Deployment

Verify:

- VPC created successfully
- Six subnets created
- Internet Gateway attached
- Route Tables configured
- NAT Gateway available
- Route Table associations completed
- Multi-AZ deployment configured

---

# Cleanup

To avoid unnecessary AWS charges:

- Delete the NAT Gateway.
- Release the Elastic IP.
- Delete any unused resources if the lab is complete.