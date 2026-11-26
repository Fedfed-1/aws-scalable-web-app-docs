# Scalable Web Application on AWS (ALB + Auto Scaling + Multi-AZ RDS)

[**🐛 Bug Report**](../../issues/new) | [**🚧 Feature Request**](../../issues/new) | [**❓ General Question**](../../issues/new)

## Table of Contents

- [Solution Overview](#solution-overview)
- [Architecture Diagram](#architecture-diagram)
- [Request Flow](#request-flow)
- [AWS Services Used](#aws-services-used)
- [Network Design](#network-design)
- [Security](#security)
- [High Availability and Scalability](#high-availability-and-scalability)
- [Monitoring and Alerting](#monitoring-and-alerting)
- [Deploying the Solution](#deploying-the-solution)
  - [Prerequisites](#prerequisites)
  - [1. Clone the repository](#1-clone-the-repository)
  - [2. Deploy the infrastructure](#2-deploy-the-infrastructure)
  - [3. Validate the deployment](#3-validate-the-deployment)
- [Cost Estimate and Cleanup](#cost-estimate-and-cleanup)
- [Learning Outcomes](#learning-outcomes)
- [Repository Structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

# Solution Overview

This solution deploys a production-style, highly available web application on AWS. EC2 instances run in **private subnets** across **two Availability Zones**, behind an **Application Load Balancer (ALB)** protected by **AWS WAF**. **Amazon CloudFront** caches static assets stored in **Amazon S3**, and a **Multi-AZ Amazon RDS** database provides automatic failover. Access to servers uses **AWS Systems Manager Session Manager**, so no bastion host or open SSH port is needed, and **Amazon CloudWatch** with **Amazon SNS** provides dashboards and alarm notifications.

# Architecture Diagram

![Architecture diagram](docs/architecture.png)

## Request Flow

1. A user opens the website. **Route 53** resolves the domain name.
2. Static content (images, CSS, JS) is requested from **CloudFront**, which serves it from its edge cache or fetches it from the **S3 bucket**.
3. Dynamic requests go to the **Application Load Balancer** in the public subnets, through the **Internet Gateway**. **AWS WAF** inspects each request first.
4. The ALB forwards healthy requests to **EC2 instances** in the private app subnets (managed by the **Auto Scaling Group**).
5. The application reads and writes data in **Amazon RDS** (primary) in the private DB subnets. If the primary fails, RDS promotes the **standby** in the other AZ.
6. EC2 instances reach the internet (for updates and Systems Manager) only through the **NAT Gateway** in their own AZ.
7. **CloudWatch** collects metrics and logs, and **SNS** sends alarm notifications.

## AWS Services Used

| Service | Purpose |
|---|---|
| VPC | Isolated network with public and private subnets in 2 AZs |
| EC2 + Launch Template | Application servers |
| Auto Scaling Group | Keeps the right number of instances, replaces unhealthy ones |
| Application Load Balancer | Layer 7 routing and health checks |
| AWS WAF | Blocks common web attacks (OWASP Top 10) |
| CloudFront | Caches static assets and reduces latency |
| S3 | Stores static assets (private, accessed through CloudFront OAC) |
| RDS (MySQL) Multi-AZ | Managed database with automated failover |
| Route 53 | DNS, alias records and health checks |
| Systems Manager | Session Manager for secure access without a bastion host |
| CloudWatch | Dashboards, metrics, alarms |
| SNS | Email notifications for alarms |

## Network Design

**VPC CIDR:** `10.0.0.0/16` (change if needed)

| Subnet | AZ | CIDR | Type | Contains |
|---|---|---|---|---|
| public-a | AZ-a | `10.0.1.0/24` | Public | ALB, NAT Gateway |
| public-b | AZ-b | `10.0.2.0/24` | Public | ALB, NAT Gateway |
| private-app-a | AZ-a | `10.0.11.0/24` | Private | EC2 (ASG) |
| private-app-b | AZ-b | `10.0.12.0/24` | Private | EC2 (ASG) |
| private-db-a | AZ-a | `10.0.21.0/24` | Private | RDS primary |
| private-db-b | AZ-b | `10.0.22.0/24` | Private | RDS standby |

**Route tables**

| Route table | Destination | Target |
|---|---|---|
| Public | `10.0.0.0/16` | local |
| Public | `0.0.0.0/0` | Internet Gateway |
| Private app (per AZ) | `10.0.0.0/16` | local |
| Private app (per AZ) | `0.0.0.0/0` | NAT Gateway in the same AZ |
| Private DB | `10.0.0.0/16` | local (no internet route) |

**NACLs:** a custom NACL per subnet tier. Allow only the ports each tier needs, and remember NACLs are stateless, so allow return traffic (ephemeral ports `1024-65535`).

## Security

**Security Groups (least privilege)**

| Security Group | Inbound | Outbound |
|---|---|---|
| `alb-sg` | 80/443 from `0.0.0.0/0` (or the CloudFront prefix list) | App port to `ec2-sg` |
| `ec2-sg` | App port (e.g. 80) from `alb-sg` only | 443 to internet (via NAT), 3306 to `rds-sg` |
| `rds-sg` | 3306 from `ec2-sg` only | None needed |

**AWS WAF (attached to the ALB)**

- AWS Managed Rules: Core rule set (OWASP Top 10 coverage)
- AWS Managed Rules: Known bad inputs
- AWS Managed Rules: SQL injection
- Rate-based rule to limit abusive IPs

**Access without a bastion host**

- EC2 instances use an IAM instance profile with `AmazonSSMManagedInstanceCore`.
- Connect with **Systems Manager Session Manager**. No SSH port is open and no public IP is needed.
- S3 is private. Only CloudFront can read it (Origin Access Control).
- RDS storage is encrypted, and the database is never publicly accessible.

## High Availability and Scalability

- **Two AZs:** every tier exists in both AZs, and each AZ has its own NAT Gateway.
- **ALB health checks:** path `/health`, healthy threshold 2, interval 30 seconds. Unhealthy targets are removed automatically.
- **Auto Scaling Group:** min 2, desired 2, max 4 (adjust as needed), spread across both private app subnets.
- **Target tracking policy:** keep average CPU at about 50%.
- **Step scaling policy:** add more instances when CPU stays above 70% / 85%.
- **RDS Multi-AZ:** synchronous replication to the standby with automatic failover (typically 1-2 minutes).
- **CloudFront:** caches static assets to reduce load on the application.

## Monitoring and Alerting

| Alarm | Condition | Action |
|---|---|---|
| ASG high CPU | CPU > 80% for 5 min | SNS email |
| ALB unhealthy hosts | UnHealthyHostCount >= 1 | SNS email |
| ALB 5xx errors | 5xx count above threshold | SNS email |
| RDS CPU | CPU > 80% | SNS email |
| RDS free storage | Below threshold | SNS email |

A **CloudWatch dashboard** shows ALB request count and latency, ASG instance count, EC2 CPU, and RDS connections and CPU.

## Deploying the Solution

### Prerequisites

- An AWS account and the [AWS Command Line Interface](https://aws.amazon.com/cli/) configured (`aws configure`)
- A domain name in Route 53 (optional)
- An email address for SNS alarm notifications
- Git installed

### 1. Clone the repository

```
git clone https://github.com/Fedfed-1/aws-scalable-web-app-docs.git
cd aws-scalable-web-app-docs
```

### 2. Deploy the infrastructure

This repository contains the architecture documentation and diagram only. Follow these steps in order in the AWS Console:

1. **Create the VPC**: 2 public and 4 private subnets, Internet Gateway, 2 NAT Gateways, route tables, NACLs.
2. **Create Security Groups**: `alb-sg`, `ec2-sg`, `rds-sg`.
3. **Create the RDS Multi-AZ instance** in a DB subnet group made of the two private DB subnets.
4. **Create the IAM role** for EC2 (`AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`).
5. **Create the Launch Template** (AMI, instance type, IAM profile, `ec2-sg`, user data to install the app).
6. **Create the ALB and Target Group** (health check path `/health`) in the public subnets.
7. **Create the Auto Scaling Group** in the private app subnets, attach it to the target group, and add the scaling policies.
8. **Create and attach AWS WAF** with the managed rules to the ALB.
9. **Create the S3 bucket and CloudFront distribution** (Origin Access Control, cache policy for static files).
10. **Create Route 53 records**: an alias to the ALB for the app (with a health check) and an alias to CloudFront for static assets.
11. **Create the SNS topic, CloudWatch alarms, and dashboard.**

> If you deploy with Terraform or CloudFormation, replace this list with the commands, for example:
> ```
> cd deployment
> terraform init
> terraform apply -var="alert_email=you@example.com"
> ```

### 3. Validate the deployment

Run the tests below to prove the architecture works. Add screenshots of each result to `docs/screenshots/`.

| Test | How | Expected result |
|---|---|---|
| Load balancing | Refresh the site and check the instance ID shown | Requests reach both AZs |
| Self-healing | Terminate one EC2 instance | ASG launches a replacement |
| Auto scaling | Run a load test (for example `ab` or `hey`) | Instance count increases, then scales in |
| RDS failover | Reboot the DB with failover | App reconnects to the standby in the other AZ |
| WAF | Send a test SQL injection request | Request is blocked (403) |
| Session Manager | Connect to an instance from the console | Shell opens with no SSH or public IP |
| Alarms | Trigger a CPU alarm | SNS email arrives |

## Cost Estimate and Cleanup

The main costs are **NAT Gateways**, **RDS Multi-AZ**, the **ALB**, and **EC2**. Use the AWS Pricing Calculator for an estimate.

**To avoid charges, delete in this order:** Route 53 records, CloudFront, WAF, ASG, ALB and target group, RDS (disable deletion protection first), NAT Gateways and Elastic IPs, VPC, S3 bucket, SNS and CloudWatch resources.

## Learning Outcomes

- Design a VPC with correct subnets, route tables, and NAT Gateways
- Build a highly available architecture across multiple AZs
- Configure ALB listener rules and target group health checks
- Implement Auto Scaling with target tracking and step scaling
- Secure the application with WAF, Security Groups, and private subnets
- Use Session Manager as a bastion-free access method

## Repository Structure

```
.
├── docs/
│   └── architecture.png   # Architecture diagram (source image: Project.png)
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues as described in [SECURITY.md](SECURITY.md).

## License

Copyright (c) 2026 Fady George. Licensed under the MIT License. See [LICENSE](LICENSE).
