# Highly Available Web Architecture on AWS (Console-Based)

A highly available web architecture built entirely with the AWS Management Console. Web servers run in private subnets across two Availability Zones, behind an Application Load Balancer, managed by an Auto Scaling Group, with static content stored in S3 and delivered through CloudFront.

> **Documentation status:** Items marked **Needs confirmation** are not stated in the original README and cannot be verified from this repository. Check each one against your AWS account and replace the note with the real value before publishing.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives and Key Features](#2-objectives-and-key-features)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [Infrastructure Components Explained](#5-infrastructure-components-explained)
6. [Execution Flow](#6-execution-flow)
7. [Repository Structure](#7-repository-structure)
8. [Prerequisites](#8-prerequisites)
9. [Step-by-Step Implementation](#9-step-by-step-implementation)
10. [Verification and Testing](#10-verification-and-testing)
11. [Security Considerations](#11-security-considerations)
12. [Troubleshooting](#12-troubleshooting)
13. [Cleanup and Resource Deletion](#13-cleanup-and-resource-deletion)
14. [Future Improvements](#14-future-improvements)
15. [Learning Outcomes](#15-learning-outcomes)

---

## 1. Project Overview

This project deploys a static website on a load-balanced, auto-scaling web tier. The infrastructure is created manually in the AWS Management Console, so there is no Terraform or CloudFormation code.

**Problem it addresses:** a single web server is a single point of failure, is exposed directly to the internet, and cannot absorb traffic spikes. This design removes those weaknesses by:

- Spreading servers across two Availability Zones (AZs).
- Keeping servers in private subnets with no public IP addresses.
- Using an Auto Scaling Group to replace failed instances and add capacity.
- Serving users through a CDN to reduce latency.

## 2. Objectives and Key Features

- Multi-AZ deployment (2 Availability Zones).
- Custom VPC with 2 public and 2 private subnets.
- Application Load Balancer (ALB) in the public subnets as the only entry point for external traffic.
- EC2 instances in private subnets, managed by an Auto Scaling Group (ASG).
- Launch Template using a custom AMI with the AWS CLI and NGINX preinstalled.
- NAT Gateway for outbound internet access from private instances.
- S3 bucket as the source of static website content.
- CloudFront for global content delivery.

## 3. Technology Stack

| Component | Role in this project |
|---|---|
| Amazon VPC | Isolated network containing all resources |
| Amazon EC2 + Auto Scaling Group | Runs and maintains the web servers |
| Launch Template + custom AMI | Defines how every instance is built |
| Application Load Balancer | Distributes incoming HTTP traffic |
| NAT Gateway | Outbound-only internet access for private instances |
| Amazon S3 | Stores static website files |
| Amazon CloudFront | CDN in front of the application |
| NGINX | Web server on each instance |
| AWS CLI | Syncs content from S3 to each instance |

## 4. System Architecture

The original project includes a diagram image (`architecture.png`):

<p align="center">
  <img src="architecture.png" width="800" alt="AWS architecture diagram"/>
</p>

The Mermaid diagram below shows the same design as text. It is rendered directly by GitHub.

```mermaid
flowchart TB
    User([Users / Internet])
    CF[CloudFront Distribution]
    S3[(S3 Bucket<br/>static content)]

    subgraph VPC[Custom VPC]
        IGW[Internet Gateway]
        subgraph AZ1[Availability Zone 1]
            PUB1[Public Subnet 1<br/>ALB node, NAT Gateway]
            PRIV1[Private Subnet 1<br/>EC2 / NGINX]
        end
        subgraph AZ2[Availability Zone 2]
            PUB2[Public Subnet 2<br/>ALB node]
            PRIV2[Private Subnet 2<br/>EC2 / NGINX]
        end
        ALB{{Application Load Balancer}}
        ASG[[Auto Scaling Group]]
    end

    User --> CF
    CF -. origin: needs confirmation .-> ALB
    IGW --- ALB
    ALB --> PRIV1
    ALB --> PRIV2
    ASG -. launches and replaces .-> PRIV1
    ASG -. launches and replaces .-> PRIV2
    PRIV1 -- outbound via NAT --> PUB1
    PRIV2 -- outbound via NAT --> PUB1
    S3 -- aws s3 sync --> PRIV1
    S3 -- aws s3 sync --> PRIV2
```

**How to read the diagram:**

- Solid arrows show traffic or data movement. Dotted arrows show management relationships or items to confirm.
- Users reach the application through CloudFront and the ALB. They never reach the EC2 instances directly.
- Instances pull their website content from S3 using the AWS CLI.
- Instances reach S3 (and the internet) through the NAT Gateway in a public subnet.

> **Needs confirmation:** the CloudFront origin (ALB or S3), whether there is one NAT Gateway or one per AZ, and whether S3 is reached through the NAT Gateway or an S3 VPC endpoint. Update the diagram to match.

## 5. Infrastructure Components Explained

### 5.1 Networking layer: VPC and subnets

**What it is:** a VPC is your private, logically isolated network in AWS. It is divided into subnets, each located in one Availability Zone.

**Why it is used:** it gives full control over which resources can talk to the internet and to each other.

**In this project:**

- **Public subnets (2):** have a route to the Internet Gateway. They host the load balancer and the NAT Gateway.
- **Private subnets (2):** have no direct route from the internet. They host the web servers. Their outbound route points to the NAT Gateway.
- Two AZs mean an outage in one data center does not take the site down.

> **Needs confirmation:** the region, VPC CIDR block, and each subnet's CIDR block.

### 5.2 Application Load Balancer

**What it is:** a Layer 7 (HTTP/HTTPS) load balancer.

**Why it is used:** it is the single public entry point. It spreads requests across healthy instances in both AZs and stops sending traffic to an instance that fails its health check.

**How it connects:** it sits in the public subnets and forwards requests to a target group that the Auto Scaling Group registers instances into.

> **Needs confirmation:** listener port(s) (HTTP 80 only, or HTTPS 443), target group name, and health check path.

### 5.3 Compute layer: EC2 and Auto Scaling Group

**What it is:** the ASG keeps a defined number of EC2 instances running and replaces unhealthy ones automatically.

**Why it is used:** it provides self-healing and the ability to scale out when load increases.

**In this project:** instances run in the private subnets, are not publicly accessible, and receive traffic only through the load balancer.

> **Needs confirmation:** minimum, desired, and maximum capacity; instance type; scaling policy (if any); whether the ASG uses ELB health checks.

### 5.4 Launch Template and custom AMI

**What it is:** a Launch Template defines how each instance is created (AMI, instance type, security group, and so on). The custom AMI is a pre-built machine image.

**Why it is used:** every instance starts identical and ready to serve traffic quickly, with no manual setup.

**In this project:** the custom AMI has the **AWS CLI** and **NGINX** installed and configured.

> **Needs confirmation:** base OS of the AMI (for example Amazon Linux 2023 or Ubuntu), instance type, and how the S3 sync is triggered (see 5.5).

### 5.5 Content deployment: S3 to EC2

**What it is:** static website files live in an S3 bucket. Each instance copies them into NGINX's web root with:

```bash
aws s3 sync s3://<your-bucket-name> /usr/share/nginx/html/
```

**Why it is used:** content can be updated in one place (S3) instead of rebuilding the AMI.

**What must be true for this to work:**

1. The instance needs permission to read the bucket, normally through an **IAM instance profile** attached to the Launch Template.
2. The instance needs a network path to S3 (through the NAT Gateway or an S3 VPC endpoint).

> **Needs confirmation:** the original README does not say how the sync runs (EC2 user data at boot, a cron job, or a manual command), nor which IAM role is attached. Document the actual method here. The original bucket name was `user-bucket-hit`; S3 bucket names are globally unique, so anyone reproducing this project must choose their own.

### 5.6 NAT Gateway

**What it is:** a managed service that lets private instances start outbound connections to the internet without being reachable from it.

**Why it is used:** instances need outbound access for S3 sync and package updates, but must stay unreachable from outside.

**How it connects:** it is placed in a public subnet (with an Elastic IP), and the private route tables send `0.0.0.0/0` to it.

### 5.7 CloudFront

**What it is:** AWS's content delivery network, with edge locations around the world.

**Why it is used:** it caches content close to users, which reduces latency and load on the origin.

> **Needs confirmation:** the origin type, cache behavior, and whether HTTPS is enforced.

## 6. Execution Flow

**Request flow**

1. A user opens the CloudFront domain name in a browser.
2. CloudFront serves the content from its edge cache. On a cache miss, it requests the content from its origin.
3. The request reaches the Application Load Balancer in the public subnets.
4. The ALB selects a healthy target in one of the two AZs.
5. NGINX on that EC2 instance (in a private subnet) returns the page from `/usr/share/nginx/html/`.

**Instance lifecycle flow**

1. The Auto Scaling Group launches an instance from the Launch Template and custom AMI.
2. The instance syncs website content from S3.
3. The instance passes the ALB health check and begins receiving traffic.
4. If an instance becomes unhealthy, the ASG replaces it.

## 7. Repository Structure

> **Needs confirmation:** the original README does not list repository contents. The structure below is the minimum implied by the README. Replace it with the output of `tree -L 2`.

```text
.
├── README.md
├── architecture.png      # architecture diagram referenced by the README
└── <website files>       # static content uploaded to the S3 bucket
```

## 8. Prerequisites

- An AWS account with permission to create VPC, EC2, Auto Scaling, ELB, IAM, S3, and CloudFront resources.
- Familiarity with the AWS Management Console.
- AWS CLI installed locally (optional, useful for the verification steps).
- Static website files (for example `index.html`) ready to upload.
- Awareness of cost: the NAT Gateway and the Application Load Balancer are billed per hour while they exist. See [Cleanup](#13-cleanup-and-resource-deletion).

> **Needs confirmation:** AWS region used and any IAM policies required. If an IAM role is attached to instances, document its policy (read-only access to the content bucket is enough).

## 9. Step-by-Step Implementation

All steps are performed in the **AWS Management Console** unless a command is shown. CIDR values are examples; use the ones from your deployment.

### Step 1: Create the VPC and subnets

**Goal:** build the isolated network.

1. Open **VPC** and create a VPC (example CIDR `10.0.0.0/16`).
2. Create 2 public subnets and 2 private subnets, spread across 2 different Availability Zones (for example `10.0.1.0/24` and `10.0.2.0/24` public, `10.0.3.0/24` and `10.0.4.0/24` private).
3. Create an **Internet Gateway** and attach it to the VPC.
4. Create a public route table with `0.0.0.0/0` to the Internet Gateway and associate it with both public subnets.

**Verify:** the public route table shows the Internet Gateway route, and each subnet is in the intended AZ.

### Step 2: Create the NAT Gateway and private routing

**Goal:** allow private instances outbound access.

1. Allocate an **Elastic IP**.
2. Create a **NAT Gateway** in a public subnet using that Elastic IP.
3. Create a private route table with `0.0.0.0/0` to the NAT Gateway and associate it with both private subnets.

**Verify:** the NAT Gateway state is `Available` and the private route table shows the route.

### Step 3: Create security groups

**Goal:** restrict traffic so only the load balancer can reach the web servers.

1. **ALB security group:** allow inbound HTTP (80) from the internet (and 443 if HTTPS is used).
2. **Instance security group:** allow inbound HTTP (80) **only from the ALB security group**.

**Verify:** the instance security group has no rule open to `0.0.0.0/0`.

> **Needs confirmation:** the security group rules actually used.

### Step 3.5: Create the S3 bucket and upload content

**Goal:** store the website files.

Run on your **local machine**:

```bash
aws s3 mb s3://<your-bucket-name> --region <your-region>
aws s3 cp ./website/ s3://<your-bucket-name>/ --recursive
```

**Verify:**

```bash
aws s3 ls s3://<your-bucket-name>/
```

The files you uploaded should be listed.

### Step 4: Build the custom AMI

**Goal:** create a reusable image with NGINX and the AWS CLI.

1. Launch a temporary EC2 instance.
2. Install and enable NGINX, and make sure the AWS CLI is available.
3. Create an AMI from the instance, then terminate the temporary instance.

Commands run **on the EC2 instance**. These assume Amazon Linux; adjust the package manager for your OS.

```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
aws --version
```

**Verify:** `systemctl status nginx` shows `active (running)`, and the AMI status is `available`.

> **Needs confirmation:** the base OS and the exact install commands used.

### Step 5: Create the IAM role for S3 access

**Goal:** let instances read the content bucket.

1. Create an IAM role for EC2 with a policy allowing `s3:ListBucket` on the bucket and `s3:GetObject` on its objects.
2. Use this role as the instance profile in the Launch Template.

> **Needs confirmation:** the original README does not mention this step. If the bucket is public or credentials are supplied another way, document that instead (a public bucket is not recommended).

### Step 6: Create the Launch Template

**Goal:** define how the ASG builds instances.

1. Select the custom AMI, instance type, instance security group, and IAM instance profile.
2. Add the commands that sync content on boot (for example in **user data**):

```bash
#!/bin/bash
aws s3 sync s3://<your-bucket-name> /usr/share/nginx/html/
systemctl restart nginx
```

> **Needs confirmation:** whether sync is done in user data, cron, or manually.

### Step 7: Create the Application Load Balancer and target group

1. Create a target group (HTTP, port 80) with a health check path such as `/`.
2. Create an internet-facing ALB in the 2 public subnets with the ALB security group.
3. Add a listener on port 80 forwarding to the target group.

**Verify:** the ALB state is `active`.

### Step 8: Create the Auto Scaling Group

1. Use the Launch Template.
2. Select the 2 **private** subnets.
3. Attach the ASG to the ALB target group and enable ELB health checks.
4. Set minimum, desired, and maximum capacity.

**Verify:** instances reach `InService`, and targets in the target group become `healthy`.

### Step 9: Create the CloudFront distribution

1. Create a distribution with the appropriate origin (see the confirmation note in section 5.7).
2. Wait for the status to change from `Deploying` to `Enabled`.

## 10. Verification and Testing

Run on your **local machine**:

```bash
# Through the load balancer
curl -I http://<alb-dns-name>

# Through CloudFront
curl -I https://<cloudfront-domain>.cloudfront.net
```

Both should return `HTTP 200`.

Additional checks:

- **Private instances are not public:** instances have no public IPv4 address, and `ssh` or `curl` directly to them from the internet fails.
- **High availability:** terminate one instance in the EC2 console. The site should stay up, and the ASG should launch a replacement.
- **Multi-AZ:** confirm in the target group that healthy targets exist in both AZs.

## 11. Security Considerations

- Web servers are in private subnets with no public IPs.
- The ALB is the only public entry point; the instance security group should accept traffic only from the ALB security group.
- Use an IAM role for S3 access. Do not store access keys on the AMI or in user data.
- Keep the S3 bucket private and grant read access only to the instance role.
- Do not commit credentials, account IDs, or `.env` files to this repository.

> **Needs confirmation:** whether HTTPS is configured. If the site is HTTP only, say so here and list HTTPS (ACM certificate on CloudFront/ALB) under Future Improvements.

## 12. Troubleshooting

> These are common scenarios for this type of architecture, not confirmed bugs in this project.

**Problem:** the target group shows instances as `unhealthy`.
**Possible cause:** NGINX is not running, the health check path returns a non-200 response, or the instance security group does not allow traffic from the ALB.
**Solution:** check `systemctl status nginx` on the instance, confirm the health check path exists in `/usr/share/nginx/html/`, and confirm the instance security group allows port 80 from the ALB security group.
**Verification:** targets turn `healthy` and `curl -I http://<alb-dns-name>` returns 200.

**Problem:** `aws s3 sync` fails with `AccessDenied` or `Unable to locate credentials`.
**Possible cause:** no IAM instance profile is attached, or the role lacks `s3:ListBucket` / `s3:GetObject`.
**Solution:** attach a role with the required permissions to the Launch Template and launch a new instance.
**Verification:** `aws s3 ls s3://<your-bucket-name>` works on the instance.

**Problem:** `aws s3 sync` hangs or times out from a private instance.
**Possible cause:** missing NAT route in the private route table, or the NAT Gateway is in a subnet without an Internet Gateway route.
**Solution:** confirm the private route table sends `0.0.0.0/0` to the NAT Gateway, and the NAT Gateway's own subnet routes to the Internet Gateway.
**Verification:** the sync command completes.

**Problem:** the site returns `502 Bad Gateway` or `503 Service Unavailable` from the ALB.
**Possible cause:** no healthy targets are registered.
**Solution:** check ASG activity history and target health.
**Verification:** at least one target is `healthy`.

**Problem:** CloudFront shows old content after an update.
**Possible cause:** the edge cache still holds the previous version.
**Solution:** create an invalidation for the changed paths (for example `/*`).
**Verification:** a fresh request returns the new content.

**Problem:** the ASG keeps launching and terminating instances.
**Possible cause:** instances fail ELB health checks before NGINX and content are ready.
**Solution:** increase the health check grace period and confirm the user data script completes.
**Verification:** instances stay `InService`.

## 13. Cleanup and Resource Deletion

Delete in this order to avoid dependency errors and ongoing charges:

1. Disable, then delete the **CloudFront distribution**.
2. Delete the **Auto Scaling Group** (this terminates its instances).
3. Delete the **Application Load Balancer**, then the **target group**.
4. Delete the **Launch Template**.
5. Deregister the **custom AMI** and delete its associated **snapshot**.
6. Delete the **NAT Gateway**, wait until it is `Deleted`, then **release the Elastic IP**.
7. Delete the **security groups**, **subnets**, **route tables**, **Internet Gateway**, and finally the **VPC**.
8. Empty and delete the **S3 bucket**, and remove the **IAM role** if created for this project.

**Verify:** the Billing console shows no remaining NAT Gateway, load balancer, or Elastic IP charges.

## 14. Future Improvements

- Provision the infrastructure with Terraform for repeatable deployments.
- Add HTTPS with AWS Certificate Manager.
- Add a CloudWatch scaling policy and alarms.
- Add a database tier (for example Amazon RDS Multi-AZ) for a full two-tier application.
- Replace the S3 sync step with an automated deployment pipeline.

## 15. Learning Outcomes

- Designing a multi-AZ VPC with public and private subnets.
- Using an ALB with an Auto Scaling Group for availability and self-healing.
- Building a custom AMI and Launch Template.
- Controlling outbound access with a NAT Gateway.
- Delivering content with S3 and CloudFront.
