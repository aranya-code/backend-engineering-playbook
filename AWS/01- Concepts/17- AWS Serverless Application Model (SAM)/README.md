# README

## Overview

AWS Serverless Application Model (SAM) is an Infrastructure as Code framework for defining, building, testing, packaging, and deploying serverless applications on AWS.

SAM extends AWS CloudFormation with serverless-specific resource types and development tooling. It simplifies common application patterns involving AWS Lambda, API Gateway, DynamoDB, SQS, EventBridge, and Step Functions.

This folder covers SAM architecture, template structure, transformation behavior, and the infrastructure concepts required to build and operate production serverless applications.

## Documentation Structure

| File | Description |
|---|---|
| [01- SAM Fundamentals.md](./01-%20SAM%20Fundamentals.md) | Introduces AWS SAM, its architecture, CLI, template structure, Lambda integrations, local development, deployment lifecycle, security, and production practices. |
| [02- SAM Templates and Transformations.md](./02-%20SAM%20Templates%20and%20Transformations.md) | Explains SAM template anatomy, resource transformations, CloudFormation intrinsic functions, Globals, parameters, conditions, resource dependencies, template reuse, and transformation inspection. |

## Learning Path

```mermaid
flowchart TD
    A["SAM Fundamentals"] --> B["SAM Architecture"]
    B --> C["SAM CLI and Project Structure"]
    C --> D["SAM Template Anatomy"]
    D --> E["SAM Resource Types"]
    E --> F["SAM Transform and CloudFormation"]
    F --> G["Parameters, Globals, and Conditions"]
    G --> H["Resource Dependencies and Reuse"]
    H --> I["Template Validation and Testing"]
    I --> J["Production Deployment"]
```

Recommended reading order:

1. Understand SAM's relationship with Lambda and CloudFormation.
2. Learn the SAM CLI and application development workflow.
3. Understand template sections and serverless resource types.
4. Learn how the SAM transform generates CloudFormation resources.
5. Explore parameters, intrinsic functions, conditions, and resource dependencies.
6. Inspect transformed templates and review CloudFormation change sets.
7. Apply security, testing, and deployment practices.

## Core Concepts

| Concept | Engineering Purpose |
|---|---|
| SAM Template | Declaratively defines serverless application infrastructure. |
| SAM CLI | Provides build, local testing, packaging, validation, and deployment commands. |
| SAM Transform | Converts SAM-specific resources into CloudFormation resources. |
| `AWS::Serverless::Function` | Defines Lambda functions and associated configuration. |
| `AWS::Serverless::Api` | Defines API Gateway REST APIs. |
| `AWS::Serverless::HttpApi` | Defines API Gateway HTTP APIs. |
| `AWS::Serverless::StateMachine` | Defines Step Functions state machines. |
| `Globals` | Provides shared configuration for supported SAM resource types. |
| Parameters | Supplies deployment-time configuration. |
| Intrinsic Functions | Connects resources and resolves deployment-time values. |
| CloudFormation Change Set | Shows proposed infrastructure changes before execution. |

## SAM Application Lifecycle

```mermaid
flowchart TD
    A["Application Source and template.yaml"] --> B["SAM CLI"]
    B --> C["Validate"]
    C --> D["Build Dependencies and Artifacts"]
    D --> E["Package Application"]
    E --> F["Upload Artifacts"]
    F --> G["SAM Transform"]
    G --> H["CloudFormation Template"]
    H --> I["Change Set"]
    I --> J["CloudFormation Deployment"]
    J --> K["AWS Serverless Resources"]
```

The SAM development and deployment lifecycle includes:

- **Definition:** Declare application infrastructure in a SAM template.
- **Validation:** Check template structure and supported properties.
- **Build:** Prepare application code and dependencies.
- **Packaging:** Upload deployment artifacts to Amazon S3 or Amazon ECR, depending on the package type.
- **Transformation:** Expand SAM resource types into CloudFormation resources.
- **Deployment:** Use CloudFormation to create or update AWS infrastructure.
- **Operations:** Monitor, troubleshoot, and maintain the deployed application.

## Engineering Areas Covered

### Application Development

- SAM project initialization.
- Python Lambda applications.
- Handler and dependency organization.
- Local invocation and API testing.
- Event-driven application design.
- Application testing strategies.

### Template Engineering

