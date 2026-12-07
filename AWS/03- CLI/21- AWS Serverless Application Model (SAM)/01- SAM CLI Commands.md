# 01- SAM CLI Commands

## Overview

The AWS Serverless Application Model (AWS SAM) Command Line Interface (CLI) provides commands to initialize, build, validate, test, package, deploy, monitor, and manage serverless applications.

AWS SAM is an Infrastructure as Code framework built on AWS CloudFormation. It simplifies the definition and deployment of serverless resources such as:

- AWS Lambda functions.
- Amazon API Gateway APIs.
- Amazon DynamoDB tables.
- Amazon SQS queues.
- Amazon SNS topics.
- EventBridge rules.
- Lambda layers.
- Step Functions workflows.

The SAM CLI supports local development using Docker-based Lambda runtime environments and cloud deployment through CloudFormation.

For backend engineers building Python, Django, FastAPI, or event-driven microservices, SAM provides a repeatable workflow for developing and deploying Lambda-based applications.

## Installation and Version Management

### Install AWS SAM CLI

AWS SAM CLI installation methods depend on the operating system.

Official installation instructions:

- [Install AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)

Verify the installation:

```bash
sam --version
```

Display available commands:

```bash
sam --help
```

Display command-specific help:

```bash
sam build --help
sam deploy --help
sam local --help
```

### Version management

Keep the SAM CLI version consistent across developer machines and CI/CD environments.

```bash
sam --version
```

Production recommendations:

- Pin the SAM CLI version in CI/CD environments.
- Upgrade deliberately and test the new version.
- Keep Lambda runtime versions aligned with supported AWS runtimes.
- Use reproducible dependency lockfiles.
- Avoid relying on an unpinned latest CLI installation in production pipelines.

## SAM CLI Command Structure

The general syntax is:

```bash
sam <command> <subcommand> <arguments> <options>
```

Examples:

```bash
sam init
sam validate
sam build
sam local invoke
sam local start-api
sam deploy
sam logs
```

The SAM CLI uses the SAM template, normally named `template.yaml` or `template.yml`, to understand the application's resources and configuration.

## Project Initialization Commands

### sam init

Creates a new serverless application from a supported template.

```bash
sam init
```

The interactive workflow asks for configuration such as:

- Application template.
- Runtime.
- Package type.
- Application name.
- Dependency manager.
- Architecture.

Create a Python application:

```bash
sam init \
  --runtime python3.12 \
  --name order-processing-service \
  --app-template hello-world
```

Create a Python application using a specific architecture:

```bash
sam init \
  --runtime python3.12 \
  --name order-processing-service \
  --app-template hello-world \
  --architecture arm64
```

Create a TypeScript application:

```bash
sam init \
  --runtime nodejs22.x \
  --name notification-service \
  --app-template hello-world
```

List available templates:

```bash
sam init --help
```

### Typical Python project structure

```text
order-processing-service/
│
├── template.yaml
├── samconfig.toml
├── requirements.txt
├── README.md
│
├── events/
│   ├── order-created.json
│   └── order-updated.json
│
├── src/
│   └── order_processor/
│       ├── __init__.py
│       ├── app.py
│       └── services/
│           └── order_service.py
│
└── tests/
    ├── unit/
    └── integration/
```

A SAM project can contain multiple Lambda functions, shared layers, event sources, and supporting infrastructure.

## Template Validation Commands

### sam validate

Validates the SAM template.

```bash
sam validate
```

Specify a template explicitly:

```bash
sam validate --template-file template.yaml
```

Validate using the SAM policy and schema checks available in the installed CLI:

```bash
sam validate --lint
```

The `--lint` option invokes additional linting through `cfn-lint`. Ensure the required tooling is installed and available.

### Validate a template before building

```bash
sam validate --lint
sam build
```

Validation helps detect:

- Invalid YAML or JSON syntax.
- Unsupported resource properties.
- Incorrect SAM resource definitions.
- Invalid CloudFormation structure.
- Template configuration errors.

Validation does not prove that the deployment will succeed. IAM permissions, service quotas, resource availability, account configuration, and runtime behavior must also be tested.

## Build Commands

### sam build

Builds the application and prepares deployment artifacts.

```bash
sam build
```

The command:

- Resolves function source directories.
- Installs dependencies.
- Processes build metadata.
- Packages application code.
- Creates build artifacts.
- Generates a processed template for subsequent commands.

The default build directory is `.aws-sam/build`.

### Build a specific function

```bash
sam build OrderProcessorFunction
```

This builds only the resource identified by the logical ID.

### Build using Docker

```bash
sam build --use-container
```

Container-based builds are useful when the local development environment differs from the Lambda execution environment.

For example, a Python Lambda function with native dependencies may need Linux-compatible packages even when development happens on Windows.

### Build with parallel execution

```bash
sam build --parallel
```

This builds supported functions and layers in parallel.

### Build with caching

```bash
sam build --cached
```

Specify a cache directory:

```bash
sam build \
  --cached \
  --cache-dir .aws-sam/cache
```

Cached builds can reduce dependency installation time. However, they should not replace reproducible dependency management.

### Specify a build directory

```bash
sam build --build-dir ./build
```

### Specify a base directory

```bash
sam build --base-dir .
```

This controls how relative source paths are resolved.

### Build with JSON output

```bash
sam build --output json
```

Structured output can be consumed by CI/CD automation and other tooling.

### Build a specific resource with Docker

```bash
sam build OrderProcessorFunction --use-container
```

### Build lifecycle

```mermaid
flowchart TD
    A["SAM Template"]
    B["SAM CLI"]
    C["Resolve Function Sources"]
    D["Install Dependencies"]
    E["Execute Build Methods"]
    F["Generate Build Artifacts"]
    G["Generate Processed Template"]
    H[".aws-sam/build"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Important build considerations

- Run `sam build` after changing source files or dependencies.
- Do not edit files under `.aws-sam/build` directly.
- Use container builds when native dependencies require Linux compatibility.
- Pin Python package versions and use dependency lockfiles.
- Do not execute builds against untrusted repositories because build scripts and package installation can execute local commands.
- Use clean builds when investigating stale dependency or artifact problems.

AWS SAM uses the existing `.aws-sam` build output for subsequent local testing and deployment when available. Keep the generated artifacts synchronized with the source code.

## Local Testing Commands

SAM provides local execution capabilities that emulate supported Lambda runtime behavior using Docker.

Local testing is useful for validating handlers and event processing before deploying to AWS.

It does not reproduce every aspect of the AWS execution environment.

### sam local invoke

Invokes a Lambda function locally.

```bash
sam local invoke OrderProcessorFunction
```

Specify an event file:

```bash
sam local invoke OrderProcessorFunction \
  --event events/order-created.json
```

Use a custom environment variable file:

```bash
sam local invoke OrderProcessorFunction \
  --event events/order-created.json \
  --env-vars env.json
```

Write invocation logs to a file:

```bash
sam local invoke OrderProcessorFunction \
  --event events/order-created.json \
  --log-file local-invocation.log
```

### Example event payload

`events/order-created.json`:

```json
{
  "version": "0",
  "id": "event-123",
  "detail-type": "OrderCreated",
  "source": "orders.service",
  "account": "123456789012",
  "region": "ap-south-1",
  "detail": {
    "order_id": "ORD-1001",
    "customer_id": "CUST-101",
    "status": "CREATED"
  }
}
```

### sam local start-api

Starts a local HTTP server that routes requests to Lambda functions configured with API Gateway events.

```bash
sam local start-api
```

The default local endpoint is generally:

```text
http://127.0.0.1:3000
```

Test an endpoint:

```bash
curl http://127.0.0.1:3000/orders
```

Test a POST endpoint:

```bash
curl -X POST http://127.0.0.1:3000/orders \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": "CUST-101",
    "amount": 2500
  }'
```

### Specify a local port

```bash
sam local start-api --port 8080
```

### Specify environment variables

```bash
sam local start-api --env-vars env.json
```

Example `env.json`:

```json
{
  "OrderProcessorFunction": {
    "LOG_LEVEL": "DEBUG",
    "ENVIRONMENT": "development"
  }
}
```

### Reuse Lambda containers

```bash
sam local start-api --warm-containers eager
```

Available modes:

| Mode | Behavior |
|---|---|
| `eager` | Initializes containers for all functions at startup. |
| `lazy` | Initializes containers when a function is first invoked and reuses them afterward. |

Warm containers reduce repeated initialization overhead during development.

### sam local start-lambda

Starts a local endpoint that emulates the Lambda Invoke API.

```bash
sam local start-lambda
```

Invoke a function through the AWS CLI:

```bash
aws lambda invoke \
  --function-name OrderProcessorFunction \
  --endpoint-url http://127.0.0.1:3001 \
  --payload fileb://events/order-created.json \
  response.json
