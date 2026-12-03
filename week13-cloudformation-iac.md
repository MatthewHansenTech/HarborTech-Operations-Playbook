# Week 13: Deploy It Again
## HarborTech Ticket Summary

Ticket TKT-2026-0013 involved investigating a failed CloudFormation deployment for Bright Path Services. The deployment evidence showed the stack failed during EC2 instance creation because the specified Amazon Machine Image (AMI) did not exist. After identifying the root cause, the assignment required completing the AWS Academy Module 11 CloudFormation lab, deploying infrastructure, introducing a controlled failure, and validating the correction process.

## Client Impact

A failed CloudFormation deployment prevents infrastructure from being created successfully. In this scenario, the web server was not deployed, and CloudFormation automatically rolled back the stack. Failure to identify deployment issues can delay service availability, increase troubleshooting time, and reduce deployment consistency across multiple client environments.

## AWS Services Involved

AWS CloudFormation

Amazon EC2

Amazon S3

Amazon VPC

AWS Systems Manager Parameter Store

Security Groups

Route Tables

Subnets

Internet Gateway

## Virtualization Connection

CloudFormation demonstrates infrastructure as code by allowing cloud resources to be defined in a template rather than configured manually. Templates provide a repeatable method of deploying virtualized infrastructure, including networking, storage, and compute resources. This approach supports software-defined infrastructure and helps maintain consistency across deployments.

## Evidence Reviewed

The Bright Path deployment record showed that the WebServer resource entered CREATE_FAILED status because the specified AMI ID did not exist. The stack then entered ROLLBACK_IN_PROGRESS and eventually reached ROLLBACK_COMPLETE.

During the AWS Academy lab, I successfully deployed a CloudFormation stack containing a VPC, subnet, security group, S3 bucket, and EC2 instance. I also reviewed stack resources and deployment events to confirm successful creation and dependency order.

For troubleshooting validation, I introduced a controlled configuration error into the EC2 instance resource. This generated an UPDATE_FAILED event, allowing me to trace the failure, review the CloudFormation event history, and validate rollback behavior.

## Operational Analysis

The Bright Path failure was caused by an invalid AMI reference used by the EC2 instance resource. The stack event history provided direct evidence that the resource could not be created. The rollback events were consequences of the original failure rather than separate issues.

The AWS Academy deployment demonstrated that CloudFormation automatically manages dependencies between network, security, storage, and compute resources. The controlled failure exercise further showed how CloudFormation detects invalid configurations and protects infrastructure through rollback operations.

## Recommendation

Infrastructure should be deployed using validated CloudFormation templates and approved parameter values. AMI references should be verified before deployment, and stack events should be reviewed whenever a deployment fails. Using infrastructure as code improves repeatability, documentation, and change control compared to manual configuration.

## Escalation Notes

No escalation was required. The deployment failure was successfully traced to a specific resource configuration, and the controlled lab failure was resolved through template correction and rollback validation.

## Lessons Learned

This investigation demonstrated the importance of reviewing CloudFormation events to identify root causes rather than relying on final stack status messages. I learned how infrastructure as code enforces consistency, how CloudFormation manages dependencies, and how rollback operations help return environments to a known working state after deployment failures. By editing YAML files and using AWS CloudFormation templates, we can see live updates to features, such as adding S3 buckets and instances.

## Professional Vocabulary

CloudFormation - AWS service used to deploy infrastructure through code-based templates.

Infrastructure as Code (IaC) - The practice of defining and managing infrastructure through version-controlled configuration files.

Stack - A collection of AWS resources managed as a single CloudFormation deployment.

Rollback - The automatic process of returning resources to a previous working state after a failed deployment.

Parameter - A user-supplied value you can reference throughout a CloudFormation template.

Logical ID - The resource name defined inside a CloudFormation template.

Physical ID - The actual AWS-generated identifier assigned to a deployed resource.

Dependency - A relationship where one resource must exist before another can be created.
