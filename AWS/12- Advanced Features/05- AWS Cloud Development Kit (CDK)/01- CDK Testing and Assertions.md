# 01- CDK Testing and Assertions

## Overview

AWS Cloud Development Kit (CDK) testing validates infrastructure definitions before they are synthesized and deployed to AWS. It helps detect configuration errors, security weaknesses, unintended resource changes, and architectural regressions during development and CI/CD execution.

CDK applications define infrastructure using programming languages such as Python, TypeScript, Java, and C#. Unlike traditional application tests, infrastructure tests must verify the AWS resources and relationships produced by the CDK application.

For example, a backend platform may define:

- An API Gateway REST API.
- AWS Lambda functions.
- An Amazon DynamoDB table.
- IAM roles and policies.
- SQS queues and dead-letter queues.
- CloudWatch log groups and alarms.
- VPC networking resources.

A successful CDK synthesis does not necessarily mean the infrastructure is correct. A template can be syntactically valid while containing overly permissive IAM policies, incorrect encryption settings, missing alarms, or unintended public access.

CDK testing provides a way to validate these requirements before deployment.

## CDK Testing Architecture

CDK provides an assertions library for inspecting synthesized CloudFormation templates.

The typical testing workflow is:

1. Instantiate the CDK application or stack.
2. Synthesize the stack into a CloudFormation template.
3. Load the synthesized template through the assertions library.
4. Assert expected resources, properties, and relationships.
5. Run tests in local development and CI/CD pipelines.

```mermaid
flowchart TD
    A[CDK Application] --> B[Instantiate Stack]
    B --> C[Synthesize CloudFormation Template]
    C --> D[CDK Assertions]
    D --> E[Resource Assertions]
    D --> F[Property Assertions]
    D --> G[Template-wide Assertions]
    E --> H[Test Results]
    F --> H
    G --> H
    H --> I{Tests Passed?}
    I -->|Yes| J[Continue CI/CD]
    I -->|No| K[Fail Pipeline]
```

Testing synthesized CloudFormation templates is important because the template represents the infrastructure that CDK intends to deploy.

## Types of CDK Tests

CDK testing generally involves several complementary testing approaches.

| Testing type | Purpose | Typical use |
|---|---|---|
| Fine-grained assertions | Validate specific resources and properties | Verify encryption, runtime, IAM permissions |
| Resource count assertions | Verify the expected number of resources | Ensure exactly one DynamoDB table exists |
| Template assertions | Validate broader CloudFormation template characteristics | Check resource types and outputs |
| Snapshot tests | Detect changes in synthesized templates | Identify unexpected infrastructure changes |
| Unit tests | Validate CDK constructs and application logic | Test custom construct behavior |
| Integration tests | Validate deployed infrastructure behavior | Verify API, Lambda, SQS, and database interactions |
| Policy validation | Detect security and compliance violations | Check IAM permissions and public access |

These approaches solve different problems. A robust CDK testing strategy combines focused assertions, snapshot tests where useful, and deployment-level integration tests.

## CDK Assertions Library

The CDK assertions library provides APIs for examining synthesized CloudFormation templates.

For Python CDK applications, the assertions library is available through:

```python
from aws_cdk import assertions
```

The most commonly used APIs include:

| API | Purpose |
|---|---|
| `Template.from_stack()` | Synthesizes a stack and creates a template assertion object |
| `has_resource_properties()` | Verifies that a resource contains expected properties |
| `has_resource()` | Verifies a resource with a specified type and properties |
| `resource_count_is()` | Checks the exact number of resources of a given type |
| `resource_properties_count_is()` | Checks the number of resources matching specified properties |
| `find_resources()` | Returns matching resources for further inspection |
| `to_json()` | Returns the synthesized template as a JSON-compatible structure |
| `all_resources()` | Creates an assertion matcher for all resources of a type |
| `any_resource()` | Creates an assertion matcher for at least one matching resource |