```

The local Lambda endpoint is useful when testing code that invokes another Lambda function through the AWS SDK.

### sam local generate-event

Generates sample event payloads for supported AWS event sources.

Generate an API Gateway event:

```bash
sam local generate-event apigateway aws-proxy
```

Generate an S3 event:

```bash
sam local generate-event s3 put
```

Generate an SQS event:

```bash
sam local generate-event sqs receive-message
```

Generate an SNS event:

```bash
sam local generate-event sns notification
```

Generate an EventBridge event:

```bash
sam local generate-event eventbridge put-events
```

Redirect generated output to a file:

```bash
sam local generate-event sqs receive-message \
  > events/sqs-message.json
```

Inspect available event generators:

```bash
sam local generate-event --help
```

### Local testing limitations

Local SAM testing does not fully reproduce:

- AWS IAM authorization and resource policies.
- Real API Gateway authorization behavior.
- Service-to-service networking and VPC configuration.
- Production event source mapping behavior.
- AWS service quotas and throttling.
- CloudFormation deployment behavior.
- Every Lambda runtime and service integration detail.

Use cloud-based integration testing for critical infrastructure behavior.

## Deployment Commands

### sam deploy

Deploys a SAM application through AWS CloudFormation.

```bash
sam deploy
```

The CLI uses deployment configuration from `samconfig.toml` when available.

### Interactive deployment

```bash
sam deploy --guided
```

The guided workflow collects configuration such as:

- CloudFormation stack name.
- AWS Region.
- Deployment artifact bucket.
- IAM capability acknowledgments.
- Confirmation preferences.
- Configuration persistence.

### Deploy with an explicit stack name

```bash
sam deploy \
  --stack-name order-processing-service \
  --region ap-south-1
```

### Deploy with a specific AWS profile

```bash
sam deploy \
  --profile development \
  --region ap-south-1
```

### Deploy with IAM capabilities

```bash
sam deploy \
  --stack-name order-processing-service \
  --capabilities CAPABILITY_IAM
```

For templates that create named IAM resources:

```bash
sam deploy \
  --stack-name order-processing-service \
  --capabilities CAPABILITY_NAMED_IAM
```

Use the capability acknowledgment required by the template.

### Deploy with parameter overrides

```bash
sam deploy \
  --stack-name order-processing-service \
  --parameter-overrides \
    Environment=production \
    LogLevel=INFO
```

Parameter names must match parameters declared in the SAM template.

### Deploy with tags

```bash
sam deploy \
  --stack-name order-processing-service \
  --tags \
    Environment=production \
    Application=order-processing
```

### Deploy with an explicit S3 bucket

```bash
sam deploy \
  --stack-name order-processing-service \
  --s3-bucket company-sam-deployment-artifacts
```

### Deploy with an S3 prefix

```bash
sam deploy \
  --stack-name order-processing-service \
  --s3-bucket company-sam-deployment-artifacts \
  --s3-prefix order-processing/production
```

### Deploy using an existing ECR repository

For container-based Lambda functions:

```bash
sam deploy \
  --stack-name order-processing-service \
  --image-repository \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/order-processing
```

### Deploy without interactive confirmation

```bash
sam deploy \
  --stack-name order-processing-service \
  --no-confirm-changeset \
  --no-fail-on-empty-changeset
