# AWS VPC Peering Project

## Project Overview
This project demonstrates private network connectivity between two Amazon Virtual Private Clouds (VPCs) using VPC Peering.

## Project Objectives
- Create and configure two separate AWS VPCs.
- Configure public and private subnets.
- Establish VPC Peering between the two VPCs.
- Configure route tables and security groups.
- Verify private communication between EC2 instances.
## Architecture Diagram

![AWS VPC Peering Architecture](01-Architecture/aws-vpc-peering-architecture.png)

The project uses two VPCs connected through VPC Peering:

- **VPC A:** `10.10.0.0/16`
- **VPC B:** `10.20.0.0/16`
- **Bastion Host:** Provides SSH access to private instances.
- **App-A and App-B:** Private EC2 instances used for connectivity testing.
## AWS Services Used
- Amazon VPC
- VPC Peering
- EC2 Instances
- Subnets
- Route Tables
- Internet Gateway
- Security Groups
- Network ACLs

## Connectivity Testing
The following tests were performed:

- Bastion to App-A connectivity.
- Bastion to App-B connectivity.
- App-A to App-B private connectivity.
- App-B to App-A reverse connectivity.
- SSH access to App-B through the Bastion host.
- Controlled ICMP failure and successful restoration.

## Results
Private connectivity between the two VPCs was successfully verified through ICMP testing. The controlled ICMP restriction test also confirmed that security group rules control network access.

## Documentation
Architecture diagrams, AWS configuration screenshots, connectivity test evidence, and the final project report will be maintained in this repository.

## Security Note
No AWS passwords, access keys, private SSH keys, or other credentials are included in this repository.

---
**Project:** AWS VPC Peering — Connect Two VPCs and Prove Private Connectivity  
**Internship:** EWB Courses
