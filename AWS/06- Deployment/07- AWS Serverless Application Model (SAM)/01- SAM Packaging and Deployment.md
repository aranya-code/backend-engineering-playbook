# 01- SAM Packaging and Deployment

## Overview

AWS Serverless Application Model (SAM) provides a framework for defining, packaging, and deploying serverless applications on AWS. It extends AWS CloudFormation with simplified resource types for Lambda functions, API Gateway APIs, event sources, and other serverless components.

SAM packaging and deployment form the transition between application development and running infrastructure in AWS:

- **Packaging** prepares application code and deployment artifacts for CloudFormation.
- **Deployment** creates or updates AWS resources using a CloudFormation change set.
- **Configuration** controls deployment parameters, environments, capabilities, and artifact locations.
- **CloudFormation** manages infrastructure lifecycle, dependencies, rollback, and resource state.

A typical SAM deployment uses:

```bash
sam build
sam deploy
```

For production systems, these commands should run within a controlled CI/CD pipeline with environment-specific configuration, artifact validation, least-privilege IAM permissions, and deployment approval where required.

## SAM Deployment Architecture

A SAM application typically contains:

- A SAM template describing serverless infrastructure.
- Application source code and dependencies.
- Build configuration.
- Environment-specific deployment parameters.
- An S3 bucket for deployment artifacts.
- A CloudFormation stack representing deployed infrastructure.

The deployment process transforms the SAM template into a CloudFormation-compatible template, uploads required artifacts, and submits a CloudFormation deployment operation.

```mermaid
flowchart TD
    A[Application Source Code] --> B[sam build]
    T[SAM Template] --> B
    C[Dependency Resolution] --> B

    B --> D[.aws-sam Build Directory]
    D --> E[sam package / sam deploy]

    E --> F[Upload Artifacts to S3]
    F --> G[Generate Packaged CloudFormation Template]
    G --> H[CloudFormation Change Set]
    H --> I[Review and Execute]
    I --> J[AWS Resources Deployed]

    J --> K[Lambda]
    J --> L[API Gateway]
    J --> M[Event Sources]
    J --> N[IAM Roles and Policies]
```

The deployment flow separates application build operations from infrastructure provisioning. This makes it possible to validate and package application artifacts before changing production infrastructure.

## SAM Packaging Fundamentals

### What Packaging Does

SAM packaging prepares deployment artifacts and makes them accessible to AWS deployment services.

A Lambda function may reference a local directory:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Runtime: python3.12
```

The local `CodeUri` points to application source code. AWS CloudFormation cannot directly deploy a local filesystem path.

Packaging resolves this by uploading the application artifact to an S3 bucket and updating the generated CloudFormation template with an S3 location.

The packaged template contains references similar to:

```yaml
CodeUri: s3://my-sam-artifacts/orders-service/abc123.zip
```

The actual generated representation may use CloudFormation properties such as `CodeUri` or `Code` with an S3 bucket and key, depending on the resource type and transformation.

### Why Packaging Exists

Packaging provides several capabilities:

- Transfers local application artifacts to AWS.
- Makes artifacts available to CloudFormation.
- Separates source code from infrastructure deployment.
- Supports repeatable deployments.
- Allows CI/CD pipelines to deploy from controlled artifact locations.
- Enables deployment of applications containing multiple Lambda functions and layers.

### Packaging and Build Are Different Operations

| Operation | Responsibility |
|---|---|
| `sam build` | Resolves dependencies and prepares deployable application artifacts |
| `sam package` | Uploads artifacts and produces a packaged CloudFormation template |
| `sam deploy` | Packages artifacts when necessary and deploys the application through CloudFormation |

`sam build` does not deploy resources. It creates a local build representation, normally under `.aws-sam/build/`.

`sam package` uploads local artifacts and produces a template referencing their remote locations.

`sam deploy` is the normal deployment command. It can build and package artifacts as part of a configured workflow, depending on the supplied options and existing build output.

## SAM Build

### Purpose

The build phase prepares application code and dependencies for the target Lambda runtime.

For Python applications, this can include:

- Installing dependencies from `requirements.txt`.
- Preparing the Lambda deployment directory.
- Resolving build-time dependencies.
- Preparing Lambda layers.
- Applying build metadata from the SAM template.
- Using a containerized build environment when required.

### Basic Build

```bash
sam build
```

Build a specific function:

```bash
sam build OrdersFunction
```

Use a containerized build environment:

```bash
sam build --use-container
```

Containerized builds are useful when dependencies contain native extensions or require operating-system libraries compatible with the Lambda runtime.

For example, a Python package containing compiled extensions may behave differently when built on Windows or macOS than when executed on the Lambda Linux environment.

### Build Directory

A typical project:

```text
orders-service/
│
├── template.yaml
├── samconfig.toml
├── requirements.txt
├── src/
│   ├── app.py
│   └── services/
│       └── order_service.py
│
└── events/
    └── order-created.json
