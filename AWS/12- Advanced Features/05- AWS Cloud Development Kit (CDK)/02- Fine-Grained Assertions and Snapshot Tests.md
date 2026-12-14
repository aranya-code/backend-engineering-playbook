# 02- Fine-Grained Assertions and Snapshot Tests

## Overview

AWS CDK testing validates infrastructure through the CloudFormation templates generated during synthesis. Two important testing techniques are **fine-grained assertions** and **snapshot testing**.

They serve different purposes:

- **Fine-grained assertions** verify specific infrastructure requirements, such as Lambda runtime, DynamoDB encryption, IAM permissions, and SQS configuration.
- **Snapshot tests** compare the synthesized CloudFormation template against a previously captured baseline to detect unexpected infrastructure changes.

Fine-grained assertions focus on intended behavior. Snapshot tests provide broad regression detection.

A production CDK test suite should use both selectively. Relying exclusively on snapshots can preserve insecure configurations, while relying exclusively on individual assertions may miss unrelated template changes.

## Fine-Grained Assertions

Fine-grained assertions validate selected resources, properties, and relationships in a synthesized CloudFormation template.

They are useful when infrastructure requirements must remain stable even as unrelated implementation details evolve.

For example, a backend service may require:

- Lambda functions to use an approved runtime.
- DynamoDB tables to enable point-in-time recovery.
- S3 buckets to block public access.
- SQS queues to use encryption.
- IAM policies to grant only required permissions.
- CloudWatch log groups to have an explicit retention period.

These requirements can be expressed as automated tests.

### How Fine-Grained Assertions Work

The testing process is:

1. Instantiate the CDK application.
2. Create the stack and its constructs.
3. Synthesize the stack into a CloudFormation template.
4. Load the template using `Template.from_stack()`.
5. Match resources and properties using assertion APIs.
6. Fail the test when the expected infrastructure is not present.

```mermaid
flowchart TD
    A[CDK Stack] --> B[CloudFormation Synthesis]
    B --> C[Template.from_stack]
    C --> D[Find Resource]
    D --> E[Match Properties]
    E --> F{Assertion Passed?}
    F -->|Yes| G[Test Passed]
    F -->|No| H[Test Failed]
```

### Test Project Structure

A typical Python CDK project:

```text
backend-platform/
│
├── app.py
├── cdk.json
├── requirements.txt
│
├── infrastructure/
│   ├── __init__.py
│   └── backend_stack.py
│
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_resources.py
    ├── test_security.py
    └── test_snapshot.py
```

Install dependencies:

```bash
pip install aws-cdk-lib constructs pytest
```

### Shared Test Fixture

File: `tests/conftest.py`

```python
import aws_cdk as cdk
import pytest
from aws_cdk import assertions

from infrastructure.backend_stack import BackendStack


@pytest.fixture
def template():
    app = cdk.App()

    stack = BackendStack(
        app,
        "TestBackendStack",
    )

    return assertions.Template.from_stack(stack)
```

The fixture creates a fresh stack for each test that requests it.

This avoids shared mutable state and keeps tests independent.

For tests requiring environment-specific synthesis, pass an explicit `cdk.Environment` to the stack.

## Assertion APIs

The CDK assertions library provides several APIs for matching synthesized CloudFormation resources.

| API | Purpose |
|---|---|
| `has_resource()` | Asserts that a resource exists with matching properties and attributes. |
| `has_resource_properties()` | Asserts that a resource has matching properties. |
| `resource_count_is()` | Checks the exact number of resources of a given type. |
| `resource_properties_count_is()` | Checks the number of resources matching specified properties. |
| `find_resources()` | Returns resources matching a CloudFormation resource type. |
| `all_resources()` | Creates a matcher requiring all resources of a type to satisfy a condition. |
| `any_resource()` | Creates a matcher requiring at least one resource of a type to satisfy a condition. |
| `has_output()` | Asserts that a CloudFormation output exists with matching properties. |
| `has_parameter()` | Asserts that a CloudFormation parameter exists with matching properties. |
| `to_json()` | Returns the synthesized template as a Python dictionary. |

