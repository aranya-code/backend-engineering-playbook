# 01- SAM Fundamentals

## Overview

AWS Serverless Application Model (SAM) is an open-source framework for building, testing, packaging, and deploying serverless applications on AWS. It extends AWS CloudFormation with a simplified syntax for defining serverless resources such as Lambda functions, API Gateway APIs, DynamoDB tables, event sources, and state machines.

SAM provides two primary capabilities:

- **SAM template specification:** A declarative syntax that simplifies serverless infrastructure definitions.
- **SAM CLI:** A command-line tool for local development, testing, packaging, debugging, and deployment.

SAM templates are transformed into CloudFormation-compatible templates. CloudFormation remains responsible for provisioning and managing the underlying AWS resources.

SAM is particularly useful for Python-based APIs, event-driven microservices, asynchronous processing systems, and applications built around AWS Lambda.

## Why SAM Exists

Defining serverless infrastructure directly through CloudFormation can require substantial configuration for common application patterns.

For example, deploying a Lambda-backed REST API typically involves defining:

- Lambda execution roles and permissions.
- Lambda functions and runtime configuration.
- API Gateway resources and integrations.
- API methods and deployment stages.
- Event source mappings.
- Logging and monitoring resources.

SAM introduces higher-level resource types that reduce repetitive configuration while retaining CloudFormation's infrastructure management capabilities.

### SAM vs CloudFormation

| Area | AWS CloudFormation | AWS SAM |
|---|---|---|
| Infrastructure definition | General-purpose IaC | Serverless-focused IaC |
| Lambda functions | `AWS::Lambda::Function` | `AWS::Serverless::Function` |
| API Gateway | Explicit API resources and integrations | `AWS::Serverless::Api` |
| HTTP APIs | Explicit API Gateway v2 resources | `AWS::Serverless::HttpApi` |
| Serverless workflows | Requires explicit resource definitions | Supports serverless application abstractions |
| Local development | No built-in Lambda execution workflow | SAM CLI local commands |
| Deployment | CloudFormation deployment | SAM CLI with CloudFormation |
| Resource coverage | Broad AWS resource coverage | Serverless abstractions plus native CloudFormation resources |

SAM does not replace CloudFormation. It simplifies common serverless definitions and transforms them into CloudFormation resources.

## SAM Architecture

A SAM application consists of application code, a SAM template, dependencies, and deployment configuration.

The SAM CLI processes the application, builds deployment artifacts, and uses CloudFormation to provision the infrastructure.

```mermaid
flowchart TD
    A["Developer"] --> B["SAM Project"]
    B --> C["template.yaml"]
    B --> D["Application Code"]
    B --> E["Dependencies"]

    C --> F["SAM CLI"]
    D --> F
    E --> F

    F --> G["Build and Package"]
    G --> H["SAM Transform"]
    H --> I["CloudFormation Template"]
    I --> J["CloudFormation Deployment"]

    J --> K["AWS Lambda"]
    J --> L["API Gateway"]
    J --> M["DynamoDB"]
    J --> N["IAM and Other AWS Resources"]
```

### Core Components

| Component | Responsibility |
|---|---|
| SAM Template | Defines serverless application resources and configuration. |
| SAM CLI | Builds, validates, tests, packages, and deploys applications. |
| AWS SAM Transform | Converts SAM resource definitions into CloudFormation resources. |
| CloudFormation | Provisions, updates, and manages infrastructure. |
| Lambda | Executes application code in response to events. |
| API Gateway | Exposes HTTP APIs and routes requests to backend integrations. |
| Event Sources | Trigger functions from services such as SQS, EventBridge, and DynamoDB Streams. |
| Deployment Artifacts | Packaged application code and dependencies stored in an artifact location, commonly Amazon S3 or ECR. |

## SAM Template Structure

A SAM template is a YAML or JSON document that defines application infrastructure.

The `Transform` declaration identifies the SAM template specification used to process serverless resources.

A typical template contains:

| Section | Purpose |
|---|---|
| `AWSTemplateFormatVersion` | Identifies the CloudFormation template format version. |
| `Transform` | Enables the AWS SAM transform. |
| `Description` | Documents the infrastructure stack. |
| `Parameters` | Accepts deployment-time configuration. |
| `Globals` | Defines shared configuration for supported SAM resource types. |
| `Resources` | Declares application and infrastructure resources. |
| `Outputs` | Exposes useful deployment values. |
| `Conditions` | Controls conditional resource creation. |
| `Mappings` | Defines static configuration mappings. |

Example:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: Serverless order processing API

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - production

Globals:
  Function:
    Runtime: python3.12
    Timeout: 15
    MemorySize: 512
    Tracing: Active
    Environment:
      Variables:
        ENVIRONMENT: !Ref Environment

Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.handler
      Description: Handles order API requests
      Policies:
        - AWSLambdaBasicExecutionRole
      Events:
        OrdersApi:
          Type: HttpApi
          Properties:
            Path: /orders
            Method: GET

Outputs:
  OrdersApiUrl:
    Description: HTTP API endpoint
    Value: !Sub "https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com"
```

This template defines a Lambda function exposed through an HTTP API. SAM generates the required API Gateway integration, Lambda permissions, and supporting CloudFormation resources.

For production, use explicit authorization, application-specific IAM permissions, structured logging, and environment-specific configuration.

## SAM Resource Types

SAM provides higher-level resource types for common serverless patterns.

| SAM Resource | Purpose | Typical Use |
|---|---|---|
| `AWS::Serverless::Function` | Defines a Lambda function and related configuration. | API handlers, event processors, scheduled jobs. |
| `AWS::Serverless::Api` | Defines an API Gateway REST API. | RESTful backend services. |
| `AWS::Serverless::HttpApi` | Defines an API Gateway HTTP API. | Lightweight HTTP services. |
| `AWS::Serverless::SimpleTable` | Defines a simplified DynamoDB table. | Basic key-value workloads. |
| `AWS::Serverless::StateMachine` | Defines a Step Functions state machine. | Workflow orchestration. |
| `AWS::Serverless::LayerVersion` | Defines a Lambda layer. | Shared dependencies and runtime utilities. |
| `AWS::Serverless::Application` | References a nested serverless application. | Reusable application components. |
| `AWS::Serverless::Connector` | Defines supported service-to-service permissions and connections. | Simplifying resource permission relationships. |

SAM can also define native CloudFormation resources in the same template.

For example, a production application may use SAM for Lambda functions and APIs while using `AWS::DynamoDB::Table`, `AWS::SQS::Queue`, and `AWS::KMS::Key` for explicit infrastructure configuration.

## SAM CLI

The SAM CLI is the primary development and deployment interface.

It supports:

- Project initialization.
- Template validation.
- Dependency installation and builds.
- Local Lambda execution.
- Local API testing.
- Debugging.
- Deployment packaging.
- CloudFormation deployment.
- Local invocation with event payloads.

### Installation and Verification

Install the SAM CLI using the official installation instructions for the operating system.

Verify the installation:

```bash
sam --version
```

The SAM CLI uses the AWS CLI and configured AWS credentials for operations that interact with AWS. Docker is required for many local container-based build and invocation workflows.

### Common Commands

| Command | Purpose |
|---|---|
| `sam init` | Creates a SAM application from a template. |
| `sam validate` | Validates the SAM template. |
| `sam build` | Builds functions and prepares deployment artifacts. |
| `sam local invoke` | Invokes a Lambda function locally. |
| `sam local start-api` | Starts a local API endpoint. |
| `sam local start-lambda` | Starts a local Lambda service endpoint. |
| `sam local generate-event` | Generates sample event payloads. |
| `sam deploy --guided` | Runs the guided deployment workflow. |
| `sam deploy` | Deploys using saved configuration and parameters. |
| `sam sync` | Synchronizes local changes to an AWS environment for development workflows. |
| `sam logs` | Retrieves Lambda logs from CloudWatch Logs. |
| `sam delete` | Deletes a SAM-managed CloudFormation stack. |

## Creating a SAM Application

SAM supports multiple runtime templates and application structures.

Create a Python application:

```bash
sam init \
  --runtime python3.12 \
  --name orders-service \
  --app-template hello-world \
  --package-type Zip
