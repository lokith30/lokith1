# Cloud Security Monitoring and Automated Threat Response in AWS

**Status: In Progress.** The code is being prepared and will be added as the project develops.

## Overview
A cloud security project designed to detect suspicious activity, unauthorized API calls and misconfigurations in AWS, and to respond with automated alerts and remediation.

## Planned Architecture
CloudTrail / GuardDuty / CloudWatch → EventBridge → Lambda → SNS alert and remediation

## AWS Services
| Service | Purpose |
|---|---|
| CloudTrail | Records API activity |
| GuardDuty | Detects threats |
| CloudWatch | Logs and monitoring |
| EventBridge | Routes security events |
| Lambda | Runs response actions |
| SNS | Sends alerts |
| S3 | Stores logs with encryption |
| IAM | Enforces least-privilege access |

## Response Action (Design)
Disable a compromised IAM access key and send an alert.

## Prerequisites
- AWS account
- AWS CLI configured
- Terraform installed

## Setup
Setup instructions will be confirmed once the Terraform code is added.

## Testing
Log checks and automated response testing, carried out with help from AI tools (Claude and ChatGPT).

## Challenge
Getting the automated response and logs to happen at the right time.

## Author
Lokith
