# AWS Three-Tier Web Application

A portfolio project demonstrating a secure and scalable three-tier web application architecture using AWS.

## Architecture Diagram

```mermaid
flowchart TB
    U[Internet / Users] --> ALB[Application Load Balancer]
    ALB --> A[EC2 Application Instance A]
    ALB --> B[EC2 Application Instance B]
    A --> R[(Amazon RDS MySQL)]
    B --> R
    NAT[NAT Gateway] --> A
    NAT --> B
```

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- EC2
- Application Load Balancer
- Amazon RDS for MySQL
- IAM
- Security Groups
- Amazon S3

## Key Features

- Public and private subnet separation
- Load-balanced application tier
- Private EC2 application instances
- Private RDS MySQL database
- Controlled outbound access through NAT Gateway
- Tier-based Security Groups
- IAM-based access control
- Designed for availability, scalability, security and maintainability

## Request Flow

**Internet → Application Load Balancer → EC2 Application Instances → RDS MySQL**

## Project Objective

Demonstrate practical understanding of AWS networking, compute, load balancing, database services, IAM and secure three-tier architecture.

## Project Status

Portfolio / architecture documentation project. No active AWS deployment is required to view this repository.
