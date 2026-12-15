# README

## Overview

This directory contains documentation covering **AWS Systems Manager Parameter Store integrations** with infrastructure deployment and automated credential management.

AWS Systems Manager Parameter Store provides centralized storage for application configuration, operational settings, and encrypted values. It integrates with AWS services such as CloudFormation, AWS Lambda, EventBridge, and AWS KMS to support configuration management and automation workflows.

The documentation focuses on two practical integration patterns:

- Managing configuration and secure parameter references through AWS CloudFormation.
- Implementing scheduled credential rotation using Lambda and EventBridge.

## Directory Structure

```text
07- AWS Systems Manager Parameter Store/
│
├── README.md
│
├── 01- Parameter Store Integration with CloudFormation.md
│
└── 02- Parameter Store Rotation with Lambda and EventBridge.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- Parameter Store Integration with CloudFormation.md](./01-%20Parameter%20Store%20Integration%20with%20CloudFormation.md) | Explains how CloudFormation consumes existing Parameter Store values, uses SSM parameter types and dynamic references, manages parameters as resources, and integrates with IAM and KMS. |
| [02- Parameter Store Rotation with Lambda and EventBridge.md](./02-%20Parameter%20Store%20Rotation%20with%20Lambda%20and%20EventBridge.md) | Covers custom credential rotation using EventBridge Scheduler and Lambda, including SecureString updates, target-system synchronization, idempotency, failure recovery, application credential refresh, and monitoring. |

## Recommended Learning Path

Follow the documentation in this order:

1. **Parameter Store Integration with CloudFormation** — Understand parameter resolution, infrastructure configuration, dynamic references, secure values, and cross-stack configuration sharing.
2. **Parameter Store Rotation with Lambda and EventBridge** — Understand how to automate credential rotation and build reliable workflows around target-system updates and parameter publication.

## Scope and Engineering Focus

The documentation emphasizes the following areas:

- **Configuration management:** Organize application settings using hierarchical parameter naming conventions and environment isolation.
- **Infrastructure as Code:** Reference and manage Parameter Store values through CloudFormation templates.
- **Secure configuration:** Store sensitive values using `SecureString` and AWS KMS encryption.
- **Automation:** Build scheduled workflows using EventBridge Scheduler and Lambda.
- **Credential lifecycle:** Coordinate credential generation, target-system updates, validation, and parameter publication.
- **Application integration:** Retrieve configuration from Python, Django, FastAPI, and other backend services using AWS SDKs.
- **Reliability:** Implement idempotency, retry handling, durable rotation state, and recovery procedures.
- **Security:** Apply least-privilege IAM policies, KMS key policies, and secret-handling controls.
- **Operations:** Monitor parameter access, rotation outcomes, deployment failures, and configuration changes.
- **Scalability and cost:** Manage API request volume, parameter tiers, caching, and regional configuration requirements.

## Production Considerations

When using Parameter Store in production:

- Establish consistent parameter naming conventions across applications and environments.
- Define clear ownership for parameters managed through CloudFormation and independent automation.
- Distinguish deployment-time parameter resolution from runtime configuration retrieval.
- Avoid exposing decrypted values in application logs, CI/CD output, or diagnostic responses.
- Grant applications access only to the parameter paths they require.
- Validate KMS key policies alongside IAM permissions.
- Implement explicit application configuration refresh when parameter values change.
- Design credential rotation as a recoverable workflow rather than a sequence of unrelated API calls.
- Use durable state and idempotency controls to handle duplicate Lambda invocations.
- Consider AWS Secrets Manager when native managed rotation and richer secret lifecycle capabilities are required.

## Key Takeaways

- Parameter Store provides centralized configuration storage and integrates with CloudFormation for infrastructure deployment.
- SecureString parameters use AWS KMS encryption and require appropriate IAM and key-policy authorization.
- Updating a parameter does not automatically update deployed CloudFormation resources or application configuration.
- Lambda and EventBridge can implement custom rotation workflows, but reliability requires idempotency and failure recovery.
- Production Parameter Store integrations require clear ownership, least-privilege access, monitoring, and regional recovery planning.