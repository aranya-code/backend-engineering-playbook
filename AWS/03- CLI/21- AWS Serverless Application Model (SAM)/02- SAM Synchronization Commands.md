# 02- SAM Synchronization Commands

## Overview

The AWS Serverless Application Model (AWS SAM) CLI provides the `sam sync` command to synchronize local serverless application changes with an AWS environment.

`sam sync` is part of **AWS SAM Accelerate**. It is designed to shorten the development feedback loop by using direct AWS service APIs for supported code updates instead of requiring a complete CloudFormation deployment for every change.

It is particularly useful when developing applications built with:

- AWS Lambda
- Amazon API Gateway
- Amazon EventBridge
- AWS Step Functions
- Amazon SQS and SNS integrations
- Other resources supported by AWS SAM templates

The primary use case is rapid development and cloud-based testing. AWS recommends `sam sync` for development environments rather than production deployments. Production releases should generally use `sam deploy` or a controlled CI/CD pipeline.

## How SAM Synchronization Works

The synchronization process depends on the type of change.

- **Code changes:** SAM can use AWS service APIs to update supported resources directly.
- **Infrastructure changes:** SAM uses CloudFormation to update the stack.
- **Watch mode:** SAM monitors local files and automatically selects an appropriate synchronization method.

This distinction is important because direct service API updates can cause CloudFormation drift: the deployed resource configuration may temporarily differ from the configuration represented by the CloudFormation stack.

## Synchronization Architecture

```mermaid
flowchart TD
    A[Developer Changes Local Files] --> B[SAM CLI]
    B --> C[Build Application]
    C --> D{Change Type}

    D -->|Code Change| E[Direct AWS Service API]
    D -->|Infrastructure Change| F[CloudFormation Deployment]

    E --> G[Lambda / API Gateway / Step Functions]
    F --> H[CloudFormation Stack]

    G --> I[Cloud Application]
    H --> I

    J[sam sync --watch] --> K[File Change Monitoring]
    K --> B
```

### Initial Synchronization

When `sam sync --watch` starts, SAM performs an initial synchronization to ensure that the deployed application is aligned with the local application.

The process generally includes:

1. Building the application.
2. Deploying infrastructure changes through CloudFormation when necessary.
3. Synchronizing supported code resources.
4. Starting file-system monitoring.
5. Detecting subsequent changes and selecting the appropriate update mechanism.

### Subsequent Synchronization

| Change | Synchronization Method | Behavior |
|---|---|---|
| Lambda source code | Direct Lambda API | Updates supported function code without a full CloudFormation deployment. |
| Supported API definition | Direct service API | Updates supported API configuration. |
| Step Functions definition | Direct service API | Updates supported state machine definitions. |
| SAM template infrastructure change | CloudFormation | Updates the stack and its infrastructure resources. |
| Unsupported resource change | CloudFormation | Uses the infrastructure deployment path. |
| Dependency or build configuration change | Build and appropriate sync path | Rebuilds affected artifacts and synchronizes them. |

The exact synchronization path depends on the resource type, template metadata, and the nature of the change.

## `sam sync` Command Syntax

```bash
sam sync --stack-name <STACK_NAME>
```

The stack name is required.

For a one-time synchronization:

```bash
sam sync --stack-name backend-dev
```

For continuous synchronization:

```bash
sam sync --stack-name backend-dev --watch
```

The CLI uses the project's SAM configuration file and AWS configuration when available.

## Core Synchronization Commands

### One-Time Synchronization

```bash
sam sync --stack-name backend-dev
```

Performs a synchronization without continuously monitoring local files.

Use this when you want to synchronize the current local application state without leaving a watch process running.

### Continuous Synchronization

```bash
sam sync --stack-name backend-dev --watch
```

Starts a watch process that detects local changes and synchronizes them automatically.

Typical use cases:

- Developing Lambda functions.
- Testing API Gateway integrations.
- Validating event-driven workflows.
- Testing application behavior against real AWS services.
- Iterating on serverless application configuration.

