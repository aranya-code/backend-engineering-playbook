# 01- CDK Fundamentals

## Overview

AWS Cloud Development Kit (AWS CDK) is an infrastructure-as-code (IaC) framework that allows developers to define AWS infrastructure using familiar programming languages instead of writing infrastructure templates directly.

With CDK, infrastructure is represented as reusable software constructs. The CDK application synthesizes these constructs into AWS CloudFormation templates, which CloudFormation uses to provision and manage AWS resources.

CDK is particularly useful when infrastructure requires:

- Reusable infrastructure components.
- Environment-specific configuration.
- Complex resource relationships.
- Programmatic resource definitions.
- Type safety and IDE support.
- Automated infrastructure testing.
- Integration with application development workflows.

For backend engineers, CDK provides a way to manage infrastructure using the same engineering practices applied to application code: modularity, abstraction, testing, version control, and CI/CD.

## What Is AWS CDK?

AWS CDK is an open-source framework for defining cloud infrastructure in code.

Instead of manually creating resources through the AWS Management Console or maintaining large CloudFormation YAML files, developers write code describing the desired infrastructure.

For example, a Python CDK application can define an S3 bucket:

```python
from aws_cdk import (
    Stack,
    aws_s3 as s3,
)
from constructs import Construct


class StorageStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        s3.Bucket(
            self,
            "DocumentsBucket",
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
        )
```

CDK converts this Python definition into a CloudFormation template during synthesis.

The generated template describes the actual AWS resources and their configuration.

### Why CDK Exists

Traditional infrastructure management often introduces problems as systems grow:

- Large CloudFormation templates become difficult to maintain.
- Infrastructure definitions are duplicated across environments.
- Resource relationships become difficult to manage.
- Manual provisioning introduces configuration drift.
- Infrastructure changes are difficult to test consistently.
- Reusable infrastructure patterns are difficult to standardize.

CDK addresses these problems by allowing infrastructure to be expressed using programming-language abstractions.

### CDK Architecture

```mermaid
flowchart TD
    DEV[Developer] --> CODE[CDK Application]
    CODE --> CONSTRUCTS[CDK Constructs]
    CONSTRUCTS --> SYNTH[CDK Synthesis]
    SYNTH --> CFN[CloudFormation Template]
    CFN --> DEPLOY[CloudFormation Deployment]
    DEPLOY --> AWS[AWS Resources]
```

The important distinction is that CDK does not directly provision AWS resources when application code is executed.

It generates CloudFormation templates. CloudFormation performs the deployment.

## CDK vs CloudFormation vs Terraform

These technologies all support infrastructure as code, but they operate at different abstraction levels and have different deployment models.

| Feature | AWS CDK | CloudFormation | Terraform |
|---|---|---|---|
| Infrastructure definition | Programming languages | YAML or JSON | HCL |
| Abstraction | High-level constructs and low-level resources | Resource declarations | Resource declarations and modules |
| Execution model | Synthesizes CloudFormation | Native AWS deployment engine | Terraform engine |
| State management | CloudFormation stacks | AWS-managed stack state | Terraform state |
| AWS integration | Native | Native | Provider-based |
| Reusability | Classes, constructs, libraries | Nested stacks and modules | Modules |
| Testing | Unit and synthesis tests | Template validation and policy checks | Plan and validation tests |
| Multi-cloud support | Primarily AWS | AWS | Multiple providers |

### CDK vs CloudFormation

CloudFormation is the underlying infrastructure provisioning service used by CDK.

CDK provides a programming abstraction over CloudFormation.

```text
Python CDK code
      |
      v
CDK synthesis
      |
      v
CloudFormation template
      |
      v
CloudFormation deployment
      |
      v
AWS resources
```

Use CDK when developers benefit from reusable constructs, programming-language abstractions, and automated infrastructure testing.

Use CloudFormation directly when native template definitions are sufficient or when maintaining existing CloudFormation templates is preferable.

### CDK vs Terraform

CDK and Terraform solve similar infrastructure automation problems but use different deployment mechanisms.

AWS CDK synthesizes CloudFormation templates and delegates provisioning to CloudFormation.

Terraform uses its own execution engine and state-management model.

Choose based on:

- Cloud provider requirements.
- Existing infrastructure tooling.
- Team expertise.
- State management requirements.
- Deployment governance.
- Reusability and abstraction needs.

## CDK Programming Languages

AWS CDK supports several programming languages through generated language bindings.

