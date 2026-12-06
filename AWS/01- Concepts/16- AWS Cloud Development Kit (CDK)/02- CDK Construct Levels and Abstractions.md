# 02- CDK Construct Levels and Abstractions

## Overview

AWS Cloud Development Kit (CDK) uses constructs as the fundamental building blocks for defining cloud infrastructure. A construct represents an AWS resource, a collection of resources, or a reusable architectural pattern.

Constructs provide different levels of abstraction so developers can choose how much infrastructure detail they want to manage.

AWS CDK defines three commonly used construct levels:

- **L1 constructs:** Direct representations of CloudFormation resources.
- **L2 constructs:** Higher-level abstractions with resource-specific APIs, defaults, and convenience methods.
- **L3 constructs:** Architectural patterns that combine multiple resources into reusable solutions.

Understanding these levels is important because abstraction affects infrastructure control, maintainability, security, and deployment behavior.

A production CDK application generally uses all three levels where appropriate rather than selecting one level exclusively.

## What Is a CDK Construct?

A construct is a reusable infrastructure component defined inside a CDK application.

It can represent:

- A single AWS resource.
- A group of related AWS resources.
- An entire application architecture pattern.

For example, an S3 bucket construct represents storage infrastructure. A custom document-storage construct might combine an S3 bucket, encryption configuration, lifecycle rules, and access policies.

A higher-level application construct could combine API Gateway, Lambda, DynamoDB, and monitoring resources.

### Construct Hierarchy

CDK constructs are organized into a tree structure.

```mermaid
flowchart TD
    APP[CDK App]
    APP --> STACK[Storage Stack]
    STACK --> BUCKET[Document Storage Construct]
    BUCKET --> S3[S3 Bucket]
    BUCKET --> POLICY[Bucket Policy]
    BUCKET --> LIFECYCLE[Lifecycle Configuration]
```

Every construct has:

- **Scope:** Its parent construct.
- **ID:** Its identifier within the parent scope.
- **Props:** Configuration passed during initialization.

Python example:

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
        super().__init__(
            scope,
            construct_id,
            **kwargs,
        )

        bucket = s3.Bucket(
            self,
            "DocumentsBucket",
            versioned=True,
        )
```

In this example:

| Element | Value |
|---|---|
| Scope | `self` |
| Construct ID | `DocumentsBucket` |
| Construct type | `s3.Bucket` |
| Props | `versioned=True` |

The construct ID contributes to the construct path and generated CloudFormation logical ID.

## Construct Abstraction Levels

<text></text>

```mermaid
flowchart TD
    L3[L3: Architectural Patterns]
    L2[L2: Resource Abstractions]
    L1[L1: CloudFormation Resources]
    CFN[CloudFormation Template]
    AWS[AWS Infrastructure]

    L3 --> L2
    L2 --> L1
    L1 --> CFN
    CFN --> AWS
```

The diagram represents the abstraction relationship conceptually. A construct does not necessarily instantiate another construct level internally; implementations vary by construct.

| Level | Abstraction | Main responsibility |
|---|---|---|
| L1 | Low | Expose CloudFormation resource properties |
| L2 | Medium | Provide resource-oriented APIs and sensible defaults |
| L3 | High | Package reusable infrastructure architectures |

## L1 Constructs

### What Are L1 Constructs?

L1 constructs are low-level representations of AWS CloudFormation resources.

They map closely to individual CloudFormation resource types and generally use the `Cfn` prefix.

Examples:

- `s3.CfnBucket`
- `ec2.CfnVPC`
- `lambda_.CfnFunction`
- `dynamodb.CfnTable`

L1 constructs expose CloudFormation resource properties directly.

They provide precise control over resource configuration but require developers to manage more implementation details.

### Why L1 Constructs Exist

L1 constructs provide access to the underlying CloudFormation resource model.

They are useful when:

- A required property is not exposed by an L2 construct.
- A newly released CloudFormation property is needed.
- Exact CloudFormation configuration is required.
- A resource does not have a suitable higher-level construct.
- A team needs direct control over low-level resource behavior.

### Creating an L1 S3 Bucket

```python
from aws_cdk import (
    Stack,
    aws_s3 as s3,
)
from constructs import Construct


