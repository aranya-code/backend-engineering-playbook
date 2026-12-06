# README

## Overview

AWS Cloud Development Kit (CDK) is an Infrastructure as Code (IaC) framework for defining AWS infrastructure using familiar programming languages such as Python, TypeScript, Java, JavaScript, C#, and Go.

CDK applications define infrastructure through reusable constructs. The CDK synthesizer converts the construct tree into AWS CloudFormation templates, which CloudFormation uses to provision and manage resources.

This folder covers AWS CDK fundamentals, construct abstractions, implementation patterns, testing, deployment, and production engineering practices.

## Documentation Structure

| File | Description |
|---|---|
| [01- CDK Fundamentals.md](./01-%20CDK%20Fundamentals.md) | Covers CDK architecture, applications, stacks, constructs, synthesis, bootstrapping, environments, deployment, testing, and core development workflows. |
| [02- CDK Construct Levels and Abstractions.md](./02-%20CDK%20Construct%20Levels%20and%20Abstractions.md) | Explains L1, L2, and L3 constructs, construct composition, reusable abstractions, custom constructs, and abstraction design decisions. |

## Learning Path

```mermaid
flowchart TD
    A["CDK Fundamentals"] --> B["Applications and Stacks"]
    B --> C["Construct Tree"]
    C --> D["L1, L2, and L3 Constructs"]
    D --> E["Custom Construct Design"]
    E --> F["Synthesis and CloudFormation"]
    F --> G["Testing and Validation"]
    G --> H["Bootstrap and Deployment"]
    H --> I["Production Infrastructure Management"]
```

Recommended reading order:

1. Understand CDK's architecture and infrastructure lifecycle.
2. Learn how applications, stacks, and constructs fit together.
3. Understand the differences between L1, L2, and L3 constructs.
4. Design reusable custom constructs with clear interfaces.
5. Learn synthesis, testing, bootstrapping, and deployment workflows.
6. Apply security, reliability, and operational practices to production infrastructure.

## Core Concepts

| Concept | Engineering Purpose |
|---|---|
| CDK App | Root container for an infrastructure application. |
| Stack | Deployment unit that generally maps to a CloudFormation stack. |
| Construct | Reusable abstraction representing one or more infrastructure resources. |
| L1 Construct | Low-level representation of a CloudFormation resource with direct access to its properties. |
| L2 Construct | Higher-level resource abstraction with sensible defaults and convenience methods. |
| L3 Construct | Pattern abstraction that combines multiple resources into a reusable architecture. |
| Construct Tree | Hierarchical representation of an application's infrastructure definitions. |
| Synthesis | Conversion of the CDK application into CloudFormation templates and deployment artifacts. |
| Bootstrap | Preparation of an AWS environment for CDK deployments and asset publishing. |
| CDK Assertions | Testing utilities for validating synthesized CloudFormation templates. |

## Typical CDK Deployment Lifecycle

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CDK as CDK Application
    participant Synth as CDK Synthesizer
    participant CFN as CloudFormation
    participant AWS as AWS Services

    Dev->>CDK: Define infrastructure
    CDK->>Synth: Build construct tree
    Synth->>Synth: Synthesize CloudFormation templates
    Synth-->>Dev: Generated templates and assets
    Dev->>CFN: Deploy CDK application
    CFN->>AWS: Create or update resources
    AWS-->>CFN: Resource deployment status
    CFN-->>Dev: Deployment result
