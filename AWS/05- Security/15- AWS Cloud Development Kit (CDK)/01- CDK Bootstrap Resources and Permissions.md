# 01- CDK Bootstrap Resources and Permissions

## Overview

AWS Cloud Development Kit (CDK) bootstrap resources provide the AWS infrastructure and permissions required to deploy CDK applications. Bootstrapping prepares an AWS environment to receive deployments by provisioning resources such as an Amazon S3 asset bucket, an Amazon ECR repository, IAM roles, and deployment-support infrastructure.

A CDK environment is a specific AWS account and Region. Each account-Region combination must be bootstrapped before CDK deployments that depend on the bootstrap resources can run.

Bootstrap configuration is a security boundary. It determines which principals can publish assets, assume deployment roles, create CloudFormation stacks, and pass IAM roles to AWS services. An overly permissive bootstrap configuration can give deployment pipelines or developers broader access than intended.

This document covers:

- CDK bootstrap architecture and resource lifecycle.
- The modern bootstrap template and its IAM roles.
- Bootstrap versions and compatibility.
- Deployment permissions and trust relationships.
- Secure bootstrapping for CI/CD and multi-account environments.
- Customization, validation, troubleshooting, and operational practices.

## Why CDK Bootstrapping Is Required

CDK applications are not deployed directly from source code. The CDK CLI first synthesizes the application into a CloudFormation template and identifies deployment assets.

Assets can include:

- Lambda deployment packages.
- Docker container images.
- File and directory assets.
- Supporting templates and configuration files.

CloudFormation needs access to these assets when creating or updating resources. The CDK bootstrap infrastructure provides a standardized mechanism for publishing and consuming them.

Without bootstrapping, deployment operations can fail because the required asset storage, image repository, or deployment roles do not exist.

### Deployment lifecycle

```mermaid
flowchart TD
    A["CDK Application"] --> B["CDK CLI"]
    B --> C["Synthesize CloudFormation Template"]
    C --> D["Identify File and Docker Assets"]
    D --> E["Assume Bootstrap Publishing Roles"]
    E --> F["Publish Assets"]
    F --> G["Assume CloudFormation Deployment Role"]
    G --> H["Deploy CloudFormation Stack"]
    H --> I["Provision AWS Resources"]
```

The bootstrap stack is deployed separately from application stacks. It establishes shared deployment infrastructure that subsequent CDK deployments can reuse.

## CDK Environment

A CDK environment identifies the AWS account and Region where a stack is deployed.

```python
from aws_cdk import App, Environment, Stack
from constructs import Construct


class ApplicationStack(Stack):
    def __init__(self, scope: Construct, construct_id: str, **kwargs):
        super().__init__(scope, construct_id, **kwargs)


app = App()

ApplicationStack(
    app,
    "ApplicationStack",
    env=Environment(
        account="123456789012",
        region="ap-south-1",
    ),
)

app.synth()
```

The environment is important because bootstrap resources are scoped to an account and Region.

For example:

| Account | Region | Bootstrap stack |
|---|---|---|
| Development | `ap-south-1` | `CDKToolkit` |
| Development | `us-east-1` | `CDKToolkit` |
| Staging | `ap-south-1` | `CDKToolkit` |
| Production | `ap-south-1` | `CDKToolkit` |

Each environment requires its own bootstrap deployment.

The default bootstrap stack name is `CDKToolkit`, although a custom name can be specified.

### Environment configuration

A typical CDK application can deploy to multiple environments:

```python
from aws_cdk import App, Environment

app = App()

environments = {
    "development": Environment(
        account="111111111111",
        region="ap-south-1",
    ),
    "production": Environment(
        account="222222222222",
        region="ap-south-1",
    ),
}

for environment_name, environment in environments.items():
    ApplicationStack(
        app,
        f"ApplicationStack-{environment_name}",
        env=environment,
    )

app.synth()
```

The deployment pipeline must bootstrap each target environment before deploying application stacks.

## Modern CDK Bootstrap Architecture

Modern CDK bootstrapping uses a standardized CloudFormation template that creates the resources required for asset publishing and deployment.

The modern bootstrap template typically provisions:

| Resource | Purpose |
|---|---|
| S3 asset bucket | Stores file assets and deployment-related files |
| ECR repository | Stores Docker image assets |
| File publishing role | Allows trusted principals to publish file assets |
| Image publishing role | Allows trusted principals to publish container images |
| Deployment action role | Allows deployment principals to initiate deployments |
| CloudFormation execution role | Provides permissions used by CloudFormation during deployment |
| Lookup role | Allows CDK context lookups |
| Bootstrap version parameter | Records the deployed bootstrap template version |