- Template sections and resource declarations.
- SAM-specific resource types.
- Native CloudFormation resource integration.
- Globals and environment configuration.
- Parameters, mappings, and conditions.
- Intrinsic functions and resource references.
- Resource dependencies and nested applications.

### Transformation and Deployment

- SAM transform behavior.
- Generated CloudFormation resources.
- Build and packaging stages.
- Processed template inspection.
- CloudFormation change sets.
- Deployment configuration and environment separation.

### Production Engineering

- Least-privilege IAM policies.
- Secrets and environment configuration.
- Lambda concurrency and timeout management.
- Event delivery and idempotency.
- Logging, metrics, and tracing.
- Infrastructure testing and CI/CD.
- Reliability, disaster recovery, and cost management.

## Common SAM Commands

| Command | Purpose |
|---|---|
| `sam init` | Creates a new SAM application. |
| `sam validate` | Validates a SAM template. |
| `sam validate --lint` | Performs template validation with additional linting when the required tooling is installed. |
| `sam build` | Builds application artifacts. |
| `sam build --use-container` | Builds dependencies in a container environment. |
| `sam local invoke` | Invokes a Lambda function locally. |
| `sam local start-api` | Starts a local API endpoint. |
| `sam local start-lambda` | Starts a local Lambda endpoint. |
| `sam deploy --guided` | Runs interactive deployment configuration. |
| `sam deploy` | Deploys using saved configuration. |
| `sam sync` | Synchronizes development changes to AWS. |
| `sam logs` | Retrieves Lambda logs from CloudWatch Logs. |
| `sam delete` | Deletes a SAM-managed CloudFormation stack. |

## Recommended Development Workflow

A typical development workflow follows these steps:

```bash
# Validate the SAM template
sam validate --lint

# Build application dependencies and artifacts
sam build --use-container

# Run unit tests
pytest -q

# Invoke a function locally
sam local invoke OrdersFunction \
  --event events/order-created.json

# Start the local API
sam local start-api

# Review infrastructure changes
sam deploy --no-execute-changeset

# Deploy after reviewing the change set
sam deploy
```

For production deployments, use a controlled CI/CD pipeline with separate deployment roles, environment-specific configuration, artifact management, and approval gates.

## Production Engineering Checklist

| Area | Recommended Practice |
|---|---|
| Template design | Use clear logical IDs and maintainable resource organization. |
| Configuration | Separate environment-specific parameters from application code. |
| Transformation | Inspect processed CloudFormation templates when debugging generated infrastructure. |
| IAM | Apply least-privilege execution permissions and review generated policies. |
| Secrets | Use Secrets Manager or Systems Manager Parameter Store. |
| Networking | Configure VPC access and security groups only where required. |
| Reliability | Implement idempotency, retry handling, and dead-letter processing. |
| Scalability | Control Lambda concurrency and protect downstream dependencies. |
| Observability | Use structured logs, metrics, tracing, and CloudWatch alarms. |
| Testing | Combine unit, template, local, and AWS integration tests. |
| Deployment | Review CloudFormation change sets before production execution. |
| Cost | Monitor Lambda execution, API Gateway requests, storage, and data transfer. |
| Recovery | Define resource retention, backups, and deployment rollback procedures. |

## Common Mistakes

- Treating SAM as a replacement for CloudFormation instead of a serverless abstraction over it.
- Assuming successful template validation guarantees successful deployment.
- Confusing the built template with the fully processed CloudFormation template.
- Using broad IAM policies for convenience.
- Hardcoding environment-specific resource identifiers.
- Assuming local Lambda execution fully reproduces AWS service behavior.
- Ignoring duplicate event delivery and idempotency.
- Deploying infrastructure without reviewing the generated change set.
- Using one deployment configuration for development and production.
- Treating `sam sync` as a replacement for controlled production releases.

## Key Takeaways

- AWS SAM simplifies serverless application development while relying on CloudFormation for infrastructure lifecycle management.
- SAM templates combine serverless-specific resources with native CloudFormation resources.
- Understanding SAM transformations is essential for inspecting generated infrastructure, permissions, and dependencies.
- Production applications require secure configuration, least-privilege IAM, idempotent processing, and comprehensive observability.
- Reliable SAM deployments depend on reproducible builds, infrastructure testing, reviewed change sets, and controlled CI/CD workflows.