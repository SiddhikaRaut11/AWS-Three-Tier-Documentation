# AWS Networking Configuration

## VPC
A dedicated Amazon VPC provides an isolated network environment.

## Public Subnets
Used for internet-facing components such as the Application Load Balancer and NAT Gateway.

## Private Application Subnets
EC2 application instances are placed here to prevent direct public access.

## Private Database Subnets
Amazon RDS for MySQL is placed in private database subnets and accepts connections only from authorized application resources.

## Internet Gateway
Provides internet connectivity for resources using public routing.

## NAT Gateway
Allows private resources to initiate outbound internet connections without exposing them to unsolicited inbound traffic.

## Traffic Flow
Internet → ALB → Private EC2 → Private RDS
