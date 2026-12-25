# ☁️ CloudCart – AWS Cloud Infrastructure

A reusable AWS CloudFormation project designed to provision a secure and scalable cloud environment for a small web application.

The project demonstrates AWS infrastructure design using networking, compute, database, storage, load balancing, and serverless services, with Infrastructure as Code (IaC).

> **Note:** This repository contains a cleaned and parameterized CloudFormation implementation based on the original CloudCart architecture. It has not yet been deployed or validated in an AWS account.

---

## Architecture Overview

The infrastructure is organized into public and private network layers to separate external traffic, application resources, and database resources.

### Architecture Diagram

```mermaid
flowchart TB
    Internet((Internet)) --> ALB[Application Load Balancer]

    subgraph VPC[CloudCart VPC]
        subgraph Public[Public Subnets - Two AZs]
            ALB
            NAT[NAT Gateway]
        end

        subgraph App[Private Application Subnets]
            EC2A[EC2 Instance A]
            EC2B[EC2 Instance B]
        end

        subgraph Data[Private Database Subnets]
            RDS[(Amazon RDS MySQL)]
        end

        ALB --> EC2A
        ALB --> EC2B
        EC2A --> RDS
        EC2B --> RDS
        EC2A -. Outbound Traffic .-> NAT
        EC2B -. Outbound Traffic .-> NAT
    end

    Upload[File Upload] --> S3[Amazon S3]
    S3 --> Lambda[AWS Lambda]
    Lambda --> SNS[Amazon SNS]
```

---

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Creates an isolated cloud network. |
| Public & Private Subnets | Separates public-facing and internal resources. |
| Internet Gateway | Enables internet connectivity for public resources. |
| NAT Gateway | Allows private instances to access external services. |
| Application Load Balancer | Distributes incoming HTTP traffic across EC2 instances. |
| Amazon EC2 | Hosts the sample web application. |
| Amazon RDS (MySQL) | Provides a managed relational database. |
| Amazon S3 | Stores uploaded objects securely. |
| AWS Lambda | Processes S3 object-created events. |
| Amazon SNS | Publishes file-upload notifications. |
| AWS IAM | Manages permissions and service access. |
| AWS CloudFormation | Provisions infrastructure as code. |



## Security Implementation

The template incorporates several security practices:

- Network segmentation using public and private subnets.
- Private database access restricted through security groups.
- S3 Block Public Access enabled.
- Server-side encryption for S3 objects and database storage.
- IAM policies following the principle of least privilege.
- Systems Manager permissions for EC2 management without requiring inbound SSH access.

---

## Deployment Prerequisites

Before deploying the infrastructure, ensure you have:

- An active AWS account.
- AWS CLI configured or access to the AWS CloudFormation console.
- An AWS region supporting the selected services and instance types.
- A globally unique S3 bucket suffix.
- A secure database password.

### Validate the CloudFormation Template

```bash
aws cloudformation validate-template \
  --template-body file://cloudformation/cloudcart-infrastructure.yaml
```

Review all parameters and estimated AWS costs before creating the stack.

---

## Project Scope & Limitations

- The infrastructure uses two EC2 application instances behind an Application Load Balancer.
- The RDS database is configured as Single-AZ.
- Auto Scaling is not configured.
- The EC2 bootstrap script installs a basic Apache web page for testing the load balancer.
- The template has not yet been deployed or tested in an AWS account.
- The infrastructure includes billable AWS resources, such as NAT Gateway, ALB, EC2, and RDS.

---

## Key Learning Outcomes

- Designing AWS network architecture using VPC and subnet segmentation.
- Understanding public and private cloud resource placement.
- Configuring load balancing and application connectivity.
- Integrating managed database and object storage services.
- Building event-driven workflows using S3, Lambda, and SNS.
- Applying IAM permissions and network security controls.
- Managing cloud infrastructure using AWS CloudFormation.

---

## 💻 Technologies

`AWS` `CloudFormation` `YAML` `VPC` `EC2` `ALB` `RDS` `S3` `Lambda` `SNS` `IAM`