```

After `sam build`:

```text
orders-service/
│
├── .aws-sam/
│   └── build/
│       ├── template.yaml
│       └── OrdersFunction/
│           ├── app.py
│           ├── services/
│           │   └── order_service.py
│           └── installed-dependencies/
│
├── template.yaml
├── samconfig.toml
└── src/
```

The exact generated structure depends on the resource configuration and build method.

The generated build directory should be treated as an intermediate artifact rather than the source of truth. Keep application source code and dependency declarations under version control.

### Build with Container

```bash
sam build --use-container
```

This runs the build inside a container compatible with the configured Lambda runtime.

Use it when:

- Dependencies require native compilation.
- The developer workstation uses a different operating system.
- Build output must be compatible with Lambda's execution environment.
- Reproducible build environments are important.

A containerized build does not automatically guarantee complete reproducibility. Pin dependency versions, control build images, and manage external package repositories.

### Build Configuration

A SAM template can define build metadata.

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Metadata:
      BuildMethod: python3.12
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Runtime: python3.12
```

For Python applications, SAM can use the runtime-specific build method or a custom build process when the application requires additional packaging steps.

### Dependency Management

Example `requirements.txt`:

```text
boto3
aws-lambda-powertools
pydantic
```

For production, use controlled dependency versions and a tested dependency update process.

Example:

```text
aws-lambda-powertools==3.20.0
pydantic==2.11.7
```

The versions above are illustrative. Select versions compatible with the application's runtime and dependency constraints.

Avoid relying on an unconstrained dependency installation in production builds. A dependency update can change application behavior even when application source code remains unchanged.

## SAM Package

### Purpose

`sam package` uploads local deployment artifacts to S3 and produces a packaged CloudFormation template.

Basic command:

```bash
sam package \
  --template-file .aws-sam/build/template.yaml \
  --s3-bucket my-sam-artifacts \
  --output-template-file packaged.yaml
```

This operation:

1. Reads the built SAM template.
2. Identifies local deployment artifacts.
3. Uploads those artifacts to the configured S3 bucket.
4. Replaces local artifact references with S3 references.
5. Writes the packaged template.

The resulting `packaged.yaml` can be supplied to CloudFormation deployment workflows.

### Important Packaging Options

| Option | Purpose |
|---|---|
| `--template-file` | Specifies the SAM or CloudFormation template |
| `--s3-bucket` | Specifies the S3 bucket for artifacts |
| `--s3-prefix` | Adds a prefix to uploaded artifact keys |
| `--output-template-file` | Specifies the packaged template output path |
| `--kms-key-id` | Specifies a KMS key for artifact encryption where supported |
| `--force-upload` | Forces artifact uploads even when SAM detects an existing matching artifact |

Example with an S3 prefix:

```bash
sam package \
  --template-file .aws-sam/build/template.yaml \
  --s3-bucket my-sam-artifacts \
  --s3-prefix orders-service/production \
  --output-template-file packaged.yaml
```

Use prefixes to organize artifacts by application, environment, or release.

### Artifact Storage Design

A production artifact bucket should have:

- Block Public Access enabled.
- Encryption at rest.
- Restricted bucket policies.
- Versioning where appropriate.
- Lifecycle policies for obsolete artifacts.
- CloudTrail data events where artifact access auditing is required.
- Controlled access for CI/CD deployment roles.

Example bucket encryption configuration:

```yaml
Resources:
  DeploymentArtifactsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms
              KMSMasterKeyID: !Ref ArtifactEncryptionKey
      VersioningConfiguration:
        Status: Enabled
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
```

The deployment role must have permission to upload artifacts and use the configured KMS key.

### Packaging with KMS Encryption

Example:

```bash
sam package \
  --template-file .aws-sam/build/template.yaml \
  --s3-bucket my-sam-artifacts \
  --kms-key-id arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555 \
  --output-template-file packaged.yaml
```

The KMS key must be in the appropriate Region and accessible to the deployment principal. Its key policy and IAM permissions must allow the required encryption operations.

## SAM Deploy

### What Deployment Does

`sam deploy` deploys a SAM application through AWS CloudFormation.

It can:

- Package local artifacts.
- Upload artifacts to S3.
- Create or update a CloudFormation stack.
- Generate and execute a change set.
- Pass CloudFormation parameters.
- Configure IAM capabilities.
- Apply deployment configuration from `samconfig.toml`.

Basic command:

```bash
sam deploy --guided
```

The guided deployment collects configuration such as:

- Stack name.
- AWS Region.
- Deployment artifact bucket.
- CloudFormation capabilities.
- Parameter overrides.
- Confirmation preferences.
- Configuration environment.

For subsequent deployments, use the saved configuration.

```bash
sam deploy
```

### Deployment Lifecycle

```mermaid
sequenceDiagram
    participant Dev as Developer or CI/CD
    participant SAM as SAM CLI
    participant S3 as Artifact S3 Bucket
    participant CFN as CloudFormation
    participant AWS as AWS Services

    Dev->>SAM: sam deploy
    SAM->>SAM: Read template and configuration
    SAM->>SAM: Build or use existing build artifacts
    SAM->>S3: Upload deployment artifacts
    S3-->>SAM: Artifact locations
    SAM->>CFN: Submit deployment operation
    CFN->>CFN: Create or update change set
    CFN->>CFN: Validate dependencies and permissions
    CFN->>AWS: Create or update resources
    AWS-->>CFN: Resource operation results
    CFN-->>SAM: Stack deployment status
    SAM-->>Dev: Deployment result
```

CloudFormation manages the resource lifecycle. SAM CLI is the deployment interface, while CloudFormation is responsible for infrastructure provisioning and stack state.