The assertions library supports partial matching, allowing tests to verify important properties without coupling every test to the complete synthesized template.

## Project Structure

A maintainable Python CDK project should separate infrastructure definitions from tests.

```text
cdk-backend-platform/
│
├── app.py
├── cdk.json
├── requirements.txt
│
├── infrastructure/
│   ├── __init__.py
│   ├── backend_stack.py
│   └── constructs/
│       ├── __init__.py
│       └── database.py
│
├── tests/
│   ├── __init__.py
│   ├── test_backend_stack.py
│   └── test_database_construct.py
│
└── README.md
```

Install the required dependencies:

```bash
pip install aws-cdk-lib constructs pytest
```

A typical `requirements.txt`:

```text
aws-cdk-lib
constructs
pytest
```

For reproducible builds, pin tested dependency versions and maintain them through a controlled dependency-update process.

## Building a Testable CDK Stack

Consider a backend service that requires:

- A Lambda function.
- A DynamoDB table.
- An IAM execution role.
- CloudWatch logging.

The following stack provides a practical foundation for testing.

### CDK Stack Implementation

File: `infrastructure/backend_stack.py`

```python
from aws_cdk import (
    Duration,
    Stack,
    aws_dynamodb as dynamodb,
    aws_iam as iam,
    aws_lambda as lambda_,
)
from constructs import Construct


class BackendStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        table = dynamodb.Table(
            self,
            "OrdersTable",
            partition_key=dynamodb.Attribute(
                name="order_id",
                type=dynamodb.AttributeType.STRING,
            ),
            billing_mode=dynamodb.BillingMode.PAY_PER_REQUEST,
            point_in_time_recovery=True,
            encryption=dynamodb.TableEncryption.AWS_MANAGED,
        )

        execution_role = iam.Role(
            self,
            "OrdersFunctionRole",
            assumed_by=iam.ServicePrincipal("lambda.amazonaws.com"),
        )

        execution_role.add_managed_policy(
            iam.ManagedPolicy.from_aws_managed_policy_name(
                "service-role/AWSLambdaBasicExecutionRole"
            )
        )

        table.grant_read_write_data(execution_role)

        orders_function = lambda_.Function(
            self,
            "OrdersFunction",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="app.handler",
            code=lambda_.Code.from_inline(
                "def handler(event, context):\n"
                "    return {'statusCode': 200}\n"
            ),
            role=execution_role,
            timeout=Duration.seconds(15),
            environment={
                "TABLE_NAME": table.table_name,
            },
        )
```

This stack creates a DynamoDB table and a Lambda function with a dedicated execution role.

The function receives permission to access the table through `grant_read_write_data()`. CDK translates this grant into the required CloudFormation IAM policy resources.

This relationship is important when testing because a permission grant may synthesize into a separate `AWS::IAM::Policy` resource rather than being embedded directly in the IAM role.

## Writing Fine-Grained Assertions

Fine-grained assertions validate specific infrastructure requirements.

They are generally the preferred starting point for CDK unit tests because they focus on behavior rather than the complete template representation.

### Test Setup

File: `tests/test_backend_stack.py`

```python
import aws_cdk as cdk
from aws_cdk import assertions

from infrastructure.backend_stack import BackendStack


def create_template():
    app = cdk.App()

    stack = BackendStack(
        app,
        "TestBackendStack",
        env=cdk.Environment(
            account="123456789012",
            region="ap-south-1",
        ),
    )

    return assertions.Template.from_stack(stack)
```

The helper creates a fresh CDK application and stack for each test invocation.

Using a fresh stack avoids accidental state sharing between tests.

### Assert Resource Existence

Use `has_resource_properties()` to verify that a resource exists with specific properties.

```python
def test_dynamodb_table_configuration():
    template = create_template()

    template.has_resource_properties(
        "AWS::DynamoDB::Table",
        {
            "BillingMode": "PAY_PER_REQUEST",
            "PointInTimeRecoverySpecification": {
                "PointInTimeRecoveryEnabled": True,
            },
        },
    )
```