```

A typical generated project structure looks like this:

```text
orders-service/
├── events/
│   └── event.json
├── hello_world/
│   ├── __init__.py
│   ├── app.py
│   └── requirements.txt
├── tests/
│   └── unit/
│       └── test_handler.py
├── template.yaml
├── samconfig.toml
└── README.md
```

The exact generated structure depends on the selected template and SAM CLI version.

### Recommended Project Structure

For a larger Python backend, organize application code independently from infrastructure definitions.

```text
orders-service/
├── src/
│   ├── handlers/
│   │   ├── __init__.py
│   │   └── orders.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── order_service.py
│   ├── repositories/
│   │   ├── __init__.py
│   │   └── order_repository.py
│   └── domain/
│       ├── __init__.py
│       └── models.py
├── tests/
│   ├── unit/
│   └── integration/
├── events/
├── template.yaml
├── samconfig.toml
├── requirements.txt
└── README.md
```

Keep Lambda handlers thin. Business rules should live in services or domain modules, while persistence concerns belong in repositories.

This separation improves unit testing, reuse, and maintainability.

## Lambda Functions in SAM

`AWS::Serverless::Function` is the central resource type for defining Lambda functions.

It supports configuration for:

- Runtime and handler.
- Code location.
- Memory and timeout.
- Execution role and permissions.
- Environment variables.
- Layers.
- VPC configuration.
- Event sources.
- Dead-letter queues.
- Tracing and logging.
- Concurrency settings.

Example:

```yaml
Resources:
  OrderProcessorFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
      MemorySize: 512
      Timeout: 30
      Architectures:
        - arm64
      Environment:
        Variables:
          LOG_LEVEL: INFO
      Policies:
        - AWSLambdaBasicExecutionRole
```

The handler must be importable from the configured code directory.

Example Python handler:

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    logger.info(
        "Processing request",
        extra={
            "aws_request_id": context.aws_request_id,
        },
    )

    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
        },
        "body": json.dumps({
            "message": "Order service is available",
        }),
    }
```

Production handlers should validate inputs, handle expected exceptions, avoid logging secrets, and return responses appropriate to their invocation contract.

## Events and Integrations

SAM simplifies the configuration of event sources that invoke Lambda functions.

A Lambda function can be triggered by synchronous or asynchronous events.

| Event Source | Invocation Pattern | Example |
|---|---|---|
| API Gateway | Synchronous request | REST API or HTTP API request. |
| SQS | Event source mapping | Background message processing. |
| SNS | Asynchronous event delivery | Notification processing. |
| EventBridge | Event-driven invocation | Business event processing. |
| S3 | Event notification | File processing. |
| DynamoDB Streams | Event source mapping | Change-data processing. |
| Schedule | Scheduled invocation | Periodic reconciliation. |

Example SQS integration:

```yaml
Resources:
  OrderQueue:
    Type: AWS::SQS::Queue
    Properties:
      VisibilityTimeout: 180
      MessageRetentionPeriod: 345600

  OrderWorkerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.process_order
      Runtime: python3.12
      Timeout: 30
      Events:
        OrderQueueEvent:
          Type: SQS
          Properties:
            Queue: !GetAtt OrderQueue.Arn
            BatchSize: 10
            FunctionResponseTypes:
              - ReportBatchItemFailures
```

The SQS event source mapping polls the queue and invokes the Lambda function with batches of messages.

The visibility timeout should be configured with sufficient allowance for the function timeout, batching, and retry behavior. AWS recommends a visibility timeout of at least six times the function timeout, plus the maximum batching window, for Lambda SQS event source mappings.

When partial batch responses are enabled, the handler should return identifiers for messages that failed processing so successful messages do not need to be retried with them.

