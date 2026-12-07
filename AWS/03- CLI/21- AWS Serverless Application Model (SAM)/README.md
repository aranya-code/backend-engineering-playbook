# README

## Overview

The AWS Serverless Application Model (AWS SAM) CLI is a command-line tool for building, testing, debugging, and deploying serverless applications on AWS.

It extends AWS CloudFormation with simplified serverless resource definitions and provides local development capabilities for AWS Lambda, API Gateway, event-driven applications, and other supported AWS services.

This directory contains practical AWS SAM CLI command references focused on application development, local execution, synchronization, and deployment workflows.

## Directory Structure

```text
21- AWS Serverless Application Model (SAM)/
│
├── README.md
│
├── 01- SAM CLI Commands.md
│
├── 02- SAM Synchronization Commands.md
│
└── 03- Local Lambda Execution Commands.md
```

## Documentation Index

| File | Description |
|---|---|
| [01- SAM CLI Commands.md](./01-%20SAM%20CLI%20Commands.md) | Covers AWS SAM CLI installation, project initialization, validation, building, packaging, deployment, configuration, and application management commands. |
| [02- SAM Synchronization Commands.md](./02-%20SAM%20Synchronization%20Commands.md) | Explains `sam sync`, watch mode, code-only synchronization, resource targeting, CloudFormation synchronization, and development workflows using SAM Accelerate. |
| [03- Local Lambda Execution Commands.md](./03-%20Local%20Lambda%20Execution%20Commands.md) | Covers local Lambda invocation, API Gateway emulation, Docker-based execution, debugging, event payload testing, environment variables, and local service integration. |

## AWS SAM CLI Fundamentals

AWS SAM provides a development and deployment workflow for serverless applications.

Its primary capabilities include:

- Defining serverless resources using concise YAML or JSON templates.
- Building Lambda deployment artifacts.
- Validating SAM templates.
- Executing Lambda functions locally using Docker.
- Emulating API Gateway integrations locally.
- Synchronizing application changes with deployed AWS resources.
- Deploying infrastructure through CloudFormation.
- Managing environment-specific deployment configuration.

### Core Commands

| Command | Purpose |
|---|---|
| `sam init` | Initializes a serverless application. |
| `sam validate` | Validates the SAM template. |
| `sam build` | Builds application artifacts and dependencies. |
| `sam local invoke` | Invokes a Lambda function locally. |
| `sam local start-api` | Starts a local API Gateway-compatible HTTP endpoint. |
| `sam local start-lambda` | Starts a local Lambda Invoke API endpoint. |
| `sam sync` | Synchronizes local application changes with AWS. |
| `sam deploy` | Deploys the application through CloudFormation. |
| `sam package` | Packages application artifacts for deployment. |
| `sam logs` | Retrieves deployed Lambda logs from CloudWatch Logs. |
| `sam delete` | Deletes a deployed SAM application stack and associated resources where supported. |

## Typical AWS SAM Development Workflow

```mermaid
flowchart TD
    A[Initialize SAM Project] --> B[Define SAM Template]
    B --> C[Implement Lambda Functions]
    C --> D[Install Dependencies]
    D --> E[Validate Template]
    E --> F[Build Application]
    F --> G[Run Unit Tests]
    G --> H[Local Lambda and API Testing]
    H --> I{Ready for Cloud Testing?}
    I -->|No| C
    I -->|Yes| J[Deploy Development Stack]
    J --> K[SAM Synchronization]
    K --> L[Cloud Integration Testing]
    L --> M[Production Deployment]
```

## Important AWS SAM Concepts

| Concept | Description |
|---|---|
| SAM template | YAML or JSON infrastructure definition using AWS SAM and CloudFormation resources. |
| SAM transform | CloudFormation transform that expands SAM resources into supported CloudFormation resources. |
| Lambda function | Serverless compute resource that executes application code. |
| Event source | Service or event configuration that invokes a Lambda function. |
| Build artifact | Application code and dependencies prepared for deployment. |
| Local invocation | Execution of Lambda code using the local SAM runtime environment. |
| Synchronization | Applying local application changes to a deployed development environment. |
| Deployment | Provisioning or updating AWS resources through CloudFormation. |

## Local Development and Cloud Deployment

SAM supports both local development and cloud-based testing.

| Workflow | Primary Commands | Purpose |
|---|---|---|
| Template development | `sam validate` | Validate infrastructure definitions. |
| Application build | `sam build` | Prepare code and dependencies. |
| Unit testing | `pytest` or another test framework | Validate application logic independently. |
| Local Lambda execution | `sam local invoke` | Test Lambda handlers using event payloads. |
| Local API testing | `sam local start-api` | Test HTTP routes and Lambda integrations. |
| Local Lambda endpoint | `sam local start-lambda` | Test Lambda invocation through an AWS-compatible endpoint. |
| Development synchronization | `sam sync` | Apply supported changes to deployed resources. |
| Cloud deployment | `sam deploy` | Deploy infrastructure through CloudFormation. |
| Runtime investigation | `sam logs` | Inspect deployed Lambda execution logs. |