class RawStorageStack(Stack):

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

        s3.CfnBucket(
            self,
            "RawDocumentsBucket",
            versioning_configuration={
                "status": "Enabled",
            },
            bucket_encryption={
                "server_side_encryption_configuration": [
                    {
                        "server_side_encryption_by_default": {
                            "sse_algorithm": "AES256",
                        },
                    },
                ],
            },
        )
```

The construct maps directly to the CloudFormation `AWS::S3::Bucket` resource.

The generated CloudFormation resource contains properties corresponding to those supplied in the CDK definition.

### L1 Characteristics

| Characteristic | Description |
|---|---|
| Abstraction | Low |
| CloudFormation mapping | Direct |
| Configuration | Explicit |
| Defaults | Limited abstraction-level defaults |
| Convenience methods | Generally unavailable |
| Control | High |
| Boilerplate | Higher |

### Advantages

- Direct access to CloudFormation properties.
- Fine-grained resource configuration.
- Useful for newly introduced resource properties.
- Predictable mapping to CloudFormation resource definitions.
- Suitable for advanced infrastructure customization.

### Limitations

- More configuration is required.
- Developers must understand CloudFormation resource schemas.
- Resource-specific convenience methods are generally absent.
- IAM permissions and relationships may require more manual configuration.
- Infrastructure code can become verbose.

### Production Considerations

Use L1 constructs when a higher-level construct does not expose the required functionality.

Before using L1:

- Check whether an L2 construct already supports the required property.
- Review the CloudFormation resource documentation.
- Verify required properties and valid combinations.
- Review generated templates.
- Test resource replacement and update behavior.
- Add security configurations explicitly.

### Common L1 Mistake

Using L1 constructs for every resource can result in infrastructure code that closely resembles manually maintained CloudFormation templates.

This removes many of the productivity benefits provided by CDK.

Prefer L2 constructs when their abstractions satisfy the requirements.

## L2 Constructs

### What Are L2 Constructs?

L2 constructs provide higher-level abstractions around AWS resources.

They expose resource-specific APIs, sensible defaults, and convenience methods.

Examples:

- `s3.Bucket`
- `ec2.Vpc`
- `lambda_.Function`
- `dynamodb.Table`
- `sqs.Queue`

L2 constructs reduce boilerplate and make infrastructure definitions easier to understand.

### Why L2 Constructs Exist

CloudFormation resource definitions can require many properties and supporting configurations.

L2 constructs simplify common operations by encapsulating resource behavior.

For example, an S3 bucket can expose methods to grant access to another construct without requiring developers to manually write every IAM policy statement.

### Creating an L2 S3 Bucket

```python
from aws_cdk import (
    Stack,
    RemovalPolicy,
    aws_s3 as s3,
)
from constructs import Construct


class SecureStorageStack(Stack):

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
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            enforce_ssl=True,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

The L2 construct simplifies several CloudFormation configurations.

Instead of manually defining each underlying resource property, developers use a higher-level API.

### L2 Convenience Methods

L2 constructs often provide methods for common infrastructure operations.

Example:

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

        processor = lambda_.Function(
            self,
            "DocumentProcessor",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.handler",
            code=lambda_.Code.from_asset("lambda"),
        )

        bucket.grant_read(processor)
```

`grant_read()` generates the IAM permissions needed for the Lambda function to read from the bucket.

This is preferable to manually constructing IAM policy statements for common access patterns.

### L2 Characteristics

| Characteristic | Description |
|---|---|
| Abstraction | Medium |
| CloudFormation mapping | Encapsulated |
| Configuration | Resource-oriented properties |
| Defaults | Sensible defaults where provided |
| Convenience methods | Commonly available |
| Control | High, with some implementation details abstracted |
| Boilerplate | Lower than L1 |

### Advantages

- Cleaner infrastructure definitions.
- Reduced configuration boilerplate.
- Resource-specific convenience methods.
- Easier integration between resources.
- Better maintainability.
- Faster development.

### Limitations

- Some CloudFormation properties may not be exposed.
- Defaults may not match organizational security requirements.
- Generated resources can be less obvious.
- Advanced customization may require accessing the underlying L1 resource.
- Higher-level methods can generate permissions or resources that require review.

### Accessing the Underlying L1 Resource

An L2 construct can expose its underlying L1 CloudFormation resource.

For an S3 bucket:

```python
bucket = s3.Bucket(
    self,
    "DocumentsBucket",
    versioned=True,
)