### Guided Deployment

```bash
sam deploy --guided
```

Typical configuration prompts include:

| Setting | Example |
|---|---|
| Stack name | `orders-service-production` |
| Region | `ap-south-1` |
| Artifact bucket | Existing or automatically created bucket |
| Confirm changes | `Y` |
| Allow IAM role creation | `Y` |
| Save configuration | `Y` |
| Configuration environment | `production` |

The guided process can save values into `samconfig.toml`.

Review the generated configuration before committing it. Do not store credentials, access keys, or secrets in the file.

### Non-Interactive Deployment

For CI/CD pipelines, avoid interactive prompts.

```bash
sam deploy \
  --stack-name orders-service-production \
  --region ap-south-1 \
  --s3-bucket my-sam-artifacts \
  --capabilities CAPABILITY_IAM \
  --no-confirm-changeset \
  --no-fail-on-empty-changeset
```

Use `--no-confirm-changeset` only when the pipeline is authorized to deploy without interactive approval.

For production, change-set review and approval may be required before execution. A pipeline that automatically executes every change set should have equivalent controls elsewhere, such as protected branches, required reviews, and deployment environments.

### Deployment with Explicit Parameters

```bash
sam deploy \
  --stack-name orders-service-production \
  --region ap-south-1 \
  --s3-bucket my-sam-artifacts \
  --parameter-overrides \
    Environment=production \
    LogRetentionDays=90 \
  --capabilities CAPABILITY_IAM
```

Parameter overrides allow the same template to be deployed into multiple environments with different configuration values.

Avoid placing sensitive values directly in command-line arguments. Command arguments may be exposed through shell history, process inspection, or CI logs.

Prefer Secrets Manager or Systems Manager Parameter Store for runtime secrets.

## SAM Configuration File

### Purpose of `samconfig.toml`

`samconfig.toml` stores reusable SAM CLI configuration.

It avoids repeating deployment parameters for every command and supports environment-specific settings.

Example:

```toml
version = 0.1

[default.build.parameters]
cached = true
parallel = true

[default.deploy.parameters]
stack_name = "orders-service-dev"
region = "ap-south-1"
s3_bucket = "my-sam-artifacts"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
resolve_s3 = false

[production.deploy.parameters]
stack_name = "orders-service-production"
region = "ap-south-1"
s3_bucket = "my-sam-artifacts"
capabilities = "CAPABILITY_IAM"
confirm_changeset = true
resolve_s3 = false
parameter_overrides = "Environment=production LogRetentionDays=90"
```

The exact configuration keys and accepted values depend on the SAM CLI command and version. Use `sam deploy --guided` to generate a valid starting configuration, then verify it against the installed CLI.

### Deploying a Configuration Environment

Use the development configuration:

```bash
sam deploy --config-env default
```

Use the production configuration:

```bash
sam deploy --config-env production
```

The configuration environment selects the corresponding section in `samconfig.toml`.

### Configuration Precedence

SAM CLI configuration can come from:

1. Explicit command-line options.
2. The selected `samconfig.toml` environment.
3. CLI defaults.

Explicit command-line options are useful for CI/CD overrides, while the configuration file provides stable defaults.

Do not assume a configuration value is applied to every SAM command. Configuration is command-specific.

### Configuration Management Recommendations

- Commit non-secret deployment configuration.
- Keep development and production environments separate.
- Avoid embedding credentials or secrets.
- Use explicit stack names and Regions.
- Review deployment flags before enabling automatic change-set execution.
- Keep configuration aligned with the SAM CLI version used by developers and CI/CD.

## CloudFormation Capabilities

SAM deployments can create IAM resources and other resources that require explicit CloudFormation capabilities.

Common capabilities include:

| Capability | Purpose |
|---|---|
| `CAPABILITY_IAM` | Allows creation or modification of IAM resources with generated names |
| `CAPABILITY_NAMED_IAM` | Allows creation or modification of IAM resources with custom names |
| `CAPABILITY_AUTO_EXPAND` | Allows processing of templates containing macros and nested applications |

Example:

```bash
sam deploy \
  --stack-name orders-service \
  --s3-bucket my-sam-artifacts \
  --capabilities CAPABILITY_IAM
```

If the template defines named IAM resources, use the capability required by the template:

```bash
sam deploy \
  --stack-name orders-service \
  --s3-bucket my-sam-artifacts \
  --capabilities CAPABILITY_NAMED_IAM
```

Do not add capabilities blindly. Review the template and understand which resource types and transformations require acknowledgement.

## Deployment Parameters and Environment Configuration

A single SAM template should normally support multiple deployment environments without duplicating infrastructure definitions.

Example:

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - production

  LogRetentionDays:
    Type: Number
    Default: 30

Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      FunctionName: !Sub orders-${Environment}
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      MemorySize: 512
      Timeout: 30
      Environment:
        Variables:
          APP_ENV: !Ref Environment
```

Deploy to development:

```bash
sam deploy \
  --stack-name orders-service-dev \
  --s3-bucket my-sam-artifacts \
  --parameter-overrides Environment=dev LogRetentionDays=14 \
  --capabilities CAPABILITY_IAM