These APIs allow tests to focus on meaningful infrastructure properties instead of generated template details.

## Matching Strategies

The assertions library provides matching strategies that determine how expected properties are compared with actual template values.

### Partial Matching

Partial matching verifies selected properties while allowing additional properties to exist.

This is useful when only a subset of a resource configuration represents an architectural requirement.

```python
def test_lambda_configuration(template):
    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Runtime": "python3.12",
            "Timeout": 30,
        },
    )
```

The assertion verifies the runtime and timeout without requiring every Lambda property to be specified.

Partial matching is generally preferable for maintainable infrastructure tests.

### Exact Matching

Exact matching requires the matched structure to contain exactly the expected properties.

```python
from aws_cdk import assertions


def test_lambda_environment(template):
    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": assertions.Match.exact(
                {
                    "Variables": {
                        "APP_ENV": "production",
                    }
                }
            )
        },
    )
```

Use exact matching when additional properties would violate an explicit requirement.

For example, an environment configuration may be intentionally restricted to a known set of variables.

Exact matching can become brittle when CDK or application changes introduce additional properties that do not affect the requirement being tested.

### Object Matching

`Match.object_like()` verifies selected keys in a JSON object.

```python
def test_dynamodb_configuration(template):
    template.has_resource_properties(
        "AWS::DynamoDB::Table",
        assertions.Match.object_like(
            {
                "BillingMode": "PAY_PER_REQUEST",
                "PointInTimeRecoverySpecification": {
                    "PointInTimeRecoveryEnabled": True,
                },
            }
        ),
    )
```

Use object matching when the expected configuration is a subset of a larger resource definition.

### Array Matching

`Match.array_with()` verifies that an array contains elements matching the supplied patterns.

This is useful for:

- IAM policy statements.
- Security group ingress rules.
- Lambda environment configuration where represented as arrays.
- Event source mappings and other array-based properties.

Example:

```python
def test_iam_policy_contains_dynamodb_actions(template):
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

The matcher verifies that the expected statement and actions exist without requiring the entire policy document to match.

### Any Value Matching

`Match.any_value()` verifies that a property has a value without requiring a specific literal value.

This is useful for CloudFormation-generated references.

```python
def test_lambda_has_table_environment_variable(template):
    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": {
                "Variables": {
                    "TABLE_NAME": assertions.Match.any_value(),
                }
            }
        },
    )
```

The synthesized table name may be represented by a CloudFormation intrinsic function rather than a literal string.

### Absent Property Matching

`Match.absent()` verifies that a property does not exist.

This is useful for validating security boundaries and preventing unwanted configuration.

```python
def test_lambda_does_not_have_password_environment_variable(template):
    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Environment": {
                "Variables": {
                    "DATABASE_PASSWORD": assertions.Match.absent(),
                }
            }
        },
    )
```

This test is appropriate when the application is designed to retrieve its database password at runtime rather than inject it as a literal environment variable.

## Testing Resource Properties

Fine-grained assertions should validate properties that have operational or security implications.

### Lambda Runtime and Timeout

```python
def test_lambda_runtime_and_timeout(template):
    template.has_resource_properties(
        "AWS::Lambda::Function",
        {
            "Runtime": "python3.12",
            "Timeout": 30,
            "MemorySize": 512,
        },
    )
```

This protects runtime compatibility and execution resource requirements.

### DynamoDB Encryption and Recovery

```python
def test_dynamodb_recovery_configuration(template):
    template.has_resource_properties(
        "AWS::DynamoDB::Table",
        {
            "PointInTimeRecoverySpecification": {
                "PointInTimeRecoveryEnabled": True,
            },
        },
    )
```

For encryption requirements, assert the relevant `SSESpecification` or other synthesized encryption properties based on the selected CDK table configuration.

Do not assume that every encryption configuration produces the same CloudFormation representation.

### S3 Public Access Protection

```python
def test_s3_public_access_block(template):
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