cfn_bucket = bucket.node.default_child

if not isinstance(cfn_bucket, s3.CfnBucket):
    raise TypeError("Expected an underlying CfnBucket")

cfn_bucket.add_property_override(
    "ObjectLockEnabled",
    True,
)
```

This approach allows additional CloudFormation configuration when the L2 API does not expose the required property.

Use property overrides carefully.

They can bypass validation or abstraction behavior provided by the L2 construct. Verify the synthesized CloudFormation template and deployment behavior.

### Production Considerations

For most infrastructure resources, L2 constructs should be the default choice.

However:

- Review security-related defaults.
- Explicitly configure encryption and public access.
- Understand generated IAM permissions.
- Inspect synthesized CloudFormation templates.
- Test resource replacement behavior.
- Avoid relying on defaults that can change between construct versions without reviewing upgrades.

### Common L2 Mistake

Assuming that an L2 construct automatically provides a production-secure configuration is unsafe.

For example, creating an S3 bucket does not automatically mean that all organizational requirements for encryption, public access, logging, retention, and access policies are satisfied.

Configure these requirements explicitly.

## L3 Constructs

### What Are L3 Constructs?

L3 constructs are high-level architectural patterns that combine multiple infrastructure resources into reusable solutions.

They are also known as CDK patterns.

Examples include:

- Application Load Balanced Fargate services.
- Queue-backed processing architectures.
- API Gateway and Lambda integrations.
- Static website hosting patterns.
- Load-balanced application architectures.

An L3 construct can create several resources and configure their relationships automatically.

### Why L3 Constructs Exist

Many AWS architectures repeatedly use the same combinations of services.

For example, a containerized web application commonly requires:

- VPC networking.
- ECS cluster.
- Fargate service.
- Application Load Balancer.
- Security groups.
- IAM roles.
- CloudWatch logging.

Defining all these resources individually for every application creates duplication.

L3 constructs package common architectures into reusable components.

### Creating an L3 Application Pattern

The following example uses an Application Load Balanced Fargate service.

```python
from aws_cdk import (
    Stack,
    aws_ec2 as ec2,
    aws_ecs as ecs,
    aws_ecs_patterns as ecs_patterns,
)
from constructs import Construct


class WebApplicationStack(Stack):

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
            "ApplicationService",
            cluster=cluster,
            desired_count=2,
            task_image_options=(
                ecs_patterns.ApplicationLoadBalancedTaskImageOptions(
                    image=ecs.ContainerImage.from_registry(
                        "public.ecr.aws/nginx/nginx:latest"
                    )
                )
            ),
        )