## Global Configuration

The `Globals` section defines shared configuration for supported SAM resources.

It reduces duplication across functions, APIs, and other supported resource types.

Example:

```yaml
Globals:
  Function:
    Runtime: python3.12
    Timeout: 20
    MemorySize: 512
    Tracing: Active
    Environment:
      Variables:
        LOG_LEVEL: INFO
        ENVIRONMENT: production
```

Individual resources can override supported global properties.

Important considerations:

- Not every resource property is supported under `Globals`.
- Global configuration is not a replacement for environment-specific configuration.
- Shared defaults should represent safe application-wide behavior.
- Avoid placing secrets directly in template environment variables.
- Review the effective configuration after synthesis.

## SAM Build and Packaging

SAM separates application build preparation from infrastructure deployment.

### Build

```bash
sam build
```

The build process prepares deployment artifacts for the functions defined in the template.

For Python applications, SAM can install dependencies from `requirements.txt`.

Example:

```text
src/
├── handlers/
│   └── orders.py
└── requirements.txt
```

Build with a container matching the Lambda build environment:

```bash
sam build --use-container
```

Container builds are useful when dependencies contain native extensions or must match the Lambda runtime's operating system and architecture.

### Packaging and Deployment Artifacts

During deployment, SAM packages application artifacts and uploads them to an artifact location, commonly Amazon S3 for ZIP-based functions or Amazon ECR for container images.

The generated CloudFormation template references these artifacts.

Important considerations:

- Keep build dependencies separate from development-only dependencies.
- Match Python runtime and CPU architecture.
- Use reproducible dependency versions.
- Avoid packaging unnecessary files.
- Scan dependencies and container images for vulnerabilities.
- Keep generated artifacts out of source control unless there is a specific reason to retain them.

## Local Development and Testing

SAM supports local execution using Docker-based Lambda runtime environments.

Local testing reduces feedback time, but local behavior is not identical to the deployed AWS environment.

### Validate the Template

```bash
sam validate
```

For additional validation against supported AWS best practices:

```bash
sam validate --lint
```

Linting requires the relevant validation tooling, such as cfn-lint, to be available.

### Invoke a Function Locally

```bash
sam build

sam local invoke OrderProcessorFunction \
  --event events/order-created.json
```

Example event:

```json
{
  "order_id": "ORD-1001",
  "customer_id": "CUST-2001",
  "status": "created"
}
```

### Start a Local API

```bash
sam local start-api
```

The local API endpoint can be called using an HTTP client:

```bash
curl http://127.0.0.1:3000/orders
```

### Testing Strategy

A production SAM application should use multiple testing layers.

| Test Type | Scope | Example |
|---|---|---|
| Unit tests | Business logic and handler behavior | pytest tests for order processing. |
| Template tests | Infrastructure definitions | Verify Lambda memory, timeout, IAM, and event configuration. |
| Local invocation tests | Lambda event and response behavior | `sam local invoke`. |
| API integration tests | HTTP routing and response behavior | Test API Gateway routes after deployment. |
| AWS integration tests | Real service interactions | Verify SQS, DynamoDB, IAM, and event mappings. |
| Deployment tests | Infrastructure provisioning | Deploy to a non-production AWS account. |

Local tests cannot fully validate IAM authorization, service quotas, networking, event delivery, or CloudFormation deployment behavior. Those require AWS integration testing.

## SAM Deployment Lifecycle

SAM uses CloudFormation to deploy and manage application infrastructure.

A typical deployment workflow is:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant CLI as SAM CLI
    participant S3 as Amazon S3 or ECR
    participant CFN as CloudFormation
    participant AWS as AWS Services

    Dev->>CLI: sam build
    CLI->>CLI: Resolve dependencies and build artifacts
    Dev->>CLI: sam deploy
    CLI->>S3: Upload deployment artifacts
    CLI->>CFN: Submit transformed template
    CFN->>AWS: Provision or update resources
    AWS-->>CFN: Resource status
    CFN-->>CLI: Stack deployment result
    CLI-->>Dev: Deployment output