The exact resources and policies depend on the bootstrap template version and configuration.

### Architecture

```mermaid
flowchart TB
    subgraph Pipeline["CI/CD Pipeline"]
        CLI["CDK CLI"]
        Identity["Pipeline Deployment Identity"]
    end

    subgraph Bootstrap["CDK Bootstrap Stack"]
        FileRole["File Publishing Role"]
        ImageRole["Image Publishing Role"]
        DeployRole["Deployment Action Role"]
        LookupRole["Lookup Role"]
        ExecRole["CloudFormation Execution Role"]
        S3["S3 Asset Bucket"]
        ECR["ECR Asset Repository"]
    end

    subgraph Target["Application Deployment"]
        CFN["AWS CloudFormation"]
        Resources["Application Resources"]
    end

    Identity --> CLI
    CLI --> FileRole
    CLI --> ImageRole
    CLI --> DeployRole
    CLI --> LookupRole

    FileRole --> S3
    ImageRole --> ECR
    DeployRole --> CFN
    CFN --> ExecRole
    ExecRole --> Resources
```

The separation of roles allows different deployment operations to use different permissions.

For example, publishing a Docker image does not inherently require the same permissions as creating an IAM role through CloudFormation.

## Bootstrap Resources

### S3 Asset Bucket

The bootstrap S3 bucket stores file assets required during deployment.

Examples include:

- Lambda deployment archives.
- File assets referenced by CDK constructs.
- Deployment-related files.
- Other synthesized assets uploaded by the CDK CLI.

The CDK CLI uploads assets before CloudFormation consumes them.

A typical asset publishing flow is:

1. CDK synthesizes the application.
2. CDK calculates asset identifiers and hashes.
3. The CLI assumes the file publishing role.
4. The asset is uploaded to the bootstrap bucket.
5. The CloudFormation template references the published asset.
6. CloudFormation retrieves the asset during deployment.

The asset bucket is not intended to be a general-purpose application data bucket.

**Production considerations:**

- Restrict access to the publishing role and authorized deployment principals.
- Preserve the bucket's encryption and access-control configuration.
- Avoid manually modifying bootstrap-managed bucket policies.
- Monitor storage usage and access patterns.
- Apply lifecycle policies only after understanding which assets may be required for future deployments or rollbacks.
- Avoid deleting the bucket while deployed stacks still reference its assets.

### ECR Asset Repository

The bootstrap ECR repository stores Docker images used by CDK deployments.

For example, a CDK application may define a Lambda function using a Docker image asset or deploy a containerized workload.

The CDK CLI builds and publishes the image before CloudFormation deploys the consuming resource.

Typical flow:

```mermaid
sequenceDiagram
    participant CLI as CDK CLI
    participant Role as Image Publishing Role
    participant ECR as Amazon ECR
    participant CFN as CloudFormation
    participant Service as Target AWS Service

    CLI->>Role: Assume publishing role
    CLI->>ECR: Authenticate and push image
    ECR-->>CLI: Image available
    CLI->>CFN: Deploy template referencing image
    CFN->>Service: Create or update resource
    Service->>ECR: Retrieve image when required
```

The repository is managed as part of the bootstrap infrastructure.

**Production considerations:**

- Restrict image publishing permissions.
- Keep image repository access separate from application runtime permissions.
- Configure image retention and cleanup carefully.
- Ensure target AWS services can retrieve the image.
- Consider cross-account image access when deploying workloads across accounts.
- Avoid manually deleting images that may be referenced by deployed resources.

## Bootstrap IAM Roles

IAM roles are the most security-sensitive part of the bootstrap stack.

The modern bootstrap template separates deployment responsibilities into multiple roles.

| Role | Typical responsibility |
|---|---|
| Deployment action role | Initiates CloudFormation deployments |
| File publishing role | Publishes file assets to S3 |
| Image publishing role | Publishes Docker images to ECR |
| Lookup role | Performs CDK environment lookups |
| CloudFormation execution role | Executes resource operations defined by the deployment template |

The actual role names normally include the bootstrap qualifier and account identifier.

For the default qualifier `hnb659fds`, examples include:

```text
cdk-hnb659fds-deploy-role-123456789012-ap-south-1
cdk-hnb659fds-file-publishing-role-123456789012-ap-south-1
cdk-hnb659fds-image-publishing-role-123456789012-ap-south-1
cdk-hnb659fds-lookup-role-123456789012-ap-south-1
cdk-hnb659fds-cfn-exec-role-123456789012-ap-south-1
```

These names are examples of the default naming convention. Custom qualifiers and bootstrap configuration can change them.

