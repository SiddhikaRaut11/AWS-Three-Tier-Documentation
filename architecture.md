# AWS Three-Tier Architecture

## High-Level Design

```mermaid
flowchart TB
    subgraph VPC[AWS VPC]
        subgraph PUBLIC[Public Subnets]
            ALB[Application Load Balancer]
            NAT[NAT Gateway]
        end
        subgraph APP[Private Application Subnets]
            A[EC2 Instance A]
            B[EC2 Instance B]
        end
        subgraph DB[Private Database Subnets]
            R[(RDS MySQL)]
        end
    end
    Internet[Internet] --> ALB
    ALB --> A
    ALB --> B
    A --> R
    B --> R
    A --> NAT
    B --> NAT
```

The architecture separates the presentation, application and database responsibilities into isolated network tiers.
