# Architecture

## Overview

This project implements a production-style Virtual Private Cloud (VPC) architecture in AWS that follows industry best practices for security, scalability, and high availability.

The infrastructure is designed to separate workloads into multiple network tiers while providing secure internet connectivity and fault tolerance across multiple Availability Zones.

---

## Architecture Components

### Virtual Private Cloud (VPC)

- Name: Phoenix-VPC
- CIDR Block: 10.0.0.0/16
- Region: ap-south-1 (Mumbai)

The VPC provides an isolated networking environment for all AWS resources.

---

### Public Subnets

Two public subnets are deployed across separate Availability Zones.

Purpose:

- Internet-facing resources
- NAT Gateway
- Future Load Balancer deployment
- Bastion Host (optional)

---

### Private Application Subnets

Application resources are isolated inside private subnets.

Purpose:

- EC2 Application Servers
- Backend Services
- Internal APIs

These resources have no direct internet access.

---

### Private Database Subnets

Database workloads remain completely isolated.

Purpose:

- Amazon RDS
- Database Servers
- Internal Storage Services

Database resources are protected from direct public access.

---

### Internet Gateway

The Internet Gateway enables internet connectivity for public subnets.

Public Route Table:

0.0.0.0/0 → Internet Gateway

---

### NAT Gateway

The NAT Gateway allows private resources to access the internet for software updates and package installations while preventing inbound internet connections.

Private Route Table:

0.0.0.0/0 → NAT Gateway

---

### Multi-Availability Zone Design

Resources are distributed across:

- ap-south-1a
- ap-south-1b

Benefits include:

- High Availability
- Fault Tolerance
- Improved Reliability

---

## Network Flow

Inbound Traffic

Internet
↓
Internet Gateway
↓
Public Subnet

Outbound Traffic from Private Resources

Private Subnet
↓
Private Route Table
↓
NAT Gateway
↓
Internet Gateway
↓
Internet

---

## Architecture Diagram

![Architecture](Architecture/aws-project-02-vpc-architecture.png)