### Deployment action role

The deployment action role is assumed by the CDK CLI or deployment principal.

Its responsibilities typically include:

- Initiating CloudFormation stack operations.
- Passing the CloudFormation execution role to CloudFormation.
- Accessing deployment-related resources as required by the bootstrap template.

It does not necessarily need direct permissions to create every application resource. Those permissions are generally associated with the CloudFormation execution role.

### File publishing role

The file publishing role allows the CDK CLI to upload assets to the bootstrap S3 bucket.

Its permissions typically include operations such as:

- Uploading objects.
- Reading or checking published objects.
- Accessing the bucket's encryption configuration where required.

The role should be trusted only by approved deployment identities.

### Image publishing role

The image publishing role allows the CDK CLI to publish Docker images to the bootstrap ECR repository.

Its responsibilities include:

- Obtaining an ECR authorization token.
- Checking repository metadata.
- Uploading image layers.
- Publishing image manifests.

The role should not be used as the runtime identity of an application container.

### Lookup role

CDK context lookups retrieve information about an environment during synthesis.

Examples include:

- VPC discovery.
- Availability Zone discovery.
- Hosted zone discovery.
- Existing security group or resource lookups.

The lookup role provides read-oriented access for these operations.

Lookup permissions should be restricted to the information required by the CDK application.

### CloudFormation execution role

The CloudFormation execution role is assumed by CloudFormation when it creates, updates, or deletes application resources.

It is especially important because it defines the maximum permissions available to CloudFormation during deployment.

For example, a stack that creates an S3 bucket, Lambda function, and IAM role requires the execution role to have the corresponding permissions.

The execution role is not the same as the developer's identity or the CI/CD runner's initial IAM role.

**Security recommendation:** Use a purpose-designed execution policy instead of granting unrestricted administrative permissions.

## Trust Relationships and Deployment Permissions

A role's permissions policy determines what the role can do. Its trust policy determines which principals can assume it.

Both must be configured correctly.

### Trust policy

A trust relationship allows an external deployment identity to assume a bootstrap role.

For example, a target account can trust a specific CI/CD account or deployment role.

Conceptual trust relationship:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustDeploymentRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:role/ProductionDeploymentRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This is an illustrative trust policy. The actual bootstrap template generates role trust policies according to its configuration.

For cross-account deployments, the source deployment role must also have permission to call `sts:AssumeRole` on the target role.

The target role must trust the source principal.

### Cross-account deployment flow

```mermaid
sequenceDiagram
    participant CI as CI/CD Account
    participant Source as Source Deployment Role
    participant Target as Target AWS Account
    participant Bootstrap as Bootstrap Deployment Role
    participant CFN as CloudFormation
    participant Exec as Execution Role

    CI->>Source: Obtain deployment credentials
    Source->>Target: sts:AssumeRole
    Target-->>Source: Temporary credentials
    Source->>Bootstrap: Assume bootstrap role
    Bootstrap-->>Source: Temporary deployment credentials
    Source->>CFN: Create or update stack
    CFN->>Exec: Assume execution role
    Exec->>Target: Create or update resources
```

### Permission layers

A secure deployment requires permissions at multiple layers.

| Layer | Required authorization |
|---|---|
| CI/CD identity | Permission to assume the required bootstrap roles |
| Bootstrap role trust policy | Trusts the approved deployment principal |
| Publishing role | Allows asset publishing |
| Deployment action role | Allows deployment orchestration |
| CloudFormation execution role | Allows required resource operations |
| Resource policies | Allow required service and cross-account access |

A successful `AssumeRole` operation does not guarantee that the deployment will succeed. The assumed role must also have the required permissions.

## Bootstrap Version Compatibility

The bootstrap stack includes a version parameter that identifies the deployed bootstrap template version.

CDK CLI and framework features can require a minimum bootstrap version.

For example, newer deployment capabilities may require resources or permissions that are not present in older bootstrap templates.

The CLI checks the bootstrap version when deploying and can reject an environment that does not meet the required version.

Inspect the deployed bootstrap version:

```bash
aws ssm get-parameter \
  --name /cdk-bootstrap/hnb659fds/version \
  --region ap-south-1 \
  --query 'Parameter.Value' \
  --output text
```

The default bootstrap qualifier is `hnb659fds`. If a custom qualifier is used, the parameter path changes accordingly.

The bootstrap version parameter is stored in AWS Systems Manager Parameter Store.

### Version management recommendations