Commonly used languages include:

| Language | Typical use |
|---|---|
| Python | Backend and cloud infrastructure automation |
| TypeScript | AWS-native application and infrastructure development |
| JavaScript | Infrastructure development using Node.js |
| Java | Enterprise application infrastructure |
| C# | .NET infrastructure development |
| Go | Infrastructure development using Go |

The CDK framework has a core implementation and language bindings. The selected language is used to define infrastructure, while the resulting CloudFormation template remains language-independent.

Python is suitable for backend engineers who already work with Django, FastAPI, automation, or data-processing systems.

TypeScript is also widely used in CDK projects and has strong integration with the AWS CDK ecosystem.

## Core CDK Concepts

### App

An `App` is the root container of a CDK application.

It holds one or more stacks and acts as the entry point for synthesis.

```python
import aws_cdk as cdk

app = cdk.App()

# Stacks are instantiated here.

app.synth()
```

A CDK application can contain multiple stacks.

### Stack

A Stack represents a unit of deployment in CloudFormation.

Each stack is deployed and managed as a CloudFormation stack.

Examples:

- Networking stack.
- Database stack.
- Application stack.
- Storage stack.
- Monitoring stack.

```python
from aws_cdk import Stack
from constructs import Construct


class ApplicationStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)
```

A stack provides a deployment boundary and a logical grouping of related resources.

Use multiple stacks when resources have different ownership, deployment lifecycles, or security boundaries.

Avoid creating too many small stacks without a clear operational reason. Cross-stack references and deployment dependencies can increase complexity.

### Construct

A Construct is the fundamental building block of CDK applications.

A construct represents one or more infrastructure resources and can encapsulate configuration and behavior.

Examples:

- S3 bucket.
- Lambda function.
- VPC.
- ECS service.
- DynamoDB table.
- Reusable application infrastructure component.

Constructs are organized into a construct tree.

```text
App
 |
 +-- StorageStack
 |     |
 |     +-- DocumentsBucket
 |
 +-- ApplicationStack
       |
       +-- ApiFunction
       +-- ExecutionRole
```

Constructs allow infrastructure definitions to be modular, reusable, and composable.

## Construct Levels

AWS CDK constructs are commonly categorized into three levels.

### L1 Constructs

L1 constructs represent CloudFormation resources directly.

They generally have the `Cfn` prefix.

Example:

```python
from aws_cdk import (
    Stack,
    aws_s3 as s3,
)
from constructs import Construct


class StorageStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        s3.CfnBucket(
            self,
            "RawBucket",
            versioning_configuration={
                "status": "Enabled",
            },
        )
```

Characteristics:

- Closely match CloudFormation resource properties.
- Expose low-level configuration.
- Require more manual configuration.
- Are useful when higher-level constructs do not expose a required property.

Use L1 constructs when precise control over CloudFormation resource properties is required.

### L2 Constructs

L2 constructs provide higher-level abstractions around AWS resources.

They include sensible defaults, convenience methods, and resource-specific behavior.

Example:

```python
from aws_cdk import (
    Stack,
    aws_s3 as s3,
)
from constructs import Construct


class StorageStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        bucket = s3.Bucket(
            self,
            "DocumentsBucket",
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            enforce_ssl=True,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
        )
```

L2 constructs can provide methods such as:

```python
bucket.grant_read(principal)
bucket.grant_write(principal)
```

These methods help generate the required IAM permissions.

Use L2 constructs for most application infrastructure because they provide useful abstractions without requiring every CloudFormation property to be configured manually.

### L3 Constructs

L3 constructs, also called patterns, provide higher-level architectural solutions.

They combine multiple resources into a reusable architecture.

Examples include:

- Load-balanced ECS services.
- API Gateway backed by Lambda.
- Application patterns combining queues and workers.
- Static website hosting architectures.

Example:

```python
from aws_cdk import (
    Stack,
    aws_ecs as ecs,
    aws_ecs_patterns as ecs_patterns,
    aws_ec2 as ec2,
)
from constructs import Construct


class WebServiceStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        vpc = ec2.Vpc(
            self,
            "ApplicationVpc",
            max_azs=2,
        )

        cluster = ecs.Cluster(
            self,
            "ApplicationCluster",
            vpc=vpc,
        )

        ecs_patterns.ApplicationLoadBalancedFargateService(
            self,
            "WebService",
            cluster=cluster,
            task_image_options=(
                ecs_patterns.ApplicationLoadBalancedTaskImageOptions(
                    image=ecs.ContainerImage.from_registry(
                        "public.ecr.aws/nginx/nginx:latest"
                    )
                )
            ),
            desired_count=2,
        )
```