```

This pattern creates and connects multiple resources required for a load-balanced Fargate service.

The pattern reduces infrastructure boilerplate, but it does not remove the need to understand the resulting architecture.

For production deployments, use controlled container image versions, configure health checks, review networking, and define appropriate scaling and logging policies.

### L3 Characteristics

| Characteristic | Description |
|---|---|
| Abstraction | High |
| Resource composition | Multiple resources |
| Configuration | Architecture-oriented properties |
| Defaults | Pattern-specific defaults |
| Convenience | High |
| Control | Available through pattern properties and customization |
| Boilerplate | Significantly reduced |

### Advantages

- Reusable architecture patterns.
- Faster infrastructure development.
- Reduced duplication.
- Consistent resource integration.
- Simplified application infrastructure.
- Easier standardization across teams.

### Limitations

- Less direct control over underlying resources.
- Generated architecture can be complex.
- Pattern defaults may not match production requirements.
- Advanced customization can require access to child constructs.
- Changes in pattern versions may alter generated infrastructure.

### Production Considerations

Before adopting an L3 pattern:

- Inspect all resources it creates.
- Review generated IAM permissions.
- Understand networking and security group rules.
- Configure scaling and availability.
- Review logging and monitoring.
- Verify resource replacement behavior.
- Check whether the pattern supports required customization.
- Pin compatible CDK dependency versions.

### Common L3 Mistake

Using an L3 construct without understanding its generated resources can introduce unnecessary infrastructure or unexpected permissions.

For example, an application pattern may create networking, load balancing, and compute resources with defaults that are inappropriate for an existing production environment.

Use L3 constructs when their architecture matches the requirement. Otherwise, compose the required L2 constructs directly.

## Comparing L1, L2, and L3

### Functional Comparison

| Feature | L1 | L2 | L3 |
|---|---|---|---|
| Main abstraction | CloudFormation resource | AWS resource API | Architecture pattern |
| Resource count | Usually one | Usually one logical service/resource | Multiple resources |
| Configuration | Low-level properties | Resource-specific properties | Pattern-specific properties |
| Convenience methods | Limited | Commonly available | Pattern-level configuration |
| Control | Fine-grained | High | Depends on pattern |
| Boilerplate | High | Moderate | Low |
| Reusability | Resource definition | Resource abstraction | Architecture |
| Typical usage | Advanced customization | Normal resource creation | Repeated architecture |

### Example: Creating Infrastructure at Different Levels

Consider a requirement to create secure document storage.

**L1 approach:**

Create the S3 CloudFormation resource and configure its properties directly.

**L2 approach:**

Use `s3.Bucket` with versioning, encryption, SSL enforcement, and public access blocking.

**L3 approach:**

Create a reusable document-storage architecture that combines storage, access management, event notifications, processing, and monitoring.

The correct level depends on the scope of the infrastructure requirement.

## Building Custom Constructs

Custom constructs allow teams to encapsulate reusable infrastructure standards.

They are especially useful when multiple applications require consistent:

- Encryption.
- Logging.
- IAM permissions.
- Network configuration.
- Resource retention.
- Monitoring.
- Security controls.

A custom construct can wrap an existing L2 construct and expose a smaller, organization-specific API.

### Example: Secure S3 Bucket Construct

Project structure:

```text
aws-cdk-project/
│
├── app.py
│
├── constructs/
│   ├── __init__.py
│   └── secure_bucket.py
│
└── infrastructure/
    └── storage_stack.py
```

`constructs/secure_bucket.py`:

```python
from aws_cdk import (
    RemovalPolicy,
    aws_s3 as s3,
)
from constructs import Construct


class SecureBucket(Construct):

    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        *,
        versioned: bool = True,
        removal_policy: RemovalPolicy = RemovalPolicy.RETAIN,
    ) -> None:
        super().__init__(
            scope,
            construct_id,
        )

        self.bucket = s3.Bucket(
            self,
            "Bucket",
            versioned=versioned,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
            enforce_ssl=True,
            removal_policy=removal_policy,
        )
```

`infrastructure/storage_stack.py`:

```python
from aws_cdk import Stack
from constructs import Construct

from constructs.secure_bucket import SecureBucket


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

        document_storage = SecureBucket(
            self,
            "DocumentStorage",
            versioned=True,
        )

        self.documents_bucket = document_storage.bucket
```

The custom construct centralizes security configuration.

Applications can reuse the construct without duplicating the bucket configuration.

### Designing Reusable Constructs

A well-designed custom construct should:

- Expose only meaningful configuration.
- Provide secure defaults.
- Avoid unnecessary configuration options.
- Encapsulate related resources.
- Support testing.
- Document resource creation and permissions.
- Make important generated resources accessible when necessary.

Avoid creating a wrapper construct that merely renames an existing L2 construct without adding reusable behavior or organizational value.

## Accessing Child Constructs

L3 constructs and custom constructs can contain nested constructs.

Sometimes a developer needs to access an underlying resource to customize a property that is not exposed by the parent construct.

CDK provides construct-tree APIs for navigation.

Common APIs include:

| API | Purpose |
|---|---|
| `node.children` | Access direct child constructs |
| `node.find_child()` | Find a direct child by ID |
| `node.try_find_child()` | Find a child without raising an error when absent |
| `node.default_child` | Access the default child construct |
| `node.root` | Access the root construct |
| `node.path` | Access the construct path |

Example:

```python
bucket = s3.Bucket(
    self,
    "DocumentsBucket",
)

