# AWS Network Lab

## Architecture
- VPC: 10.0.0.0/16
- Public Subnet: 10.0.0.0/20
- Private Subnet: 10.0.128.0/20

## Components
- Public Server: test-server (10.0.13.57)
- Private Server: private-server (10.0.135.99)

## Security
- SSH restricted to My IP
- ICMP restricted to VPC range
- Private server has no public IP

## Concepts Demonstrated
- VPC architecture
- Public vs Private subnets
- Security Groups
- Bastion Host pattern
- Internet Gateway routing