- Keep bootstrap environments compatible with the CDK CLI and framework versions used by the deployment pipeline.
- Upgrade bootstrap stacks deliberately.
- Test bootstrap changes in a non-production account first.
- Avoid manually editing the bootstrap version parameter.
- Do not assume that changing the version parameter upgrades the underlying resources.
- Review the synthesized bootstrap template when changing deployment configuration.

A bootstrap version mismatch is an infrastructure compatibility problem, not necessarily an application code problem.

## Bootstrapping an AWS Environment

The CDK CLI provides the `bootstrap` command.

### Basic bootstrap

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

The command deploys the bootstrap CloudFormation stack into the specified account and Region.

The CLI must have credentials that allow it to deploy the bootstrap stack.

### Verify the active AWS identity

Before bootstrapping, verify the identity used by the CLI:

```bash
aws sts get-caller-identity
```

Example output:

```json
{
  "UserId": "AIDAXXXXXXXXXXXXXXXX",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/deployment-user"
}
```

Confirm that the account and Region match the intended environment.

### Bootstrap a specific account and Region

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --profile production
```

### Bootstrap using a custom qualifier

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --qualifier prod12345
```

The qualifier is used in resource naming and related bootstrap configuration.

Stacks using a custom qualifier must be configured consistently with the bootstrap environment.

### Bootstrap using a custom execution policy

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --cloudformation-execution-policies \
  arn:aws:iam::123456789012:policy/CDKProductionExecutionPolicy
```

The supplied policy controls the permissions available to the CloudFormation execution role.

This is a security-critical configuration. The policy must include all permissions required by the application stacks while avoiding unnecessary privileges.

### Bootstrap using a custom deployment trust relationship

```bash
cdk bootstrap \
  aws://222222222222/ap-south-1 \
  --trust 111111111111 \
  --cloudformation-execution-policies \
  arn:aws:iam::222222222222:policy/CDKProductionExecutionPolicy
```

This example allows the specified AWS account to be trusted for deployment according to the generated bootstrap role configuration.

Trusting an entire account can be broader than trusting a specific deployment role. Use the narrowest supported trust configuration for the CDK version and deployment architecture in use.

## Customizing Bootstrap Resources

The CDK bootstrap command supports customization of the generated bootstrap stack.

Common customization requirements include:

- Custom S3 bucket names.
- Custom ECR repository names.
- Custom bootstrap qualifiers.
- Custom CloudFormation execution policies.
- Trusted deployment accounts.
- Custom KMS encryption keys.
- Custom bootstrap stack names.

### Custom bootstrap stack name

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --toolkit-stack-name CDKToolkitProduction
```

A custom stack name can help separate bootstrap infrastructure for different deployment workflows.

However, all related CDK deployment configuration must reference the correct bootstrap stack.

### Custom S3 bucket

A custom bucket name can be configured using the bootstrap command's supported bucket configuration options.

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --bootstrap-bucket-name company-cdk-assets-production
```

S3 bucket names are globally unique within an AWS partition. Choose a naming convention that avoids collisions.

### Custom KMS encryption key

The bootstrap asset bucket can use a customer-managed KMS key.

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --bootstrap-kms-key-id \
  arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555
```

When using a customer-managed key, verify:

- The key exists in the target Region.
- The publishing role can use the key as required.
- The KMS key policy permits the required operations.
- CloudFormation and other relevant deployment principals have the necessary access.
- Key lifecycle and deletion policies are appropriate.

KMS key authorization is separate from S3 bucket authorization. A valid S3 permission does not automatically grant permission to use the encryption key.

### Custom bootstrap template

For advanced requirements, the bootstrap template can be customized and deployed through the CDK CLI.

A common workflow is:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --show-template > bootstrap-template.yaml
```

Review the generated template and apply controlled changes.

Deploy the customized template:

```bash
cdk bootstrap \
  aws://123456789012/ap-south-1 \
  --template bootstrap-template.yaml
