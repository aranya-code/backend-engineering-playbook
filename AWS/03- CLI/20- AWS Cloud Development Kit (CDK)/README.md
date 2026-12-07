# README

## Overview

The AWS Cloud Development Kit (AWS CDK) is an infrastructure-as-code framework that allows developers to define AWS infrastructure using familiar programming languages such as Python, TypeScript, JavaScript, Java, C#, and Go.

The AWS CDK CLI provides the commands required to initialize projects, synthesize CloudFormation templates, compare infrastructure changes, bootstrap AWS environments, deploy stacks, and manage infrastructure lifecycle operations.

This directory contains practical command references for working with AWS CDK from local development environments and automated CI/CD pipelines.

## Directory Structure

```text
20- AWS Cloud Development Kit (CDK)/
│
├── README.md
│
└── 01- AWS CDK CLI Commands.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- AWS CDK CLI Commands.md](./01-%20AWS%20CDK%20CLI%20Commands.md) | Covers AWS CDK CLI installation, project initialization, synthesis, deployment, stack management, bootstrapping, context, debugging, and CI/CD workflows. |

## AWS CDK CLI Fundamentals

The CDK CLI coordinates the infrastructure development and deployment workflow.

Its primary responsibilities include:

- Initializing CDK applications.
- Discovering stacks defined in an application.
- Synthesizing CDK constructs into CloudFormation templates.
- Comparing local infrastructure definitions with deployed stacks.
- Preparing AWS accounts and Regions through bootstrapping.
- Publishing deployment assets.
- Deploying and destroying CloudFormation stacks.
- Managing context and environment-specific configuration.

### Core Commands

| Command | Purpose |
|---|---|
| `cdk init` | Initializes a CDK project. |
| `cdk list` | Lists application stacks. |
| `cdk synth` | Generates CloudFormation templates. |
| `cdk diff` | Compares local and deployed infrastructure. |
| `cdk bootstrap` | Prepares an AWS environment for CDK deployments. |
| `cdk deploy` | Deploys infrastructure stacks. |
| `cdk destroy` | Deletes deployed stacks. |
| `cdk context` | Inspects and manages context values. |
| `cdk doctor` | Checks the local CDK environment. |
| `cdk watch` | Watches for supported infrastructure changes. |

## Typical CDK Workflow

```mermaid
flowchart TD
    A[Initialize CDK Project] --> B[Define Constructs and Stacks]
    B --> C[Install Dependencies]
    C --> D[CDK Synthesis]
    D --> E[Review CloudFormation Templates]
    E --> F[CDK Diff]
    F --> G{Changes Approved?}
    G -->|No| B
    G -->|Yes| H[Bootstrap Target Environment]
    H --> I[CDK Deploy]
    I --> J[CloudFormation]
    J --> K[AWS Resources]
    K --> L[Post-Deployment Validation]
```

## Important CDK Concepts

| Concept | Description |
|---|---|
| CDK application | Entry point containing infrastructure definitions. |
| Construct | Reusable infrastructure component. |
| Stack | Deployment unit represented by a CloudFormation stack. |
| Synthesis | Conversion of CDK application definitions into CloudFormation templates and deployment metadata. |
| Cloud assembly | Output generated during synthesis and consumed by deployment tooling. |
| Bootstrap | Preparation of an AWS account and Region for CDK deployments. |
| Context | Configuration and cached environment lookup values used during synthesis. |
| Asset publishing | Uploading required file and container assets to bootstrap resources. |

## Recommended Command Workflow

### Local Development

```bash
cdk list
cdk synth
cdk diff
cdk deploy
```

### Production Deployment

```bash
aws sts get-caller-identity

cdk list

cdk synth BackendStack

cdk diff BackendStack --profile production

cdk deploy BackendStack --profile production
```

Production deployments should include infrastructure review, appropriate approval controls, least-privilege deployment permissions, and post-deployment validation.

## Development and Deployment Considerations

### Version Management

- Keep the CDK CLI and CDK library versions compatible.
- Pin dependencies in project and CI/CD configuration.
- Review release notes before upgrading CDK versions.
- Test synthesis and deployment behavior after upgrades.

### Environment Management

- Configure AWS account and Region explicitly.
- Use separate AWS accounts for development, staging, and production where practical.
- Bootstrap every target account and Region.
- Verify the active AWS identity before production deployment.

### Deployment Safety

- Run `cdk diff` before deploying infrastructure changes.
- Review IAM, networking, encryption, and resource replacement changes.
- Protect stateful resources using appropriate retention and deletion policies.
- Use controlled approval gates for production deployments.
- Promote the same reviewed cloud assembly through deployment stages.

### Security

- Prefer IAM roles and OIDC federation over long-lived access keys.
- Restrict deployment and CloudFormation execution permissions.
- Keep application runtime permissions separate from deployment permissions.
- Never store credentials or secrets in CDK context files.
- Audit infrastructure changes through CloudTrail and CloudFormation events.

### CI/CD Integration

A production CDK pipeline should separate validation, synthesis, review, and deployment.

Typical stages:

1. Install pinned dependencies.
2. Run unit tests and static checks.
3. Synthesize CloudFormation templates.
4. Validate templates and security configurations.
5. Review infrastructure differences.
6. Obtain production approval where required.
7. Deploy the approved cloud assembly.
8. Validate deployed resources.

## Common Mistakes

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Deploying without reviewing `cdk diff` | Unexpected infrastructure changes may reach production. | Review changes before deployment. |
| Using an incorrect AWS profile | Infrastructure may be deployed into the wrong account. | Verify identity using STS. |
| Forgetting to bootstrap an environment | Deployment may fail because required bootstrap resources are missing. | Bootstrap the target account and Region. |
| Using unpinned CLI versions | Local and CI/CD environments may behave differently. | Pin and manage CLI versions. |
| Treating synthesis as deployment validation | A synthesized template may still fail during CloudFormation deployment. | Validate templates and test deployments. |
| Using unrestricted deployment permissions | A compromised pipeline can modify sensitive infrastructure. | Apply least-privilege IAM policies. |
| Deleting bootstrap resources casually | Existing deployments may lose required publishing or deployment infrastructure. | Manage bootstrap resources as shared infrastructure. |

## Official References

- [AWS CDK Documentation](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [AWS CDK CLI Reference](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)
- [AWS CDK Getting Started](https://docs.aws.amazon.com/cdk/v2/guide/getting_started.html)
- [AWS CDK Bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html)
- [AWS CDK Environments](https://docs.aws.amazon.com/cdk/v2/guide/environments.html)
- [AWS CDK Context](https://docs.aws.amazon.com/cdk/v2/guide/context.html)
- [AWS CDK Pipelines](https://docs.aws.amazon.com/cdk/v2/guide/cdk_pipeline.html)
- [AWS CDK API Reference](https://docs.aws.amazon.com/cdk/api/v2/)

## Key Takeaways

- AWS CDK defines infrastructure using code and synthesizes it into CloudFormation templates.
- The CDK CLI manages project initialization, synthesis, infrastructure comparison, bootstrapping, and deployment.
- Bootstrap each target account and Region before deploying stacks that require CDK bootstrap resources.
- Production deployments require pinned dependencies, least-privilege permissions, change reviews, and controlled approvals.
- Treat synthesized cloud assemblies as deployment artifacts and validate infrastructure after deployment.