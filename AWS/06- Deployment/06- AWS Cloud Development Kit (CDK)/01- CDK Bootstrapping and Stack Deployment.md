# 01- CDK Bootstrapping and Stack Deployment

## Overview

AWS Cloud Development Kit (CDK) bootstrapping and stack deployment establish the infrastructure required to deploy CDK applications into AWS accounts and Regions.

CDK allows engineers to define infrastructure using familiar programming languages such as Python, TypeScript, Java, and C#. The CDK application is synthesized into AWS CloudFormation templates, which CloudFormation uses to provision and manage AWS resources.

Two operations form the foundation of this deployment process:

- **Bootstrapping:** Prepares an AWS account and Region with the resources and permissions required for CDK deployments.
- **Stack deployment:** Synthesizes the CDK application, publishes deployment assets, and provisions infrastructure through CloudFormation.

Bootstrapping is generally performed once per target account and Region, then updated when required by newer CDK capabilities or platform changes. Stack deployment is performed whenever application infrastructure needs to be created or updated.

Understanding this distinction is essential for designing reliable CDK workflows, particularly in multi-account environments and automated CI/CD pipelines.

## CDK Deployment Architecture

A CDK deployment involves several components:

| Component | Responsibility |
|---|---|
| CDK application | Defines infrastructure using a supported programming language |
| CDK CLI | Synthesizes, validates, and deploys CDK applications |
| Cloud Assembly | Contains synthesized templates, metadata, and deployment assets |
| Bootstrap stack | Provides shared resources required by CDK deployments |
| Amazon S3 | Stores file assets such as Lambda deployment packages |
| Amazon ECR | Stores container image assets |
| AWS IAM | Controls deployment and asset-publishing permissions |
| AWS CloudFormation | Creates, updates, and deletes infrastructure resources |
| Target AWS environment | The account and Region where infrastructure is deployed |

### Deployment lifecycle

```mermaid
flowchart TD
    A["CDK Application"] --> B["CDK CLI"]
    B --> C["CDK Synthesis"]
    C --> D["Cloud Assembly"]
    D --> E["Asset Publishing"]
    E --> F["S3 / ECR Bootstrap Resources"]
    D --> G["CloudFormation Deployment"]
    F --> G
    G --> H["AWS Resources"]
    H --> I["Deployed CDK Stack"]
```

The deployment process separates application synthesis, asset publishing, and infrastructure provisioning. This allows CloudFormation templates to reference deployment artifacts without embedding large files directly in the templates.

## CDK Environments

A CDK environment represents a specific AWS account and Region.

For example:

```text
Account: 123456789012
Region: ap-south-1
```

The same CDK application can be deployed into multiple environments:

- Development account in `ap-south-1`.
- Staging account in `ap-south-1`.
- Production account in `us-east-1`.

Each target environment may require its own bootstrap resources.

### Environment-specific stacks

A CDK stack can explicitly declare its target environment.

Python example:

```python
import os

import aws_cdk as cdk

from infrastructure.application_stack import ApplicationStack


app = cdk.App()

ApplicationStack(
    app,
    "ApplicationStack",
    env=cdk.Environment(
        account=os.environ["CDK_DEFAULT_ACCOUNT"],
        region=os.environ["CDK_DEFAULT_REGION"],
    ),
)

app.synth()
```

The CDK CLI can provide `CDK_DEFAULT_ACCOUNT` and `CDK_DEFAULT_REGION` based on the selected AWS credentials and environment.

For production systems, explicitly defining environments is generally preferable when infrastructure requires account- or Region-specific information.

### Environment-agnostic versus environment-specific stacks

| Characteristic | Environment-agnostic | Environment-specific |
|---|---|---|
| Account and Region | Not fixed in the stack definition | Explicitly configured |
| Deployment flexibility | Can be deployed into different environments | Bound to the configured environment |
| Environment lookups | Restricted | Supported |
| Account-specific configuration | Limited | Supported |
| Typical use | Portable infrastructure definitions | Production and multi-account infrastructure |

Environment-specific stacks are appropriate when using account-specific resources, availability zones, VPC lookups, or other environment-dependent configuration.

## CDK Bootstrapping

### What bootstrapping does

CDK bootstrapping provisions infrastructure required by the CDK deployment process.

The modern bootstrap template creates resources such as:

- An Amazon S3 bucket for file assets.
- An Amazon ECR repository for container assets.
- IAM roles used by the CDK CLI and deployment pipelines.
- CloudFormation-related deployment resources.
- Parameters and metadata describing the bootstrap environment.

The bootstrap stack is normally named:

```text
CDKToolkit
```

It is itself a CloudFormation stack.

Bootstrapping does not deploy application infrastructure. It prepares the target environment so CDK can publish assets and perform deployments.

### Why bootstrapping is required

A CDK application may contain resources that require external deployment artifacts.

For example, a Lambda function may reference a locally packaged Python application. CDK must upload that package to S3 before CloudFormation can deploy the function.

Similarly, a Lambda container image must be built and published to ECR before the corresponding infrastructure can reference it.

Without the required bootstrap resources, CDK cannot complete these deployment stages.

### Bootstrap architecture

```mermaid
flowchart TD
    A["CDK CLI / CI Pipeline"] --> B["Bootstrap Roles"]
    B --> C["Asset Publishing"]
    C --> D["S3 Asset Bucket"]
    C --> E["ECR Repository"]
    A --> F["CloudFormation Deployment Role"]
    F --> G["CloudFormation"]
    D --> G
    E --> G
    G --> H["Application Resources"]
```

Bootstrap resources are shared infrastructure for CDK deployments within an account and Region. They are not normally recreated for every application stack.

### Bootstrap an AWS environment

Authenticate with the intended AWS account and execute:

```bash
npx cdk bootstrap aws://123456789012/ap-south-1
```

For a Python CDK project using an installed CDK CLI:

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

To bootstrap the account and Region associated with the active AWS credentials:

```bash
cdk bootstrap
```

For production workflows, specifying the account and Region explicitly reduces the risk of bootstrapping the wrong environment.

### Verify the target identity before bootstrapping

Use the AWS CLI:

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDXXXXXXXXXXXXXXX",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/deployment-user"
}
```

Verify the account and selected Region before executing bootstrap or deployment commands.

Check the configured Region:

```bash
aws configure get region
```

In CI/CD environments, prefer short-lived credentials obtained through identity federation rather than long-lived IAM user access keys.

## Bootstrap Resources and Roles

The modern CDK bootstrap template creates resources and IAM roles that support different deployment responsibilities.

### Bootstrap roles

| Role | Responsibility |
|---|---|
| Deployment role | Assumes the permissions required to perform CloudFormation deployments |
| CloudFormation execution role | Allows CloudFormation to create, update, and delete application resources |
| File publishing role | Publishes file assets to the bootstrap S3 bucket |
| Image publishing role | Publishes container assets to the bootstrap ECR repository |
| Lookup role | Supports read-only environment lookups performed by CDK |

The exact role names and trust relationships are determined by the bootstrap template and its configuration.

A typical modern bootstrap environment uses role names derived from the bootstrap qualifier, such as:

```text
cdk-hnb659fds-deploy-role-123456789012-ap-south-1
cdk-hnb659fds-cfn-exec-role-123456789012-ap-south-1
cdk-hnb659fds-file-publishing-role-123456789012-ap-south-1
cdk-hnb659fds-image-publishing-role-123456789012-ap-south-1
cdk-hnb659fds-lookup-role-123456789012-ap-south-1
```

Do not hardcode these names into application logic. The qualifier and bootstrap configuration can change them.

### Deployment role versus CloudFormation execution role

These roles serve different purposes.

**Deployment role**

- Used by the CDK CLI or deployment pipeline.
- Coordinates the deployment.
- Publishes assets and initiates CloudFormation operations.
- Operates within the permissions granted to the deployment principal.

**CloudFormation execution role**

- Assumed by CloudFormation during stack operations.
- Determines which AWS resources CloudFormation can create, update, or delete.
- Defines the infrastructure permissions available during deployment.

This separation allows organizations to restrict what a CI/CD identity can deploy while independently controlling the permissions available to CloudFormation.

A deployment role with broad permissions does not mean the application should receive broad runtime permissions. Runtime IAM roles must be designed separately.

### Bootstrap qualifier

The bootstrap qualifier is a string used to distinguish bootstrap resources and roles.

The default qualifier is:

```text
hnb659fds
```

A custom qualifier can be supplied during bootstrapping:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --qualifier platform01
```