underlying_resource = bucket.node.default_child
```

The underlying resource is commonly an L1 construct.

However, relying on internal child IDs of third-party patterns can make applications fragile.

Prefer public properties and APIs. If child access is necessary, add tests that verify the expected construct structure.

## Choosing the Right Abstraction Level

Use the following decision process when designing infrastructure.

```mermaid
flowchart TD
    A[Infrastructure Requirement] --> B{Does an L3 Pattern Match?}
    B -->|Yes| C[Use L3 Pattern]
    B -->|No| D{Does an L2 Construct Support It?}
    D -->|Yes| E[Use L2 Construct]
    D -->|No| F[Use L1 Construct]
    C --> G[Review Generated Resources]
    E --> G
    F --> G
    G --> H[Add Custom Construct if Reuse Is Needed]
    H --> I[Test and Synthesize]
```

### Recommended Selection Strategy

| Requirement | Recommended approach |
|---|---|
| Standard S3 bucket | L2 |
| Custom CloudFormation resource property | L1 or L2 with a carefully reviewed override |
| Standard Lambda function | L2 |
| Complete load-balanced ECS service | L3 |
| Organization-wide secure bucket standard | Custom construct wrapping L2 |
| Complex architecture reused by multiple applications | Custom L3-style pattern |
| Resource without a suitable L2 construct | L1 |

The recommended approach is to use the highest-level abstraction that satisfies the requirements without hiding important operational behavior.

## Abstraction and CloudFormation Synthesis

All three construct levels ultimately contribute to the CloudFormation template generated by CDK.

Consider:

```python
bucket = s3.Bucket(
    self,
    "DocumentsBucket",
    versioned=True,
)
```

Although the developer uses an L2 construct, the synthesized template contains a CloudFormation resource.

Example simplified output:

```yaml
Resources:
  DocumentsBucket:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration:
        Status: Enabled
```

The actual synthesized template can include additional properties, metadata, policies, or supporting resources depending on the construct configuration and CDK version.

### Why Synthesis Review Matters

Synthesis allows engineers to verify what the abstractions actually generate.

Use:

```bash
cdk synth
```

Inspect the generated template for:

- Resource types.
- Resource properties.
- IAM policies.
- Security group rules.
- Dependencies.
- Outputs.
- Removal policies.
- Resource replacement implications.

Never assume that a short CDK definition necessarily generates a simple or minimal CloudFormation template.

## Testing Custom Constructs and Abstractions

Custom constructs should be tested independently from the stacks that use them.

This helps verify that security and configuration standards remain consistent.

Example test for the `SecureBucket` construct:

```python
import aws_cdk as cdk

from aws_cdk.assertions import Template
from constructs.secure_bucket import SecureBucket


def test_secure_bucket_configuration():
    app = cdk.App()
    stack = cdk.Stack(app, "TestStack")

    SecureBucket(
        stack,
        "Documents",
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
            "PublicAccessBlockConfiguration": {
                "BlockPublicAcls": True,
                "BlockPublicPolicy": True,
                "IgnorePublicAcls": True,
                "RestrictPublicBuckets": True,
            },
        },
    )