This test verifies that the DynamoDB table uses on-demand billing and point-in-time recovery.

It does not require the complete resource definition to match.

### Assert Resource Count

Use `resource_count_is()` to verify the number of resources.

```python
def test_exactly_one_dynamodb_table():
    template = create_template()

    template.resource_count_is(
        "AWS::DynamoDB::Table",
        1,
    )
```

This is useful when a stack must contain a fixed number of resources.

Be careful with exact counts when constructs intentionally create additional resources as the architecture evolves.

### Assert Lambda Configuration

```python
def test_lambda_configuration():
    template = create_template()

    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Runtime": "python3.12",
            "Handler": "app.handler",
            "Timeout": 15,
        },
    )
```

This test protects runtime, handler, and timeout requirements.

### Assert Lambda Environment Variables

```python
def test_lambda_environment_configuration():
    template = create_template()

    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": {
                "Variables": {
                    "TABLE_NAME": assertions.Match.any_value(),
                },
            },
        },
    )
```

The table name is represented through a CloudFormation reference. It should not be assumed to be a literal string in the synthesized template.

`Match.any_value()` verifies that a value exists without coupling the test to a generated logical ID.

For stricter validation, inspect the synthesized expression and verify that it references the expected DynamoDB resource.

## Matching CloudFormation Properties

CDK assertions provide matchers for flexible template validation.

Common matchers include:

| Matcher | Purpose |
|---|---|
| `Match.any_value()` | Matches any defined value |
| `Match.absent()` | Verifies that a property is absent |
| `Match.object_like()` | Matches an object containing specified properties |
| `Match.array_with()` | Matches an array containing expected elements |
| `Match.exact()` | Requires an exact match |
| `Match.string_like_regexp()` | Matches a string against a regular expression |

### Partial Object Matching

Use `Match.object_like()` when only selected properties matter.

```python
def test_lambda_runtime_and_timeout():
    template = create_template()

    template.has_resource_properties(
        "AWS::Lambda::Function",
        assertions.Match.object_like(
            {
                "Runtime": "python3.12",
                "Timeout": 15,
            }
        ),
    )
```

This allows unrelated properties to change without breaking the test.

### Exact Object Matching

Use `Match.exact()` when the complete object must match.

```python
def test_lambda_environment_exact_values():
    template = create_template()

    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": assertions.Match.exact(
                {
                    "Variables": {
                        "TABLE_NAME": assertions.Match.any_value(),
                    }
                }
            )
        },
    )
```

Exact matching is useful for security-sensitive or tightly controlled configuration objects, but it can make tests brittle when CDK adds or modifies synthesized properties.

### Verify Absent Properties

Absence assertions are useful for security requirements.

```python
def test_lambda_does_not_use_inline_code_for_external_secrets():
    template = create_template()

    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": {
                "Variables": assertions.Match.absent(),
            },
        },
    )
```

This particular assertion is appropriate only when the Lambda is expected to have no environment variables at all. For a more targeted security requirement, inspect the expected variable structure and assert that a prohibited variable is absent.

For example, a test should verify that a database password is not injected as a literal environment variable when the design requires runtime secret retrieval.

## Testing IAM Permissions

IAM permissions are among the most important infrastructure properties to test.

An application can function correctly while having excessive permissions. Infrastructure tests should verify both required access and the absence of dangerous access patterns.

The example stack grants read/write access to the DynamoDB table.

CDK may synthesize the grant into an IAM policy resource.

### Verify Required Permissions

```python
def test_lambda_has_dynamodb_permissions():
    template = create_template()

    template.has_resource_properties(
        "AWS::IAM::Policy",
        {
            "PolicyDocument": {
                "Statement": assertions.Match.array_with(
                    [
                        assertions.Match.object_like(
                            {
                                "Effect": "Allow",
                                "Action": assertions.Match.array_with(
                                    [
                                        "dynamodb:GetItem",
                                        "dynamodb:PutItem",
                                    ]
                                ),
                            }
                        )
                    ]
                )
            }
        },
    )
```