A custom qualifier changes the naming of bootstrap resources and roles. It must be used consistently by applications and deployment tooling that target that bootstrap environment.

Do not change the qualifier casually in an existing environment. A mismatch between the application's expected bootstrap resources and the actual environment can cause deployment failures.

### Bootstrap version

CDK bootstrap templates have versions that identify the capabilities available in the environment.

The CDK CLI checks bootstrap compatibility during deployment. If the bootstrap stack is outdated, deployment may fail because required resources or permissions are missing.

Inspect the bootstrap stack:

```bash
aws cloudformation describe-stacks \
  --stack-name CDKToolkit \
  --region ap-south-1
```

Inspect its parameters and outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name CDKToolkit \
  --query "Stacks[0].[Parameters,Outputs]" \
  --region ap-south-1
```

The bootstrap version is also represented in an SSM parameter:

```bash
aws ssm get-parameter \
  --name /cdk-bootstrap/hnb659fds/version \
  --region ap-south-1
```

The parameter path uses the configured qualifier. Replace `hnb659fds` when a custom qualifier is used.

## Bootstrap Configuration

The CDK CLI supports options for customizing bootstrap behavior.

Common options include:

| Option | Purpose |
|---|---|
| `--qualifier` | Changes the bootstrap resource qualifier |
| `--trust` | Specifies additional AWS accounts trusted to deploy into the environment |
| `--trust-for-lookup` | Specifies accounts trusted for environment lookups |
| `--cloudformation-execution-policies` | Configures policies attached to the CloudFormation execution role |
| `--public-access-block-configuration` | Configures S3 public access blocking |
| `--termination-protection` | Enables termination protection on the bootstrap stack |
| `--tags` | Adds tags to the bootstrap stack |
| `--toolkit-stack-name` | Changes the bootstrap CloudFormation stack name |
| `--bootstrap-bucket-name` | Specifies the bootstrap S3 bucket name |
| `--bootstrap-kms-key-id` | Configures the KMS key used for bootstrap asset encryption |
| `--template` | Uses a custom bootstrap template |

Check the installed CLI version and its supported options:

```bash
cdk --version
cdk bootstrap --help
```

### Restrict CloudFormation execution permissions

The CloudFormation execution role is security-sensitive because it determines what infrastructure operations can be performed.

For example, a deployment environment may use a managed policy:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --cloudformation-execution-policies \
  arn:aws:iam::aws:policy/AdministratorAccess
```

This example uses broad administrative permissions and should not be treated as a production default.

For production, use a purpose-built IAM policy that grants only the resource-management permissions required by the application and its deployment process.

Consider:

- Restricting resource creation to approved services.
- Limiting IAM role and policy creation.
- Controlling `iam:PassRole`.
- Restricting access to sensitive resources.
- Separating deployment permissions by environment.
- Reviewing permissions whenever the CDK application introduces new resource types.

A policy that is too restrictive can prevent CloudFormation from creating legitimate resources. A policy that is too broad increases the impact of compromised deployment credentials or malicious infrastructure changes.

### Cross-account deployment trust

In a multi-account architecture, a central CI/CD account may deploy CDK applications into separate workload accounts.

The target account can trust the deployment account during bootstrapping:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --trust 111122223333 \
  --cloudformation-execution-policies \
  arn:aws:iam::123456789012:policy/CdkDeploymentExecutionPolicy
```

Here:

- `123456789012` is the target workload account.
- `111122223333` is the trusted deployment account.

The trusted account must also have an appropriate identity capable of assuming the target environment's deployment roles.

Trusting an account does not automatically grant every principal in that account unrestricted deployment access. IAM permissions and role trust relationships must still be designed and controlled.

For production environments:

- Trust only designated deployment accounts.
- Restrict who can assume deployment roles in the trusted account.
- Use separate roles for development, staging, and production.
- Protect production deployment workflows with approvals.
- Audit role assumptions and deployment activity.

## CDK Application Synthesis

### What synthesis produces

Synthesis converts the CDK application into a Cloud Assembly containing CloudFormation templates and deployment metadata.

Run:

```bash
cdk synth
```

For a specific stack:

```bash
cdk synth ApplicationStack
```

The synthesized output is normally written to:

```text
cdk.out/
```

A typical Cloud Assembly contains:

```text
cdk.out/
├── ApplicationStack.template.json
├── manifest.json
├── tree.json
└── asset.<hash>/
```

The exact files depend on the application and its assets.

### Why synthesis matters

Synthesis is the boundary between application code and infrastructure deployment.

Before deployment, engineers can inspect:

- Generated CloudFormation resources.
- IAM policies.
- Resource dependencies.
- Network configuration.
- Lambda runtime and deployment configuration.
- Environment-specific values.
- Asset references.
- Stack outputs.

This makes synthesis a valuable CI validation stage.

### Example: CDK application in Python

Project structure:

```text
cdk-project/
├── app.py
├── cdk.json
├── requirements.txt
├── requirements-dev.txt
├── source/
│   └── handler.py
└── infrastructure/
    └── application_stack.py