```

### First Deployment

```bash
sam deploy --guided
```

The guided workflow collects deployment configuration such as:

- Stack name.
- AWS Region.
- Artifact bucket.
- Required parameter values.
- IAM capability acknowledgement.
- Confirmation preferences.
- Configuration file persistence.

The CLI can save these values in `samconfig.toml`.

### Subsequent Deployments

```bash
sam build

sam deploy
```

Use separate configuration for development, staging, and production.

Example configuration:

```toml
version = 0.1

[dev.deploy.parameters]
stack_name = "orders-service-dev"
resolve_s3 = true
region = "ap-south-1"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true

[production.deploy.parameters]
stack_name = "orders-service-production"
resolve_s3 = true
region = "ap-south-1"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
```

The configuration file should not contain credentials or secrets. Use IAM roles and approved credential providers.

## SAM and CloudFormation Transform

SAM templates use the following transform declaration:

```yaml
Transform: AWS::Serverless-2016-10-31
```

The SAM transform expands high-level serverless resources into CloudFormation resources.

For example, an `AWS::Serverless::Function` may result in:

- `AWS::Lambda::Function`.
- Lambda execution role resources when SAM generates a role.
- Lambda permissions for configured event sources.
- Event source mappings.
- API Gateway integrations and permissions where applicable.

The generated resources depend on the function configuration and event definitions.

Inspect the transformed output:

```bash
sam build

sam package \
  --s3-bucket my-sam-artifacts

sam deploy --no-execute-changeset
```

For a packaged template, inspect the generated CloudFormation representation before deployment.

Understanding the transformed template is important when diagnosing unexpected permissions, resource naming, dependencies, and deployment behavior.

## IAM and Permissions

Lambda functions should receive only the permissions required by their responsibilities.

SAM supports several ways to configure permissions:

- Managed policy templates.
- Inline IAM policy statements.
- Explicit execution roles.
- SAM connectors for supported resource relationships.

Example using an explicit policy:

```yaml
Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: order_id
          AttributeType: S
      KeySchema:
        - AttributeName: order_id
          KeyType: HASH

  OrderReaderFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.get_order
      Runtime: python3.12
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref OrdersTable
```

This policy template grants the function the DynamoDB read permissions associated with the specified table.

Production considerations:

- Prefer resource-scoped permissions.
- Avoid wildcard actions and resources unless justified.
- Separate execution permissions from deployment permissions.
- Review generated IAM policies.
- Use resource policies where cross-account access is required.
- Protect secrets using Secrets Manager or Parameter Store.
- Use KMS permissions when accessing customer-managed encrypted resources.

## Environment Configuration and Secrets

SAM supports Lambda environment variables through the function's `Environment` property.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Environment:
        Variables:
          ENVIRONMENT: production
          TABLE_NAME: !Ref OrdersTable
```

Environment variables are suitable for non-sensitive configuration such as table names, feature flags, and log levels.

Do not hardcode passwords, API keys, or database credentials.

For sensitive values, use AWS Secrets Manager or Systems Manager Parameter Store and grant the Lambda execution role access to the required secret or parameter.

For database-backed serverless applications, also consider connection management. Lambda concurrency can create a large number of database connections. RDS Proxy or another suitable pooling strategy may be necessary.

## SAM and Python Backend Applications

SAM is suitable for deploying Python services using Lambda.

A typical architecture may contain:

- API Gateway for HTTP access.
- Lambda handlers for request processing.
- Service modules for business logic.
- DynamoDB or RDS for persistence.
- SQS for asynchronous processing.
- EventBridge for event routing.
- CloudWatch for logs and metrics.

Example application flow:

```mermaid
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["Lambda Handler"]
    C --> D["Service Layer"]
    D --> E["Repository Layer"]
    E --> F["DynamoDB or RDS"]

    D --> G["SQS"]
    G --> H["Worker Lambda"]
    H --> I["External Integration"]

    C --> J["CloudWatch Logs"]
    H --> J
```