The exact synthesized actions depend on the grant method and CDK version. Inspect the synthesized template when writing strict permission assertions.

### Verify No Wildcard Resource Access

A security test can inspect IAM policies and reject unrestricted resource access.

```python
def test_iam_policies_do_not_use_wildcard_resources():
    template = create_template()

    policies = template.find_resources("AWS::IAM::Policy")

    for logical_id, resource in policies.items():
        statements = resource["Properties"]["PolicyDocument"]["Statement"]

        for statement in statements:
            if statement.get("Effect") == "Allow":
                assert statement.get("Resource") != "*", (
                    f"Wildcard resource found in policy {logical_id}"
                )
```

This is a simplified policy check. Some AWS actions require `"Resource": "*"`, and some permissions are represented using CloudFormation intrinsic functions.

A production policy validator should distinguish between actions that support resource-level permissions and actions that require wildcard resources.

Also inspect inline policies attached through other resource types and managed policies referenced by ARN.

## Testing Resource Dependencies and Relationships

Infrastructure correctness depends on relationships between resources, not only their individual properties.

Examples include:

- Lambda functions referencing the correct DynamoDB table.
- Lambda execution roles receiving the required permissions.
- Event source mappings connecting queues to functions.
- API Gateway integrations referencing the intended Lambda function.
- Security groups allowing only required traffic.

### Verify Resource References

The synthesized template may contain CloudFormation intrinsic functions such as:

- `Ref`
- `Fn::GetAtt`
- `Fn::Join`
- `Fn::Sub`

For example, a Lambda environment variable referencing a DynamoDB table may look like:

```json
{
  "Environment": {
    "Variables": {
      "TABLE_NAME": {
        "Ref": "OrdersTableResource"
      }
    }
  }
}
```

The logical ID is generated by CDK and should not be hardcoded unless the test deliberately controls it.

Use the assertion library to verify relationships where possible. For more complex relationships, inspect `template.to_json()` and assert the relevant intrinsic function structure.

```python
def test_lambda_references_dynamodb_table():
    template = create_template()

    resources = template.to_json()["Resources"]

    table_ids = [
        logical_id
        for logical_id, resource in resources.items()
        if resource["Type"] == "AWS::DynamoDB::Table"
    ]

    lambda_resources = [
        resource
        for resource in resources.values()
        if resource["Type"] == "AWS::Lambda::Function"
    ]

    assert len(table_ids) == 1
    assert len(lambda_resources) == 1

    table_reference = lambda_resources[0]["Properties"]["Environment"][
        "Variables"
    ]["TABLE_NAME"]

    assert table_reference == {"Ref": table_ids[0]}
```

This test verifies the relationship without depending on a specific generated logical ID.

## Testing Multiple Resources

A production backend stack often contains several resources of the same type.

For example, an event-driven backend may define multiple SQS queues.

Use `has_resource_properties()` and `resource_properties_count_is()` to validate specific resource configurations.

```python
def test_queue_configuration(template):
    template.has_resource_properties(
        "AWS::SQS::Queue",
        {
            "VisibilityTimeout": 60,
            "MessageRetentionPeriod": 1209600,
        },
    )
```

For a queue with a dead-letter queue, test both the main queue's redrive policy and the DLQ configuration.

```python
def test_dead_letter_queue_configuration(template):
    template.has_resource_properties(
        "AWS::SQS::Queue",
        {
            "RedrivePolicy": {
                "deadLetterTargetArn": assertions.Match.any_value(),
                "maxReceiveCount": 5,
            },
        },
    )
```

CloudFormation property names and casing must match the synthesized template, not necessarily the CDK Python API property names.

