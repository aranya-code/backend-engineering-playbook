# README

## Overview

AWS Cloud Development Kit (CDK) enables infrastructure to be defined using familiar programming languages such as Python, TypeScript, Java, and C#. CDK applications synthesize infrastructure definitions into AWS CloudFormation templates, which are then deployed to AWS.

Testing is an important part of CDK development. A valid synthesis does not guarantee that the generated infrastructure meets security, reliability, operational, or architectural requirements.

This folder focuses on testing CDK applications using fine-grained assertions, snapshot testing, and automated infrastructure validation.

## Documentation Index

| File | Description |
|---|---|
| [01- CDK Testing and Assertions.md](./01-%20CDK%20Testing%20and%20Assertions.md) | CDK testing fundamentals, assertions library, resource validation, IAM testing, security checks, integration testing, and CI/CD workflows. |
| [02- Fine-Grained Assertions and Snapshot Tests.md](./02-%20Fine-Grained%20Assertions%20and%20Snapshot%20Tests.md) | Fine-grained resource matching, assertion APIs, CloudFormation intrinsic functions, snapshot testing with pytest and Syrupy, and regression-testing strategies. |

## Recommended Learning Path

Follow the documents in sequence:

```mermaid
flowchart TD
    A[CDK Testing Fundamentals] --> B[Assertions Library]
    B --> C[Fine-Grained Assertions]
    C --> D[CloudFormation Resource Matching]
    D --> E[Snapshot Testing]
    E --> F[Security and Policy Validation]
    F --> G[CI/CD Integration]
    G --> H[Deployment and Integration Testing]
```

Recommended progression:

1. Understand why infrastructure testing is necessary and how CDK synthesizes CloudFormation templates.
2. Learn the CDK assertions library and its resource-validation APIs.
3. Write fine-grained assertions for resource properties, IAM permissions, and security requirements.
4. Understand CloudFormation intrinsic functions and resource relationships.
5. Implement snapshot tests to detect broad infrastructure changes.
6. Combine assertions, snapshots, and security validation in CI/CD pipelines.

## Core Concepts

| Concept | Engineering relevance |
|---|---|
| CDK synthesis | Converts application constructs into CloudFormation templates. |
| Assertions library | Provides APIs for validating synthesized infrastructure. |
| Fine-grained assertions | Verify specific resources, properties, and relationships. |
| Matchers | Support partial, exact, object, array, and absence matching. |
| Resource count assertions | Validate architectural assumptions about resource quantities. |
| IAM assertions | Verify required permissions and identify overly broad access. |
| Intrinsic function matching | Validates CloudFormation references and resource relationships. |
| Snapshot testing | Detects unexpected changes in synthesized templates. |
| Policy validation | Enforces security and compliance requirements. |
| Integration testing | Validates actual behavior of deployed AWS resources. |

## Testing Architecture

A typical CDK testing workflow validates infrastructure at multiple levels.

```mermaid
flowchart TD
    A[CDK Application] --> B[Stack Instantiation]
    B --> C[CloudFormation Synthesis]
    C --> D[Fine-Grained Assertions]
    C --> E[Snapshot Tests]
    C --> F[Security Validation]
    D --> G[Test Results]
    E --> G
    F --> G
    G --> H{Validation Passed?}
    H -->|Yes| I[Deployment Review]
    H -->|No| J[Fix Infrastructure]
    I --> K[Deploy]
    K --> L[Integration Tests]
```

## Fine-Grained Assertions vs Snapshot Tests

| Dimension | Fine-grained assertions | Snapshot tests |
|---|---|---|
| Validation scope | Selected resources and properties | Broad synthesized template |
| Primary purpose | Verify explicit infrastructure requirements | Detect unexpected template changes |
| Test readability | Usually focused and descriptive | Depends on snapshot size and diff quality |
| Security validation | Effective for explicit security requirements | Detects changes but does not evaluate security |
| Maintenance | Requires assertion updates when requirements change | Requires reviewed snapshot updates |
| Best use | IAM, encryption, runtime, networking, retention | Broad regression detection |

Use fine-grained assertions for requirements that must always hold. Use snapshots as complementary regression protection.