### Framework Considerations

| Technology | SAM Integration |
|---|---|
| Python | Native Lambda runtime support. |
| FastAPI | Can run through a Lambda adapter such as Mangum for ASGI applications. |
| Django | Can run through an appropriate WSGI/ASGI adapter, subject to packaging and runtime constraints. |
| PostgreSQL | Can be accessed through RDS or Aurora, with connection management considerations. |
| Redis | Can be used through a network-accessible Redis-compatible service such as ElastiCache. |
| SQS | Supports asynchronous processing through event source mappings. |
| Docker | Used by SAM for local container-based builds and invocations. |

A traditional Django or FastAPI deployment is not automatically a good Lambda workload. Evaluate startup latency, dependency size, execution duration, concurrency, connection management, and operational complexity before selecting the runtime model.

## Observability and Monitoring

SAM can configure Lambda logging and tracing, but production observability requires deliberate instrumentation.

Important monitoring areas include:

| Area | Signals |
|---|---|
| Lambda execution | Invocations, errors, duration, throttles, concurrency. |
| API Gateway | Request count, latency, 4XX errors, 5XX errors. |
| SQS | Approximate queue depth, message age, DLQ messages. |
| DynamoDB | Throttled requests, consumed capacity, latency. |
| Application | Business failures, validation errors, processing outcomes. |
| Distributed tracing | End-to-end request and dependency latency. |

Example function configuration:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.12
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Tracing: Active
      LoggingConfig:
        LogFormat: JSON
        ApplicationLogLevel: INFO
        SystemLogLevel: WARN
```

Use structured logs with correlation identifiers. Avoid logging authorization headers, credentials, personal data, or sensitive request payloads.

Create CloudWatch alarms for critical operational signals such as sustained Lambda errors, throttling, high API latency, and messages accumulating in dead-letter queues.

## Reliability and Scalability

Lambda scales automatically within account, function, and service limits. Automatic scaling does not remove the need for capacity planning.

Important considerations:

- Configure reserved concurrency when protecting downstream systems.
- Use provisioned concurrency when predictable low latency is required.
- Apply retries and dead-letter handling according to the event source's delivery model.
- Make asynchronous handlers idempotent.
- Use SQS buffering to absorb traffic spikes.
- Configure timeouts based on actual workload behavior.
- Monitor downstream database and API capacity.
- Use multi-AZ designs for supported stateful services.
- Design recovery procedures for failed deployments and data loss scenarios.

For asynchronous Lambda processing, retries can cause duplicate execution. Business operations should be safe to repeat, typically through idempotency keys, conditional writes, or deduplication records.

SAM defines infrastructure; it does not automatically provide application-level reliability.

## Security Considerations

Production SAM applications should follow AWS security best practices.

### Identity and Access Management

- Use least-privilege Lambda execution roles.
- Separate CI/CD deployment roles from runtime roles.
- Avoid embedding credentials in templates.
- Restrict cross-account trust relationships.
- Review generated IAM permissions.

### Network Security

- Place functions in a VPC only when private network access is required.
- Configure security groups with narrowly scoped rules.
- Use VPC endpoints where appropriate.
- Validate private subnet egress and DNS requirements.
- Avoid unnecessary public exposure.

### Data Protection

- Encrypt sensitive data at rest and in transit.
- Use customer-managed KMS keys when required by security policy.
- Store secrets in managed secret services.
- Apply appropriate data retention policies.
- Avoid exposing sensitive values through logs or deployment outputs.

### Supply Chain Security

- Pin application dependencies.
- Scan dependencies and container images.
- Use trusted build environments.
- Restrict deployment permissions.
- Review changes to templates and generated infrastructure.

## CI/CD Integration

SAM can be integrated into GitHub Actions, GitLab CI, and other CI/CD platforms.

A typical pipeline performs:

1. Dependency installation.
2. Unit tests.
3. Template validation.
4. SAM build.
5. Artifact packaging.
6. Deployment to a non-production environment.
7. Integration tests.
8. Approval and production deployment.

Example GitHub Actions workflow:

```yaml
name: SAM CI