Stop the watch process using `Ctrl+C`.

### Code-Only Synchronization

```bash
sam sync --stack-name backend-dev --code
```

Synchronizes only supported code resources.

This avoids a full CloudFormation deployment for code-only changes.

Supported resource types include:

| Resource Type | Description |
|---|---|
| `AWS::Serverless::Function` | SAM Lambda function. |
| `AWS::Lambda::Function` | Native Lambda function. |
| `AWS::Serverless::LayerVersion` | SAM Lambda layer. |
| `AWS::Lambda::LayerVersion` | Native Lambda layer. |
| `AWS::Serverless::Api` | SAM REST API. |
| `AWS::ApiGateway::RestApi` | API Gateway REST API. |
| `AWS::Serverless::HttpApi` | SAM HTTP API. |
| `AWS::ApiGatewayV2::Api` | API Gateway v2 API. |
| `AWS::Serverless::StateMachine` | SAM Step Functions state machine. |
| `AWS::StepFunctions::StateMachine` | Native Step Functions state machine. |

Code-only synchronization uses service APIs directly rather than deploying through CloudFormation. Consequently, it can introduce CloudFormation drift.

Use it primarily for development and testing.

### Code-Only Watch Mode

```bash
sam sync --stack-name backend-dev --code --watch
```

Continuously monitors supported code resources and synchronizes their changes.

This is useful when the infrastructure is already deployed and development is focused on application code.

### Synchronize Without Watch Mode

```bash
sam sync --stack-name backend-dev --no-watch
```

Performs a one-time synchronization and exits instead of continuously watching for file changes.

## Targeting Specific Resources

For larger serverless applications, synchronizing every function after each change is unnecessary.

SAM supports resource-level filtering through `--resource` and `--resource-id`. Both options require `--code`.

### Synchronize a Specific Function

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource-id OrdersFunction
```

### Synchronize Multiple Functions

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource-id OrdersFunction \
  --resource-id PaymentsFunction
```

### Synchronize a Specific Resource Type

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource AWS::Serverless::Function
```

### Synchronize a Specific Resource Type and ID

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource AWS::Serverless::Function \
  --resource-id OrdersFunction
```

### Synchronize a Resource in a Nested Stack

Use the root stack name and identify the nested resource using the nested stack logical ID followed by the resource logical ID.

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource-id OrdersNestedStack/OrdersFunction
```

Resource identifiers must match the logical IDs defined in the SAM or CloudFormation templates.

## Watch Mode Configuration

The `--watch` option monitors local application files and automatically initiates synchronization.

### Basic Watch Command

```bash
sam sync --stack-name backend-dev --watch
```

### Exclude Files from Triggering Synchronization

Use `--watch-exclude` to prevent selected files or folders from independently triggering a synchronization.

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --watch-exclude OrdersFunction=tests
```

Exclude multiple paths:

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --watch-exclude OrdersFunction=tests \
  --watch-exclude OrdersFunction=README.md
```

The option accepts a logical resource ID and an associated file or folder path.

An excluded file is not ignored permanently. If another change triggers synchronization, the excluded file can still be included in the resulting build and synchronization process.

### Watch Exclusion for Nested Resources

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --watch-exclude OrdersNestedStack/OrdersFunction=tests
```

### When to Use Watch Exclusions

Useful examples include:

- Unit-test directories.
- Documentation files.
- Local database files.
- Generated files that do not affect deployment.
- Development-only artifacts.

Avoid excluding dependency manifests or build configuration files unless their effect on the build process is understood.

## CloudFormation Synchronization Behavior

### Skip Unnecessary Initial Infrastructure Deployment

```bash
sam sync \
  --stack-name backend-dev \
  --skip-deploy-sync
```

This allows SAM to compare the local template with the deployed CloudFormation template and skip the initial infrastructure deployment when no relevant template change is detected.