```

Deploy to production:

```bash
sam deploy \
  --stack-name orders-service-production \
  --s3-bucket my-sam-artifacts \
  --parameter-overrides Environment=production LogRetentionDays=90 \
  --capabilities CAPABILITY_IAM
```

### Configuration Versus Secrets

Use CloudFormation parameters for non-sensitive deployment configuration.

Use managed secret stores for credentials and sensitive application values.

| Configuration | Recommended location |
|---|---|
| Environment name | CloudFormation parameter |
| Log retention | CloudFormation parameter |
| Database hostname | Environment-specific configuration or managed configuration store |
| Database password | Secrets Manager |
| Third-party API key | Secrets Manager |
| Feature flags | AppConfig or an appropriate configuration store |
| AWS credentials | IAM role or federated identity |

Avoid embedding secrets directly in templates, deployment commands, or source-controlled configuration files.

## Lambda Deployment Artifact Design

### ZIP-Based Deployment

SAM commonly deploys Lambda functions as ZIP artifacts.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Runtime: python3.12
      MemorySize: 512
      Timeout: 30
```

SAM packages the function code and dependencies into an artifact that Lambda can execute.

For Python applications, dependencies must be included in the deployment artifact unless they are supplied through a Lambda layer or another supported mechanism.

### Lambda Layers

Layers provide shared dependencies or reusable code across functions.

Example:

```yaml
Resources:
  SharedDependencies:
    Type: AWS::Serverless::LayerVersion
    Properties:
      LayerName: shared-dependencies
      ContentUri: layers/shared/
      CompatibleRuntimes:
        - python3.12

  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/orders/
      Handler: app.lambda_handler
      Runtime: python3.12
      Layers:
        - !Ref SharedDependencies
```

A Python layer must follow the Lambda layer directory structure. For Python 3.12, dependencies are commonly placed under `python/` or a compatible `python/lib/python3.12/site-packages/` directory.

Layers are useful when multiple functions share dependencies, but they introduce versioning and compatibility concerns.

Avoid placing rapidly changing application code into a shared layer. Keep independently deployable function code separate.

### Container Image Deployment

SAM also supports Lambda functions packaged as container images.

Example:

```yaml
Resources:
  ImageProcessorFunction:
    Type: AWS::Serverless::Function
    Properties:
      PackageType: Image
      Timeout: 60
      MemorySize: 1024
    Metadata:
      Dockerfile: Dockerfile
      DockerContext: .
      DockerTag: image-processor-v1
```

A container-based function is built and pushed to Amazon ECR as part of the deployment workflow.

Use container images when:

- Dependencies exceed ZIP packaging constraints.
- The application needs custom operating-system libraries.
- A container-based build process is already established.
- The runtime requires a specialized filesystem or dependency layout.

Container images introduce image scanning, lifecycle, storage, and deployment concerns. Keep image tags immutable or use digest-based promotion in controlled release pipelines.

## Change Sets and Safe Deployments

### Why Change Sets Matter

CloudFormation change sets describe the proposed infrastructure changes before execution.

They help identify:

- Resources that will be created.
- Resources that will be modified.
- Resources that will be deleted.
- Changes that may replace existing resources.
- Potentially disruptive infrastructure updates.

For production deployments, reviewing infrastructure changes is an important safety control.

### Deployment with Change-Set Review

SAM deploy normally uses CloudFormation change-set-based deployment behavior.

For a controlled production process:

1. Build the application.
2. Package artifacts.
3. Generate a deployment change set.
4. Review the proposed infrastructure changes.
5. Approve the change set.
6. Execute the deployment.
7. Verify application health.

SAM CLI supports deployment options for controlling change-set confirmation and execution. For workflows requiring strict separation between planning and execution, use the CloudFormation change-set APIs or a deployment process that explicitly manages change-set creation and execution.

### Avoiding Unintended Resource Replacement

Some CloudFormation property changes require resource replacement.

Examples may include:

- Changes to immutable resource properties.
- Changes to certain resource identifiers.
- Changes to physical resource configuration that cannot be updated in place.

Always review replacement indicators for stateful resources such as:

- DynamoDB tables.
- RDS databases.
- S3 buckets.
- EventBridge event buses.
- SQS queues.

A replacement operation can result in data loss or service interruption if retention and migration strategies are not designed correctly.

## Deployment Rollbacks and Failure Handling

### CloudFormation Rollback

CloudFormation attempts to roll back failed stack operations according to the stack operation and configured rollback behavior.

A failed deployment may leave the stack in a state such as:

- `CREATE_FAILED`
- `ROLLBACK_COMPLETE`
- `UPDATE_ROLLBACK_COMPLETE`
- `UPDATE_ROLLBACK_FAILED`

The exact recovery procedure depends on the stack status and the underlying resource failure.

Inspect the stack events:

```bash
aws cloudformation describe-stack-events \
  --stack-name orders-service-production \
  --region ap-south-1
```

Inspect stack status:

```bash
aws cloudformation describe-stacks \
  --stack-name orders-service-production \
  --region ap-south-1
```

### Common Deployment Failures

