# README

## Overview

AWS Serverless Application Model (SAM) is an open-source framework for defining, building, testing, packaging, and deploying serverless applications on AWS. It extends AWS CloudFormation with simplified resource types for Lambda functions, API Gateway APIs, event sources, and other serverless components.

This directory covers the SAM CLI deployment workflow, including application packaging, CloudFormation deployment, local execution, synchronization, and operational practices.

SAM is particularly useful for backend systems built around:

- AWS Lambda functions.
- API Gateway REST and HTTP APIs.
- Event-driven microservices.
- SQS and SNS integrations.
- S3-triggered processing pipelines.
- Scheduled workloads.
- Serverless applications written in Python, Node.js, Java, and other supported runtimes.

SAM does not replace CloudFormation. It provides a serverless-oriented development and deployment experience while CloudFormation manages the lifecycle of deployed infrastructure.

## Directory Structure

```text
07- AWS Serverless Application Model (SAM)/
│
├── README.md
│
├── 01- SAM Packaging and Deployment.md
│
├── 02- SAM Synchronization Commands.md
│
└── 03- Local Lambda Execution Commands.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- SAM Packaging and Deployment.md](01-%20SAM%20Packaging%20and%20Deployment.md) | Covers SAM build, packaging, deployment, configuration, CloudFormation change sets, deployment strategies, CI/CD integration, artifact management, security, and production release practices. |


## SAM CLI Fundamentals

The SAM CLI provides commands for the main stages of serverless application development.

| Command | Responsibility |
|---|---|
| `sam init` | Creates a new SAM application |
| `sam validate` | Validates the SAM template |
| `sam build` | Builds application code and dependencies |
| `sam package` | Uploads deployment artifacts and produces a packaged template |
| `sam deploy` | Deploys the application through CloudFormation |
| `sam sync` | Synchronizes local application changes with a deployed development stack |
| `sam local invoke` | Invokes a Lambda function locally |
| `sam local start-api` | Runs a local API Gateway-compatible endpoint |
| `sam local start-lambda` | Starts a local Lambda invocation endpoint |
| `sam logs` | Retrieves logs from deployed Lambda functions |
| `sam delete` | Deletes a deployed SAM application stack |

The exact options available for individual commands depend on the installed SAM CLI version.

## Core SAM Deployment Workflow

A typical SAM application moves through validation, build, packaging, deployment, and verification.

```mermaid
flowchart TD
    A[Application Source Code] --> B[SAM Template]
    B --> C[sam validate]
    C --> D[sam build]
    D --> E[Local Testing]
    E --> F[Package Artifacts]
    F --> G[Upload Artifacts to S3]
    G --> H[CloudFormation Deployment]
    H --> I[AWS Serverless Resources]
    I --> J[Smoke Tests and Monitoring]