```

Custom templates introduce maintenance responsibility.

**Production recommendations:**

- Start with the current CDK-generated template.
- Keep customizations minimal.
- Preserve required resources, outputs, parameters, and metadata.
- Validate IAM policies and trust relationships.
- Track the customized template in version control.
- Review changes when upgrading the CDK CLI.
- Test changes in a non-production environment.
- Do not assume that a custom template remains compatible with future CDK features.

## Least-Privilege Execution Policies

The CloudFormation execution role is a critical security boundary.

If it has unrestricted administrative permissions, any deployment template accepted by the deployment process may be able to create or modify a broad range of resources.

A restricted execution policy should grant only the permissions needed by the application.

### Example execution policy

The following policy is illustrative for a deployment that manages selected S3 and Lambda resources. It is not a complete policy for every CDK application.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageApplicationLambdaFunctions",
      "Effect": "Allow",
      "Action": [
        "lambda:CreateFunction",
        "lambda:UpdateFunctionCode",
        "lambda:UpdateFunctionConfiguration",
        "lambda:DeleteFunction",
        "lambda:GetFunction",
        "lambda:TagResource",
        "lambda:UntagResource"
      ],
      "Resource": "arn:aws:lambda:ap-south-1:123456789012:function:application-*"
    },
    {
      "Sid": "ManageApplicationBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:CreateBucket",
        "s3:DeleteBucket",
        "s3:PutBucketPolicy",
        "s3:GetBucketPolicy",
        "s3:PutEncryptionConfiguration",
        "s3:GetEncryptionConfiguration",
        "s3:PutBucketTagging",
        "s3:GetBucketTagging"
      ],
      "Resource": "arn:aws:s3:::application-*"
    }
  ]
}
```

This policy is only a starting point. Real deployments may require additional permissions for:

- IAM role and policy creation.
- Lambda execution roles and permissions.
- CloudWatch log groups.
- API Gateway.
- DynamoDB.
- VPC networking.
- KMS.
- EventBridge.
- SQS and SNS.
- CloudFormation-managed service integrations.

Some AWS actions require `"Resource": "*"` because the service does not support resource-level authorization for those operations. Add such permissions only when required.

### IAM permission boundaries

Permission boundaries can constrain the maximum permissions that IAM roles created by CloudFormation may receive.

They are useful when application teams can deploy infrastructure but must not create privileged IAM roles.

A permission boundary does not grant permissions. It limits the maximum permissions that identity-based policies can grant.

When using permission boundaries:

- Ensure the execution role can attach the required boundary.
- Ensure the boundary permits the intended application operations.
- Prevent deployment templates from creating privileged roles without the boundary.
- Validate generated IAM resources before deployment.

## Secure CI/CD Integration

A production deployment pipeline should use short-lived credentials and role assumption rather than long-lived IAM user access keys.

A typical architecture separates the pipeline identity from the target account's bootstrap roles.

### Recommended architecture

```mermaid
flowchart TB
    subgraph CI["CI/CD Platform"]
        Runner["Deployment Runner"]
        OIDC["OIDC Identity Provider"]
        SourceRole["Source Deployment Role"]
    end

    subgraph AWS["AWS Deployment Account"]
        Bootstrap["CDK Bootstrap Roles"]
        S3["Bootstrap S3 Bucket"]
        ECR["Bootstrap ECR Repository"]
        CFN["CloudFormation"]
        Exec["Execution Role"]
        App["Application Resources"]
    end

    Runner --> OIDC
    OIDC --> SourceRole
    SourceRole --> Bootstrap
    Bootstrap --> S3
    Bootstrap --> ECR
    Bootstrap --> CFN
    CFN --> Exec
    Exec --> App
```

### Pipeline deployment sequence

1. The CI/CD runner authenticates using an approved identity provider.
2. The runner obtains short-lived AWS credentials.
3. The deployment identity assumes the appropriate bootstrap roles.
4. The CDK CLI synthesizes the application.
5. File and Docker assets are published.
6. The deployment action role initiates CloudFormation deployment.
7. CloudFormation assumes its execution role.
8. CloudFormation creates or updates application resources.

### GitHub Actions example

The following example uses GitHub Actions OIDC authentication and the CDK CLI.

The AWS role must already trust the GitHub OIDC provider and restrict access to the intended repository and branch or deployment environment.

```yaml
name: CDK Deployment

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

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Configure Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Configure Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install CDK CLI
        run: npm install --global aws-cdk

      - name: Install Python dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/GitHubActionsDeploymentRole
          aws-region: ap-south-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: Synthesize CDK application
        run: cdk synth

      - name: Deploy CDK application
        run: cdk deploy --require-approval broadening
```

For production, pin third-party GitHub Actions to reviewed commit SHAs rather than relying indefinitely on mutable version tags. Pin and test the CDK CLI and application dependencies as part of the repository's dependency management strategy.

The deployment role should have only the permissions required to assume the target bootstrap roles and perform approved deployment operations.

### OIDC trust policy considerations

The source role's trust policy should restrict:

- The OIDC provider.
- The repository or organization.
- The intended branch or protected environment.
- The expected audience.
- The permitted workflow identity where supported.

Avoid trusting every repository in an organization unless that is an intentional security design.

## Multi-Account and Multi-Region Bootstrapping

Organizations commonly use separate AWS accounts for development, staging, and production.

Each account and Region must be bootstrapped independently.

For example:

```bash
cdk bootstrap aws://111111111111/ap-south-1
cdk bootstrap aws://222222222222/ap-south-1
cdk bootstrap aws://333333333333/ap-south-1

cdk bootstrap aws://333333333333/us-east-1
```

A centralized deployment account can assume roles in workload accounts.

### Multi-account architecture

```mermaid
flowchart TB
    Pipeline["Central CI/CD Account"]

    subgraph Dev["Development Account"]
        DevBootstrap["CDK Bootstrap Stack"]
        DevApp["Development Workloads"]
    end

    subgraph Stage["Staging Account"]
        StageBootstrap["CDK Bootstrap Stack"]
        StageApp["Staging Workloads"]
    end

    subgraph Prod["Production Account"]
        ProdBootstrap["CDK Bootstrap Stack"]
        ProdApp["Production Workloads"]
    end

    Pipeline --> DevBootstrap
    Pipeline --> StageBootstrap
    Pipeline --> ProdBootstrap

    DevBootstrap --> DevApp
    StageBootstrap --> StageApp
    ProdBootstrap --> ProdApp
```

**Production recommendations:**

- Use separate deployment roles for different environments.
- Restrict production deployment to approved workflows.
- Avoid sharing broad administrative roles across accounts.
- Use explicit account and Region configuration.
- Keep bootstrap configuration consistent where practical.
- Validate trust relationships after account or pipeline changes.
- Use separate approval and release controls for production.
- Monitor CloudFormation and IAM activity across accounts.

## Inspecting Bootstrap Resources

The bootstrap stack is managed through CloudFormation.

### Describe the bootstrap stack

```bash
aws cloudformation describe-stacks \
  --stack-name CDKToolkit \
  --region ap-south-1
```

### List bootstrap stack resources

```bash
aws cloudformation list-stack-resources \
  --stack-name CDKToolkit \
  --region ap-south-1
```

### Inspect bootstrap stack outputs

```bash
aws cloudformation describe-stacks \
  --stack-name CDKToolkit \
  --region ap-south-1 \
  --query 'Stacks[0].Outputs'
```

### Inspect bootstrap version

```bash
aws ssm get-parameter \
  --name /cdk-bootstrap/hnb659fds/version \
  --region ap-south-1
```

### Inspect IAM roles

```bash
aws iam list-roles \
  --query "Roles[?contains(RoleName, 'cdk-hnb659fds')].RoleName"
```

### Inspect a role's trust policy

```bash
aws iam get-role \
  --role-name cdk-hnb659fds-deploy-role-123456789012-ap-south-1 \
  --query 'Role.AssumeRolePolicyDocument'
```

### Inspect attached policies

```bash
aws iam list-attached-role-policies \
  --role-name cdk-hnb659fds-cfn-exec-role-123456789012-ap-south-1
```

These commands help diagnose missing roles, incorrect trust relationships, and unexpected policy attachments.

## Bootstrap Security Best Practices

### Protect deployment identities

Use short-lived credentials through OIDC or an approved federation mechanism.

Avoid:

- Long-lived access keys in CI/CD variables.
- Shared IAM users for deployment.
- Broad trust relationships.
- Unrestricted cross-account role assumption.

### Restrict execution permissions

The CloudFormation execution role should have the minimum permissions needed by the deployed infrastructure.

For sensitive production environments:

- Use dedicated execution policies.
- Apply permission boundaries where appropriate.
- Review IAM changes in synthesized templates.
- Require approval for privilege broadening.
- Separate application deployment permissions from security administration.

### Protect bootstrap assets

The bootstrap S3 bucket and ECR repository contain deployment artifacts.

Protect them through:

- Least-privilege IAM policies.
- Appropriate encryption.
- Restricted bucket and repository access.
- CloudTrail auditing.
- Lifecycle and retention policies designed around rollback requirements.

### Protect KMS keys

If the bootstrap bucket uses a customer-managed KMS key:

- Restrict key administration.
- Grant only the necessary cryptographic permissions.
- Monitor key usage.
- Avoid disabling or deleting keys that protect required deployment assets.
- Ensure cross-account deployment principals have the necessary key access.

### Review bootstrap changes

Treat bootstrap stack changes as infrastructure security changes.

Before applying an update:

1. Review the generated CloudFormation template.
2. Inspect IAM policy changes.
3. Inspect role trust policy changes.
4. Check resource replacements and deletions.
5. Validate deployment compatibility.
6. Test in a non-production environment.

## Monitoring and Auditing

Bootstrap resources are shared infrastructure. Changes can affect multiple application deployments.

Monitoring should cover both deployment activity and the security of bootstrap resources.