For example, CDK's `max_receive_count` becomes `maxReceiveCount` in the CloudFormation `RedrivePolicy`.

## Snapshot Testing

Snapshot testing compares the synthesized CloudFormation template against a previously stored snapshot.

It is useful for detecting broad infrastructure changes that may not be covered by individual assertions.

With pytest, snapshot testing can be implemented using a plugin such as `syrupy`.

Install:

```bash
pip install syrupy
```

Example:

```python
import aws_cdk as cdk
from aws_cdk import assertions


def test_backend_stack_snapshot(snapshot):
    app = cdk.App()

    stack = BackendStack(
        app,
        "TestBackendStack",
    )

    template = assertions.Template.from_stack(stack)

    assert template.to_json() == snapshot
```

The first execution creates a snapshot. Later executions compare the synthesized template with the stored baseline.

Update snapshots deliberately after reviewing the infrastructure changes.

### Advantages

- Detects unexpected changes across the entire template.
- Provides broad regression coverage.
- Useful for large stacks with many generated resources.
- Helps identify changes caused by CDK upgrades.

### Limitations

- Snapshots can become large and difficult to review.
- Generated logical IDs and metadata may change.
- Tests may fail because of harmless synthesis differences.
- A snapshot does not explain whether a change is secure or architecturally correct.

Snapshot tests should complement semantic assertions rather than replace them.

## Testing Custom Constructs

Custom constructs encapsulate reusable infrastructure patterns.

For example, an organization may define a reusable construct that creates a secure DynamoDB table with:

- Encryption.
- Point-in-time recovery.
- Retention settings.
- Removal policies.
- Standard tags.

Testing custom constructs ensures that security and operational defaults are consistently applied.

Example construct:

```python
from aws_cdk import (
    RemovalPolicy,
    aws_dynamodb as dynamodb,
)
from constructs import Construct


class SecureTable(Construct):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
    ) -> None:
        super().__init__(scope, construct_id)

        self.table = dynamodb.Table(
            self,
            "Table",
            partition_key=dynamodb.Attribute(
                name="id",
                type=dynamodb.AttributeType.STRING,
            ),
            billing_mode=dynamodb.BillingMode.PAY_PER_REQUEST,
            encryption=dynamodb.TableEncryption.AWS_MANAGED,
            point_in_time_recovery=True,
            removal_policy=RemovalPolicy.RETAIN,
        )
```

Test the construct independently:

```python
import aws_cdk as cdk
from aws_cdk import assertions

from infrastructure.constructs.database import SecureTable


def test_secure_table_defaults():
    app = cdk.App()
    stack = cdk.Stack(app, "TestStack")

    SecureTable(stack, "Orders")

    template = assertions.Template.from_stack(stack)

    template.resource_count_is(
        "AWS::DynamoDB::Table",
        1,
    )

    template.has_resource_properties(
        "AWS::DynamoDB::Table",
        {
            "BillingMode": "PAY_PER_REQUEST",
            "PointInTimeRecoverySpecification": {
                "PointInTimeRecoveryEnabled": True,
            },
        },
    )

    template.has_resource(
        "AWS::DynamoDB::Table",
        {
            "DeletionPolicy": "Retain",
        },
    )
```

The exact synthesized deletion-policy representation should be checked against the CDK version and template output used by the project.

Testing reusable constructs independently reduces duplication and helps enforce infrastructure standards across multiple stacks.

## Testing CloudFormation Outputs and Parameters

CDK stacks can define CloudFormation outputs and parameters.

These should be tested when they form part of a deployment contract.

Example output:

```python
from aws_cdk import CfnOutput

CfnOutput(
    self,
    "OrdersTableName",
    value=table.table_name,
    description="Name of the orders table",
)
```

Test the output:

```python
def test_orders_table_output():
    template = create_template()

    template.has_output(
        "OrdersTableName",
        {
            "Description": "Name of the orders table",
            "Value": assertions.Match.any_value(),
        },
    )
```

