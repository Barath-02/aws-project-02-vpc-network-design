# 🌐 AWS Project 02 - Production VPC Network Design


## 📌 Project Overview

This project demonstrates the design and implementation of a highly available, production-style Virtual Private Cloud (VPC) architecture in Amazon Web Services (AWS).

The infrastructure follows cloud networking best practices by separating resources into public and private subnets across two Availability Zones. It includes Internet connectivity through an Internet Gateway, secure outbound internet access using a NAT Gateway (created temporarily for testing), and properly configured Route Tables for network traffic management.

This project was built to strengthen practical AWS networking skills and simulate how enterprise cloud environments are designed for scalability, security, and high availability.

## 🏗️ Architecture Summary

The infrastructure includes:

- 1 Custom VPC
- 6 Subnets
  - 2 Public Subnets
  - 2 Private Application Subnets
  - 2 Private Database Subnets
- Internet Gateway
- NAT Gateway (Lab Demonstration)
- Elastic IP
- Public Route Table
- Private Route Table
- Multi-AZ Design (ap-south-1a & ap-south-1b)

## 🎯 Project Objectives

- Design a production-style AWS VPC from scratch.
- Implement network segmentation using public and private subnets.
- Configure secure internet access using an Internet Gateway.
- Demonstrate private subnet outbound connectivity using a NAT Gateway.
- Configure Route Tables and subnet associations.
- Apply AWS networking best practices for scalability, availability, and security.
- Document the complete deployment process for reproducibility.

## ☁️ AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon VPC | Create an isolated virtual network |
| Subnets | Separate public, application, and database tiers |
| Internet Gateway | Enable internet access for public subnets |
| NAT Gateway | Allow outbound internet access from private subnets |
| Elastic IP | Provide a static public IP for the NAT Gateway |
| Route Tables | Control network traffic routing |
| Availability Zones | Improve high availability and fault tolerance |

## ✨ Project Features

- Custom VPC with CIDR block `10.0.0.0/16`
- Six subnets distributed across two Availability Zones
- Public and private network segregation
- Internet Gateway for inbound and outbound public traffic
- NAT Gateway for secure outbound internet access from private subnets
- Dedicated Route Tables for public and private traffic
- Enterprise-inspired network architecture
- Fully documented deployment with screenshots

##  🖼️ Architecture Diagram

The following diagram illustrates the production-style VPC architecture implemented in this project.

![AWS Project 02 Architecture](Architecture/aws-project-02-vpc-architecture.png)

##  🌐 Network Design

### VPC

| Property | Value |
|----------|-------|
| VPC Name | Phoenix-VPC |
| Region | ap-south-1 (Mumbai) |
| CIDR Block | 10.0.0.0/16 |

### Subnet Design

| Subnet | CIDR | Availability Zone | Purpose |
|---------|------|-------------------|---------|
| Public Subnet A | 10.0.1.0/24 | ap-south-1a | Public Resources |
| Public Subnet B | 10.0.2.0/24 | ap-south-1b | Public Resources |
| Private App A | 10.0.11.0/24 | ap-south-1a | Application Tier |
| Private App B | 10.0.12.0/24 | ap-south-1b | Application Tier |
| Private DB A | 10.0.21.0/24 | ap-south-1a | Database Tier |
| Private DB B | 10.0.22.0/24 | ap-south-1b | Database Tier |

## 🛣️ Routing Configuration

### Public Route Table

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

### Private Route Table

| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

##  📷 Deployment Screenshots

### 1. VPC

![VPC](Screenshots/01-VPC.png)

---

### 2. Subnets

![Subnets](Screenshots/02-Subnets.png)

---

### 3. Internet Gateway

![Internet Gateway](Screenshots/04-Internet-Gateway.png)

---

### 4. NAT Gateway

![NAT Gateway](Screenshots/08-NAT-Gateway.png)

---

### 5. Private Route Table

![Private Route Table](Screenshots/09-Private-Route-Table.png)