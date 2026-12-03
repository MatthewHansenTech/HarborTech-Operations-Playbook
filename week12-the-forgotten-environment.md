# Week 12 The Forgotten Environment

## HarborTech Ticket Summary

Ticket TKT-2026-0012:

HarborTech was asked to review the AWS environment for Bright Path Services following a recent transition in cloud administrators that left no complete resource inventory. The objective was to establish what resources currently exist, identify governance gaps, evaluate ongoing cost exposure, and determine what safe, reversible actions could be taken without disrupting a legitimate workload.

## Client Impact
Unknown ownership and missing governance information can increase operational risk. Administrators may be unable to determine resource purpose, lifecycle responsibility, or whether resources are still required. This can lead to unnecessary cloud spending and make troubleshooting more difficult.

## AWS Services Involved

Amazon EC2

Amazon EBS

AWS CloudShell

AWS Resource Tagging

AWS Cost Management

AWS Identity and Access Management (permissions affecting Trusted Advisor access)

## Virtualization Connection
Amazon EC2 demonstrates server virtualization by allowing virtual machines to run on shared physical infrastructure. EBS provides virtualized storage that can be attached to instances independently of the underlying hardware. Cloud resources are delivered through software-defined infrastructure and managed cloud services.

## Environment Inventory
Region: us-east-1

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
* Managing costs
* Troubleshooting issues
* Determining when resources should be retained or removed

## Tagging Standard
| Tag | Standard |
| :--- | :--- |
| Owner | Responsible person's initials |
| Environment | Dev, Test, or Production |
| Purpose | Business or learning purpose |
| LifecycleOwner | Person responsible for retention or deletion |
| ResourceName | Must follow ht-w12-review- |

## Applied Tags
* Owner = MH
* Environment = Dev
* Purpose = AWS Course Review
* LifecycleOwner = MH
* ResourceName = ht-w12-review-MH

## Cost Review
### Consumption Evidence
Current month cost:
$0.22
 
Forecasted month-end cost:
$0.24

## Trusted Advisor
Trusted Advisor access was unavailable due to account restrictions: "400 AccessDeniedException: Access denied due to explicit deny on overlapping operations."

## Potential Consumption
Running EC2 instance consumes compute resources.
Attached EBS volume consumes persistent storage resources.

## Decision Analysis
Initial Recommendation:
Stop the EC2 instance if it is not actively required.

## Updated Information
Development may require the environment for a client demonstration next week.

## Final Decision
Investigate
Reason:
Resource ownership remains uncertain.
Workload purpose remains uncertain.
Assignment guidance prohibits deleting or terminating uncertain workloads.

## Verification
Action Taken:
Applied governance tags to the EC2 instance.

### Before
* EC2 instance running
* EBS volume attached and in-use

### After
* EC2 instance remains running
* EBS volume remains attached and in-use
* Governance tags successfully applied

## Verification Evidence
Resource state remained unchanged after review and tagging. No stop, terminate, or delete actions were performed.

## Manual Repetition Risk
### Risks
* Manual EC2 creation could result in inconsistent instance configurations.
* Manual tagging could result in governance gaps.
* Manual documentation could lead to inaccurate inventory records.

### Why Automation Matters
Repeating these tasks across 20 client accounts increases the risk of:
* Human error
* Missing tags
* Cost management issues
* Configuration drift
* Inconsistent documentation

## Escalation Notes
Development indicated the environment may be needed for a future client demonstration. Resource ownership and workload purpose remain uncertain. Additional review is required before any cost-reduction actions are implemented.

## Week 12 Operational Lesson
The lesson from this is to always verify inventory resources before making any sudden changes. Apply governance tags that identify ownership, environment purpose, lifecycle responsibilities, and naming standards to make resources easier to locate. Always review running computing resources and persistent storage for ongoing cost exposures. When resource purpose or ownership is uncertain, investigate or escalate instead of blindly deleting or terminating resources. Use a reversible action approach whenever possible, collect evidence before acting, and especially verify the final state after any change and document it. 

## Professional Vocabulary
EC2: A virtual server service that allows users to run workloads in AWS.

EBS: Persistent block storage that can be attached to EC2 instances.

Governance Tag: Metadata applied to resources to identify ownership, environment, purpose, and lifecycle responsibility.

Configuration Drift: A condition where resources become inconsistent over time because of manual changes.

Change Control: A process that requires collecting evidence, assessing risk, implementing approved actions, and verifying results after the change.