This can reduce synchronization time during development.

### Always Perform Infrastructure Deployment

```bash
sam sync \
  --stack-name backend-dev \
  --no-skip-deploy-sync
```

Forces a CloudFormation deployment during synchronization.

Use this when you need to ensure that the local infrastructure definition is applied through CloudFormation.

### Skip Versus Force Deployment

| Option | Behavior | Use Case |
|---|---|---|
| `--skip-deploy-sync` | Skips the initial CloudFormation deployment when SAM determines it is unnecessary. | Faster development synchronization. |
| `--no-skip-deploy-sync` | Performs a CloudFormation deployment each time synchronization starts. | Explicit infrastructure reconciliation. |

With `--skip-deploy-sync`, SAM can still perform a CloudFormation deployment when it determines that deployment is necessary, including certain time-based or code-change conditions.

This option does not mean that CloudFormation is permanently bypassed.

### CloudFormation Express Mode

```bash
sam sync \
  --stack-name backend-dev \
  --express
```

CloudFormation Express mode changes the infrastructure synchronization behavior. The command can return once resource configuration has been applied, while resources continue becoming ready in the background.

This option applies to the infrastructure synchronization path. Code-only synchronization is not affected.

Use it when faster infrastructure synchronization feedback is useful and the development workflow can tolerate resources continuing to become ready after the command returns.

The current SAM CLI documentation indicates that Express mode becomes the default on September 1, 2026. Explicitly configure the option when predictable behavior across CLI versions is important.

## Build Optimization Options

SAM synchronization includes application build operations. Build configuration can have a significant impact on synchronization latency.

### Build Using Docker

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --use-container
```

Use container-based builds when Lambda dependencies require a Linux-compatible environment or native compiled packages.

For example, Python packages containing native extensions may behave differently when built on Windows or macOS than when deployed to Lambda's Linux runtime.

### Specify a Build Image

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --use-container \
  --build-image public.ecr.aws/sam/build-python3.12:latest
```

The build image must be compatible with the function runtime and build environment.

For resource-specific build images:

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --use-container \
  --build-image OrdersFunction=public.ecr.aws/sam/build-python3.12:latest
```

Pin image versions or digests in controlled environments rather than relying on mutable tags for reproducible builds.

### Build in Source

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --build-in-source
```

Builds supported projects directly in their source directories instead of copying source files into a separate build directory.

This can reduce build overhead, but support is limited to particular runtimes and build methods. Current documented support includes Node.js runtimes and the `Makefile` and `esbuild` build methods.

`--build-in-source` is not compatible with `--use-container`.

### Dependency Layers

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --dependency-layer
```

SAM can separate dependencies into a layer to improve synchronization performance.

Disable this behavior when required:

```bash
sam sync \
  --stack-name backend-dev \
  --watch \
  --no-dependency-layer
```

The default is `--dependency-layer`. However, this option is not compatible with `--use-container`; when both are specified, SAM continues without dependency-layer separation.

An `AWS::Serverless::WebFunction` does not use dependency layers through this mechanism.

## Deployment Configuration Options

The following options control how SAM synchronizes and deploys application resources.

| Option | Purpose |
|---|---|
| `--stack-name` | Specifies the CloudFormation stack. Required. |
| `--template-file` | Specifies the SAM template path. |
| `--parameter-overrides` | Overrides CloudFormation parameters. |
| `--capabilities` | Specifies CloudFormation capabilities. |
| `--role-arn` | Specifies the CloudFormation execution role. |
| `--tags` | Associates tags with the stack. |
| `--profile` | Selects an AWS CLI profile where supported by the installed CLI. |
| `--region` | Selects the AWS Region where supported by the installed CLI. |
| `--s3-bucket` | Specifies the S3 bucket for uploaded deployment artifacts. |
| `--s3-prefix` | Specifies an S3 object key prefix. |
| `--resolve-s3` | Allows SAM to manage deployment artifact bucket selection. |
| `--image-repository` | Specifies an ECR repository for image-based functions. |
| `--image-repositories` | Maps image-based functions to ECR repository URIs. |
| `--kms-key-id` | Specifies a KMS key for encrypting artifacts stored in S3. |
| `--notification-arns` | Specifies SNS notification topic ARNs for CloudFormation stack events. |
| `--metadata` | Adds metadata to uploaded artifacts. |
| `--save-params` | Saves supplied parameters to the SAM configuration file. |
| `--config-file` | Specifies the SAM configuration file. |
| `--config-env` | Selects a named configuration environment. |

### Parameter Overrides

```bash
sam sync \
  --stack-name backend-dev \
  --parameter-overrides \
    ParameterKey=Environment,ParameterValue=development \
    ParameterKey=LogLevel,ParameterValue=DEBUG
