# README

## Overview

AWS Secrets Manager provides centralized storage, retrieval, encryption, and lifecycle management for application secrets, database credentials, API keys, and other sensitive configuration.

This folder covers production-oriented integrations between Secrets Manager and AWS database services, with an emphasis on credential management, automatic rotation, application connectivity, and operational reliability.

The documentation progresses from database connectivity and rotation fundamentals to integrations with Amazon Redshift and Amazon DocumentDB.

## Folder Structure

```text
08- AWS Secrets Manager/
│
├── README.md
│
├── 01- Database Integration with RDS.md
│
├── 02- Secrets Rotation with Lambda.md
│
└── 03- Secrets Manager Integration with Redshift and DocumentDB.md
```

## Documentation Index

| File | Description | Key Topics |
|---|---|---|
| [01- Database Integration with RDS.md](./01-%20Database%20Integration%20with%20RDS.md) | Integrates Secrets Manager with Amazon RDS to securely manage database credentials and application connections. | RDS credentials, managed master passwords, Boto3, Django, FastAPI, connection pooling, IAM, KMS |
| [02- Secrets Rotation with Lambda.md](./02-%20Secrets%20Rotation%20with%20Lambda.md) | Explains automated credential rotation using Lambda and the Secrets Manager rotation protocol. | Rotation lifecycle, `createSecret`, `setSecret`, `testSecret`, `finishSecret`, version stages, idempotency, monitoring |
| [03- Secrets Manager Integration with Redshift and DocumentDB.md](./03-%20Secrets%20Manager%20Integration%20with%20Redshift%20and%20DocumentDB.md) | Covers managed and application-specific credentials for Amazon Redshift and Amazon DocumentDB. | Redshift integration, DocumentDB integration, Boto3, Data API, PyMongo, credential caching, rotation, networking |

## Learning Path

Follow the documents in sequence:

```mermaid
flowchart TD
    A[Database Integration with RDS] --> B[Secrets Rotation with Lambda]
    B --> C[Redshift and DocumentDB Integration]

    A --> D[Secure Credential Retrieval]
    B --> E[Automated Credential Lifecycle]
    C --> F[Multi-Database Integration Patterns]
```

### Database integration fundamentals

Start with the RDS integration document to understand:

- Managed database credentials.
- Secret retrieval using Boto3.
- Application-level database connectivity.
- Connection pooling and credential caching.
- IAM and KMS permissions.

### Automated credential rotation

Continue with the Lambda rotation document to understand:

- Secrets Manager rotation architecture.
- Rotation Lambda execution.
- Secret version staging.
- Single-user and alternating-users rotation.
- Idempotency and failure recovery.
- Rotation monitoring.

### Redshift and DocumentDB integration

Complete the folder with the Redshift and DocumentDB integration document to understand:

- Service-managed administrative credentials.
- Application-specific database users.
- Redshift Data API integration.
- DocumentDB connectivity through PyMongo.
- Credential caching and connection replacement.
- Database-specific rotation considerations.
- Private networking and deployment patterns.

## Core Engineering Concepts

The documents collectively cover the following concepts:

| Area | Engineering Focus |
|---|---|
| Secret management | Centralized credential storage and retrieval |
| Encryption | KMS encryption, key policies, and access control |
| Authentication | IAM roles and database user credentials |
| Rotation | Managed rotation and Lambda-based workflows |
| Application integration | Boto3, Django, FastAPI, psycopg, and PyMongo |
| Credential caching | TTL, refresh strategies, and concurrent access |
| Connection management | Connection pools and client replacement |
| Networking | VPC endpoints, private subnets, and security groups |
| Reliability | Rotation failures, retries, and recovery |
| Observability | CloudTrail, CloudWatch, and application metrics |
| Deployment | ECS, EKS, Lambda, and Infrastructure as Code |

## Production Engineering Guidelines

Apply these principles when integrating Secrets Manager into backend systems:

- Use IAM workload roles instead of static AWS access keys.
- Grant applications access only to the secrets they require.
- Use dedicated database users instead of administrative credentials.
- Retrieve secrets at runtime and avoid embedding credentials in source code or container images.
- Cache credentials with a bounded lifetime to reduce API calls.
- Implement controlled credential refresh and connection replacement after rotation.
- Use AWS-provided rotation templates for supported database configurations where possible.
- Validate database and secret synchronization before promoting pending credentials.
- Keep database endpoints private and restrict access through security groups.
- Monitor rotation failures, secret retrieval errors, and database authentication failures.
- Test credential rotation and disaster recovery before production deployment.

## Key Takeaways

- Secrets Manager centralizes database credentials and provides encryption, access control, and lifecycle management.
- Managed database credentials and application-specific credentials serve different operational requirements.
- Credential rotation must account for database state, secret versions, application caches, and active connections.
- IAM roles, least-privilege database users, private networking, and KMS controls are essential production safeguards.
- Reliable integrations require monitoring, controlled retries, rotation recovery, and tested disaster recovery procedures.