```

Run:

```bash
pytest -v
```

Additional tests should verify:

- Encryption configuration.
- SSL enforcement.
- Removal policy.
- Generated bucket policy.
- Resource count.
- Expected IAM permissions.

Testing a construct's synthesized output is especially valuable when the construct is reused across many applications.

## Performance and Maintainability Considerations

Construct abstraction levels affect code organization more than AWS runtime performance.

The deployed AWS resources determine runtime performance.

However, abstraction design can influence:

- Synthesis complexity.
- Template size.
- Construct-tree complexity.
- Deployment dependencies.
- Developer productivity.
- Maintenance effort.

### Avoid Excessive Abstraction

Creating custom constructs for every individual resource can produce unnecessary layers of indirection.

For example, wrapping a basic S3 bucket without adding security defaults, reusable behavior, or meaningful configuration provides limited value.

### Avoid Excessive L3 Usage

Large architectural patterns can hide important resource relationships.

Use L3 patterns when the complete architecture matches the requirement. Compose L2 constructs when more control is needed.

### Keep Constructs Focused

A reusable construct should have a clear responsibility.

For example:

- `SecureBucket`: Secure object storage.
- `QueueWithDlq`: Queue and dead-letter configuration.
- `ApplicationService`: Application compute and related infrastructure.
- `DatabaseMonitoring`: Database monitoring resources.

Avoid combining unrelated infrastructure responsibilities into a single large construct.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Using L1 for every resource | Developers assume low-level control is always preferable | Prefer L2 unless direct CloudFormation control is needed |
| Treating L2 as automatically production-ready | Higher-level APIs hide some configuration details | Explicitly configure security and operational requirements |
| Using L3 without reviewing generated resources | Patterns reduce visible infrastructure code | Inspect synthesized templates and resource relationships |
| Creating unnecessary custom constructs | Overengineering abstraction boundaries | Create constructs when they provide reusable value |
| Depending on internal child IDs | Developers access undocumented implementation details | Prefer public APIs and test necessary child access |
| Renaming constructs casually | Construct paths can influence logical IDs | Review CloudFormation changes before deployment |
| Using property overrides excessively | Missing L2 features encourage direct overrides | Consider L1 or a more suitable abstraction |
| Exposing every underlying resource | Makes abstractions difficult to evolve | Expose only resources and configuration needed by consumers |
| Ignoring generated IAM policies | Convenience methods can create permissions automatically | Inspect synthesized IAM policies |
| Assuming abstraction affects runtime performance | Confuses CDK synthesis with deployed service behavior | Evaluate the actual AWS resources and configuration |

## Senior-Level Engineering Considerations

### How should an organization standardize CDK abstractions?

A platform engineering team can publish reusable constructs that enforce organizational requirements.

For example, a standard storage construct may require:

- Encryption.
- Public access blocking.
- SSL enforcement.
- Versioning.
- Retention policy.
- Logging or audit integration.
- Approved lifecycle policies.

Application teams consume these constructs instead of independently implementing security configuration.

This reduces configuration drift and makes security requirements easier to test.

### How should custom constructs handle breaking changes?

Treat reusable constructs as software libraries.

Use:

- Semantic versioning.
- Automated unit tests.
- Explicit configuration defaults.
- Deprecation periods.
- Changelogs.
- Compatibility testing.
- Controlled dependency upgrades.

Changes to construct IDs, resource properties, or defaults can affect deployed infrastructure.

Review synthesized templates when upgrading construct libraries.

### How should teams decide between a custom L2-style construct and an L3 pattern?

Use a custom L2-style construct when the objective is to standardize an individual resource or a small group of tightly related resources.

Use an L3 pattern when the objective is to standardize an entire architecture or deployment topology.

For example:

| Requirement | Suitable abstraction |
|---|---|
| Standard encrypted S3 bucket | Custom L2-style construct |
| SQS queue with DLQ and alarms | Custom composite construct |
| API Gateway, Lambda, and DynamoDB architecture | L3-style pattern |
| Load-balanced ECS application | Existing L3 pattern or custom pattern |
| Reusable multi-service deployment architecture | Custom L3-style pattern |

The abstraction should reflect the responsibility and lifecycle of the infrastructure it represents.

## Key Takeaways

- L1 constructs provide direct CloudFormation resource control, L2 constructs provide resource-oriented APIs, and L3 constructs package reusable architectures.
- L2 constructs are generally the preferred starting point for individual AWS resources, while L1 and L3 are appropriate for specialized control and architectural reuse.
- Custom constructs help enforce consistent security, configuration, and operational standards across applications.
- Every abstraction ultimately contributes to CloudFormation templates, so synthesized infrastructure and generated IAM permissions must be reviewed.
- Choose abstraction boundaries based on reuse, ownership, lifecycle, and operational requirements rather than maximizing abstraction.