L3 constructs accelerate development by packaging common architectural patterns.

However, they can hide important infrastructure details. Understand the generated resources, networking, IAM permissions, and operational behavior before using them in production.

### Construct Comparison

| Level | Abstraction | Main purpose | Typical usage |
|---|---|---|---|
| L1 | Low | Direct CloudFormation resource representation | Advanced configuration |
| L2 | Medium | Resource-specific APIs and defaults | Individual AWS resources |
| L3 | High | Reusable architectural patterns | Complete infrastructure patterns |

A practical CDK project commonly combines all three levels.

## CDK Construct Tree

CDK organizes constructs into a hierarchical tree.

Each construct has:

- A scope.
- A construct ID.
- A parent-child relationship.
- A path within the construct tree.

Example:

```python
app = cdk.App()

stack = Stack(
    app,
    "StorageStack",
)

bucket = s3.Bucket(
    stack,
    "DocumentsBucket",
)
```

The construct tree is:

```text
App
 |
 +-- StorageStack
       |
       +-- DocumentsBucket
```

The construct path contributes to the generation of CloudFormation logical IDs.

Logical IDs identify resources inside a CloudFormation template.

Changing construct IDs or their paths can change generated logical IDs and potentially cause CloudFormation to replace resources.

**Production consideration:** Avoid casually renaming or restructuring constructs that represent stateful resources such as databases, buckets, and persistent storage.

Review synthesized templates whenever construct paths change.

## CDK Application Lifecycle

A CDK application generally follows this lifecycle:

```mermaid
flowchart TD
    A[Write CDK Code] --> B[Instantiate App]
    B --> C[Create Stacks]
    C --> D[Instantiate Constructs]
    D --> E[Build Construct Tree]
    E --> F[Run Synthesis]
    F --> G[Generate CloudFormation Templates]
    G --> H[Review Changes]
    H --> I[Deploy with CloudFormation]
    I --> J[AWS Resources Provisioned]
```

### Application Execution

When a CDK application executes:

1. The selected programming-language runtime executes the CDK application.
2. The application creates an `App`.
3. Stacks and constructs are instantiated.
4. CDK builds the construct tree.
5. The synthesis process generates CloudFormation templates and related deployment artifacts.
6. The CDK CLI uses the synthesized cloud assembly for deployment.

The synthesis phase does not normally create the AWS resources described in the template.

### Synthesis

Synthesis converts the construct tree into deployable CloudFormation templates.

```bash
cdk synth
```

Typical output:

```text
cdk.out/
    manifest.json
    tree.json
    StorageStack.template.json
```

The generated CloudFormation template can be inspected before deployment.

This is important for:

- Reviewing resource configuration.
- Detecting unintended changes.
- Validating IAM permissions.
- Reviewing security settings.
- Debugging construct behavior.

### Deployment

Deployment submits the synthesized infrastructure definition to CloudFormation.

```bash
cdk deploy
```

CloudFormation creates or updates the resources according to the generated template.

CDK is therefore an infrastructure authoring and synthesis framework, while CloudFormation performs the resource deployment.

## CDK Project Structure

A typical Python CDK project:

```text
aws-cdk-project/
│
├── app.py
├── cdk.json
├── cdk.context.json
├── requirements.txt
├── README.md
│
├── infrastructure/
│   ├── __init__.py
│   ├── storage_stack.py
│   ├── networking_stack.py
│   └── application_stack.py
│
├── constructs/
│   ├── __init__.py
│   ├── secure_bucket.py
│   └── application_service.py
│
├── tests/
│   ├── unit/
│   │   ├── test_storage_stack.py
│   │   └── test_networking_stack.py
│   │
│   └── integration/
│
└── cdk.out/
```

Responsibilities:

| File or directory | Responsibility |
|---|---|
| `app.py` | Application entry point |
| `cdk.json` | CDK CLI configuration |
| `requirements.txt` | Python dependencies |
| `infrastructure/` | Stack definitions |
| `constructs/` | Reusable custom constructs |
| `tests/` | Infrastructure tests |
| `cdk.out/` | Synthesized CloudFormation templates and deployment artifacts |

The exact structure depends on project size and organizational conventions.

