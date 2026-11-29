# Week 12 The Forgotten Environment

## Environment Inventory
Region
<us-east-1>

### Resource A
Name: ht-w12-review-MH
Type: Amazon EC2 Instance
Status: Running

Evidence:
Amazon Linux 2023
t3.micro instance
Created for environment review
Attached 8 GiB gp3 EBS root volume

### Resource B

Name: vol-07da8cd51242343c5
Type: Amazon EBS Volume
Status: In-use

Evidence:
8 GiB gp3 volume
Attached to EC2 instance ht-w12-review-MH
Used as root storage volume

### Resource C
Name: No additional resource found
Evidence:
Only one EC2 instance and one attached EBS volume were identified during inventory.

## Governance Review
Identified Weakness:
Ownership and resource purpose were not documented.

## Risk
Without ownership, environment, and lifecycle information, administrators may have difficulty:
*Managing costs
*Troubleshooting issues
*Determining when resources should be retained or removed