| Area | Monitoring approach |
|---|---|
| CloudFormation | Stack deployment events and failures |
| IAM | Role assumption and policy changes |
| STS | Cross-account role assumption activity |
| S3 | Asset bucket access and configuration changes |
| ECR | Image publishing and repository activity |
| KMS | Key usage and key policy changes |
| CI/CD | Deployment failures and approval events |
| Parameter Store | Bootstrap version and configuration changes |

### CloudTrail

CloudTrail records AWS API activity associated with bootstrap resources.

Useful events include:

- `AssumeRole`
- `CreateStack`
- `UpdateStack`
- `DeleteStack`
- `PutBucketPolicy`
- `PutObject`
- `CreateRepository`
- `PutRolePolicy`
- `AttachRolePolicy`
- `CreateGrant`

The exact event set depends on the operations being performed.

Use CloudTrail to investigate unexpected role assumptions, policy modifications, and bootstrap resource changes.

### CloudWatch

CloudFormation events and deployment pipeline logs provide operational visibility.

Useful alerts include:

- Bootstrap stack update failures.
- Repeated deployment failures.
- Unexpected role assumption patterns.
- Unauthorized asset publishing attempts.
- Changes to critical bootstrap resources.
- KMS access failures.

Avoid logging temporary credentials, secret values, or sensitive deployment parameters.

## Reliability, Availability, and Disaster Recovery

Bootstrap infrastructure is a deployment dependency rather than an application runtime dependency.

An application can continue serving requests even if the CDK bootstrap stack is temporarily unavailable. However, new deployments and updates may fail.

### Reliability considerations

- Keep the bootstrap stack in a stable state.
- Avoid manual changes to managed resources.
- Protect the bootstrap asset bucket from accidental deletion.
- Maintain the required IAM roles and trust relationships.
- Test deployment recovery after permission or networking changes.
- Preserve asset availability for rollback and recovery workflows.

### Disaster recovery

The bootstrap stack can generally be recreated by running the CDK bootstrap process again with the intended configuration.

However, recreating the stack does not automatically restore every asset or configuration that existed before a destructive failure.

A recovery plan should account for:

- The bootstrap template and its version.
- Custom bootstrap configuration.
- IAM execution and trust policies.
- KMS key availability.
- Asset bucket contents.
- ECR image retention.
- Cross-account trust relationships.
- Deployment pipeline configuration.

For critical environments, maintain the bootstrap configuration in version control and test recovery procedures.

Do not delete and recreate a production bootstrap stack as a routine troubleshooting step. Existing application stacks may still depend on its resources.

## Cost Considerations

CDK bootstrap resources can incur AWS charges.

| Resource | Cost considerations |
|---|---|
| S3 asset bucket | Storage, requests, and data transfer |
| ECR repository | Image storage and data transfer |
| KMS key | Key storage and API requests, depending on key type and usage |
| CloudTrail | Event data storage and delivery configuration |
| CloudWatch | Logs, metrics, and alarms |
| Cross-Region deployment | Data transfer and regional service charges |

The bootstrap stack itself does not represent a single fixed deployment cost. Charges depend on the resources provisioned and how frequently assets are published or retrieved.

Use lifecycle and retention policies carefully. Aggressive cleanup can remove assets required for rollback or redeployment.

## Common Mistakes and Production Pitfalls

| Mistake | Why it happens | Recommended approach |
|---|---|---|
| Deploying without bootstrapping | The target account-Region has no required bootstrap resources | Bootstrap every target environment |
| Bootstrapping the wrong account | CLI credentials point to an unexpected account | Verify identity with `aws sts get-caller-identity` |
| Using the wrong Region | Bootstrap resources are Region-specific | Bootstrap and deploy in the intended Region |
| Granting unrestricted execution permissions | Broad permissions appear to simplify deployment | Use a dedicated, least-privilege execution policy |
| Trusting an entire account unnecessarily | Cross-account configuration is implemented too broadly | Restrict trust to approved deployment principals |
| Confusing the publishing and execution roles | Different deployment stages are treated as one permission boundary | Understand each role's responsibility |
| Manually changing bootstrap-managed resources | Emergency fixes bypass the CDK configuration | Update through a reviewed bootstrap template |
| Deleting the asset bucket | Bootstrap resources are treated as disposable | Preserve assets required by active stacks and rollback |
| Assuming bootstrap upgrades are harmless | New templates may change roles and policies | Review and test bootstrap updates |
| Using long-lived CI/CD credentials | Static credentials are easier to configure initially | Prefer OIDC and temporary credentials |
| Assuming S3 permissions imply KMS access | Encryption authorization is overlooked | Validate both IAM and KMS key policies |
| Reusing one bootstrap qualifier inconsistently | Custom naming is not aligned across environments | Keep qualifier configuration consistent |
| Treating the bootstrap version parameter as an upgrade mechanism | The version value is mistaken for the actual infrastructure | Upgrade the bootstrap stack using the CLI and template |