Keep stack definitions focused on infrastructure composition. Move reusable infrastructure behavior into custom constructs.

## Installing AWS CDK

AWS CDK requires a supported Node.js runtime for the CDK CLI, even when the infrastructure application is written in Python.

Python projects also require a compatible Python runtime and the CDK Python libraries.

### Install Node.js

Install a supported Node.js LTS version.

Verify the installation:

```bash
node --version
npm --version
```

### Install AWS CDK CLI

```bash
npm install -g aws-cdk
```

Verify:

```bash
cdk --version
```

### Create a Python CDK Project

```bash
mkdir aws-cdk-project
cd aws-cdk-project

cdk init app --language python
```

The command generates a starter Python CDK application.

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Linux or macOS:

```bash
source .venv/bin/activate
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Install Dependencies

A generated project typically contains `requirements.txt`.

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For reproducible environments, pin compatible dependency versions and maintain a dependency lock file using the team's chosen Python dependency-management tool.

### Verify the Project

```bash
cdk ls
cdk synth
```

`cdk ls` lists stacks in the application.

`cdk synth` generates the CloudFormation templates.

## Creating a Complete Python CDK Application

The following example creates an S3 bucket using a reusable stack definition.

### Application Entry Point

`app.py`:

```python
#!/usr/bin/env python3

import aws_cdk as cdk

from infrastructure.storage_stack import StorageStack

app = cdk.App()

StorageStack(
    app,
    "DocumentStorageStack",
    env=cdk.Environment(
        account=app.node.try_get_context("account"),
        region=app.node.try_get_context("region"),
    ),
)

app.synth()
```

The account and Region are supplied through CDK context.

### Stack Definition

`infrastructure/storage_stack.py`:

```python
from aws_cdk import (
    Stack,
    RemovalPolicy,
    aws_s3 as s3,
)
from constructs import Construct


class StorageStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(
            scope,
            construct_id,
            **kwargs,
        )

        self.documents_bucket = s3.Bucket(
            self,
            "DocumentsBucket",
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            enforce_ssl=True,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

This bucket configuration includes:

- Versioning.
- Server-side encryption using S3-managed keys.
- Public access blocking.
- SSL enforcement.
- Retention when the CloudFormation stack is deleted.

`RemovalPolicy.RETAIN` protects the bucket from automatic deletion when the stack is removed. It does not replace backup, replication, or lifecycle management.

### CDK Configuration

`cdk.json` contains application and CLI configuration.

A typical Python project uses an application command similar to:

```json
{
  "app": "python app.py"
}
```

The generated project may include additional context and feature flags. Preserve and review those settings instead of replacing the entire file unnecessarily.

### Synthesis and Deployment

List stacks:

```bash
cdk ls
```

Generate templates:

```bash
cdk synth
```

Review infrastructure changes:

```bash
cdk diff
```

Deploy:

```bash
cdk deploy DocumentStorageStack
```

The CDK CLI submits the synthesized template to CloudFormation.

## CDK Environments

A CDK environment identifies the AWS account and Region in which a stack is deployed.

```python
import aws_cdk as cdk

environment = cdk.Environment(
    account="123456789012",
    region="ap-south-1",
)
```

Environment-specific stacks are useful when deploying infrastructure to:

- Development.
- Testing.
- Staging.
- Production.
- Multiple AWS accounts.
- Multiple AWS Regions.

### Environment Configuration

Avoid hardcoding account IDs and Regions throughout stack definitions.

Use configuration or context:

```python
import aws_cdk as cdk

app = cdk.App()

account = app.node.try_get_context("account")
region = app.node.try_get_context("region")

if not account or not region:
    raise ValueError(
        "Both account and region must be provided"
    )

environment = cdk.Environment(
    account=account,
    region=region,
)
```

Run:

```bash
cdk synth \
  -c account=123456789012 \
  -c region=ap-south-1
```

The environment can also be configured through deployment pipelines.

**Production recommendation:** Use separate AWS accounts for meaningful environment isolation where possible. Do not treat a context value as a security boundary.

## CDK Bootstrap

Bootstrapping prepares an AWS environment for CDK deployments.

It creates and configures resources required by the CDK deployment process.

Depending on the bootstrap configuration, these resources can include:

- An S3 bucket for deployment assets.
- An ECR repository for container assets.
- IAM roles used by CDK and CloudFormation.
- Supporting deployment infrastructure.

Bootstrap each target account and Region before deploying CDK applications there.

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

For a multi-account environment, bootstrap each required account and Region.

### Why Bootstrapping Is Required

CDK applications can contain deployment assets such as:

- Lambda source packages.
- Docker container images.
- File assets.
- Other artifacts referenced by synthesized templates.

These assets must be available to the deployment process.

The bootstrap resources provide the infrastructure required to publish and reference those assets.

### Bootstrap Security

The bootstrap stack creates IAM roles and permissions used during deployment.

Production environments should use:

- Restricted deployment principals.
- Trusted account configuration.
- Permission boundaries where appropriate.
- Organization-level governance.
- Controlled bootstrap template updates.
- Auditable deployment roles.

Avoid granting broad deployment permissions to ordinary application runtime roles.

## CDK Context and Configuration

CDK context provides configuration values to applications and constructs.

Context can be supplied through:

- Command-line arguments.
- `cdk.json`.
- `cdk.context.json`.
- Application configuration.

Example:

```json
{
  "app": "python app.py",
  "context": {
    "environment": "development",
    "application": "document-service"
  }
}
```

Read values in Python:

```python
import aws_cdk as cdk

app = cdk.App()

environment = app.node.try_get_context("environment")
application = app.node.try_get_context("application")
```

Context is useful for non-secret configuration such as environment names, feature selections, and infrastructure options.

Do not store credentials, passwords, API tokens, or other secrets in CDK context files.

### Context Lookups

CDK can perform environment lookups for existing AWS resources, such as VPCs and hosted zones.

Lookup results can be cached in `cdk.context.json`.

For reproducible synthesis:

- Commit appropriate context lookup results.
- Review context changes.
- Avoid unexpected environment lookups in CI.
- Understand which account and Region are used during lookup.

Context lookups can make synthesis environment-dependent. Control them carefully in multi-account pipelines.

## CDK Tokens

CDK tokens represent values that are not known until deployment or CloudFormation execution.

Examples include:

- Resource ARNs.
- Resource names generated by AWS.
- VPC identifiers.
- Security group IDs.
- CloudFormation parameters.

Consider:

```python
bucket = s3.Bucket(
    self,
    "DocumentsBucket",
)

bucket_arn = bucket.bucket_arn
```

The bucket ARN may not be known during synthesis because AWS can generate the bucket name.

CDK represents the unresolved value using a token that is resolved during deployment.

Use CDK-provided references instead of attempting to calculate generated resource values manually.

### Token Resolution

```text
CDK Code
   |
   v
Unresolved Token
   |
   v
CloudFormation Intrinsic Function
   |
   v
Deployment-Time Value
```

A token can synthesize into a CloudFormation intrinsic function such as `Ref` or `Fn::GetAtt`.

### Common Token Mistake

Do not assume that an unresolved token is an ordinary Python string.

For example, string operations that require the actual deployed value may not behave as expected during synthesis.

Prefer CDK APIs designed to work with unresolved values.

## Resource Dependencies and References

CDK automatically detects many resource dependencies through references.

For example, granting a Lambda function access to an S3 bucket can generate the appropriate IAM policy and resource relationships.

```python
from aws_cdk import (
    Stack,
    aws_lambda as lambda_,
    aws_s3 as s3,
)
from constructs import Construct


class StorageIntegrationStack(Stack):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(
            scope,
            construct_id,
            **kwargs,
        )

        bucket = s3.Bucket(
            self,
            "DocumentsBucket",
        )

        function = lambda_.Function(
            self,
            "DocumentProcessor",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.handler",
            code=lambda_.Code.from_asset("lambda"),
        )

        bucket.grant_read(function)
```

The grant method generates IAM permissions for the Lambda execution role.

### Explicit Dependencies

Sometimes a resource must be created before another resource even when no direct reference establishes the dependency.

Use `add_dependency()` when necessary.

```python
resource_b.node.add_dependency(resource_a)
```

Avoid adding unnecessary dependencies because they can restrict deployment parallelism.

## CDK Testing

Infrastructure code should be tested before deployment.

AWS CDK provides testing utilities that allow developers to inspect synthesized CloudFormation templates.

For Python, tests commonly use `pytest` and the CDK assertions library.

Install test dependencies:

```bash
pip install pytest
```

### Example Unit Test

```python
import aws_cdk as cdk

from aws_cdk.assertions import Template
from infrastructure.storage_stack import StorageStack


def test_storage_bucket_configuration():
    app = cdk.App()

    stack = StorageStack(
        app,
        "TestStorageStack",
    )

    template = Template.from_stack(stack)

    template.resource_count_is(
        "AWS::S3::Bucket",
        1,
    )

    template.has_resource_properties(
        "AWS::S3::Bucket",
        {
            "VersioningConfiguration": {
                "Status": "Enabled",
            },
        },
    )
```

Run:

```bash
pytest -v
```

### Important Testing Strategies

| Test type | Purpose |
|---|---|
| Unit tests | Verify construct behavior and configuration |
| Template assertions | Verify generated CloudFormation resources |
| Snapshot tests | Detect unintended template changes |
| Integration tests | Validate deployed infrastructure behavior |
| Policy tests | Detect security and governance violations |

Unit tests cannot prove that a deployment will succeed or that the deployed infrastructure behaves correctly.

Use integration tests for important runtime behavior.

## CDK CLI Fundamentals

The CDK CLI is used to inspect, synthesize, compare, deploy, and manage CDK applications.

| Command | Purpose |
|---|---|
| `cdk init` | Create a CDK project |
| `cdk ls` | List application stacks |
| `cdk synth` | Generate CloudFormation templates |
| `cdk diff` | Compare deployed infrastructure with local synthesis |
| `cdk deploy` | Deploy stacks |
| `cdk destroy` | Delete deployed stacks |
| `cdk bootstrap` | Prepare an AWS environment |
| `cdk context` | Manage context values |
| `cdk doctor` | Diagnose CDK environment issues |
| `cdk watch` | Watch source changes and trigger deployment workflows |

Common commands:

```bash
cdk ls
cdk synth
cdk diff
cdk deploy
```

For production environments, review the synthesized template and deployment diff before approving infrastructure changes.

## CDK and CloudFormation Deployment Model

CDK deployment is based on CloudFormation stack operations.

The deployment process generally involves:

1. Synthesizing the application.
2. Publishing required assets.
3. Preparing a CloudFormation change set when applicable.
4. Executing the stack update.
5. Waiting for CloudFormation resource operations.
6. Reporting deployment results.

CloudFormation tracks stack resources and their lifecycle.

This provides infrastructure management capabilities such as:

- Dependency ordering.
- Resource creation and updates.
- Rollback on supported deployment failures.
- Stack outputs.
- Change sets.
- Stack events.

A successful CDK synthesis does not guarantee a successful CloudFormation deployment.

Deployment can still fail because of IAM permissions, service quotas, invalid resource configuration, unavailable dependencies, or resource-specific constraints.

## Infrastructure Security Best Practices

CDK makes it easier to define security controls consistently, but developers must still understand the permissions and resource configuration being generated.

### IAM Least Privilege

Grant only the permissions required by each resource.

Prefer resource-specific grant methods:

```python
bucket.grant_read(function)
```

Avoid attaching broad administrator permissions to application roles.

### Encryption

Enable encryption for sensitive data stores.

Use AWS-managed encryption when it meets requirements. Use customer-managed KMS keys when explicit key policies, cross-account access, or key-management controls are required.

### Network Security

For networked workloads:

- Place private workloads in appropriate subnets.
- Restrict security group ingress and egress.
- Use VPC endpoints where suitable.
- Avoid public access unless explicitly required.
- Separate public and private application components.

### Secret Management

Do not embed credentials in CDK source code or context.

Use services such as:

- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- AWS KMS.

Grant runtime roles access to only the secrets they require.

### Resource Protection

For stateful resources, evaluate:

- Removal policies.
- Backup configuration.
- Versioning.
- Deletion protection.
- Retention requirements.
- Recovery procedures.

A resource retention policy prevents certain automatic deletion paths but does not provide complete disaster recovery.

## CDK in CI/CD Pipelines

CDK infrastructure should be deployed through a controlled pipeline rather than relying on manual production deployment.

A typical pipeline:

```mermaid
flowchart TD
    A[Git Commit] --> B[Install Dependencies]
    B --> C[Lint and Type Checks]
    C --> D[Unit Tests]
    D --> E[CDK Synth]
    E --> F[Security and Policy Checks]
    F --> G[CDK Diff]
    G --> H[Approval]
    H --> I[CDK Deploy]
    I --> J[Integration Tests]
```

Typical validation commands:

```bash
python -m pip install -r requirements.txt

pytest

cdk synth

cdk diff
```

### CI/CD Recommendations

- Pin CDK library and CLI versions.
- Use isolated deployment roles.
- Avoid long-lived AWS access keys.
- Prefer CI/CD federation through OpenID Connect where supported.
- Separate deployment permissions from runtime permissions.
- Require approval for production infrastructure changes.
- Review synthesized templates.
- Store deployment artifacts for traceability.
- Test infrastructure changes before production deployment.

### Version Compatibility

The AWS CDK CLI and CDK libraries should be maintained with compatible versions.

A mismatch can cause synthesis or deployment errors.

Use dependency locking and update CDK packages through controlled maintenance changes.

## Production Considerations

### Resource Lifecycle

CloudFormation updates resources according to their resource-specific update and replacement behavior.

A small code change can cause a resource replacement rather than an in-place update.

Before deploying changes to stateful resources, inspect:

- CloudFormation logical IDs.
- Replacement behavior.
- Deletion policies.
- Retention policies.
- Data migration requirements.
- Dependency relationships.

### Stack Boundaries

Use stack boundaries that reflect operational ownership and deployment requirements.

For example:

```text
Application
 |
 +-- NetworkStack
 |
 +-- DatabaseStack
 |
 +-- StorageStack
 |
 +-- ApplicationStack
 |
 +-- MonitoringStack
```

A stack should not be split merely because the code has many resources. Split when lifecycle, ownership, permissions, or deployment requirements justify it.

### CloudFormation Drift

Drift occurs when deployed infrastructure differs from the configuration managed by CloudFormation.

It can happen through:

- Manual console changes.
- Direct AWS API modifications.
- External automation.
- Changes made outside the stack lifecycle.

Use CloudFormation drift detection where supported and investigate differences before applying updates.

CDK synthesis does not automatically reconcile every external modification.

### High Availability

CDK can define highly available infrastructure, but availability depends on architecture and service configuration.

For production workloads:

- Use multiple Availability Zones where appropriate.
- Configure load balancing and health checks.
- Use managed database availability features.
- Configure backups and recovery.
- Avoid single-instance dependencies.
- Test failover behavior.

### Cost Management

CDK does not automatically optimize infrastructure costs.

Review:

- Resource sizing.
- NAT Gateway usage.
- Load balancer count.
- Data transfer.
- Storage lifecycle.
- Log retention.
- Provisioned capacity.
- Idle development resources.

Use tagging and AWS cost-management tools to support cost allocation and monitoring.

## Common Mistakes and Pitfalls

| Mistake | Why it is problematic | Recommended approach |
|---|---|---|
| Assuming CDK directly provisions resources | CDK synthesizes CloudFormation templates | Understand the synthesis and deployment lifecycle |
| Using L1 constructs for everything | Creates unnecessary low-level configuration | Prefer L2 constructs where suitable |
| Using L3 constructs without reviewing generated resources | Hides important architectural details | Inspect synthesized templates |
| Hardcoding account IDs and Regions | Makes environment reuse difficult | Use environment configuration |
| Storing secrets in context files | Exposes sensitive information | Use Secrets Manager or Parameter Store |
| Ignoring construct logical IDs | Can cause resource replacement | Review construct path changes carefully |
| Deploying without `cdk diff` | Unintended infrastructure changes may go unnoticed | Review changes before deployment |
| Assuming synthesis proves deployment success | Runtime deployment constraints remain | Test deployment in a controlled environment |
| Giving deployment roles administrator access | Increases security exposure | Use least-privilege deployment roles |
| Ignoring CloudFormation drift | External changes can create inconsistent infrastructure | Detect and reconcile drift |
| Using too many stacks | Increases cross-stack complexity | Define stacks around lifecycle and ownership |
| Treating removal policy as backup | Retention does not provide recovery | Configure backups and recovery procedures |

## Key Takeaways

- AWS CDK defines infrastructure using programming languages and synthesizes it into CloudFormation templates for deployment.
- Constructs are the fundamental CDK building blocks: L1 provides low-level CloudFormation resources, L2 provides resource abstractions, and L3 provides architectural patterns.
- Apps, stacks, and constructs organize infrastructure into reusable components and deployment boundaries.
- Bootstrapping, context, tokens, resource dependencies, and synthesis are essential concepts for understanding CDK's deployment lifecycle.
- Production CDK projects require infrastructure testing, least-privilege IAM, controlled CI/CD, CloudFormation change review, and explicit resource lifecycle management.