## Recommended Learning Order

| Order | Topic | Engineering Focus |
|---|---|---|
| 1 | SAM CLI fundamentals | Understand installation, project initialization, and command structure. |
| 2 | Template validation and building | Validate infrastructure definitions and prepare deployment artifacts. |
| 3 | Local Lambda execution | Test handlers, event payloads, and runtime behavior. |
| 4 | Local API execution | Validate API Gateway routes and HTTP integrations. |
| 5 | Synchronization | Understand rapid development workflows using `sam sync`. |
| 6 | Cloud deployment | Deploy applications using CloudFormation. |
| 7 | Monitoring and debugging | Investigate runtime failures and deployment issues. |
| 8 | CI/CD integration | Automate testing, artifact creation, and controlled releases. |

## Production Engineering Considerations

### Environment Isolation

- Maintain separate development, staging, and production environments.
- Use explicit AWS account and Region configuration.
- Keep environment-specific parameters in controlled SAM configuration.
- Avoid using production credentials for local development.
- Use dedicated IAM roles for deployment workflows.

### Deployment Safety

- Validate templates before deployment.
- Build and test application artifacts before releasing them.
- Review CloudFormation changes before applying them.
- Use approval gates for production deployments.
- Protect stateful resources with appropriate retention policies.
- Avoid treating local synchronization as a production release mechanism.

### Security

- Use IAM roles and short-lived credentials instead of long-lived access keys.
- Apply least-privilege permissions to Lambda execution roles.
- Keep secrets outside source code and configuration files.
- Restrict access to deployment artifact buckets and ECR repositories.
- Review IAM policies and resource permissions before deployment.
- Audit deployment activity through CloudTrail.

### Reliability and Performance

- Configure Lambda timeout and memory according to workload requirements.
- Use realistic event payloads during local testing.
- Validate retry behavior and idempotency for event-driven functions.
- Test database connection management and external service dependencies.
- Monitor Lambda errors, duration, throttling, and concurrency.
- Validate actual AWS service integrations in a cloud development environment.

### CI/CD Integration

A production SAM pipeline should separate validation, testing, packaging, deployment, and post-deployment verification.

Typical stages:

1. Install pinned dependencies and SAM CLI.
2. Validate the SAM template.
3. Run unit tests and static checks.
4. Build application artifacts.
5. Execute local integration tests where appropriate.
6. Review infrastructure changes.
7. Deploy to a development or staging environment.
8. Run cloud integration tests.
9. Obtain production approval.
10. Deploy and validate the production release.

## Common Mistakes

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Treating local execution as a complete AWS simulation | AWS networking, IAM, and managed-service behavior may differ. | Validate critical integrations in AWS. |
| Skipping `sam build` | Dependencies or generated artifacts may be missing. | Build before local invocation and deployment. |
| Using unrealistic event payloads | Handler behavior may differ from actual service invocations. | Use representative AWS event schemas. |
| Using production credentials locally | Increases the impact of accidental changes and compromised development environments. | Use isolated development roles. |
| Treating `sam sync` as a production deployment mechanism | Direct service API updates can create CloudFormation drift. | Use controlled CloudFormation deployments for releases. |
| Ignoring Lambda execution permissions | Functions may fail when accessing AWS services. | Review execution roles and resource policies. |
| Storing secrets in SAM configuration files | Credentials can leak through source control. | Use Secrets Manager or Systems Manager Parameter Store. |
| Testing only successful execution paths | Retry, timeout, and partial-failure behavior remain unverified. | Include failure and recovery scenarios in tests. |

## Official References

- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [AWS SAM CLI Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html)
- [AWS SAM CLI Command Reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-reference.html)
- [AWS SAM Template Specification](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html)
- [AWS SAM Local Testing](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local.html)
- [AWS SAM Synchronization](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-sync.html)
- [AWS SAM Deployment](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)

## Key Takeaways

- AWS SAM simplifies serverless application development through declarative templates and CloudFormation-based deployment.
- Use `sam validate` and `sam build` to validate infrastructure definitions and prepare application artifacts.
- Use local invocation and API emulation to test Lambda handlers and HTTP integrations before cloud deployment.
- Use `sam sync` for rapid development feedback and `sam deploy` for controlled infrastructure releases.
- Production SAM workflows require isolated environments, least-privilege IAM permissions, automated testing, monitoring, and deployment approvals.