## Troubleshooting

### Bootstrap version is too old

**Symptom:** CDK reports that the environment's bootstrap stack is outdated.

Check the current version:

```bash
aws ssm get-parameter \
  --name /cdk-bootstrap/hnb659fds/version \
  --region ap-south-1
```

Upgrade the bootstrap stack:

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

Use the same intended qualifier and custom configuration when upgrading.

### Access denied while assuming a bootstrap role

**Possible causes:**

- The source identity lacks `sts:AssumeRole`.
- The target role does not trust the source principal.
- The wrong account or Region is selected.
- An organization SCP or permissions boundary blocks the operation.
- The role name or bootstrap qualifier is incorrect.

Inspect the role:

```bash
aws iam get-role \
  --role-name cdk-hnb659fds-deploy-role-123456789012-ap-south-1
```

Check both the source identity's permissions and the target role's trust policy.

### CloudFormation deployment fails with access denied

**Possible causes:**

- The CloudFormation execution role lacks a required action.
- A permission boundary blocks the operation.
- An SCP denies the action.
- A resource policy blocks access.
- A KMS key policy denies cryptographic access.

Inspect CloudFormation events:

```bash
aws cloudformation describe-stack-events \
  --stack-name ApplicationStack \
  --region ap-south-1
```

Identify the exact failed operation and principal before changing permissions.

### Asset publishing fails

**Possible causes:**

- The file publishing role cannot access the bootstrap bucket.
- The image publishing role lacks ECR permissions.
- The S3 bucket policy denies access.
- KMS authorization is missing.
- The deployment principal cannot assume the publishing role.

Check the bootstrap stack resources and publishing role policies.

### CDK lookup fails

**Possible causes:**

- The lookup role is missing.
- The deployment identity cannot assume the lookup role.
- The lookup role lacks read permissions.
- The application targets the wrong account or Region.

Check the lookup role trust relationship and permissions.

## Interview Questions

### What is CDK bootstrapping?

CDK bootstrapping provisions shared infrastructure in an AWS account and Region so the CDK CLI can publish assets and deploy CloudFormation stacks.

### Why does CDK require an S3 bucket?

The bootstrap S3 bucket stores file assets, such as Lambda deployment packages, that must be available to CloudFormation during deployment.

### What is the purpose of the ECR repository?

It stores Docker image assets built and published by the CDK CLI for deployments that use container images.

### What is the difference between the deployment role and the CloudFormation execution role?

The deployment role allows the CDK CLI to initiate deployment operations. The CloudFormation execution role provides the permissions CloudFormation uses to create, update, and delete application resources.

### Why are multiple IAM roles used in the bootstrap stack?

Role separation provides distinct permission boundaries for asset publishing, image publishing, lookups, and CloudFormation deployment. This reduces the need for a single deployment identity to have every permission.

### What is the CDK bootstrap qualifier?

The qualifier is a naming component used to distinguish bootstrap resources. It allows different bootstrap configurations to coexist, provided the CDK application and deployment configuration reference the correct qualifier.

### Does bootstrapping need to be performed in every Region?

Yes. Bootstrap resources are deployed into a specific account and Region. Each target account-Region environment must be bootstrapped independently.

### Why is the CloudFormation execution policy security-sensitive?

It determines the maximum permissions available to CloudFormation when deploying application resources. An unrestricted policy can allow deployment templates to create or modify privileged resources.

### Can a CDK application deploy across AWS accounts?

Yes. Cross-account deployment requires appropriate trust relationships, role assumption permissions, and bootstrapped target environments.

### Does deleting the bootstrap stack delete application stacks?

Deleting the bootstrap stack does not automatically delete application stacks, but it can break future deployments and access to assets required by existing stacks. It can also remove shared deployment infrastructure that application stacks depend on operationally.

## Key Takeaways

- CDK bootstrapping provisions account- and Region-specific infrastructure required for asset publishing and CloudFormation deployments.
- The modern bootstrap stack separates deployment, file publishing, image publishing, lookup, and CloudFormation execution responsibilities.
- The CloudFormation execution role is a critical security boundary and should use a least-privilege policy.
- Secure CI/CD deployments should use short-lived credentials, restricted trust relationships, and explicit cross-account authorization.
- Treat bootstrap upgrades, custom templates, IAM changes, and asset retention as controlled infrastructure operations.