## Production Testing Checklist

### Infrastructure Configuration

- [ ] Verify required resources exist.
- [ ] Validate resource counts where architecturally significant.
- [ ] Check Lambda runtimes, timeouts, and memory configuration.
- [ ] Verify DynamoDB billing, encryption, and recovery settings.
- [ ] Validate SQS redrive policies and queue encryption.
- [ ] Check CloudWatch log retention.
- [ ] Verify resource references and dependencies.

### Security

- [ ] Validate IAM permissions and resource-level restrictions.
- [ ] Check S3 public access configuration.
- [ ] Verify encryption requirements.
- [ ] Inspect security group ingress and egress rules.
- [ ] Validate logging and audit requirements.
- [ ] Run policy validation tools such as cdk-nag.
- [ ] Review and justify every security suppression.

### Regression Testing

- [ ] Maintain focused fine-grained assertions.
- [ ] Use snapshots for broad template regression detection.
- [ ] Review every snapshot difference before updating baselines.
- [ ] Check CDK dependency upgrades for synthesis changes.
- [ ] Avoid hardcoded generated logical IDs.
- [ ] Keep tests deterministic and independent.

### CI/CD and Deployment

- [ ] Run unit tests on every pull request.
- [ ] Synthesize CDK applications in CI.
- [ ] Run security and policy validation.
- [ ] Review CloudFormation changes before deployment.
- [ ] Keep deployment credentials separate from unit-test jobs.
- [ ] Use workload federation such as GitHub Actions OIDC for deployment authentication.
- [ ] Run integration tests after deployment.

## Recommended Testing Tools

| Tool | Purpose |
|---|---|
| `pytest` | Python test framework for CDK unit tests. |
| `aws-cdk-lib.assertions` | Validates synthesized CloudFormation templates. |
| `syrupy` | Snapshot testing integration for pytest. |
| `cdk-nag` | Checks CDK applications against security and compliance rules. |
| `Checkov` | Infrastructure-as-code security and configuration scanning. |
| `CloudFormation Guard` | Validates CloudFormation templates against policy rules. |
| `cdk diff` | Reviews infrastructure changes before deployment. |
| AWS IAM Access Analyzer | Helps identify unintended access and policy risks. |

## Common Mistakes

| Mistake | Impact | Recommended practice |
|---|---|---|
| Testing only synthesis | Valid templates may still be insecure or misconfigured. | Add explicit resource and security assertions. |
| Relying only on snapshots | Snapshots do not determine whether infrastructure changes are safe. | Combine snapshots with semantic assertions. |
| Hardcoding logical IDs | Tests break when construct paths change. | Discover resources by type and properties. |
| Updating snapshots blindly | Unintended changes become accepted. | Review snapshot diffs before updating. |
| Using exact matching everywhere | Harmless template changes cause unnecessary failures. | Prefer partial matching unless exactness is required. |
| Ignoring IAM policy structure | CDK grants may synthesize into separate policy resources. | Inspect the complete synthesized template. |
| Skipping integration tests | Synthesis does not validate deployed service behavior. | Test critical service interactions in an isolated AWS environment. |
| Suppressing security findings without review | Weakens automated security controls. | Require documented, justified suppressions. |

## Further Reading

- [AWS CDK Testing Documentation](https://docs.aws.amazon.com/cdk/v2/guide/testing.html)
- [AWS CDK Assertions API](https://docs.aws.amazon.com/cdk/api/v2/python/aws_cdk.assertions.html)
- [AWS CDK Python API Reference](https://docs.aws.amazon.com/cdk/api/v2/python/)
- [Syrupy Documentation](https://syrupy-project.github.io/syrupy/)
- [cdk-nag GitHub Repository](https://github.com/cdklabs/cdk-nag)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

## Key Takeaways

- CDK testing validates synthesized CloudFormation templates before infrastructure deployment.
- Fine-grained assertions protect explicit resource, configuration, IAM, and security requirements.
- Snapshot tests detect broad infrastructure regressions but require deliberate review of every update.
- A production testing strategy combines assertions, snapshots, security validation, synthesis, and integration tests.
- Infrastructure tests should run automatically in CI/CD before deployment approval.