This verifies the public-access-block configuration for the bucket.

It does not independently prove that every possible access path is private. Bucket policies, access points, identity policies, and other access mechanisms must also be evaluated.

### CloudWatch Log Retention

```python
def test_log_group_retention(template):
    template.has_resource_properties(
        "AWS::Logs::LogGroup",
        {
            "RetentionInDays": 30,
        },
    )
```

Explicit retention prevents application logs from accumulating indefinitely under an unintended retention policy.

### SQS Dead-Letter Queue Configuration

```python
def test_sqs_redrive_policy(template):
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

The assertion checks that the queue has a redrive policy with the expected receive threshold.

A complete test should also verify that the dead-letter queue exists and has the intended retention, encryption, and access configuration.

## Testing Resource Counts

Resource count assertions protect architectural assumptions.

Example:

```python
def test_stack_resource_counts(template):
    template.resource_count_is(
        "AWS::Lambda::Function",
        2,
    )

    template.resource_count_is(
        "AWS::DynamoDB::Table",
        1,
    )

    template.resource_count_is(
        "AWS::SQS::Queue",
        2,
    )
```

Use exact resource counts when the architecture requires a fixed number of resources.

For reusable constructs or stacks that evolve frequently, exact counts may create unnecessary maintenance. Prefer property-based assertions when the number of resources is not itself a requirement.

### Count Resources Matching Properties

`resource_properties_count_is()` checks how many resources match a particular property pattern.

```python
def test_expected_lambda_runtime_count(template):
    template.resource_properties_count_is(
        "AWS::Lambda::Function",
        {
            "Runtime": "python3.12",
        },
        2,
    )
```

This verifies that two Lambda functions use the specified runtime.

## Testing IAM Policies

IAM assertions require special attention because CDK grants may synthesize into separate policy resources.

A construct that grants DynamoDB access to a Lambda role may generate:

- An IAM role.
- An IAM policy.
- A policy attachment or managed-policy reference.

Do not assume that every permission is represented directly inside the role resource.

### Verify Required Permissions

```python
def test_dynamodb_read_permission(template):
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

The exact actions depend on the CDK grant method. Inspect the synthesized policy before writing assertions that assume a specific action list.

### Verify Resource-Level Restrictions

A production application should normally access only the resources it requires.

A simple policy inspection test can detect literal wildcard resources:

```python
def test_iam_policies_avoid_wildcard_resources(template):
    resources = template.to_json()["Resources"]

    for logical_id, resource in resources.items():
        if resource["Type"] != "AWS::IAM::Policy":
            continue

        statements = resource["Properties"]["PolicyDocument"]["Statement"]

        for statement in statements:
            if statement.get("Effect") == "Allow":
                assert statement.get("Resource") != "*", (
                    f"Wildcard resource found in {logical_id}"
                )
```

This is only a basic check. It does not evaluate intrinsic functions, managed policies, resource policies, or whether a particular AWS action requires `"Resource": "*"`.

For comprehensive IAM validation, use dedicated policy analysis tools and action-aware rules.

## Inspecting Synthesized Templates

Sometimes a high-level assertion is insufficient.

For complex infrastructure, inspect the synthesized template directly.

```python
def test_template_contains_expected_resources(template):
    resources = template.to_json()["Resources"]

    resource_types = [
        resource["Type"]
        for resource in resources.values()
    ]

    assert "AWS::Lambda::Function" in resource_types
    assert "AWS::DynamoDB::Table" in resource_types
```

Direct inspection is useful for validating:

- CloudFormation intrinsic functions.
- Resource relationships.
- Generated IAM policies.
- Dependencies.
- Resource metadata.
- Complex nested properties.

Prefer the assertions library when it can express the requirement clearly. Use direct template inspection when the structure is too complex for a concise matcher.

## CloudFormation Intrinsic Function Assertions