```

## Engineering Areas Covered

### Infrastructure Definition

- CDK application and stack organization.
- Construct hierarchy and resource composition.
- Environment-specific configuration.
- Resource dependencies and CloudFormation behavior.
- Tokens, context values, and environment lookups.

### Construct Design

- L1, L2, and L3 construct selection.
- Custom construct implementation.
- Reusable infrastructure abstractions.
- Construct interfaces and encapsulation.
- Configuration defaults and validation.

### Testing and Validation

- Unit testing synthesized infrastructure.
- CDK assertions.
- Resource property and IAM policy validation.
- Template inspection.
- Infrastructure validation in CI/CD pipelines.

### Deployment and Operations

- CDK bootstrapping.
- AWS account and Region configuration.
- CloudFormation deployment lifecycle.
- Asset publishing.
- Deployment environments and release workflows.
- Infrastructure change review and rollback considerations.

### Production Engineering

- Least-privilege IAM policies.
- Encryption and secrets management.
- Resource retention and deletion policies.
- High availability and disaster recovery.
- Infrastructure observability.
- Cost management.
- Reproducible deployments and dependency management.

## Recommended Development Workflow

A typical CDK development workflow follows these steps:

```bash
# Create a Python CDK application
mkdir backend-infrastructure
cd backend-infrastructure

cdk init app --language python

# Create and activate a virtual environment
python -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Review the CDK application
cdk ls

# Synthesize CloudFormation templates
cdk synth

# Compare the proposed infrastructure changes
cdk diff

# Bootstrap the target AWS environment when required
cdk bootstrap aws://ACCOUNT_ID/REGION

# Deploy the application
cdk deploy
```

Before deploying infrastructure to production:

- Review the synthesized CloudFormation template.
- Inspect IAM policies and resource permissions.
- Validate encryption, networking, and public-access settings.
- Review resource replacement and deletion behavior.
- Run construct and infrastructure tests.
- Examine `cdk diff` before approving deployment.
- Use controlled CI/CD deployment permissions.

## Production Engineering Checklist

| Area | Recommended Practice |
|---|---|
| Project structure | Organize applications, stacks, constructs, tests, and configuration into maintainable modules. |
| Configuration | Keep environment-specific configuration explicit and validate required values. |
| Construct design | Prefer L2 constructs where they provide suitable resource abstractions; use L1 when direct CloudFormation control is necessary. |
| IAM | Apply least privilege and inspect synthesized policies. |
| Networking | Avoid unintended public exposure and validate security group rules. |
| Encryption | Enable encryption for data stores, queues, buckets, and other supported resources. |
| Secrets | Use AWS Secrets Manager or Systems Manager Parameter Store rather than hardcoding credentials. |
| Resource lifecycle | Define retention and deletion behavior for stateful resources. |
| Testing | Test synthesized templates and critical security properties. |
| Deployment | Use `cdk diff`, controlled approvals, and dedicated deployment roles. |
| Reproducibility | Pin dependencies and manage CDK context deliberately. |
| Monitoring | Define infrastructure monitoring, alarms, and operational ownership. |
| Cost | Review resource sizing, scaling policies, retention, and data-transfer costs. |

## Common Mistakes

- Treating CDK as a replacement for CloudFormation rather than an abstraction that synthesizes CloudFormation templates.
- Assuming a successful synthesis guarantees that deployment will succeed.
- Using broad IAM permissions because they are convenient during development.
- Building custom constructs before understanding the capabilities of existing L2 constructs.
- Ignoring the construct tree and creating tightly coupled infrastructure definitions.
- Hardcoding account IDs, credentials, or environment-specific values.
- Assuming `RemovalPolicy.RETAIN` provides backups or disaster recovery.
- Deploying without reviewing `cdk diff` and the generated template.
- Treating CDK unit tests as a substitute for deployment and integration validation.
- Failing to bootstrap every target account and Region.

## Key Takeaways

- AWS CDK defines infrastructure using programming languages and synthesizes CloudFormation templates for deployment.
- Applications, stacks, and constructs provide the foundational structure for organizing infrastructure code.
- L1, L2, and L3 constructs offer different levels of abstraction and control.
- Production CDK workflows require testing, least-privilege permissions, reproducible synthesis, and controlled deployment.
- Infrastructure lifecycle, security, resource retention, and operational ownership must be designed explicitly.