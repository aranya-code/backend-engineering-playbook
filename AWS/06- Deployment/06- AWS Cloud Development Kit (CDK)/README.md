# README

## Overview

AWS Cloud Development Kit (CDK) is an infrastructure-as-code framework that allows backend and platform engineers to define AWS infrastructure using familiar programming languages such as Python and TypeScript.

CDK applications are synthesized into AWS CloudFormation templates, which CloudFormation uses to provision and manage infrastructure resources.

This directory documents the CDK deployment lifecycle, including environment bootstrapping, stack deployment, deployment configuration, and production deployment practices.

The focus is on understanding how CDK translates application code into deployable infrastructure and how to operate that process reliably across development, staging, and production environments.

## Documentation Index

| File | Description |
|---|---|
| [01- CDK Bootstrapping and Stack Deployment.md](./01-%20CDK%20Bootstrapping%20and%20Stack%20Deployment.md) | Explains CDK environments, bootstrap resources, IAM deployment roles, synthesis, CloudFormation stack deployment, cross-account deployment, CI/CD integration, and production deployment practices. |

## Recommended Learning Path

Follow this sequence to understand the CDK deployment lifecycle:

1. **Understand CDK environments**
   - Learn how AWS accounts and Regions define deployment environments.
   - Understand environment-specific and environment-agnostic stacks.

2. **Learn CDK bootstrapping**
   - Understand the purpose of the `CDKToolkit` stack.
   - Explore bootstrap S3 buckets, ECR repositories, IAM roles, and bootstrap versions.
   - Learn how deployment trust works across AWS accounts.

3. **Understand synthesis**
   - Learn how CDK application code becomes CloudFormation templates.
   - Inspect the Cloud Assembly and synthesized resources.
   - Review generated IAM policies and resource dependencies.

4. **Learn stack deployment**
   - Deploy individual stacks and complete CDK applications.
   - Understand CloudFormation updates, change review, outputs, and resource replacement.
   - Explore cross-stack references and deployment ordering.

5. **Apply production deployment practices**
   - Configure CI/CD using GitHub Actions and AWS OIDC.
   - Separate deployment permissions from CloudFormation execution permissions.
   - Implement controlled deployments across multiple accounts and Regions.
   - Monitor CloudFormation events and troubleshoot deployment failures.

## Core CDK Deployment Concepts

| Concept | Purpose | Engineering Consideration |
|---|---|---|
| CDK Environment | Identifies the target AWS account and Region | Keep environment configuration explicit and controlled |
| Bootstrapping | Prepares deployment infrastructure | Bootstrap each target account and Region |
| Bootstrap Stack | Provides shared deployment resources | Protect it from accidental deletion |
| Bootstrap Roles | Separate deployment and asset-publishing responsibilities | Apply least-privilege permissions |
| Cloud Assembly | Contains synthesized templates and deployment assets | Inspect and validate generated artifacts |
| CDK Synthesis | Converts infrastructure code into CloudFormation templates | Include synthesis in CI validation |
| CDK Stack | Defines a deployable infrastructure unit | Organize stacks around lifecycle and ownership |
| CloudFormation | Provisions and manages AWS resources | Review replacements, deletions, and rollback behavior |
| Cross-Stack References | Connect resources across stacks | Avoid unnecessary deployment coupling |
| CDK Diff | Identifies infrastructure changes | Review security-sensitive and destructive changes |
| CI/CD Deployment | Automates infrastructure releases | Use short-lived credentials and deployment approvals |

## CDK Deployment Lifecycle

The following diagram illustrates the relationship between the CDK application, bootstrap infrastructure, asset publishing, and CloudFormation deployment.

```mermaid
flowchart TD
    A["CDK Application"] --> B["CDK CLI"]
    B --> C["Synthesis"]
    C --> D["Cloud Assembly"]
    D --> E["Asset Publishing"]
    E --> F["Bootstrap S3 / ECR"]
    D --> G["CloudFormation"]
    F --> G
    G --> H["AWS Infrastructure"]
```

The bootstrap environment provides shared resources needed by the deployment process. The Cloud Assembly contains the synthesized templates and asset metadata. CloudFormation then manages the lifecycle of the deployed infrastructure.

## Production Engineering Considerations

### Environment Management

- Maintain separate AWS accounts for development, staging, and production where practical.
- Explicitly configure account and Region targets.
- Bootstrap every target environment before deploying CDK stacks.
- Avoid relying on whichever AWS profile happens to be active on an engineer's machine.

### Security

- Use dedicated deployment roles.
- Prefer OIDC-based authentication for CI/CD.
- Restrict cross-account trust to approved deployment principals.
- Apply least privilege to bootstrap and CloudFormation execution roles.
- Review generated IAM policies before deployment.
- Never store credentials in CDK context or source code.

### Deployment Reliability

- Run synthesis and infrastructure validation in CI.
- Review CDK diffs before applying production changes.
- Understand CloudFormation resource replacement behavior.
- Protect stateful resources with appropriate retention and backup policies.
- Treat bootstrap updates as controlled platform changes.

### Maintainability

- Use reusable CDK constructs for common infrastructure patterns.
- Organize stacks around resource ownership and deployment lifecycle.
- Minimize unnecessary cross-stack references.
- Pin CDK dependencies and maintain reproducible build environments.
- Keep deployment configuration separate from application secrets.

### Monitoring and Troubleshooting

- Inspect CloudFormation stack events when deployments fail.
- Monitor deployment role assumptions through CloudTrail.
- Track failed stack updates and rollback events.
- Verify asset publishing permissions and bootstrap resource availability.
- Maintain a documented recovery procedure for critical infrastructure.

## Useful AWS References

| Resource | Purpose |
|---|---|
| [AWS CDK Developer Guide](https://docs.aws.amazon.com/cdk/v2/guide/home.html) | CDK concepts, application development, and deployment |
| [AWS CDK CLI Reference](https://docs.aws.amazon.com/cdk/v2/guide/cli.html) | CDK command-line operations |
| [CDK Bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html) | Bootstrap environments and deployment resources |
| [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) | Stack lifecycle, change sets, and resource management |
| [AWS IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) | IAM roles, trust policies, and permissions |
| [GitHub Actions OIDC for AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) | Federated authentication for CI/CD workflows |

## Key Takeaways

- AWS CDK provides a programming-language-based approach to defining infrastructure, while CloudFormation manages the actual resource lifecycle.
- Bootstrapping prepares each target account and Region with shared resources and permissions required for CDK deployments.
- Production deployment workflows should separate deployment identities, asset-publishing roles, CloudFormation execution roles, and application runtime roles.
- Synthesized templates, CDK diffs, and CloudFormation events are essential tools for validating and troubleshooting infrastructure changes.
- Reliable CDK operations require controlled multi-account deployment, least-privilege IAM, reproducible builds, and explicit infrastructure change reviews.