| Failure | Likely cause | Investigation |
|---|---|---|
| Access denied | Missing IAM permissions | Review deployment role and resource policies |
| S3 upload failure | Artifact bucket permissions or encryption issue | Inspect S3 and KMS permissions |
| Lambda creation failure | Invalid runtime, handler, or package | Inspect CloudFormation events |
| IAM capability error | Missing CloudFormation capability | Review IAM resources in the template |
| Resource already exists | Name collision or unmanaged resource | Review stack ownership and physical names |
| Dependency failure | Resource dependency or invalid reference | Inspect template references and stack events |
| Rollback failure | Resource cannot be restored or deleted | Inspect failed resources and rollback events |

### Deployment Recovery

Do not repeatedly rerun deployment commands without understanding the failed resource operation.

A reliable recovery process:

1. Inspect CloudFormation stack events.
2. Identify the first failing resource operation.
3. Review the underlying AWS service error.
4. Determine whether the failure is caused by configuration, permissions, quotas, or resource state.
5. Correct the template or deployment permissions.
6. Confirm the stack is in a state that supports the next operation.
7. Retry deployment.

For `UPDATE_ROLLBACK_FAILED`, CloudFormation may require `continue-update-rollback` after the underlying issue is addressed. Skipping resources during rollback should be a last resort because it can leave infrastructure inconsistent with the template.

## Production Deployment with CI/CD

### Recommended Pipeline

A production SAM pipeline should separate validation, build, artifact creation, deployment, and verification.

```mermaid
flowchart TD
    A[Code Push or Pull Request] --> B[Static Checks]
    B --> C[Unit Tests]
    C --> D[Template Validation]
    D --> E[SAM Build]
    E --> F[Package Artifacts]
    F --> G[Deploy to Development]
    G --> H[Integration Tests]
    H --> I[Approval Gate]
    I --> J[Deploy to Production]
    J --> K[Smoke Tests]
    K --> L[Monitoring and Verification]
```

Recommended controls:

- Require pull-request review before production deployment.
- Run unit and integration tests.
- Validate the SAM template.
- Use a controlled build environment.
- Use immutable release artifacts.
- Separate deployment roles by environment.
- Use OIDC federation for GitHub Actions where supported.
- Avoid long-lived AWS access keys.
- Protect production deployment environments.
- Record deployment metadata and artifact versions.
- Verify application health after deployment.

### GitHub Actions Example

The following example uses GitHub Actions OIDC federation to assume an AWS deployment role. The role must be configured in AWS with a trust policy restricted to the intended repository and deployment environment.

```yaml
name: Deploy SAM Application

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install SAM CLI
        uses: aws-actions/setup-sam@v2
        with:
          use-installer: true

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOYMENT_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Install application dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r src/requirements.txt

      - name: Run tests
        run: |
          python -m pytest tests/ -q

      - name: Validate SAM template
        run: |
          sam validate --lint

      - name: Build SAM application
        run: |
          sam build --use-container

      - name: Deploy SAM application
        run: |
          sam deploy \
            --config-env production \
            --no-confirm-changeset
```

This example is a baseline pipeline, not a complete production release strategy. It assumes that the production environment, artifact bucket, SAM configuration, IAM role, and required CloudFormation capabilities have already been configured.

For higher-assurance deployments:

- Pin GitHub Actions to reviewed commit SHAs.
- Add dependency and container vulnerability scanning.
- Generate and retain deployment artifacts.
- Use a separate approval step before production deployment.
- Promote the same tested artifact between environments rather than rebuilding it independently.
- Use a deployment strategy appropriate for the application's availability requirements.

### IAM Permissions for CI/CD

The deployment role typically needs permissions for:

- CloudFormation stack and change-set operations.
- S3 artifact uploads and reads.
- KMS operations when using customer-managed encryption keys.
- Lambda and other resource creation or update operations.
- IAM role creation and policy attachment when the template defines IAM resources.
- ECR operations for container-based Lambda deployments.

Prefer a deployment role scoped to the application and environment. Avoid broad administrator permissions in routine deployment pipelines.

CloudFormation execution roles can further separate the permissions used by the pipeline to initiate deployments from the permissions CloudFormation uses to provision resources.

## Deployment Strategies for Lambda Applications

SAM deployments ultimately use CloudFormation to update infrastructure. Lambda-specific deployment strategies can reduce the risk of application releases.

### Direct Deployment

A direct deployment updates the Lambda function to the new version or configuration.

This is appropriate for:

- Internal applications with acceptable deployment interruption risk.
- Low-risk changes.
- Systems with strong automated verification and rollback procedures.

It does not provide gradual traffic shifting by itself.

### Canary and Linear Deployments

SAM supports Lambda deployment preferences through the `DeploymentPreference` property.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Runtime: python3.12
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
        Alarms:
          - !Ref OrdersErrorAlarm
```

This configuration enables gradual traffic shifting through Lambda aliases and CodeDeploy.

The deployment preference controls how traffic moves from the previous version to the new version.

Common strategies include:

| Strategy | Behavior |
|---|---|
| `Canary10Percent5Minutes` | Sends a small percentage of traffic to the new version, then shifts the remainder after the interval |
| `Canary10Percent10Minutes` | Uses a longer initial observation period |
| `Linear10PercentEvery1Minute` | Gradually shifts traffic in fixed increments |
| `AllAtOnce` | Shifts traffic to the new version immediately |

The available deployment preference names should be checked against the SAM specification and supported CodeDeploy configuration.

### Automated Rollback with Alarms

A production deployment should monitor indicators that reflect actual application health.

Example:

```yaml
Resources:
  OrdersErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmDescription: Detect elevated Lambda errors during deployment
      Namespace: AWS/Lambda
      MetricName: Errors
      Dimensions:
        - Name: FunctionName
          Value: !Ref OrdersFunction
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 2
      Threshold: 5
      ComparisonOperator: GreaterThanOrEqualToThreshold
      TreatMissingData: notBreaching
