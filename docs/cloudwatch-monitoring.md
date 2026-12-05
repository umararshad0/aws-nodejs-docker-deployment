# AWS CloudWatch Monitoring

## Overview

This project can be monitored using Amazon CloudWatch when deployed to an EC2 instance.

Monitoring helps operators observe system resource usage, review application logs, and detect deployment issues.

## Monitoring Components

- **CPU Metrics:** Observe host CPU idle, user, and system utilization.
- **Memory Metrics:** Track host memory usage percentage.
- **Disk Metrics:** Monitor root filesystem usage.
- **Application Logs:** Collect Docker container logs into CloudWatch Logs.
- **CloudWatch Alarms:** Alert operators when resource utilization exceeds configured thresholds.

## Agent Configuration

The CloudWatch Agent configuration is provided in:

`monitoring/cloudwatch-agent.json`

It collects CPU, memory, and disk metrics under the namespace:

`NodeJSDockerDeployment`

Docker logs are sent to the CloudWatch log group:

`/aws/docker/nodejs/app`

The log group retention is configured for 7 days.

## EC2 Setup Requirements

1. Deploy the Node.js Docker application to an EC2 instance.
2. Attach an IAM role with the required CloudWatch Agent permissions.
3. Install the Amazon CloudWatch Agent on the EC2 host.
4. Copy the agent configuration to the EC2 instance.
5. Start the agent using the supplied configuration.
6. Verify metrics in the CloudWatch Metrics console.
7. Verify application logs in CloudWatch Logs.

## Suggested CloudWatch Alarms

| Metric | Suggested Threshold | Purpose |
|---|---|---|
| CPU Utilization | Greater than 80% | Detect sustained high CPU |
| Memory Used Percent | Greater than 80% | Detect memory pressure |
| Disk Used Percent | Greater than 80% | Detect low disk capacity |

Thresholds should be adjusted based on workload and operational requirements.

## Security and Cost Notes

- Use an EC2 IAM role instead of hardcoded AWS credentials.
- Restrict access to CloudWatch logs and metrics using IAM policies.
- Review CloudWatch ingestion, storage, and metric costs before enabling monitoring.
- Configure log retention to prevent unnecessary long-term storage costs.
- This repository contains configuration and documentation only; it does not automatically create AWS resources.