CDK frequently generates intrinsic functions instead of literal values.

Common expressions include:

| Intrinsic function | Purpose |
|---|---|
| `Ref` | References another resource or parameter |
| `Fn::GetAtt` | Retrieves a resource attribute |
| `Fn::Join` | Combines strings and expressions |
| `Fn::Sub` | Substitutes variables into a string |
| `Fn::ImportValue` | Imports an exported CloudFormation value |
| `Fn::Select` | Selects an item from a list |
| `Fn::If` | Evaluates a CloudFormation condition |

For example, a Lambda environment variable referencing a DynamoDB table may be synthesized as:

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

Avoid hardcoding generated logical IDs.

Instead, discover the resource and verify that the expression references its logical ID.

```python
def test_lambda_references_orders_table(template):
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

    table_reference = (
        lambda_resources[0]["Properties"]["Environment"]["Variables"][
            "TABLE_NAME"
        ]
    )

    assert table_reference == {"Ref": table_ids[0]}
```

This test validates the relationship without depending on a particular generated logical ID.

## Snapshot Testing

Snapshot testing compares the complete synthesized template against a previously stored expected representation.

It is useful for detecting infrastructure changes that individual assertions may not cover.

A snapshot can reveal changes to:

- Resource counts.
- Resource properties.
- IAM policies.
- Dependencies.
- CloudFormation outputs.
- Metadata.
- Generated infrastructure relationships.

Snapshot testing is particularly useful for large CDK stacks and reusable constructs.

### Snapshot Testing Workflow

```mermaid
flowchart TD
    A[CDK Stack] --> B[Synthesize Template]
    B --> C[Normalize Template]
    C --> D[Compare with Snapshot]
    D --> E{Templates Match?}
    E -->|Yes| F[Test Passed]
    E -->|No| G[Show Snapshot Difference]
    G --> H[Review Infrastructure Change]
    H --> I{Change Intended?}
    I -->|Yes| J[Update Snapshot]
    I -->|No| K[Fix CDK Implementation]
```

A snapshot is a baseline, not an approval mechanism. Every change should be reviewed before accepting a new snapshot.

## Implementing Snapshot Tests with Syrupy

For Python CDK projects, `syrupy` integrates snapshot testing with pytest.

Install:

```bash
pip install syrupy
```

Example:

File: `tests/test_snapshot.py`

```python
import aws_cdk as cdk
from aws_cdk import assertions

from infrastructure.backend_stack import BackendStack


def test_backend_stack_snapshot(snapshot):
    app = cdk.App()

    stack = BackendStack(
        app,
        "TestBackendStack",
    )

    template = assertions.Template.from_stack(stack)

    assert template.to_json() == snapshot
```

On the initial execution, Syrupy creates a snapshot.

Subsequent executions compare the generated template with the stored snapshot.

A typical project may contain:

```text
tests/
├── test_resources.py
├── test_security.py
├── test_snapshot.py
│
└── __snapshots__/
    └── test_snapshot.ambr
```

The exact snapshot file naming and location depend on the Syrupy version and configuration.

### Generate or Update Snapshots

Run:

```bash
pytest tests/test_snapshot.py
```

To update snapshots:

```bash
pytest tests/test_snapshot.py --snapshot-update
```

Snapshot updates should be deliberate.

Before accepting an updated snapshot:

1. Review the changed CloudFormation resources.
2. Identify added, removed, or modified properties.
3. Check IAM permission changes.
4. Review encryption and network changes.
5. Confirm that the change is intentional.
6. Run fine-grained assertions and security checks again.

Never update snapshots automatically just because a test fails.

## Snapshot Testing Considerations

### Advantages

- Detects broad infrastructure regressions.
- Requires less initial assertion code for large templates.
- Helps identify changes introduced by CDK upgrades.
- Provides a reviewable baseline for synthesized infrastructure.
- Complements fine-grained assertions.

### Limitations