Output assertions are useful when deployment pipelines, operational scripts, or dependent stacks consume exported values.

Avoid exposing credentials or sensitive configuration through CloudFormation outputs.

## Testing Security and Compliance Requirements

Infrastructure tests should encode security requirements as executable assertions.

Examples include:

- S3 buckets must block public access.
- DynamoDB tables must have encryption enabled.
- Lambda functions must use supported runtimes.
- IAM policies must avoid unnecessary wildcard access.
- Security groups must not expose administrative ports publicly.
- CloudWatch log groups must have an explicit retention period.
- SQS queues must use encryption where required.
- Production databases must have backup and recovery controls.

Example S3 public access assertion:

```python
def test_s3_bucket_blocks_public_access(template):
    template.has_resource_properties(
        "AWS::S3::Bucket",
        {
            "PublicAccessBlockConfiguration": {
                "BlockPublicAcls": True,
                "BlockPublicPolicy": True,
                "IgnorePublicAcls": True,
                "RestrictPublicBuckets": True,
            },
        },
    )
```

Example Lambda log retention assertion:

```python
def test_lambda_log_group_has_retention(template):
    template.has_resource_properties(
        "AWS::Logs::LogGroup",
        {
            "RetentionInDays": 30,
        },
    )
```

These assertions are examples of policy-as-code: infrastructure requirements become repeatable automated checks.

For broader security validation, combine CDK assertions with tools such as:

- AWS CDK policy validation plugins.
- cdk-nag.
- Checkov.
- CloudFormation Guard.
- AWS Config.
- IAM Access Analyzer.

Each tool operates at a different stage and provides different coverage.

## CDK-Nag Integration

`cdk-nag` is a CDK validation tool that evaluates infrastructure against security and compliance rules.

It can detect issues such as:

- Broad IAM permissions.
- Missing encryption.
- Public resource exposure.
- Missing logging configuration.
- Inadequate security controls.

Install the Python package:

```bash
pip install cdk-nag
```

Add a policy pack to the CDK application:

```python
import aws_cdk as cdk
from cdk_nag import AwsSolutionsChecks


app = cdk.App()

stack = BackendStack(
    app,
    "BackendStack",
)

cdk.Aspects.of(app).add(AwsSolutionsChecks())

app.synth()
```

The policy pack evaluates constructs during synthesis.

Some findings may require explicit suppressions. Suppressions should include a meaningful explanation and should be reviewed as part of the security process.

Do not suppress findings merely to make the pipeline pass.

Example suppression:

```python
from cdk_nag import NagSuppressions

NagSuppressions.add_stack_suppressions(
    stack,
    [
        {
            "id": "AwsSolutions-IAM5",
            "reason": (
                "Wildcard resource access is required by this specific "
                "AWS action and has been reviewed."
            ),
        }
    ],
)
```

The suppression identifier must correspond to an actual finding. Prefer resource-level suppressions when only one resource requires an exception.

## Testing Environment-Specific Configuration

Production infrastructure frequently differs from development and staging infrastructure.

Examples include:

- Different AWS accounts and Regions.
- Different database capacities.
- Different retention periods.
- Different logging levels.
- Different network configurations.
- Different encryption keys.

Tests should verify environment-dependent behavior explicitly.

A useful design is to pass configuration into the stack through typed properties rather than embedding environment assumptions throughout construct definitions.

Example:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class BackendConfig:
    environment: str
    log_retention_days: int
    enable_point_in_time_recovery: bool
```

The stack can consume this configuration and tests can instantiate it with different values.

```python
def test_production_configuration():
    config = BackendConfig(
        environment="production",
        log_retention_days=90,
        enable_point_in_time_recovery=True,
    )

    assert config.environment == "production"
    assert config.log_retention_days == 90
    assert config.enable_point_in_time_recovery is True