```

An alarm associated with a deployment should be designed around expected traffic and baseline error rates. A fixed error count may be unsuitable for functions with highly variable request volumes.

For production systems, consider:

- Error rate rather than raw error count.
- Duration and timeout metrics.
- Throttling.
- Downstream dependency failures.
- Business-level success metrics.
- Minimum traffic requirements for meaningful evaluation.

A deployment alarm should detect regressions without triggering false rollbacks during low-volume periods.

## Deployment Validation and Verification

A successful CloudFormation deployment does not guarantee that the application is functioning correctly.

Validate infrastructure and application behavior separately.

### Validate the SAM Template

```bash
sam validate --lint
```

This checks template structure and can run additional linting when supported.

### Inspect Stack Resources

```bash
aws cloudformation describe-stack-resources \
  --stack-name orders-service-production \
  --region ap-south-1
```

### Inspect Lambda Configuration

```bash
aws lambda get-function-configuration \
  --function-name orders-production \
  --region ap-south-1
```

### Inspect Recent Lambda Logs

```bash
aws logs tail /aws/lambda/orders-production \
  --since 15m \
  --follow \
  --region ap-south-1
```

### Run a Smoke Test

For an API Gateway endpoint:

```bash
curl --fail-with-body \
  --request GET \
  --url "https://api.example.com/health"
```

A useful smoke test should validate a meaningful application path, not merely confirm that the endpoint returns HTTP 200.

For a backend application, verification may include:

- API health checks.
- Authentication and authorization.
- Database connectivity.
- Queue publishing and consumption.
- External dependency availability.
- Expected response schema.
- Error handling and timeout behavior.

## Artifact Promotion and Release Management

### Why Artifact Promotion Matters

Rebuilding independently for each environment can produce different artifacts because of:

- Dependency changes.
- Package repository changes.
- Build image updates.
- Environment-specific build variables.
- Non-deterministic build processes.

A stronger release model builds once, tests the resulting artifact, and promotes the same artifact through environments.

```mermaid
flowchart LR
    A[Source Commit] --> B[Build]
    B --> C[Package]
    C --> D[Immutable Artifact]
    D --> E[Development Deployment]
    E --> F[Integration Tests]
    F --> G[Staging Deployment]
    G --> H[Approval]
    H --> I[Production Deployment]
```

The artifact should be associated with:

- Source commit SHA.
- Build identifier.
- Dependency lock information.
- Build environment.
- Artifact checksum.
- Template version.
- Deployment environment.
- Release timestamp.

### S3 Artifact Versioning

S3 versioning can preserve previous artifact objects and support auditability.

However, versioning alone does not make a release immutable. A deployment process should record the exact artifact key and checksum used by each release and prevent unauthorized overwrites.

Use unique artifact keys or release-specific prefixes.

Example:

```text
s3://my-sam-artifacts/
└── orders-service/
    ├── releases/
    │   ├── commit-a1b2c3/
    │   │   └── function.zip
    │   └── commit-d4e5f6/
    │       └── function.zip
    └── templates/
        └── production/
            └── packaged.yaml
```

Keep artifact retention aligned with rollback, audit, and compliance requirements.

## Deployment Security

SAM deployments can create highly privileged resources. Deployment security must cover both the deployment process and the deployed application.

### IAM Least Privilege

Use separate IAM roles for:

- CI/CD deployment.
- CloudFormation execution.
- Lambda execution.
- Artifact access.
- Operational administration.

A Lambda execution role should not inherit deployment permissions.

Example Lambda execution role configuration:

```yaml
Resources:
  OrdersFunctionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - lambda.amazonaws.com
            Action:
              - sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

For production, prefer narrowly scoped inline or managed policies for application-specific resources instead of granting broad managed policies.

### Artifact Bucket Security

The artifact bucket should:

- Block public access.
- Require encrypted uploads.
- Restrict access to approved deployment roles.
- Use TLS-only bucket policies.
- Enable access logging or CloudTrail data events where required.
- Apply lifecycle rules to old artifacts.
- Restrict cross-account access.

### Secret Management

Do not store secrets in:

- `samconfig.toml`.
- SAM templates.
- Source code.
- GitHub Actions workflow literals.
- Command-line arguments.
- Unencrypted build artifacts.

Use Secrets Manager or Systems Manager Parameter Store with appropriate IAM permissions.

### Supply Chain Security

Production build pipelines should:

- Pin application dependencies.
- Scan dependencies for known vulnerabilities.
- Use trusted build images.
- Restrict package repository access.
- Review generated deployment artifacts.
- Scan container images when using image-based Lambda deployment.
- Protect the CI/CD workflow and its deployment permissions.

## Networking and Deployment Considerations

### VPC-Connected Lambda Functions

A SAM deployment can create Lambda functions configured for VPC access.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Runtime: python3.12
      VpcConfig:
        SecurityGroupIds:
          - sg-0123456789abcdef0
        SubnetIds:
          - subnet-0123456789abcdef0
          - subnet-0abcdef0123456789