```

These options are useful in automated pipelines. They should be combined with protected branches, reviewed infrastructure changes, deployment approvals, and controlled IAM permissions.

### Deploy workflow

```mermaid
flowchart TD
    A["SAM Source Code and Template"]
    B["sam build"]
    C["Deployment Artifacts"]
    D["Upload Artifacts to S3 or ECR"]
    E["CloudFormation Change Set"]
    F["Review and Execute Change Set"]
    G["Provision or Update AWS Resources"]
    H["Verify Deployment"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Deployment considerations

- Verify the target AWS account and Region.
- Review infrastructure changes before production deployment.
- Use least-privilege deployment roles.
- Protect stateful resources from accidental replacement or deletion.
- Review IAM capabilities before acknowledging them.
- Use parameter overrides or configuration files for environment-specific settings.
- Monitor CloudFormation events during deployment.
- Validate application health after deployment.

## SAM Configuration Commands

SAM supports persistent CLI configuration through `samconfig.toml`.

This reduces repetitive command-line arguments and helps standardize development and deployment workflows.

### samconfig.toml

Example:

```toml
version = 0.1

[default]
[default.global.parameters]
region = "ap-south-1"

[default.build.parameters]
cached = true
parallel = true
use_container = true

[default.deploy.parameters]
stack_name = "order-processing-dev"
resolve_s3 = true
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
parameter_overrides = "Environment=development LogLevel=DEBUG"

[production]
[production.global.parameters]
region = "ap-south-1"

[production.deploy.parameters]
stack_name = "order-processing-production"
resolve_s3 = true
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
parameter_overrides = "Environment=production LogLevel=INFO"
```

### Use a named configuration environment

```bash
sam build --config-env default
sam deploy --config-env production
```

### Specify a configuration file

```bash
sam deploy --config-file samconfig.toml
```

### Save command parameters

```bash
sam deploy --guided
```

The guided workflow can save selected deployment settings to the configuration file.

### Configuration best practices

- Keep non-sensitive deployment configuration in version control.
- Do not store passwords, API keys, or secret values in `samconfig.toml`.
- Use separate configuration environments for development, staging, and production.
- Review parameter overrides before deployment.
- Keep account and Region selection explicit in production pipelines.

## Packaging Commands

### sam package

Packages the application and uploads deployment artifacts to Amazon S3 or Amazon ECR.

```bash
sam package \
  --s3-bucket company-sam-deployment-artifacts \
  --output-template-file packaged.yaml
```

The command prepares a CloudFormation-compatible template with references to uploaded artifacts.

### Specify an S3 prefix

```bash
sam package \
  --s3-bucket company-sam-deployment-artifacts \
  --s3-prefix order-processing \
  --output-template-file packaged.yaml
```

### Package a specific template

```bash
sam package \
  --template-file template.yaml \
  --s3-bucket company-sam-deployment-artifacts \
  --output-template-file packaged.yaml
```

### Package container-based functions

Container image functions require an ECR repository.

```bash
sam package \
  --image-repository \
  123456789012.dkr.ecr.ap-south-1.amazonaws.com/order-processing \
  --output-template-file packaged.yaml
```

### Package and deploy relationship

The common workflow is:

```text
sam build
    |
    v
sam package
    |
    v
packaged.yaml
    |
    v
CloudFormation deployment
```

For most modern workflows, `sam deploy` can perform the packaging and deployment steps automatically.

Use `sam package` when packaging and deployment need to be separate pipeline stages or when a packaged template is required as an artifact.

## Cloud Synchronization Commands

### sam sync

Synchronizes local application changes with an AWS Cloud environment.

```bash
sam sync --stack-name order-processing-service
```

SAM Sync is designed to accelerate development and cloud testing.

### Watch for changes

```bash
sam sync \
  --stack-name order-processing-service \
  --watch
```

The CLI monitors local files and synchronizes supported changes.

### Sync with a specific configuration environment

```bash
sam sync \
  --stack-name order-processing-service \
  --config-env development \
  --watch
```

### Perform infrastructure synchronization

```bash
sam sync \
  --stack-name order-processing-service \
  --watch \
  --code
```

The `--code` option limits synchronization to code resources where supported, avoiding a full infrastructure deployment for code-only changes.

### Skip the initial infrastructure deployment

```bash
sam sync \
  --stack-name order-processing-service \
  --skip-deploy-sync \
  --watch
```

This option skips the initial CloudFormation synchronization when the CLI determines that it is not required.

### SAM Sync versus SAM Deploy

| Feature | `sam sync` | `sam deploy` |
|---|---|---|
| Primary purpose | Accelerated cloud development | Controlled application deployment |
| Code updates | Can synchronize supported code changes directly | Uses deployment artifacts and CloudFormation |
| Infrastructure updates | Can perform CloudFormation updates | Performs CloudFormation deployment |
| Watch mode | Supported | Not its primary workflow |
| Production suitability | Primarily development and testing | Standard deployment workflow |
| Deployment consistency | Some updates can bypass normal CloudFormation resource updates | Uses CloudFormation-managed deployment |

### Production considerations

- Use `sam sync` primarily for development and cloud testing.
- Do not assume direct code synchronization is equivalent to a reviewed production deployment.
- Use normal CloudFormation deployments for controlled releases.
- Ensure the synchronized stack belongs to the intended AWS account and Region.
- Never run synchronization against an untrusted repository.

## Monitoring and Logging Commands

### sam logs

Retrieves Lambda function logs from Amazon CloudWatch Logs.

```bash
sam logs
```

Specify a function:

```bash
sam logs \
  --stack-name order-processing-service \
  --name OrderProcessorFunction
```

Follow logs continuously:

```bash
sam logs \
  --stack-name order-processing-service \
  --name OrderProcessorFunction \
  --tail
```

Retrieve logs for a time range:

```bash
sam logs \
  --stack-name order-processing-service \
  --name OrderProcessorFunction \
  --start-time "10min ago"
```

Retrieve logs with a specific filter:

```bash
sam logs \
  --stack-name order-processing-service \
  --name OrderProcessorFunction \
  --filter "ERROR"
```

### Filter logs by time and severity

```bash
sam logs \
  --stack-name order-processing-service \
  --name OrderProcessorFunction \
  --start-time "1h ago" \
  --filter "ERROR" \
  --tail
```

### sam traces

Retrieves AWS X-Ray trace information for supported Lambda functions.

```bash
sam traces
```

Specify a time range:

```bash
sam traces \
  --start-time "1h ago"
```

Filter by HTTP status code:

```bash
sam traces \
  --http-status-code 500
```

Tracing requires the appropriate X-Ray instrumentation, service configuration, and permissions.

### Monitoring recommendations

Monitor:

- Lambda invocation count.
- Lambda error count.
- Lambda duration and timeout frequency.
- Concurrent executions and throttles.
- API Gateway 4XX and 5XX responses.
- SQS queue depth and message age.
- Dead-letter queue message count.
- EventBridge delivery failures.
- X-Ray traces and service latency.
- CloudFormation deployment failures.

Do not log credentials, authorization headers, access tokens, or sensitive customer information.

## Application and Stack Management Commands

### sam list

Lists deployed resources and application information.

```bash
sam list
```

List deployed stacks:

```bash
sam list stacks
```

List resources in a stack:

```bash
sam list resources \
  --stack-name order-processing-service
```

List endpoints:

```bash
sam list endpoints \
  --stack-name order-processing-service
```

List outputs:

```bash
sam list outputs \
  --stack-name order-processing-service
```

These commands help inspect deployed application resources and discover API endpoints and CloudFormation outputs.

### sam delete

Deletes a deployed SAM application and its CloudFormation stack.

```bash
sam delete
```

Specify a stack:

```bash
sam delete \
  --stack-name order-processing-service
```

Delete without interactive confirmation:

```bash
sam delete \
  --stack-name order-processing-service \
  --no-prompts
```

Before deleting a stack:

- Review resource retention policies.
- Confirm that databases and S3 buckets do not contain required data.
- Verify whether other applications depend on the resources.
- Check CloudFormation deletion protection and resource dependencies.
- Confirm the AWS account and Region.

Deleting a stack does not necessarily delete resources configured with retention policies or resources that CloudFormation cannot delete.

## Cloud-Based Invocation Commands

Local invocation is useful for development, but some integration behavior can only be validated against deployed AWS resources.

### sam remote invoke

Invokes a supported deployed AWS resource remotely.

Invoke a Lambda function:

```bash
sam remote invoke OrderProcessorFunction
```

Provide a JSON event:

```bash
sam remote invoke OrderProcessorFunction \
  --event '{"order_id":"ORD-1001"}'
```

Specify a stack:

```bash
sam remote invoke OrderProcessorFunction \
  --stack-name order-processing-service
```

Remote invocation is useful for testing deployed function behavior with actual AWS permissions, configuration, and integrations.

### sam remote test-event

Manages shareable test events for supported Lambda event functions.

List or inspect available test events using the command's supported subcommands:

```bash
sam remote test-event --help
```

Typical use cases include:

- Managing reusable event payloads.
- Sharing test events across development teams.
- Reproducing production-like event scenarios.
- Testing deployed Lambda functions with controlled payloads.

### Remote testing considerations

- Use a non-production test stack whenever possible.
- Avoid test payloads containing real customer secrets or sensitive data.
- Restrict permissions for remote invocation.
- Monitor invocation costs and side effects.
- Use idempotent handlers when tests may be repeated.

## Pipeline Commands

SAM provides commands to bootstrap and initialize deployment pipelines.

### sam pipeline init

Initializes a CI/CD pipeline configuration for a SAM application.

```bash
sam pipeline init
```

The interactive workflow guides the configuration of pipeline infrastructure and deployment stages.

### sam pipeline bootstrap

Prepares AWS accounts and Regions for SAM pipeline deployments.

```bash
sam pipeline bootstrap
```

Pipeline bootstrapping can configure deployment roles and supporting resources required by the pipeline.

### Typical pipeline architecture

```mermaid
flowchart TD
    A["Git Repository"]
    B["CI Pipeline"]
    C["Unit Tests"]
    D["SAM Validate"]
    E["SAM Build"]
    F["Template and Security Checks"]
    G["Deployment Approval"]
    H["SAM Deploy"]
    I["AWS CloudFormation"]
    J["Lambda and Supporting Resources"]
    K["Post-deployment Tests"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

### Pipeline best practices

- Use separate deployment roles for different environments.
- Prefer AWS OIDC federation for GitHub Actions and other supported CI platforms.
- Avoid permanent AWS credentials in pipeline variables.
- Pin the SAM CLI version.
- Validate and test before deployment.
- Use protected production environments.
- Keep deployment artifacts associated with the source commit.
- Restrict who can modify deployment workflows.
- Record deployment history and CloudFormation events.

## Publishing Commands

### sam publish

Publishes a serverless application to the AWS Serverless Application Repository.

```bash
sam publish \
  --template packaged.yaml
```

Specify the region:

```bash
sam publish \
  --template packaged.yaml \
  --region ap-south-1
```

Publishing is useful when distributing reusable serverless applications through the Serverless Application Repository.

It is not required for normal deployment of a SAM application to an AWS account.

## Practical End-to-End Workflow

The following workflow demonstrates a typical Python Lambda application development lifecycle.

### Initialize the application

```bash
sam init \
  --runtime python3.12 \
  --name order-processing-service \
  --app-template hello-world
```

### Validate the template

```bash
sam validate --lint
```

### Build the application

```bash
sam build --use-container
```

### Invoke the Lambda function locally

```bash
sam local invoke HelloWorldFunction \
  --event events/order-created.json
```

### Start the local API

```bash
sam local start-api \
  --port 3000
```

### Test the API

```bash
curl http://127.0.0.1:3000/hello
```

### Deploy to AWS

```bash
sam deploy --guided
```

### Inspect deployed resources

```bash
sam list resources \
  --stack-name order-processing-service
```

### Retrieve application logs

```bash
sam logs \
  --stack-name order-processing-service \
  --name HelloWorldFunction \
  --tail
```

### Delete the development stack

```bash
sam delete \
  --stack-name order-processing-service
```

## Recommended Repository Configuration

A practical `.gitignore` for a Python SAM project:

```gitignore
# Python
__pycache__/
*.py[cod]
.venv/
venv/

# Testing and coverage
.pytest_cache/
.coverage
htmlcov/

# SAM generated artifacts
.aws-sam/

# Local environment
.env
.env.*
!.env.example

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

Commit:

- `template.yaml`
- `samconfig.toml` when it contains non-sensitive configuration.
- Application source code.
- Dependency manifests and lockfiles.
- Test event payloads that contain no sensitive information.
- Unit and integration tests.

Do not commit:

- `.aws-sam/build` artifacts unless there is a deliberate artifact-management requirement.
- Local virtual environments.
- AWS credentials.
- Production secrets.
- Local environment files containing sensitive values.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Skipping `sam validate` | Invalid templates reach later pipeline stages | Validate templates before building and deploying. |
| Running local tests without rebuilding | Tests execute stale build artifacts | Run `sam build` after source or dependency changes. |
| Building native dependencies on an incompatible OS | Lambda deployment can fail with missing shared libraries or incompatible binaries | Use `sam build --use-container` where appropriate. |
| Editing `.aws-sam/build` directly | Changes are overwritten by subsequent builds | Modify original source files and rebuild. |
| Treating local execution as full AWS emulation | IAM, networking, and service integration failures remain undetected | Perform cloud integration tests. |
| Using `sam sync` for production releases | Direct code synchronization can bypass the normal CloudFormation deployment workflow | Use controlled `sam deploy` releases. |
| Using broad deployment IAM permissions | CI/CD can modify resources beyond its intended scope | Use dedicated least-privilege deployment roles. |
| Storing credentials in `samconfig.toml` | Sensitive values can leak through source control | Use Secrets Manager, Parameter Store, or approved secret injection mechanisms. |
| Ignoring Lambda architecture compatibility | Native packages may not run on the deployed architecture | Align build architecture and Lambda architecture. |
| Deploying without reviewing parameters | Infrastructure can be deployed with incorrect environment settings | Review stack parameters and configuration environments. |
| Assuming successful deployment means healthy application | Runtime errors and failed integrations may remain undetected | Run post-deployment smoke and integration tests. |
| Ignoring CloudFormation rollback events | The underlying deployment failure remains unresolved | Inspect stack events and resource-specific errors. |
| Running commands against the wrong AWS profile | Resources may be created or deleted in an unintended account | Verify identity with `aws sts get-caller-identity`. |

## Quick Reference

| Task | Command |
|---|---|
| Check SAM CLI version | `sam --version` |
| Display help | `sam --help` |
| Initialize application | `sam init` |
| Validate template | `sam validate` |
| Validate with linting | `sam validate --lint` |
| Build application | `sam build` |
| Build in Docker | `sam build --use-container` |
| Build in parallel | `sam build --parallel` |
| Build with cache | `sam build --cached` |
| Invoke Lambda locally | `sam local invoke FunctionName` |
| Invoke with event | `sam local invoke FunctionName --event event.json` |
| Start local API | `sam local start-api` |
| Start local Lambda endpoint | `sam local start-lambda` |
| Generate SQS event | `sam local generate-event sqs receive-message` |
| Deploy interactively | `sam deploy --guided` |
| Deploy a stack | `sam deploy --stack-name StackName` |
| Package application | `sam package --s3-bucket BUCKET` |
| Synchronize changes | `sam sync --stack-name StackName` |
| Watch synchronized changes | `sam sync --stack-name StackName --watch` |
| Retrieve Lambda logs | `sam logs --stack-name StackName --name FunctionName` |
| Follow Lambda logs | `sam logs --stack-name StackName --name FunctionName --tail` |
| List stacks | `sam list stacks` |
| List resources | `sam list resources --stack-name StackName` |
| List API endpoints | `sam list endpoints --stack-name StackName` |
| Invoke deployed function | `sam remote invoke FunctionName` |
| Initialize pipeline | `sam pipeline init` |
| Bootstrap pipeline | `sam pipeline bootstrap` |
| Publish application | `sam publish --template packaged.yaml` |
| Delete application | `sam delete --stack-name StackName` |

## Official References

- [AWS SAM CLI Command Reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html)
- [AWS SAM CLI Core Commands](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-corecommands.html)
- [AWS SAM CLI Overview](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html)
- [SAM CLI Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-configure.html)
- [Building with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-build.html)
- [Deploying with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [Local Testing with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local.html)
- [AWS SAM CLI Installation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)

## Key Takeaways

- The SAM CLI manages the serverless application lifecycle, including initialization, validation, building, local testing, deployment, and monitoring.
- `sam build` prepares deployment artifacts, while `sam deploy` provisions or updates AWS resources through CloudFormation.
- Docker-based local builds and invocations help reproduce Lambda runtime environments, but they do not fully emulate AWS IAM, networking, and service integrations.
- Use `sam sync` for accelerated development and cloud testing, and controlled CloudFormation deployments for production releases.
- Production SAM workflows require pinned tooling, least-privilege IAM roles, reproducible artifacts, reviewed infrastructure changes, and post-deployment verification.