```

The responsibilities are distinct:

- **Build:** Prepare source code and dependencies for the target Lambda runtime.
- **Package:** Upload local artifacts to S3 and generate a deployment-ready template.
- **Deploy:** Submit infrastructure changes through CloudFormation.
- **Verify:** Confirm that deployed infrastructure and application behavior meet expectations.

For production systems, these stages should run through a controlled CI/CD pipeline.

## Important Concepts

### SAM Template

A SAM template defines the application's infrastructure using SAM resource types and CloudFormation resources.

Common resource types include:

- `AWS::Serverless::Function`
- `AWS::Serverless::Api`
- `AWS::Serverless::HttpApi`
- `AWS::Serverless::SimpleTable`
- `AWS::Serverless::LayerVersion`
- `AWS::Serverless::StateMachine`

The SAM transform converts supported SAM resources into CloudFormation resources during deployment.

### Build and Packaging

SAM build prepares application artifacts and dependencies. Packaging uploads local artifacts to S3 so that CloudFormation can access them.

For production builds, use controlled dependency versions and build environments compatible with the target Lambda runtime.

### CloudFormation Deployment

SAM uses CloudFormation to create and update infrastructure. CloudFormation manages resource dependencies, stack state, change sets, and rollback behavior.

A successful SAM CLI command does not necessarily mean that the application is operational. Post-deployment verification is still required.

### SAM Configuration

`samconfig.toml` stores reusable command configuration, including:

- Stack name.
- AWS Region.
- Artifact bucket.
- CloudFormation capabilities.
- Parameter overrides.
- Deployment confirmation preferences.

Keep environment-specific configuration separate and never store credentials or secrets in the file.

### Local Development

SAM can run Lambda functions and API endpoints locally using Docker-based emulation.

Local testing provides fast feedback but does not reproduce every AWS service behavior, IAM authorization rule, networking condition, or production integration.

### Synchronization

`sam sync` supports rapid development by synchronizing application changes with a deployed stack.

It is useful for development environments, but synchronization options can update resources outside the normal full CloudFormation deployment workflow. Understand the implications before using resource-level or code-only synchronization.

## Development and Deployment Environments

A practical SAM project should distinguish local development, shared testing, staging, and production environments.

| Environment | Primary purpose | Typical workflow |
|---|---|---|
| Local | Fast development and debugging | `sam build`, `sam local invoke`, `sam local start-api` |
| Development | Rapid integration and iteration | `sam sync`, development deployments |
| Staging | Release validation | Controlled `sam deploy`, integration tests |
| Production | Customer-facing workloads | Approved CI/CD deployment, change-set review, monitoring |

Environment-specific configuration should not require maintaining separate copies of the SAM template.

Use CloudFormation parameters, environment-specific configuration, and managed secret stores to control deployment differences.

## Recommended Learning Order

Follow the documentation in this sequence:

1. **SAM Packaging and Deployment** — Understand the complete deployment lifecycle, build artifacts, S3 packaging, CloudFormation, deployment configuration, and CI/CD.
2. **SAM Synchronization Commands** — Learn rapid development workflows and the operational implications of synchronizing changes to deployed resources.
3. **Local Lambda Execution Commands** — Learn local invocation, API emulation, event simulation, debugging, and integration testing.

This order establishes the deployment lifecycle before introducing faster development workflows and local execution techniques.

## Production Engineering Considerations

### Deployment Safety

- Use CloudFormation change sets to review infrastructure changes.
- Protect production deployment environments with approval controls.
- Avoid deploying unreviewed infrastructure changes.
- Understand resource replacement and deletion behavior.
- Test rollback procedures before relying on them.

### Artifact Management

- Store deployment artifacts in private S3 buckets.
- Enable encryption and restrict artifact access.
- Use unique release identifiers or immutable artifact references.
- Retain artifacts according to rollback and audit requirements.
- Promote tested artifacts between environments.

### IAM and Security

- Use least-privilege deployment roles.
- Separate CI/CD permissions from Lambda execution permissions.
- Prefer OIDC federation for supported CI/CD platforms.
- Store application secrets in Secrets Manager or Systems Manager Parameter Store.
- Restrict artifact bucket access and enforce encryption requirements.

### Reliability and Monitoring

- Monitor CloudFormation stack operations.
- Configure CloudWatch alarms for critical Lambda functions.
- Track invocation errors, duration, throttling, and concurrency.
- Use deployment alarms for gradual traffic-shifting deployments.
- Run smoke tests after deployment.
- Retain deployment metadata for incident investigation.

### Scalability and Cost

- Review Lambda memory, timeout, and concurrency configuration.
- Consider downstream database connection limits.
- Use appropriate event-source batch sizes and retry behavior.
- Monitor S3 artifact storage and CloudWatch log retention.
- Account for NAT Gateway, KMS, and ECR costs where applicable.
- Remove unused development stacks and obsolete resources.

## Common Mistakes

| Mistake | Impact | Recommended approach |
|---|---|---|
| Treating SAM as a replacement for CloudFormation | Misunderstanding stack lifecycle and resource management | Understand SAM transformation and CloudFormation responsibilities |
| Skipping the build stage | Deploying stale or incorrectly prepared artifacts | Build explicitly in controlled pipelines |
| Storing secrets in `samconfig.toml` | Exposing sensitive configuration | Use managed secret stores |
| Using broad IAM permissions | Increasing deployment and runtime security risk | Separate roles and apply least privilege |
| Rebuilding independently for every environment | Producing inconsistent release artifacts | Build once and promote the tested artifact |
| Relying exclusively on local testing | Missing AWS-specific integration failures | Run integration tests in AWS |
| Ignoring CloudFormation change sets | Accidentally replacing or deleting resources | Review infrastructure changes before production deployment |
| Treating successful deployment as application health | Missing runtime and integration failures | Run smoke tests and monitor application metrics |

## Official References

- [AWS Serverless Application Model Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [AWS SAM CLI Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html)
- [AWS SAM Build](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-build.html)
- [AWS SAM Package](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-package.html)
- [AWS SAM Deploy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [AWS SAM Sync](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-sync.html)
- [AWS SAM Local Testing](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local.html)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

## Key Takeaways

- AWS SAM simplifies serverless application development and deployment while relying on CloudFormation for infrastructure lifecycle management.
- Understand the distinction between building, packaging, deploying, synchronizing, and locally executing an application.
- Use controlled artifacts, environment-specific configuration, and least-privilege IAM roles in production pipelines.
- Treat local execution and synchronization as development tools, not substitutes for AWS integration testing and controlled production deployment.
- Validate deployed application behavior with smoke tests, CloudWatch monitoring, and release verification.