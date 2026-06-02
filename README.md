# Capstone Project: Event-Driven Auto-Remediation and Observability System on AWS

## Overview

This project demonstrates the implementation of a fully automated, event-driven security and compliance remediation system on AWS. The solution continuously monitors AWS resources for configuration drift and security violations, automatically responds to detected issues, and provides centralized monitoring and observability.

The architecture integrates AWS Config, Amazon EventBridge, Amazon SQS, Amazon Kinesis Data Streams, AWS Lambda, AWS Step Functions, AWS Systems Manager Automation, Amazon CloudWatch, and AWS X-Ray.

---

# Objectives

The project was designed to:

* Detect security and compliance violations automatically.
* Capture and distribute operational events using an event-driven architecture.
* Trigger automated remediation workflows.
* Provide centralized logging, monitoring, and tracing.
* Demonstrate fan-out event processing using multiple AWS services.
* Implement a scalable and loosely coupled cloud-native solution.

---

# Architecture

## High-Level Workflow

```text
AWS Config
    │
    ▼
Amazon EventBridge
    │
 ┌──┼─────────────┐
 │  │             │
 ▼  ▼             ▼
SQS Kinesis   Step Functions
                  │
                  ▼
               Lambda
                  │
                  ▼
       Systems Manager Automation
                  │
                  ▼
          Auto Remediation

CloudWatch + X-Ray
        Monitoring
```

---

# AWS Services Used

| Service             | Purpose                        |
| ------------------- | ------------------------------ |
| AWS Config          | Detect non-compliant resources |
| EventBridge         | Event routing and fan-out      |
| Amazon SQS          | Audit event storage            |
| Amazon Kinesis      | Event streaming                |
| AWS Lambda          | Event processing               |
| AWS Step Functions  | Workflow orchestration         |
| AWS Systems Manager | Automated remediation          |
| CloudWatch          | Logging and monitoring         |
| AWS X-Ray           | Distributed tracing            |
| Amazon S3           | AWS Config log storage         |
| Amazon SNS          | Alert notifications            |

---

# Implementation Steps

## Step 1: AWS Config Setup

Configured AWS Config to record supported resources and deliver compliance logs to an S3 bucket.

### Resources Created

* Configuration Recorder
* Delivery Channel
* S3 Bucket



```bash
capstone-config-bucket
```

---

## Step 2: AWS Config Rule

Created the managed AWS Config rule:

```text
INCOMING_SSH_DISABLED
```

Purpose:

Detect security groups that allow unrestricted SSH access.

Non-compliant condition:

```text
Port 22
Source: 0.0.0.0/0
```

---

## Step 3: Amazon SQS

Created an audit queue:

```text
capstone-audit-queue
```

Purpose:

Store a copy of all compliance events for auditing and future analysis.

---

## Step 4: Amazon Kinesis Data Stream

Created a Kinesis stream:

```text
capstone-event-stream
```

Configuration:

* 1 Shard

Purpose:

Provide real-time event streaming and analytics capabilities.

---

## Step 5: AWS Lambda Function

Created:

```text
CapstoneEvaluator
```

### Function Code

```python
import json

def lambda_handler(event, context):
    print("Event received:", json.dumps(event))
    
    return {
        "status": "NON_COMPLIANT_RESOURCE_DETECTED"
    }
```

Purpose:

* Process incoming compliance events
* Generate logs
* Pass results to Step Functions

---

## Step 6: AWS Step Functions

Created state machine:

```text
CapstoneAutoRemediation
```

### Workflow

1. Invoke Lambda function
2. Evaluate compliance event
3. Execute remediation workflow
4. Complete execution

---

## Step 7: EventBridge Fan-Out Architecture

Created EventBridge rule:

```text
ConfigNonCompliantRule
```

### Event Pattern

```json
{
  "source": ["aws.config"],
  "detail-type": ["Config Rules Compliance Change"]
}
```

### Targets

| Target         | Purpose                   |
| -------------- | ------------------------- |
| Step Functions | Auto-remediation workflow |
| SQS            | Audit trail               |
| Kinesis        | Streaming analytics       |

This demonstrates a fan-out architecture where a single event triggers multiple independent consumers.

---

## Step 8: Monitoring and Observability

### Amazon CloudWatch

Configured:

* Lambda logs
* Metrics
* Alarms

Example Alarm:

```text
HighCPUAlarm
```

Threshold:

```text
CPU Utilization > 80%
```

---

### AWS X-Ray

Enabled Active Tracing on Lambda.

Purpose:

* Request tracing
* Performance analysis
* Service dependency visualization

---

# Testing Procedure

## Test Scenario

A security group was intentionally configured with:

```text
Port: 22
Protocol: TCP
Source: 0.0.0.0/0
```

### Expected Outcome

1. AWS Config detects violation.
2. Compliance change event generated.
3. EventBridge captures event.
4. Event distributed to:

   * Step Functions
   * SQS
   * Kinesis
5. Lambda processes event.
6. CloudWatch logs generated.
7. Remediation workflow executed.

---

# Results

## Successful Event Detection

AWS Config successfully identified the non-compliant security group.

## Event Routing

EventBridge successfully routed compliance events to all configured targets.

## Workflow Execution

Step Functions executed the remediation workflow without errors.

## Audit Logging

SQS received compliance events for auditing purposes.

## Streaming

Kinesis successfully ingested event data.

## Monitoring

CloudWatch recorded metrics and logs.

## Tracing

X-Ray captured Lambda execution traces.

---

# Security Considerations

* IAM roles configured with least privilege where possible.
* AWS Config continuously evaluates resource compliance.
* Automated remediation reduces manual intervention.
* Event-driven architecture minimizes response time.
* CloudWatch and X-Ray provide operational visibility.


# Lessons Learned

* Event-driven architectures improve scalability and responsiveness.
* AWS Config provides effective compliance monitoring.
* EventBridge simplifies service integration.
* Step Functions improve workflow orchestration.
* CloudWatch and X-Ray enhance observability.
* Automated remediation significantly reduces operational effort.
