# Week 14: Final Support Desk Simulation

## HarborTech Ticket Summary

Ticket ID: TKT-2026-1408

Client: Cedarfield Energy

Defect Area: Networking

HarborTech was asked to investigate an inaccessible telemetry review website and a missing asset file in Amazon S3. The objective was to identify the underlying defect, correct the infrastructure configuration, and verify that both issues were resolved.

## Client Impact

The inaccessible website prevented users from reviewing telemetry information, while the missing S3 asset file affected access to operational data. Both issues affected service availability and could delay daily operations.

## AWS Services Involved

* AWS CloudFormation
* Amazon EC2
* Amazon VPC
* Amazon S3
* AWS IAM
* AWS CloudShell

## Virtualization Connection

Amazon EC2 provides virtual servers, while Amazon VPC provides software-defined networking through subnets, route tables, and internet gateways. CloudFormation allows these resources to be managed through infrastructure templates. 
This investigation demonstrated that a virtual server can be running successfully but remain inaccessible because of an incorrect network configuration.

## Evidence Reviewed

* CloudFormation deployment status
* EC2 instance configuration
* Subnet assignments
* Route table configuration
* S3 object listings
* CloudFormation template properties
* HTTP response headers

### AWS Commands Used

```bash
aws cloudformation describe-stack-resources --stack-name "$STACK"

aws ec2 describe-instances --filters "$FILTER"

aws ec2 describe-subnets --filters "$FILTER"

aws ec2 describe-route-tables --filters "$FILTER"

aws s3 ls s3://$BUCKET/ --recursive

curl -I --max-time 10 "http://$PUBLIC_IP/"
```

### AWS Evidence Collected

Stack Name: ht-hansen-m-final

Region: us-east-1

Deployment Status: CREATE_COMPLETE

Instance ID: i-0ac35aeb77d490288

Instance State: running

Private IP: 10.60.20.34

Public IP: null

| Subnet | CIDR | Auto Public IP |
|---|---|---|
| PrivateSubnet | 10.60.20.0/24 | False |
| PublicSubnet | 10.60.10.0/24 | True |

The public subnet had a default route of 0.0.0.0/0 pointing to the internet gateway. The S3 bucket listing returned no objects before the correction.

## Operational Analysis

The investigation confirmed that the EC2 instance was running but was incorrectly assigned to the private subnet. This prevented the instance from receiving a public IP address and accessing the intended public network path.

The lack of network connectivity also likely prevented the initialization process from uploading the expected asset file to S3.

### Defect Identified

Resource: WebServer

Property: SubnetId

Incorrect Configuration:

```yaml
SubnetId: !Ref PrivateSubnet
```

Correct Configuration:

```yaml
SubnetId: !Ref PublicSubnet
```

### Correction Applied

I corrected the SubnetId property in the YAML template and updated the existing CloudFormation stack. Correcting the template ensures that future deployments using it place the web server in the intended subnet.

### Verification Evidence

The website returned:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.71 (Amazon Linux)
```

The S3 bucket returned:

```text
2026-12-04 02:44:36 18 catalog/catalog.txt
```

| Verification | Before | After |
|---|---|---|
| Subnet | PrivateSubnet | PublicSubnet |
| Public IP | null | Assigned |
| Website | Inaccessible directly | HTTP 200 OK |
| S3 Asset File | Missing | Present |

Both reported symptoms were resolved after correcting the subnet assignment. The exact initialization failure was not independently confirmed through server logs.

## Recommendation

HarborTech should maintain the corrected CloudFormation template and verify subnet assignments, network connectivity, and expected S3 objects after future deployments. S3 encryption and public access protection should remain enabled.

## Escalation Notes

Finding: The WebServer resource contained an incorrect SubnetId property.

Assumption: The missing S3 file was likely caused by the server's lack of network connectivity during initialization.

Authority: In production, I would not modify infrastructure templates, replace EC2 instances, or delete client resources without approval.

Escalation: The correction should be escalated to the authorized Cloud Operations or Infrastructure Engineering team for review and approval.

## Cleanup
Cleanup: After collecting the required evidence, I emptied
the S3 bucket and deleted the CloudFormation stack.
The stack reached DELETE_COMPLETE.

## Lessons Learned

Week 14 demonstrated that a successful CloudFormation deployment does not guarantee that an application is functioning correctly. Comparing actual resource configurations against expected configurations helped identify the underlying defect. Correcting the infrastructure template and collecting before-and-after evidence demonstrated that both reported symptoms were resolved.

## Professional Vocabulary

- Infrastructure as Code: Managing infrastructure through configuration templates.
- CloudFormation: AWS service used to deploy and manage infrastructure.
- Subnet: A subdivision of a virtual network.
- Route Table: Rules that determine where network traffic is directed.
- Internet Gateway: A VPC component that enables internet connectivity.
- Root Cause Analysis: Identifying the underlying cause of a technical issue.
- Verification: Collecting evidence to confirm that a correction was successful.
- Change Management: Reviewing, approving, and documenting infrastructure changes.
- Escalation: Referring an issue to personnel with appropriate authority.