```

The actual infrastructure tests should verify that these configuration values are reflected in the synthesized CloudFormation template.

Avoid testing only the configuration object. The important requirement is that the resulting infrastructure has the expected properties.

## Integration Testing Deployed Infrastructure

Unit tests validate synthesized templates. They do not prove that deployed resources behave correctly.

Integration tests validate actual AWS resources and service interactions.

For example, an event-driven backend may require verification that:

1. An API request reaches API Gateway.
2. API Gateway invokes the intended Lambda function.
3. Lambda writes a record to DynamoDB.
4. An SQS message is delivered to a consumer.
5. The consumer processes the message successfully.

```mermaid
sequenceDiagram
    participant Test as Integration Test
    participant API as API Gateway
    participant Lambda as Lambda
    participant DB as DynamoDB
    participant Queue as SQS

    Test->>API: Submit order request
    API->>Lambda: Invoke handler
    Lambda->>DB: Store order
    Lambda->>Queue: Publish event
    Test->>DB: Verify stored order
    Test->>Queue: Verify event delivery
    Test-->>Test: Assert expected behavior
```

Integration tests should run against an isolated AWS environment or dedicated test account.

Important practices:

- Use unique resource names or isolated stacks.
- Avoid sharing mutable test data between parallel test runs.
- Clean up temporary resources.
- Use bounded retries for eventually consistent operations.
- Avoid hardcoded production credentials.
- Track test-created resources to prevent unexpected costs.
- Test failure paths, not only successful requests.

Integration tests are more expensive and slower than unit tests. Run them selectively after fast synthesis and assertion tests pass.

## CDK Testing in CI/CD

Infrastructure tests should execute automatically before deployment.

A typical pipeline contains:

1. Dependency installation.
2. Static analysis and formatting checks.
3. Unit tests.
4. CDK synthesis.
5. Security and compliance validation.
6. CloudFormation template review.
7. Integration tests where applicable.
8. Deployment approval and deployment.

```mermaid
flowchart TD
    A[Git Commit or Pull Request] --> B[Install Dependencies]
    B --> C[Lint and Type Checks]
    C --> D[Run Pytest]
    D --> E[CDK Synthesis]
    E --> F[Security Validation]
    F --> G[Review CloudFormation Diff]
    G --> H{All Checks Passed?}
    H -->|No| I[Fail Pipeline]
    H -->|Yes| J[Deployment Approval]
    J --> K[Deploy CDK Stack]
    K --> L[Post-Deployment Tests]
```

### GitHub Actions Example

File: `.github/workflows/cdk-tests.yml`

```yaml
name: CDK Tests

on:
  pull_request:
    paths:
      - "infrastructure/**"
      - "tests/**"
      - "app.py"
      - "requirements.txt"
      - "cdk.json"
      - ".github/workflows/cdk-tests.yml"

  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: |
          pytest -v

      - name: Synthesize CDK application
        run: |
          cdk synth