```

`requirements.txt`:

```text
aws-cdk-lib
constructs
```

`app.py`:

```python
import os

import aws_cdk as cdk

from infrastructure.application_stack import ApplicationStack


app = cdk.App()

ApplicationStack(
    app,
    "ApplicationStack",
    env=cdk.Environment(
        account=os.environ["CDK_DEFAULT_ACCOUNT"],
        region=os.environ["CDK_DEFAULT_REGION"],
    ),
)

app.synth()
```

`infrastructure/application_stack.py`:

```python
import aws_cdk as cdk

from aws_cdk import (
    Stack,
    aws_lambda as lambda_,
)
from constructs import Construct


class ApplicationStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        lambda_.Function(
            self,
            "ApiHandler",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="handler.lambda_handler",
            code=lambda_.Code.from_asset("source"),
            timeout=cdk.Duration.seconds(30),
            memory_size=512,
        )
```

The function package is treated as a file asset. During deployment, CDK publishes the asset to the bootstrap S3 bucket before CloudFormation creates or updates the Lambda function.

For production, pin the CDK library and constructs versions in the project's dependency lock or constraints file. Also ensure that dependencies requiring native libraries are built for a compatible Lambda runtime and architecture.

### Inspect the synthesized template

```bash
cdk synth ApplicationStack
```

To save the generated template:

```bash
cdk synth ApplicationStack > template.yaml
```

For automated validation, inspect the synthesized CloudFormation template rather than relying only on the original Python or TypeScript code. CDK constructs can generate resources and permissions that are not immediately obvious from the application source.

## Stack Deployment

### What stack deployment does

A CDK stack is a unit of deployment and lifecycle management. Each stack is represented by a CloudFormation stack in the target account and Region.

Deploying a stack typically involves:

1. Loading the CDK application.
2. Synthesizing the application.
3. Preparing and publishing file and container assets.
4. Assuming the required deployment roles.
5. Submitting the CloudFormation template.
6. Creating or updating resources.
7. Waiting for the CloudFormation operation to complete.
8. Reporting stack outputs and deployment status.

### Deploy all stacks

```bash
cdk deploy --all
```

### Deploy a specific stack

```bash
cdk deploy ApplicationStack
```

### Deploy with an explicit environment

```bash
cdk deploy ApplicationStack \
  --context environment=production
```

Context values are available to the CDK application through the appropriate context APIs. For example, TypeScript applications can use `node.tryGetContext()`.

Context should not be used to store secrets. Use AWS Secrets Manager, Systems Manager Parameter Store, or an appropriate secure deployment mechanism for sensitive values.

### Deploy without interactive approval

```bash
cdk deploy ApplicationStack --require-approval never
```

This is useful in controlled CI/CD pipelines, but it removes the CLI's interactive approval safeguard for security-sensitive changes.

It does not replace code review, policy validation, deployment approvals, or change management.

### Deploy with hotswap

```bash
cdk deploy ApplicationStack --hotswap
```

Hotswap attempts to update supported resources directly through service APIs instead of performing a full CloudFormation deployment.

It is intended primarily for development workflows.

Important limitations:

- It supports only specific resource changes.
- It can introduce CloudFormation drift.
- Unsupported changes may fall back to a CloudFormation deployment.
- It should not be treated as the normal production release mechanism.

Use standard CloudFormation-backed deployment for production releases.

## CloudFormation Change Sets and Deployment Safety

Before applying infrastructure changes, engineers should understand what CloudFormation will modify.

CDK provides a diff command:

```bash
cdk diff ApplicationStack
```

The command compares the synthesized application against the deployed stack where possible.

It can identify:

- New resources.
- Removed resources.
- Property changes.
- IAM policy changes.
- Replacement operations.
- Potentially destructive modifications.

A diff is an important review tool, but it is not a complete substitute for inspecting the generated CloudFormation change set and understanding service-specific replacement behavior.

### Deployment with approval

For environments where deployment changes require explicit approval:

```bash
cdk deploy ApplicationStack \
  --require-approval broadening
