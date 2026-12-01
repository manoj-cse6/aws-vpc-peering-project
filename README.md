# aws-vpc-peering-project
AWS VPC Peering implementation with private EC2 connectivity

# AWS VPC Peering – Private EC2 Connectivity

## Project Overview
Implemented AWS VPC Peering to establish private network connectivity between two Virtual Private Clouds (VPCs) in the Sydney region.

## Architecture

- **Cloud Provider:** AWS
- **Region:** Asia Pacific (Sydney) – ap-southeast-2
- **VPC A:** 10.10.0.0/16
- **VPC B:** 10.20.0.0/16
- **Peering:** VPC A ↔ VPC B
- **Compute:** Amazon EC2 – Amazon Linux 2023

## Network Configuration

| Resource | CIDR / Private IP |
|---|---|
| VPC A | 10.10.0.0/16 |
| Public Subnet A | 10.10.1.0/24 |
| Private Subnet A | 10.10.2.0/24 |
| Bastion Host | 10.10.1.10 |
| App-A | 10.10.2.10 |
| VPC B | 10.20.0.0/16 |
| Private Subnet B | 10.20.1.0/24 |
| App-B | 10.20.1.10 |

## Implementation

1. Created two VPCs with non-overlapping CIDR ranges.
2. Configured public and private subnets.
3. Created and attached an Internet Gateway to VPC A.
4. Launched three EC2 instances.
5. Established and accepted VPC Peering.
6. Configured route tables for bidirectional communication.
7. Configured Security Groups with restricted SSH and ICMP access.
8. Tested private connectivity between EC2 instances.

## Testing and Validation

- Bastion Host SSH access – Successful.
- Bastion to App-A SSH – Successful.
- Bastion to App-B SSH – Successful.
- App-A to App-B ping – Successful.
- App-B to App-A ping – Successful.
- ICMP restriction test – Successful.
- ICMP rule restoration and connectivity recovery – Successful.

## Technologies Used

- Amazon VPC
- Amazon EC2
- VPC Peering
- Route Tables
- Internet Gateway
- Security Groups
- Amazon Linux 2023
- PuTTY / SSH

## Project Evidence

Screenshots and architecture documentation will be available in the repository.

## Learning Outcomes

- Understanding VPC isolation and private networking.
- Configuring VPC Peering connections.
- Managing route tables and Security Groups.
- Establishing secure SSH access through a Bastion Host.
- Testing network connectivity and troubleshooting access restrictions.