```

Pin GitHub Actions to reviewed versions or immutable commit SHAs according to organizational supply-chain policy.

If the workflow only synthesizes templates and runs unit tests, it generally does not need deployment credentials. Keep AWS credentials out of test jobs unless a specific test requires access to AWS.

For deployment jobs, use GitHub Actions OIDC federation with an appropriately restricted AWS IAM role instead of long-lived access keys.

## Running CDK Tests Locally

Run all tests:

```bash
pytest
```

Run a specific test file:

```bash
pytest tests/test_backend_stack.py
```

Run a single test:

```bash
pytest tests/test_backend_stack.py::test_dynamodb_table_configuration
```

Run with verbose output:

```bash
pytest -v
```

Run with coverage:

```bash
pip install pytest-cov
pytest --cov=infrastructure --cov-report=term-missing
```

Synthesize the CDK application:

```bash
cdk synth
```

Generate a CloudFormation diff against the deployed stack:

```bash
cdk diff
```

`cdk diff` is useful for reviewing deployment changes, but it is not a substitute for assertions or security validation.

## Testing Strategy and Best Practices

A mature CDK testing strategy should balance test coverage, maintainability, and execution speed.

| Layer | Validation target | Execution frequency |
|---|---|---|
| Unit tests | Custom construct logic and configuration | Every commit |
| Fine-grained assertions | Resource properties and security requirements | Every commit |
| Snapshot tests | Broad template regressions | Every commit or controlled validation |
| Synthesis validation | CloudFormation template generation | Every commit |
| Policy validation | Security and compliance requirements | Every commit |
| Integration tests | Actual AWS service behavior | Pull request or deployment stage |
| Post-deployment tests | Deployed application and infrastructure behavior | After deployment |

### Prefer Semantic Assertions

Test the infrastructure requirement rather than generated logical IDs or unrelated template metadata.

For example, verify that a Lambda function has the expected runtime and timeout rather than asserting the entire resource JSON.

### Test Security Boundaries Explicitly

Do not rely only on successful resource creation.

Verify:

- Required IAM permissions exist.
- Unnecessary wildcard access is absent.
- Sensitive resources use encryption.
- Public access is disabled where required.
- Logging and retention policies are configured.
- Network access follows the intended architecture.

### Keep Tests Independent

Each test should create its own application and stack or use a carefully controlled shared fixture.

Avoid modifying synthesized templates inside tests because it can create order-dependent behavior.

### Avoid Excessive Snapshot Testing

Snapshots are useful for broad regression detection but should not be the only validation mechanism.

Use explicit assertions for requirements that matter to security, reliability, and cost.

### Validate CloudFormation-Level Behavior

CDK constructs are abstractions. A high-level method can generate multiple CloudFormation resources.

Always inspect synthesized output when testing complex permissions, dependencies, encryption, or resource policies.

### Test Failure Scenarios

For deployed systems, include scenarios such as:

- Lambda execution role denied access to DynamoDB.
- SQS messages exceeding the maximum receive count.
- API Gateway integration failures.
- Missing environment configuration.
- KMS decryption failures.
- Resource access denied by a bucket policy.

Infrastructure tests should verify that the deployed architecture handles these failures according to the intended design.

## Common Mistakes and Pitfalls

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Testing only successful synthesis | Valid templates can still contain insecure configuration | Add resource and security assertions |
| Asserting complete resource definitions unnecessarily | Tests become brittle when unrelated properties change | Prefer partial semantic matching |
| Hardcoding generated logical IDs | Logical IDs can change when construct paths change | Discover resources by type and properties |
| Assuming IAM grants appear on the role | CDK may create separate IAM policy resources | Inspect synthesized CloudFormation |
| Testing only CDK constructs | Does not validate actual AWS service behavior | Add integration tests |
| Treating snapshots as security validation | A snapshot can preserve insecure infrastructure | Add explicit security assertions and policy checks |
| Ignoring intrinsic functions | CloudFormation references are not always literal values | Assert `Ref`, `Fn::GetAtt`, and other expressions where appropriate |
| Overusing exact matching | Harmless template changes can break tests | Use exact matching only when required |
| Suppressing every cdk-nag finding | Weakens automated security validation | Require reviewed, justified suppressions |
| Running integration tests against shared resources | Parallel tests can interfere with each other | Use isolated environments and unique resources |
| Giving test jobs unnecessary AWS credentials | Increases CI/CD compromise impact | Keep unit-test jobs credential-free |

## Key Takeaways

- CDK assertions validate synthesized CloudFormation templates and should be part of every infrastructure CI/CD pipeline.
- Fine-grained assertions are best for testing resource properties, IAM permissions, encryption, and security requirements.
- Snapshot tests detect broad template changes but should complement semantic assertions rather than replace them.
- Integration tests are necessary to validate actual AWS service behavior because synthesis alone cannot prove runtime correctness.
- Production CDK testing should combine unit tests, security validation, synthesis, deployment review, and post-deployment verification.