- Snapshots can become large and difficult to review.
- Unrelated template changes can cause failures.
- Generated metadata and logical IDs may create noisy differences.
- A matching snapshot does not prove that the infrastructure is secure.
- Snapshot updates can accidentally approve unintended changes.

### Avoiding Brittle Snapshots

A stable snapshot strategy should:

- Use deterministic stack configuration.
- Avoid dynamic values that change between test runs.
- Keep unrelated infrastructure in separate stacks where practical.
- Use focused snapshots for reusable constructs.
- Review snapshot diffs rather than accepting them blindly.
- Avoid normalizing away security-relevant properties.

Do not remove important resource properties merely to make snapshots stable.

If a snapshot includes a generated value that changes between runs, investigate whether the stack is using an unnecessary dynamic value or whether the test should focus on a smaller infrastructure unit.

## Fine-Grained Assertions vs Snapshot Tests

| Dimension | Fine-grained assertions | Snapshot tests |
|---|---|---|
| Validation scope | Selected resources and properties | Entire synthesized template or selected structure |
| Test intent | Explicit infrastructure requirements | Detect any difference from a baseline |
| Failure diagnosis | Usually focused and readable | May require reviewing a large diff |
| Maintenance | Requires assertion updates when requirements change | Requires snapshot updates when templates change |
| Security validation | Effective for explicit security requirements | Detects changes but does not evaluate their security impact |
| CDK upgrade impact | Usually limited to relevant assertions | May produce many snapshot differences |
| Best use | Critical properties and architecture rules | Broad regression detection |

A useful strategy is to use fine-grained assertions for critical requirements and snapshots for broader change detection.

## Testing Reusable Constructs

Custom constructs should have their own focused tests.

For example, an organization may define a reusable secure S3 bucket construct that enforces:

- Blocked public access.
- Server-side encryption.
- Versioning.
- A defined removal policy.
- Standard tags.

Fine-grained assertions can verify these requirements.

```python
import aws_cdk as cdk
from aws_cdk import assertions


def test_secure_bucket_construct():
    app = cdk.App()
    stack = cdk.Stack(app, "TestStack")

    # Assume SecureBucket is a reusable construct in the project.
    SecureBucket(stack, "DocumentsBucket")

    template = assertions.Template.from_stack(stack)

    template.resource_count_is(
        "AWS::S3::Bucket",
        1,
    )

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

    template.has_resource_properties(
        "AWS::S3::Bucket",
        {
            "VersioningConfiguration": {
                "Status": "Enabled",
            },
        },
    )
```

The example assumes `SecureBucket` is implemented and imported from the project.

For reusable constructs, focused snapshots can also be useful, but explicit assertions should protect mandatory security properties.

## Combining Fine-Grained and Snapshot Tests

A practical testing layout separates semantic assertions from snapshot coverage.

```text
tests/
├── conftest.py
├── test_lambda.py
├── test_dynamodb.py
├── test_iam.py
├── test_s3_security.py
├── test_snapshot.py
│
└── __snapshots__/
```

A useful division of responsibility is:

| Test file | Responsibility |
|---|---|
| `test_lambda.py` | Runtime, timeout, memory, environment configuration |
| `test_dynamodb.py` | Billing mode, encryption, backups, indexes |
| `test_iam.py` | Required permissions and access restrictions |
| `test_s3_security.py` | Public access, encryption, versioning |
| `test_snapshot.py` | Broad synthesized-template regression detection |

This organization makes failures easier to diagnose and allows infrastructure requirements to evolve independently.

## CI/CD Integration

Both testing techniques should run automatically during pull-request validation.

A typical pipeline:

```mermaid
flowchart TD
    A[Pull Request] --> B[Install Dependencies]
    B --> C[Run Fine-Grained Assertions]
    C --> D[Run Snapshot Tests]
    D --> E[Run Security Validation]
    E --> F[CDK Synthesis]
    F --> G[Review CloudFormation Diff]
    G --> H{All Checks Passed?}
    H -->|No| I[Fail Pipeline]
    H -->|Yes| J[Approve Deployment]
```