```

Parameter overrides are useful for selecting environment-specific configuration without modifying the SAM template.

Avoid passing secrets as plain CloudFormation parameter values. Use Secrets Manager or Systems Manager Parameter Store and reference secrets through appropriate runtime configuration.

### Capabilities

```bash
sam sync \
  --stack-name backend-dev \
  --capabilities CAPABILITY_IAM CAPABILITY_AUTO_EXPAND
```

Common CloudFormation capabilities include:

| Capability | Purpose |
|---|---|
| `CAPABILITY_IAM` | Allows creation or modification of IAM resources with generated names. |
| `CAPABILITY_NAMED_IAM` | Allows creation or modification of IAM resources with custom names. |
| `CAPABILITY_AUTO_EXPAND` | Allows processing of templates containing macros or nested applications where required. |
| `CAPABILITY_RESOURCE_POLICY` | Acknowledges certain resource policy changes. |

The default `sam sync` capabilities include `CAPABILITY_NAMED_IAM` and `CAPABILITY_AUTO_EXPAND`. Override them only when the application requires different capabilities.

## SAM Configuration File

SAM supports storing synchronization settings in `samconfig.toml`.

This reduces repetitive command-line arguments and makes development workflows easier to reproduce.

### Example `samconfig.toml`

```toml
version = 0.1

[default.global.parameters]
stack_name = "backend-dev"

[default.build.parameters]
cached = true
parallel = true

[default.sync.parameters]
watch = true
skip_deploy_sync = true

[development.global.parameters]
stack_name = "backend-dev"

[development.sync.parameters]
watch = true
skip_deploy_sync = true

[production.global.parameters]
stack_name = "backend-production"

[production.sync.parameters]
watch = false
```

Run synchronization with a named configuration environment:

```bash
sam sync --config-env development
```

Inspect configuration defaults:

```bash
sam sync --help
```

Configuration values should be committed when they represent non-secret project settings. Credentials and sensitive values must remain outside the configuration file.

## Practical Backend Development Workflow

Consider a Python FastAPI application deployed through AWS Lambda and API Gateway.

A simplified project structure:

```text
serverless-api/
│
├── template.yaml
├── samconfig.toml
│
├── src/
│   ├── app.py
│   ├── requirements.txt
│   └── handlers/
│       ├── orders.py
│       └── payments.py
│
└── tests/
    ├── test_orders.py
    └── test_payments.py
```

A SAM template can define the Lambda functions:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
      Timeout: 30
      MemorySize: 512
      Events:
        OrdersApi:
          Type: HttpApi
          Properties:
            Path: /orders
            Method: GET

  PaymentsFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.payments.lambda_handler
      Runtime: python3.12
      Timeout: 30
      MemorySize: 512
```

Build and deploy the application initially:

```bash
sam build

sam deploy \
  --stack-name backend-dev \
  --resolve-s3 \
  --capabilities CAPABILITY_IAM
```

Start continuous synchronization:

```bash
sam sync \
  --stack-name backend-dev \
  --watch
```

If development is focused only on the orders function:

```bash
sam sync \
  --stack-name backend-dev \
  --code \
  --resource-id OrdersFunction \
  --watch
```

This reduces unnecessary updates to unrelated resources.

## Synchronization Lifecycle

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant SAM as SAM CLI
    participant Build as Build System
    participant AWS as AWS Services
    participant CFN as CloudFormation

    Dev->>SAM: sam sync --watch
    SAM->>Build: Build application
    Build-->>SAM: Build artifacts
    SAM->>CFN: Initial infrastructure synchronization
    CFN-->>SAM: Deployment result
    SAM->>SAM: Start file watcher

    Dev->>SAM: Modify Lambda source
    SAM->>Build: Rebuild affected function
    Build-->>SAM: Updated artifact
    SAM->>AWS: Direct service API update
    AWS-->>SAM: Update result

    Dev->>SAM: Modify infrastructure template
    SAM->>CFN: CloudFormation deployment
    CFN-->>SAM: Stack update result
```

## CloudFormation Drift Considerations

One of the most important operational characteristics of `sam sync` is that direct service API updates can bypass CloudFormation.

For example:

```bash
sam sync \
  --stack-name backend-dev \
  --code
```

This can update a Lambda function's deployed code directly through the Lambda service API.

CloudFormation may still represent the previously deployed configuration or code reference. This creates a potential difference between the actual resource state and the stack's recorded state.

### Why Drift Matters

- Subsequent CloudFormation deployments may overwrite direct updates.
- CloudFormation drift detection may report differences.
- Infrastructure changes may become harder to reason about.
- Deployment pipelines may produce unexpected updates if they use stale templates or artifacts.

### Recommended Approach

- Use direct synchronization for development and testing.
- Use CloudFormation-based deployments to reconcile infrastructure.
- Do not treat a code-only sync as a production release.
- Validate the final deployed state before promoting changes.
- Use `sam deploy` or a controlled CI/CD pipeline for production releases.

## Development Versus Production

| Concern | Development with `sam sync` | Production with `sam deploy` |
|---|---|---|
| Primary purpose | Rapid feedback and cloud testing. | Controlled application releases. |
| Code updates | Direct service APIs when supported. | CloudFormation-managed deployment. |
| Infrastructure changes | CloudFormation synchronization. | CloudFormation deployment. |
| File watching | Supported through `--watch`. | Not normally used. |
| Change approval | Development-oriented workflow. | Formal review and approval. |
| Reproducibility | Depends on local source and configuration. | Can be tied to reviewed build artifacts. |
| Drift risk | Possible with direct code synchronization. | Managed through CloudFormation deployment workflows. |
| Recommended environment | Development and testing. | Staging and production. |

## Security Considerations

`sam sync` executes local build tools and scripts and deploys resources using the configured AWS credentials.

This means running the command against untrusted code can expose both the local development environment and AWS account.

Recommended controls:

- Run synchronization only against code you wrote or reviewed.
- Use a dedicated development AWS account.
- Use a development-specific IAM role with limited permissions.
- Avoid using production credentials for local development.
- Protect Lambda environment variables and secrets.
- Restrict access to deployment artifact buckets and ECR repositories.
- Review IAM policy changes before applying infrastructure updates.
- Avoid storing credentials in `samconfig.toml`.
- Use CloudTrail to audit deployment and resource update activity.

## Reliability and Performance Considerations

### Synchronization Latency

Synchronization time depends on:

- Application size.
- Number of resources.
- Dependency installation and build time.
- Container image availability.
- AWS API latency.
- CloudFormation deployment duration.
- Number of resources being synchronized.

For faster development cycles:

- Use `--code` when infrastructure does not need to change.
- Target individual resources with `--resource-id`.
- Enable build caching where appropriate.
- Exclude irrelevant files from watch triggers.
- Use dependency layers when compatible with the build workflow.
- Avoid unnecessary infrastructure deployments.

### Failure Handling

A synchronization operation can fail because of:

- Invalid SAM templates.
- Build errors.
- Missing dependencies.
- AWS authorization failures.
- Missing bootstrap or deployment resources.
- Lambda package or runtime incompatibilities.
- CloudFormation resource update failures.
- AWS service throttling.

Investigate the failing stage rather than repeatedly rerunning the entire synchronization process.

Useful commands:

```bash
sam validate

