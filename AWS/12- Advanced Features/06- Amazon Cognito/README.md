# README

## Overview

Amazon Cognito provides managed identity and authentication capabilities for web applications, mobile applications, and backend services. It supports user registration, sign-in, multi-factor authentication, token issuance, identity federation, and integration with external identity providers.

This section focuses on advanced Cognito capabilities that extend the standard authentication lifecycle, particularly adaptive authentication and Lambda-based authentication triggers.

These capabilities are useful when applications require risk-based authentication, custom identity workflows, application-specific validation, or integration with existing backend systems.

## Documentation Index

| File | Description |
|---|---|
| [01- Cognito Adaptive Authentication.md](./01-%20Cognito%20Adaptive%20Authentication.md) | Risk-based authentication, threat protection modes, risk levels, MFA integration, device tracking, backend integration, monitoring, and security configuration. |
| [02- Cognito Authentication Triggers.md](./02-%20Cognito%20Authentication%20Triggers.md) | Cognito Lambda triggers for authentication, registration, custom challenges, messaging, token generation, and user migration. |

## Recommended Learning Path

Follow the documents in sequence to understand how Cognito extends its authentication lifecycle.

```mermaid
flowchart TD
    A[Cognito Adaptive Authentication] --> B[Risk-Based Authentication]
    B --> C[Threat Protection Modes]
    C --> D[MFA and Device Tracking]
    D --> E[Cognito Authentication Triggers]
    E --> F[Authentication and Registration Triggers]
    F --> G[Custom Authentication Challenges]
    G --> H[Token Generation and User Migration]
    H --> I[Production Integration]
```

| Stage | Focus | Engineering outcome |
|---|---|---|
| Adaptive authentication | Risk evaluation and threat protection | Configure authentication responses based on sign-in risk |
| MFA and device tracking | Additional verification and device context | Design secure authentication experiences |
| Authentication triggers | Lambda integration with Cognito | Extend authentication and registration behavior |
| Custom challenges | Define, create, and verify challenges | Implement application-specific authentication flows |
| Token generation | Claims and scopes customization | Integrate identity context with backend authorization |
| User migration | Legacy identity integration | Migrate users without requiring an immediate password reset for every account |

## Core Concepts

### Adaptive Authentication

Adaptive authentication evaluates contextual signals associated with sign-in attempts and applies configurable security responses.

| Concept | Description |
|---|---|
| Risk evaluation | Assesses authentication context for suspicious activity |
| Risk levels | Classifies sign-ins as low, medium, or high risk |
| Audit mode | Records risk information without enforcing configured responses |
| Full-function mode | Enforces configured threat protection responses |
| MFA | Adds verification when required by authentication policy |
| Device tracking | Maintains device-related information for supported authentication scenarios |

### Cognito Authentication Triggers

Authentication triggers allow Cognito to invoke Lambda functions during user lifecycle operations.

| Trigger | Primary responsibility |
|---|---|
| Pre authentication | Validate additional sign-in requirements |
| Post authentication | Perform post-login processing |
| Define Auth Challenge | Determine the next custom authentication step |
| Create Auth Challenge | Generate custom challenge parameters |
| Verify Auth Challenge Response | Validate the user's challenge response |
| Pre sign-up | Validate registration requests |
| Post confirmation | Provision application-side user records |
| Custom message | Customize supported verification and authentication messages |
| Pre token generation | Customize supported token claims and scopes |
| Migrate user | Integrate with a legacy user directory |

## Authentication Architecture

Cognito advanced authentication capabilities typically fit into a backend architecture as follows:

```mermaid
flowchart TD
    A[Web or Mobile Application] --> B[Amazon Cognito User Pool]

    B --> C[Adaptive Authentication]
    C --> D[Lambda Authentication Triggers]
    D --> E[Custom Identity Logic]

    B --> F[JWT Tokens]
    F --> G[API Gateway or Nginx]
    G --> H[FastAPI or Django]

    H --> I[Authorization Layer]
    I --> J[(PostgreSQL)]
    H --> K[Redis]

    D --> L[EventBridge]
    L --> M[Asynchronous Processing]
    M --> N[Analytics and Audit Systems]
```

The architecture separates identity verification from application authorization.

Cognito authenticates users and issues tokens. Backend services validate those tokens and independently enforce access controls, tenant isolation, and business permissions.

## Production Engineering Considerations

| Area | Engineering considerations |
|---|---|
| Security | Use MFA, risk-based controls, least-privilege IAM, and trusted server-side identity data |
| Authentication | Keep synchronous trigger execution minimal and validate supported authentication flows |
| Authorization | Validate JWT signatures, issuer, expiration, token use, scopes, and application permissions |
| Reliability | Handle Lambda failures, external dependency timeouts, and user recovery workflows |
| Scalability | Move non-critical processing to asynchronous services such as EventBridge, SQS, or Kafka |
| Monitoring | Track authentication failures, MFA challenges, Lambda errors, latency, and suspicious activity |
| Deployment | Manage User Pools, Lambda functions, and permissions through infrastructure as code |
| Disaster recovery | Plan for Regional User Pool configuration, user migration, and authentication failover |
| Cost | Review advanced security, MFA delivery, Lambda execution, and logging costs |

## Common Integration Mistakes

| Mistake | Recommended approach |
|---|---|
| Treating authentication as authorization | Enforce application permissions independently in backend services |
| Trusting client-provided metadata | Validate identity and authorization data against trusted systems |
| Performing long-running operations inside triggers | Move non-critical work to asynchronous processing |
| Logging complete Cognito events | Log only selected non-sensitive fields |
| Ignoring trigger event versions | Validate event and response contracts for the configured trigger version |
| Enabling enforcement without testing | Validate behavior in audit mode and a non-production User Pool |
| Using email as the permanent identity key | Use Cognito `sub` as the stable user identifier |
| Deploying trigger changes manually | Use version-controlled infrastructure and controlled CI/CD deployments |

## Recommended Tools and Services

| Tool or service | Purpose |
|---|---|
| Amazon Cognito | User directory and authentication |
| AWS Lambda | Authentication and user lifecycle customization |
| AWS IAM | Lambda execution and invocation permissions |
| Amazon EventBridge | Event-driven integration and asynchronous workflows |
| Amazon SQS | Reliable asynchronous processing |
| Amazon CloudWatch | Logs, metrics, dashboards, and alarms |
| AWS Secrets Manager | Secure storage of external service credentials |
| AWS CDK | Infrastructure as code |
| Terraform | Infrastructure provisioning and configuration management |
| FastAPI / Django | Backend authentication and authorization integration |
| PostgreSQL | Application-side user profiles and business data |
| Redis | Caching and short-lived application state |

## Key Takeaways

- Cognito advanced features extend managed authentication with risk evaluation, custom challenges, and application-specific identity workflows.
- Adaptive authentication applies risk-based responses, while Lambda triggers customize specific stages of the user lifecycle.
- Cognito authentication and backend authorization are separate responsibilities; APIs must independently validate tokens and enforce permissions.
- Synchronous triggers should remain lightweight, secure, and reliable, with non-critical work delegated to asynchronous processing.
- Production Cognito deployments require least-privilege permissions, observability, infrastructure as code, integration testing, and explicit disaster recovery planning.