```

The deployment role must have the required EC2 permissions to configure Lambda networking.

The Lambda execution role also needs the permissions required for VPC network interface management.

### Networking Flow

```mermaid
flowchart TD
    A[API Gateway] --> B[Lambda Function]
    B --> C[Lambda VPC Network Interfaces]
    C --> D[Private Subnets]
    D --> E[RDS or ElastiCache]
    D --> F[NAT Gateway]
    F --> G[Public AWS or Internet Endpoints]
```

VPC attachment changes the networking behavior of the Lambda function.

Consider:

- Subnet route tables.
- Security group rules.
- NAT Gateway availability and cost.
- VPC endpoints for supported AWS services.
- DNS resolution.
- Database connection limits.
- Availability across multiple Availability Zones.

A Lambda function in a private subnet does not automatically have internet access. Configure NAT or appropriate VPC endpoints for outbound connectivity.

## Monitoring and Operational Readiness

Deployment should include operational observability.

### CloudFormation Monitoring

Monitor:

- Stack operation status.
- Failed resource operations.
- Change-set execution.
- Drift detection results.
- Deployment duration.
- Resource replacement events.

CloudFormation drift detection can identify differences between the expected stack configuration and the actual resource configuration for supported resource properties.

### Lambda Monitoring

Important metrics include:

| Metric | Operational significance |
|---|---|
| `Invocations` | Request volume |
| `Errors` | Failed invocations |
| `Duration` | Execution latency |
| `Throttles` | Concurrency or account-limit pressure |
| `ConcurrentExecutions` | Active function concurrency |
| `AsyncEventAge` | Age of asynchronous events waiting for processing |
| `DeadLetterErrors` | Failures delivering events to a configured dead-letter destination |

Use CloudWatch dashboards and alarms for critical functions.

### Structured Logging

Example Python logging:

```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    logger.info(
        json.dumps(
            {
                "event": "orders_request_received",
                "request_id": context.aws_request_id,
            }
        )
    )

    return {
        "statusCode": 200,
        "body": json.dumps({"status": "accepted"}),
    }
```

For production applications, AWS Lambda Powertools can provide structured logging, tracing, metrics, and event handling utilities.

Avoid logging credentials, authorization headers, payment data, or other sensitive information.

### Deployment Observability

Record:

- Stack name and deployment environment.
- Source commit and release identifier.
- Deployment start and completion times.
- Change-set summary.
- Artifact location and checksum.
- Deployment result.
- Smoke-test result.
- Rollback events.

These records improve incident investigation and release auditing.

## Scalability and Reliability Considerations

SAM deployment configuration affects the infrastructure created by CloudFormation. It does not remove the need to design the deployed application for scale and failure.

### Lambda Concurrency

A deployment can change memory, timeout, reserved concurrency, or event-source configuration.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.12
      Handler: app.lambda_handler
      CodeUri: src/
      MemorySize: 1024
      Timeout: 30
      ReservedConcurrentExecutions: 100
```

Reserved concurrency limits the function's concurrency and reserves that capacity from the account's available concurrency pool.

Incorrect concurrency settings can cause throttling or prevent other functions from scaling.

### Deployment Availability

For critical services:

- Use Lambda aliases and gradual traffic shifting.
- Configure CloudWatch alarms for deployment health.
- Validate downstream compatibility before releasing.
- Avoid destructive schema changes during application deployment.
- Keep rollback artifacts available.
- Test rollback procedures.
- Use backward-compatible API and event schema changes.

### Database Migration Safety

SAM deployments do not automatically make application database migrations safe.

For systems using PostgreSQL or another relational database, use an expand-and-contract migration strategy:

1. Add backward-compatible schema changes.
2. Deploy application code that supports both old and new schemas.
3. Migrate existing data.
4. Switch application behavior to the new schema.
5. Remove obsolete schema elements in a later release.

Avoid coupling an irreversible database migration to a Lambda deployment that may need to roll back.

## Cost Considerations

SAM packaging and deployment introduce costs beyond Lambda invocation charges.

| Component | Cost consideration |
|---|---|
| S3 artifact storage | Storage of deployment packages and templates |
| S3 requests | Artifact upload and retrieval operations |
| KMS | Key usage and request charges where applicable |
| CloudFormation | Generally no additional charge for standard stack operations, but provisioned resources incur their own costs |
| ECR | Container image storage and data transfer |
| CodeDeploy | Deployment-related service charges where applicable |
| CloudWatch | Logs, metrics, alarms, and dashboards |
| NAT Gateway | Hourly and data processing charges for VPC-connected workloads |

Cost controls:

- Apply lifecycle policies to obsolete artifacts.
- Avoid unnecessary artifact uploads.
- Use appropriate Lambda package sizes.
- Review CloudWatch log retention.
- Avoid unnecessary NAT traffic.
- Remove unused development stacks.
- Monitor ECR image retention.
- Keep deployment and rollback requirements in balance with storage retention.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Deploying without `sam build` after source changes | Assuming deployment always rebuilds in the intended way | Explicitly build in CI/CD and deploy the generated artifact |
| Using different dependency versions across environments | Dependencies are not pinned | Use controlled dependency versions and reproducible builds |
| Using local paths in a CloudFormation deployment template | Local paths are not accessible to CloudFormation | Package artifacts to S3 |
| Using an unrestricted deployment role | Initial setup often uses broad permissions | Scope permissions by application and environment |
| Storing secrets in `samconfig.toml` | Treating deployment configuration as a secret store | Use Secrets Manager or Parameter Store |
| Deploying directly to production without reviewing changes | Assuming all template updates are safe | Review change sets and protect production releases |
| Rebuilding separately for each environment | Treating each environment as an independent build | Promote the same tested artifact |
| Replacing stateful resources unintentionally | Not reviewing resource replacement indicators | Inspect change sets and design migration procedures |
| Ignoring rollback status | Assuming a failed deployment can always be retried | Inspect CloudFormation events and recover stack state first |
| Using mutable container tags | Assuming a tag always identifies the same image | Record immutable image digests |
| Relying only on successful CloudFormation status | Infrastructure creation does not prove application correctness | Run smoke tests and monitor application behavior |
| Treating local SAM tests as production validation | Local emulation does not reproduce every AWS behavior | Run integration tests in an AWS environment |

## Practical Deployment Workflow

A disciplined SAM deployment workflow can be organized into the following stages.

### Development

```bash
sam validate --lint
sam build --use-container
sam local invoke OrdersFunction --event events/order-created.json
```

Use local invocation for fast feedback. Validate behavior against real AWS services in an integration environment when service-specific behavior matters.

### Package

```bash
sam package \
  --template-file .aws-sam/build/template.yaml \
  --s3-bucket my-sam-artifacts \
  --s3-prefix orders-service/releases/dev \
  --output-template-file packaged.yaml
```

Inspect the packaged template and confirm that all local artifacts have been resolved.

### Deploy to Development

```bash
sam deploy \
  --template-file packaged.yaml \
  --stack-name orders-service-dev \
  --region ap-south-1 \
  --capabilities CAPABILITY_IAM \
  --no-confirm-changeset
```

### Verify Deployment

```bash
aws cloudformation describe-stacks \
  --stack-name orders-service-dev \
  --region ap-south-1

aws lambda get-function-configuration \
  --function-name orders-dev \
  --region ap-south-1
```

Run integration and smoke tests after infrastructure deployment.

### Deploy to Production

Use the approved release artifact and production configuration.

```bash
sam deploy \
  --config-env production \
  --no-confirm-changeset
```

This assumes the production configuration references the correct stack, Region, artifact bucket, and required deployment settings.

After deployment:

- Verify CloudFormation stack status.
- Verify Lambda configuration and aliases.
- Run smoke tests.
- Inspect CloudWatch metrics and logs.
- Confirm no unexpected throttling or error increase.
- Record the release metadata.

## Interview Questions

### What is the difference between `sam build`, `sam package`, and `sam deploy`?

- `sam build` prepares application code and dependencies.
- `sam package` uploads local artifacts and generates a template referencing remote artifacts.
- `sam deploy` deploys the application through CloudFormation and can perform packaging as part of the deployment workflow.

### Why does SAM upload artifacts to S3?

CloudFormation cannot access local files on a developer workstation or CI runner. SAM uploads application artifacts to S3 so CloudFormation and Lambda can access them during deployment.

### Does `sam deploy` replace CloudFormation?

No. SAM is an abstraction over CloudFormation. SAM transforms serverless resources into CloudFormation resources, and CloudFormation manages infrastructure provisioning and stack state.

### What is `samconfig.toml`?

It is a configuration file used to store reusable SAM CLI settings, such as stack name, Region, artifact bucket, capabilities, and parameter overrides.

### Why should production deployments use change sets?

Change sets expose proposed infrastructure changes before execution. They help identify resource replacement, deletion, and other potentially disruptive updates.

### How should SAM deployments be handled in CI/CD?

A controlled pipeline should validate the template, run tests, build and package the application, deploy through an environment-specific role, verify the deployment, and retain release metadata. Production deployments should use approval controls appropriate to the system's risk.

### What is the difference between a Lambda layer and a deployment package?

A deployment package contains the function's code and dependencies. A Lambda layer provides reusable libraries or other content that can be shared across functions. Layers require explicit version management and runtime compatibility.

### How can Lambda deployment risk be reduced?

Use published versions, aliases, gradual traffic shifting, CloudWatch alarms, automated rollback, smoke tests, and backward-compatible application and database changes.

## Official References

- [AWS SAM CLI Documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli.html)
- [Building Applications with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-build.html)
- [Packaging Applications with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-package.html)
- [Deploying Applications with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [AWS SAM Configuration File](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-config.html)
- [AWS SAM Deployment Preferences](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-deploy.html)
- [AWS CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [AWS Lambda Deployment Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [GitHub Actions: Configuring OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

## Key Takeaways

- `sam build` prepares deployment artifacts, `sam package` uploads local artifacts to S3, and `sam deploy` deploys the application through CloudFormation.
- Use `samconfig.toml` for reusable, environment-specific deployment configuration, but never store credentials or secrets in it.
- Production deployments should use least-privilege IAM roles, controlled artifact storage, change-set review, and release approval.
- Promote the same tested artifact across environments and retain release metadata to support traceability and rollback.
- Validate application health after deployment using smoke tests, CloudWatch metrics, structured logs, and deployment alarms.