Example GitHub Actions workflow:

```yaml
name: CDK Infrastructure Tests

on:
  pull_request:
    paths:
      - "infrastructure/**"
      - "tests/**"
      - "requirements.txt"
      - "cdk.json"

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
          pip install syrupy

      - name: Run infrastructure tests
        run: |
          pytest -v

      - name: Synthesize CDK application
        run: |
          cdk synth
```

For reproducible CI execution, pin dependency versions and use a lock file or another controlled dependency-management mechanism.

Unit tests and synthesis generally do not require AWS deployment credentials. Keep credentials out of these jobs unless a test explicitly needs to access AWS.

## Performance and Scalability Considerations

Large CDK applications may contain many stacks and thousands of synthesized resources.

Testing strategy affects execution time and maintenance cost.

Consider the following:

- Create focused stacks for reusable constructs and independent infrastructure domains.
- Avoid repeatedly synthesizing the same stack inside one test when a shared read-only fixture is appropriate.
- Keep tests independent when running them in parallel.
- Use fine-grained assertions for high-value requirements.
- Use snapshots selectively instead of creating redundant snapshots for every construct.
- Avoid integration tests in the fast unit-test stage.
- Track test duration and investigate unexpected growth.

Snapshot size and comparison cost can increase with large templates. Splitting infrastructure into logical stacks can improve both test isolation and deployment management.

## Common Mistakes and Pitfalls

| Mistake | Why it causes problems | Recommended approach |
|---|---|---|
| Using snapshots as the only test | A snapshot can preserve insecure infrastructure | Add explicit security assertions |
| Using exact matching everywhere | Harmless template changes cause failures | Prefer partial matching unless exactness is required |
| Hardcoding generated logical IDs | Construct refactoring can change IDs | Discover resources by type and properties |
| Updating snapshots without review | Unintended infrastructure changes become accepted | Review every snapshot diff |
| Ignoring intrinsic functions | Resource references may be mistaken for literal values | Inspect `Ref`, `Fn::GetAtt`, and other expressions |
| Testing only resource existence | Critical properties may still be misconfigured | Assert encryption, permissions, retention, and networking |
| Treating a passing snapshot as proof of security | Snapshots do not understand security requirements | Combine snapshots with policy validation |
| Creating one enormous snapshot | Failures become difficult to diagnose | Split stacks and snapshot logical infrastructure units |
| Ignoring CDK version changes | Upgrades can alter synthesized templates | Review dependency upgrades and resulting diffs |
| Over-normalizing snapshots | Security-relevant changes may become invisible | Normalize only genuinely irrelevant data |

## Recommended Testing Strategy

For a production CDK application, use the following validation layers:

| Layer | Recommended approach |
|---|---|
| Construct behavior | Unit tests |
| Resource configuration | Fine-grained assertions |
| Security requirements | Explicit assertions and policy validation |
| Broad template regression | Focused snapshot tests |
| CloudFormation validity | CDK synthesis and deployment validation |
| Actual AWS behavior | Integration tests |
| Deployment changes | `cdk diff` and infrastructure review |

The most important design principle is to make critical infrastructure requirements explicit.

For example, a test should clearly communicate that a production S3 bucket must block public access, rather than relying on a snapshot that happens to contain the correct configuration.

## Key Takeaways

- Fine-grained assertions validate specific CloudFormation resources, properties, and relationships without coupling tests to the entire template.
- Matchers such as `object_like`, `array_with`, `exact`, `any_value`, and `absent` provide flexible ways to express infrastructure requirements.
- Snapshot tests detect broad synthesized-template changes but do not determine whether those changes are safe or intentional.
- Use explicit assertions for security, encryption, IAM, backups, and public-access requirements; use snapshots as complementary regression protection.
- Review snapshot updates and CDK version changes carefully, and run both assertion and snapshot tests automatically in CI/CD.