sam build

sam sync --stack-name backend-dev --no-watch

sam logs \
  --stack-name backend-dev \
  --name OrdersFunction \
  --tail
```

The logs command helps inspect runtime failures after a successful synchronization.

## Common Mistakes and Pitfalls

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Running `sam sync` against production | Local changes can be deployed without the normal release process. | Restrict synchronization to development environments. |
| Assuming `--code` updates CloudFormation | Direct service API updates can create stack drift. | Reconcile infrastructure through CloudFormation deployments. |
| Using `--watch` without understanding its behavior | Local file changes can trigger unexpected cloud updates. | Review watched paths and use `--watch-exclude` where appropriate. |
| Synchronizing every resource unnecessarily | Increases build time and deployment overhead. | Use `--resource-id` or `--resource` with `--code`. |
| Ignoring dependency changes | Deployed code may use stale or incomplete dependencies. | Rebuild and synchronize after changing dependency manifests. |
| Using host-built native dependencies for Lambda | Compiled packages may be incompatible with the Lambda runtime environment. | Use `--use-container` where required. |
| Treating command completion as application readiness | Express-mode infrastructure synchronization can return before resources are fully ready. | Perform post-sync health checks. |
| Running untrusted project build scripts | Build scripts execute locally with the developer's permissions. | Review project code before running synchronization. |
| Using production credentials locally | Increases the impact of accidental or malicious changes. | Use isolated development credentials and accounts. |

## Quick Command Reference

| Requirement | Command |
|---|---|
| One-time synchronization | `sam sync --stack-name backend-dev` |
| Continuous synchronization | `sam sync --stack-name backend-dev --watch` |
| Code-only synchronization | `sam sync --stack-name backend-dev --code` |
| Code-only watch | `sam sync --stack-name backend-dev --code --watch` |
| Synchronize one function | `sam sync --stack-name backend-dev --code --resource-id OrdersFunction` |
| Synchronize multiple functions | `sam sync --stack-name backend-dev --code --resource-id OrdersFunction --resource-id PaymentsFunction` |
| Synchronize a resource type | `sam sync --stack-name backend-dev --code --resource AWS::Serverless::Function` |
| Exclude a watched directory | `sam sync --stack-name backend-dev --watch --watch-exclude OrdersFunction=tests` |
| Force CloudFormation deployment | `sam sync --stack-name backend-dev --no-skip-deploy-sync` |
| Skip unnecessary initial deployment | `sam sync --stack-name backend-dev --skip-deploy-sync` |
| Use Docker build | `sam sync --stack-name backend-dev --watch --use-container` |
| Disable watch mode | `sam sync --stack-name backend-dev --no-watch` |
| Enable Express mode | `sam sync --stack-name backend-dev --express` |

## Official References

- [AWS SAM Sync Command Reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-sync.html)
- [Introduction to Using sam sync](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-sync.html)
- [AWS SAM CLI Core Commands](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-corecommands.html)
- [AWS SAM CLI Configuration](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html)
- [AWS SAM Deployment](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [AWS SAM CLI Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html)

## Key Takeaways

- `sam sync` accelerates serverless development by synchronizing local changes with deployed AWS resources.
- `--watch` monitors local files and automatically selects direct service API updates or CloudFormation deployments.
- `--code`, `--resource`, and `--resource-id` reduce synchronization scope and improve development feedback time.
- Direct code synchronization can create CloudFormation drift, so it should be treated as a development workflow rather than a production release mechanism.
- Use isolated development credentials, reviewed source code, controlled deployment permissions, and post-synchronization validation.