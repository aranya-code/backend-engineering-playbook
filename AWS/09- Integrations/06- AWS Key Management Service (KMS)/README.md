# README

## Overview

This directory contains documentation covering **AWS Key Management Service (AWS KMS) integrations** with AWS services and application infrastructure.

AWS KMS provides centralized cryptographic key management for protecting data across AWS workloads. Its integrations allow services such as Amazon CloudWatch Logs, Amazon S3, Amazon RDS, Amazon SQS, Amazon SNS, AWS Lambda, and other AWS services to encrypt data using AWS-managed or customer-managed KMS keys.

The documentation focuses on practical integration patterns, key authorization, encryption configuration, AWS CDK implementation, and production security considerations.

## Directory Structure

```text
06- AWS Key Management Service (KMS)/
│
├── README.md
│
├── 01- AWS CloudWatch Logs Encryption with KMS.md
│
└── 02- KMS Integration with AWS Services.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- AWS CloudWatch Logs Encryption with KMS.md](./01-%20AWS%20CloudWatch%20Logs%20Encryption%20with%20KMS.md) | Covers customer-managed KMS key integration with CloudWatch Logs, including key policies, encryption context, IAM permissions, CDK configuration, monitoring, and operational considerations. |
| [02- KMS Integration with AWS Services.md](./02-%20KMS%20Integration%20with%20AWS%20Services.md) | Explains KMS integration patterns across AWS services, including S3, EBS, RDS, DynamoDB, SQS, SNS, Secrets Manager, Lambda, and CloudWatch Logs. Covers envelope encryption, authorization, cross-account access, and CDK implementation. |

## Recommended Learning Path

Follow the documentation in this order:

1. **AWS CloudWatch Logs Encryption with KMS** — Understand how customer-managed KMS keys protect application logs and how service-specific key policies and encryption contexts work.
2. **KMS Integration with AWS Services** — Extend those concepts to other AWS services and understand the differences in their encryption and authorization models.

## Scope and Engineering Focus

The documentation emphasizes the following areas:

- **Encryption architecture:** Understand envelope encryption, data keys, KMS key types, and service-managed encryption workflows.
- **Authorization:** Configure key policies, IAM policies, grants, encryption contexts, and service-specific permissions.
- **AWS service integrations:** Apply KMS encryption to storage, messaging, database, logging, and application services.
- **Infrastructure as Code:** Implement encryption configurations and reusable infrastructure components using AWS CDK with Python.
- **Cross-account access:** Understand the authorization requirements and service-specific limitations of using KMS keys across AWS accounts.
- **Security:** Apply least-privilege access, key rotation, key lifecycle controls, and audit logging.
- **Operations:** Monitor key usage, troubleshoot authorization failures, manage encryption dependencies, and plan for disaster recovery.
- **Cost and performance:** Evaluate KMS request volume, data-key caching or reuse where supported, and service-specific encryption trade-offs.

## Production Considerations

When integrating KMS into production workloads:

- Prefer customer-managed keys when explicit control over key policies, rotation, lifecycle, and auditability is required.
- Design key policies and IAM permissions together. A permissive IAM policy alone does not guarantee access to a KMS key.
- Use service-specific principals and encryption-context conditions rather than copying generic key-policy statements across integrations.
- Avoid embedding sensitive information in encryption contexts because encryption-context values are not secret and can appear in audit records.
- Understand the impact of disabling, scheduling deletion, or replacing a KMS key before changing its lifecycle.
- Monitor KMS API activity and authorization failures through CloudTrail and relevant CloudWatch metrics.
- Plan key access and recovery alongside the resources encrypted by those keys.

## Key Takeaways

- AWS KMS centralizes cryptographic key management and enables encryption integrations across AWS services.
- KMS authorization depends on key policies, IAM policies, grants, and service-specific integration requirements.
- Encryption configuration and key-policy design must be evaluated for each AWS service independently.
- AWS CDK provides repeatable infrastructure definitions for KMS keys and service encryption integrations.
- Key lifecycle management, auditability, least privilege, and recovery planning are essential production responsibilities.