on:
  pull_request:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Set up SAM CLI
        uses: aws-actions/setup-sam@v2

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest

      - name: Run tests
        run: pytest -q

      - name: Validate template
        run: sam validate --lint

      - name: Build application
        run: sam build --use-container
```

This workflow validates and builds the application. A deployment job should be added separately with environment protection, AWS OIDC role assumption, and explicit deployment approval where required.

Pin third-party GitHub Actions to reviewed commit SHAs in security-sensitive production pipelines.

## SAM vs AWS CDK

SAM and CDK both use CloudFormation for infrastructure management, but they target different development workflows.

| Area | AWS SAM | AWS CDK |
|---|---|---|
| Primary focus | Serverless applications | General AWS infrastructure |
| Definition model | Declarative YAML or JSON | Imperative infrastructure definitions in programming languages |
| Abstraction | Serverless resource types | Construct hierarchy |
| Lambda support | Native serverless function abstraction | Lambda constructs and patterns |
| Local Lambda testing | SAM CLI | Requires separate tooling or testing approaches |
| Serverless API integration | Built-in event configuration | Construct-based API integration |
| General infrastructure | Native CloudFormation resources can be included | Broad infrastructure construct ecosystem |
| Typical use | Lambda-centric applications | Complex infrastructure platforms and reusable infrastructure libraries |

Choose SAM when the application is primarily serverless and benefits from its template and local development workflow.

Choose CDK when infrastructure composition, reusable programming abstractions, or broader AWS resource orchestration are central requirements.

Both can coexist in a broader engineering organization, but avoid managing the same CloudFormation stack through multiple independent deployment systems.

## Common Mistakes and Production Pitfalls

| Mistake | Why It Causes Problems | Recommended Practice |
|---|---|---|
| Treating SAM as a separate deployment engine | SAM ultimately relies on CloudFormation for resource management. | Understand the SAM transform and CloudFormation lifecycle. |
| Skipping `sam build` | Deployment artifacts may be missing or stale. | Build before packaging and deployment. |
| Assuming local execution guarantees AWS compatibility | IAM, networking, service integrations, and quotas differ. | Run AWS integration tests. |
| Giving Lambda broad IAM permissions | Increases the impact of compromised functions. | Apply least-privilege policies. |
| Using environment variables for secrets | Sensitive values can be exposed through configuration and operational access. | Use Secrets Manager or Parameter Store. |
| Ignoring Lambda concurrency | Downstream databases and APIs can become overloaded. | Set concurrency controls and monitor dependencies. |
| Ignoring duplicate event delivery | Business operations may execute more than once. | Implement idempotent processing. |
| Using oversized deployment packages | Increases deployment time and may exceed package limits. | Minimize dependencies and use layers or container images appropriately. |
| Deploying without reviewing changes | Resource replacements or deletions may cause outages or data loss. | Review CloudFormation changesets and `sam deploy` output. |
| Assuming SAM handles application observability | Infrastructure definitions alone do not provide business-level visibility. | Add structured logs, metrics, tracing, and alarms. |
| Using one configuration for every environment | Can cause accidental production changes or incorrect resource references. | Separate environment configuration and deployment roles. |
| Treating `sam sync` as a production release process | Fast development synchronization is not a substitute for controlled releases. | Use reviewed, reproducible CI/CD deployments for production. |

## Key Takeaways

- AWS SAM simplifies serverless infrastructure definitions through higher-level resources while using CloudFormation for deployment and lifecycle management.
- The SAM CLI supports project initialization, builds, local execution, testing, packaging, and deployment.
- Production applications require explicit IAM controls, secure configuration, idempotent event processing, and downstream capacity management.
- Local testing accelerates development but must be complemented by AWS integration tests and deployment validation.
- Reliable SAM delivery depends on reproducible builds, reviewed infrastructure changes, environment separation, and production observability.