```

The approval modes are:

| Mode | Behavior |
|---|---|
| `never` | Does not prompt for approval |
| `any-change` | Prompts for any security-sensitive change |
| `broadening` | Prompts when permissions are broadened |

The default behavior is determined by the CDK CLI configuration and version. Set the mode explicitly in automation rather than depending on an assumed default.

### Resource replacement risk

CloudFormation may replace a resource when a property cannot be modified in place.

For example, changing certain database identifiers, encryption settings, or immutable resource properties can trigger replacement.

Before deploying changes to stateful infrastructure:

- Inspect the CDK diff.
- Review CloudFormation replacement behavior.
- Confirm backup and recovery procedures.
- Verify deletion and retention policies.
- Test migrations in a non-production environment.
- Confirm that dependent applications can tolerate the change.

For databases and other critical resources, consider explicit retention policies and carefully designed migration procedures.

## Stack Outputs

CDK stacks can expose values after deployment using CloudFormation outputs.

Python example:

```python
import aws_cdk as cdk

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
            "ApplicationBucket",
            versioned=True,
            encryption=s3.BucketEncryption.S3_MANAGED,
            block_public_access=s3.BlockPublicAccess.BLOCK_ALL,
        )

        cdk.CfnOutput(
            self,
            "BucketName",
            value=bucket.bucket_name,
            description="Application storage bucket",
        )
```

After deployment, inspect outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name StorageStack \
  --query "Stacks[0].Outputs" \
  --region ap-south-1
```

Outputs are useful for exposing resource identifiers and endpoints to operators and downstream deployment workflows.

Do not expose credentials, secret values, private keys, or other sensitive information through CloudFormation outputs. Outputs can be visible to principals with CloudFormation read permissions.

## Stack Dependencies and Deployment Ordering

CDK applications often contain multiple stacks.

For example:

```text
NetworkStack
    |
    v
DatabaseStack
    |
    v
ApplicationStack
```

The application stack may depend on a database stack, which in turn depends on a network stack.

CDK can infer dependencies through cross-stack references. Explicit dependencies can also be declared:

```python
application_stack.add_dependency(database_stack)
```

Deploy all related stacks:

```bash
cdk deploy --all
```

CDK determines deployment order based on stack dependencies.

### Cross-stack references

A stack can expose a resource to another stack through CDK references.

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

        self.bucket = s3.Bucket(
            self,
            "ApplicationBucket",
        )


class ApplicationStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        bucket: s3.IBucket,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        # Consume the bucket from the storage stack.
        # The actual application principal should be granted access.
```

A more complete application stack can grant access to a Lambda execution role:

```python
import aws_cdk as cdk

from aws_cdk import (
    Stack,
    aws_lambda as lambda_,
    aws_s3 as s3,
)
from constructs import Construct


class ApplicationStack(Stack):
    def __init__(
        self,
        scope: Construct,
        construct_id: str,
        bucket: s3.IBucket,
        **kwargs,
    ) -> None:
        super().__init__(scope, construct_id, **kwargs)

        handler = lambda_.Function(
            self,
            "ApplicationHandler",
            runtime=lambda_.Runtime.PYTHON_3_12,
            handler="handler.lambda_handler",
            code=lambda_.Code.from_asset("source"),
        )

        bucket.grant_read_write(handler)
```

The application stack must receive the bucket reference from the storage stack. CDK can then establish the required cross-stack reference and deployment dependency.

Cross-stack references create deployment dependencies. They can also complicate stack removal and resource migration.

For independently deployable systems, consider whether explicit resource identifiers, parameterized configuration, or service discovery are more appropriate than tightly coupled cross-stack references.

## Multi-Account and Multi-Region Deployment

Production infrastructure commonly spans multiple accounts and Regions.

A typical account structure is:

```text
AWS Organization
│
├── Development Account
│   └── ap-south-1
│
├── Staging Account
│   └── ap-south-1
│
├── Production Account
│   ├── ap-south-1
│   └── us-east-1
│
└── Deployment Account
    └── CI/CD Roles
