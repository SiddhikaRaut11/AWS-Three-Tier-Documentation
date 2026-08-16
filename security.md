# Security Design

Security is implemented using multiple layers of access control.

## Security Groups

**ALB Security Group:** Allows required client traffic to reach the load balancer.

**Application Security Group:** Allows application traffic only from the ALB security group.

**Database Security Group:** Allows MySQL traffic only from the application tier.

## IAM
IAM roles provide AWS permissions to resources without storing long-term credentials on EC2 instances.

## Security Principles

- Least-privilege access
- Private application and database tiers
- Restricted inbound rules
- Tier-to-tier Security Groups
- No hard-coded credentials
- HTTPS recommended for production