```

Each target account and Region must be bootstrapped before the application is deployed there.

Example:

```bash
cdk bootstrap aws://111111111111/ap-south-1
cdk bootstrap aws://222222222222/ap-south-1
cdk bootstrap aws://333333333333/ap-south-1
cdk bootstrap aws://333333333333/us-east-1
```

The commands must run with credentials authorized to bootstrap each target environment.

### Environment-specific deployment configuration

A common approach is to maintain explicit environment configuration:

```python
ENVIRONMENTS = {
    "development": {
        "account": "111111111111",
        "region": "ap-south-1",
    },
    "staging": {
        "account": "222222222222",
        "region": "ap-south-1",
    },
    "production": {
        "account": "333333333333",
        "region": "ap-south-1",
    },
}
```

Select the intended environment through a controlled deployment parameter.

Avoid embedding account credentials or secret values in this configuration. Account IDs and Regions are identifiers, not credentials, but deployment configuration should still be reviewed and version-controlled.

## CDK Deployment in CI/CD

A production deployment pipeline should separate validation from deployment.

A typical pipeline includes:

- Dependency installation.
- Unit tests.
- Static analysis.
- CDK synthesis.
- CloudFormation template validation.
- Security and policy checks.
- Diff or change review.
- Deployment to a non-production environment.
- Integration tests.
- Production approval.
- Production deployment.

### Example GitHub Actions workflow

The following example uses GitHub Actions OIDC to obtain short-lived AWS credentials.

```yaml
name: CDK Deployment

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    environment: production

    env:
      AWS_REGION: ap-south-1
      CDK_DEFAULT_REGION: ap-south-1
      CDK_DEFAULT_ACCOUNT: ${{ vars.AWS_ACCOUNT_ID }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Configure Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install AWS CDK CLI
        run: npm install --global aws-cdk

      - name: Install Python dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOYMENT_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: Synthesize CDK application
        run: cdk synth

      - name: Review infrastructure changes
        run: cdk diff ApplicationStack

      - name: Deploy CDK stack
        run: |
          cdk deploy ApplicationStack \
            --require-approval never
```

This is a starting point, not a complete production release pipeline.

The workflow assumes:

- The target environment has already been bootstrapped.
- The GitHub OIDC provider is configured in AWS.
- The assumed role trusts the intended GitHub repository and deployment environment.
- The deployment role has the permissions required for CDK asset publishing and CloudFormation deployment.
- The CloudFormation execution role has the required resource permissions.
- The account ID is configured as a repository or environment variable.
- Production environment protection rules are configured where required.

For stronger deployment governance, add a separate review stage that stores and inspects synthesized templates and deployment differences before production approval.

### Why OIDC is preferable to long-lived access keys

OIDC allows GitHub Actions to obtain temporary AWS credentials through an IAM role.

Advantages include:

- No permanent AWS access key stored in GitHub secrets.
- Short-lived credentials.
- Repository and branch restrictions through trust policies.
- Centralized IAM control.
- Better auditability.

Restrict the OIDC trust policy to the expected repository, branch, tag, or GitHub environment. Avoid broad trust conditions that allow unrelated workflows to assume the deployment role.

## Deployment Configuration with cdk.json and cdk.context.json

### cdk.json

The `cdk.json` file defines application execution and context configuration.

Example:

```json
{
  "app": "python app.py",
  "context": {
    "@aws-cdk/core:checkSecretUsage": true
  }
}
```

The exact feature flags depend on the CDK version and application requirements.

### cdk.context.json

CDK can store environment lookup results in `cdk.context.json`.

Examples include:

- Availability Zones.
- VPC lookup results.
- Hosted zone lookup results.
- Other environment-specific lookup information.

Context caching improves deployment reproducibility by preventing every synthesis from silently resolving different environment data.

Commit `cdk.context.json` when the project relies on its cached lookup results. Review context changes as infrastructure changes.

Do not treat context files as secret stores.

## Bootstrapping and Deployment Across Environments

A practical deployment sequence for a new account and Region is:

```bash
# Verify the active AWS identity.
aws sts get-caller-identity

# Verify the intended Region.
aws configure get region

# Bootstrap the target environment.
cdk bootstrap aws://123456789012/ap-south-1

# Synthesize the application.
cdk synth

# Review the infrastructure changes.
cdk diff ApplicationStack

# Deploy the stack.
cdk deploy ApplicationStack

# Inspect the deployed stack.
aws cloudformation describe-stacks \
  --stack-name ApplicationStack \
  --region ap-south-1
```

For an existing environment, do not automatically bootstrap on every application deployment. Bootstrap updates should be treated as infrastructure maintenance and performed through a controlled process.

## Updating the Bootstrap Stack

The CDK CLI and bootstrap template evolve over time. New CDK capabilities may require a newer bootstrap stack version.

Update the bootstrap stack by running:

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

The CLI compares the existing bootstrap stack with the required bootstrap template and applies necessary updates.

Before updating a production bootstrap stack:

- Confirm the target account and Region.
- Review the bootstrap template and configuration.
- Verify the deployment role and execution policies.
- Check trusted accounts and role trust policies.
- Confirm that the update will not remove required customizations.
- Test the change in a non-production environment.

A custom bootstrap template must preserve the resources and contracts expected by the CDK CLI. Removing or renaming required resources can break deployments.

## Monitoring and Troubleshooting

CDK deployments are primarily executed through CloudFormation. When deployment fails, inspect both the CDK CLI output and CloudFormation events.

### Inspect stack status

```bash
aws cloudformation describe-stacks \
  --stack-name ApplicationStack \
  --region ap-south-1
```

### Inspect stack events

```bash
aws cloudformation describe-stack-events \
  --stack-name ApplicationStack \
  --region ap-south-1
```

### List stack resources

```bash
aws cloudformation list-stack-resources \
  --stack-name ApplicationStack \
  --region ap-south-1
```

### Common deployment problems

| Problem | Likely cause | Resolution |
|---|---|---|
| Bootstrap stack missing | Environment has not been bootstrapped | Run `cdk bootstrap` for the target account and Region |
| Bootstrap version too old | Existing bootstrap template lacks required capabilities | Update the bootstrap stack |
| Access denied during deployment | Deployment role or trust policy is insufficient | Inspect role trust, identity permissions, and execution policies |
| Asset publishing failure | S3 or ECR publishing permissions are missing | Inspect publishing roles and bootstrap resources |
| CloudFormation resource creation failure | Execution role lacks service permissions or configuration is invalid | Inspect CloudFormation events and execution-role permissions |
| Wrong account deployment | Incorrect AWS profile or assumed role | Verify using `aws sts get-caller-identity` |
| Wrong Region deployment | Incorrect Region configuration | Verify the stack environment and CLI Region |
| Stack stuck in rollback | Resource creation or update failed | Inspect the first failure in CloudFormation events |
| Resource replacement | A property requires replacement | Review the diff and service-specific replacement behavior |
| Cross-stack reference failure | Dependency or export relationship is invalid | Review stack dependencies and CloudFormation exports |
| Asset not found | Asset publishing or reference generation failed | Verify the bootstrap bucket or ECR repository and publishing permissions |

### Inspect failed CloudFormation resources

```bash
aws cloudformation describe-stack-events \
  --stack-name ApplicationStack \
  --region ap-south-1 \
  --query "StackEvents[?ResourceStatus=='CREATE_FAILED' || ResourceStatus=='UPDATE_FAILED'].[LogicalResourceId,ResourceType,ResourceStatusReason]" \
  --output table
```

Start with the earliest relevant failure rather than focusing only on the final `ROLLBACK_COMPLETE` or `UPDATE_ROLLBACK_COMPLETE` status.

The final rollback status often describes the outcome of the failed deployment, not the original cause.

## Security Best Practices

CDK deployment permissions are part of the infrastructure security boundary.

Apply the following controls:

- Use dedicated deployment roles rather than personal IAM users.
- Prefer OIDC or another federation mechanism for CI/CD authentication.
- Restrict deployment role trust policies to approved principals.
- Apply least privilege to bootstrap and CloudFormation execution roles.
- Restrict `iam:PassRole` to explicitly approved roles.
- Review IAM policy changes during CDK diff and code review.
- Protect production deployment environments with approval controls.
- Encrypt deployment assets and restrict access to bootstrap S3 and ECR resources.
- Enable S3 Block Public Access for asset buckets.
- Avoid placing secrets in CDK context, source code, or CloudFormation outputs.
- Monitor CloudTrail for role assumptions and CloudFormation activity.
- Protect the bootstrap stack from accidental deletion.

### Bootstrap stack termination protection

Termination protection helps prevent accidental deletion of the bootstrap stack.

Enable it during bootstrapping:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --termination-protection
```

Termination protection does not prevent all changes to the stack. It specifically protects against stack deletion through supported CloudFormation operations.

## Reliability, Scalability, and Cost Considerations

### Reliability

- Keep bootstrap resources available for all active deployment environments.
- Use controlled bootstrap updates.
- Keep deployment roles and trust policies consistent across environments.
- Use CloudFormation rollback behavior and inspect failed events.
- Protect stateful resources against accidental replacement or deletion.
- Test recovery procedures for critical infrastructure.

### Scalability

- Use separate CDK stacks for independently managed infrastructure domains.
- Avoid unnecessary cross-stack references.
- Keep application asset packages reasonably small.
- Use reusable constructs for consistent infrastructure patterns.
- Separate account-level foundation infrastructure from application-level stacks.
- Use parallel deployment only when stack dependencies and operational constraints allow it.

### Cost

CDK itself does not charge for synthesis or CLI execution. AWS resources created by the deployed stacks incur normal service charges.

Bootstrap resources may also incur costs:

- S3 storage for deployment assets.
- ECR storage for container images.
- KMS charges if a customer-managed key is configured.
- Data transfer and API usage associated with asset publishing.

Use lifecycle policies and asset cleanup procedures where appropriate. Do not manually delete bootstrap assets that may still be referenced by active deployments.

## Common Mistakes and Production Pitfalls

### Treating bootstrap as application deployment

Bootstrapping prepares an account and Region. It does not create the application's Lambda functions, databases, APIs, or networking resources.

**Avoidance:** Bootstrap the environment, then deploy application stacks separately.

### Bootstrapping the wrong account

A local AWS profile or assumed role may point to an unexpected account.

**Avoidance:** Verify the identity with `aws sts get-caller-identity` and explicitly specify the target environment.

### Using AdministratorAccess without justification

Broad CloudFormation execution permissions increase the impact of compromised deployment workflows and infrastructure changes.

**Avoidance:** Define a least-privilege execution policy and review it as the application evolves.

### Confusing deployment and execution roles

The CI/CD identity, CDK deployment role, CloudFormation execution role, and application runtime role have different responsibilities.

**Avoidance:** Design and audit each identity separately.

### Using hotswap in production

Hotswap can update supported resources outside the normal CloudFormation deployment path and introduce drift.

**Avoidance:** Use hotswap for development and standard CloudFormation-backed deployments for production.

### Ignoring synthesized templates

CDK source code is not the final infrastructure definition. Constructs can generate additional resources and IAM policies.

**Avoidance:** Synthesize and inspect templates during code review and CI validation.

### Deleting the bootstrap stack

Application deployments may stop working when shared bootstrap resources are removed.

**Avoidance:** Protect the bootstrap stack and treat its lifecycle as shared platform infrastructure.

### Assuming cross-account trust is sufficient

A trust relationship alone does not guarantee that a deployment principal can successfully publish assets and execute CloudFormation operations.

**Avoidance:** Validate the complete chain of role assumptions, identity permissions, resource policies, and CloudFormation execution permissions.

### Failing to review destructive changes

A CDK deployment can trigger resource replacement or deletion.

**Avoidance:** Review diffs, CloudFormation change sets, retention policies, and service-specific replacement semantics before production deployment.

## Key Takeaways

- CDK bootstrapping prepares an AWS account and Region with shared resources and IAM roles required for deployments; it does not deploy application infrastructure.
- The CDK deployment process synthesizes CloudFormation templates, publishes assets to S3 or ECR, and uses CloudFormation to provision resources.
- Deployment roles, publishing roles, CloudFormation execution roles, and application runtime roles have distinct responsibilities and should follow least-privilege principles.
- Production deployments should use controlled CI/CD workflows, short-lived credentials, reviewed infrastructure changes, and standard CloudFormation-backed deployments.
- Treat bootstrap updates, cross-account trust, stack dependencies, and destructive resource changes as platform-level operational concerns.