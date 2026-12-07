# 01- AWS CDK CLI Commands

## Overview

The AWS Cloud Development Kit (AWS CDK) CLI is the command-line interface used to manage CDK applications and deploy infrastructure defined in code. It provides commands for synthesizing CloudFormation templates, comparing deployed infrastructure with local definitions, deploying stacks, managing bootstrap resources, and inspecting deployment environments.

The CDK CLI is part of the infrastructure development and deployment workflow. It is commonly used locally by developers and in CI/CD pipelines to automate infrastructure provisioning.

A typical CDK workflow is:

1. Define infrastructure using a supported programming language such as Python or TypeScript.
2. Install project dependencies.
3. Synthesize the CDK application into CloudFormation templates.
4. Review the generated templates and deployment differences.
5. Bootstrap the target AWS environment when required.
6. Deploy the required stacks.
7. Monitor deployment results and validate the provisioned resources.

The CLI does not directly provision most AWS resources. It synthesizes CloudFormation templates and uses AWS deployment mechanisms to create or update infrastructure.

## AWS CDK CLI Architecture

The CDK CLI coordinates the local CDK application, CloudFormation synthesis, AWS credentials, and deployment process.

```mermaid
flowchart TD
    A[Developer or CI/CD Pipeline] --> B[AWS CDK CLI]
    B --> C[CDK Application]
    C --> D[Application Entry Point]
    D --> E[Stacks and Constructs]
    E --> F[CDK Synthesis]
    F --> G[CloudFormation Templates]
    G --> H[AWS Credentials and Environment]
    H --> I[AWS CloudFormation]
    I --> J[AWS Resources]

    B --> K[CDK Bootstrap Resources]
    K --> I
```

Important components:

| Component | Responsibility |
|---|---|
| CDK CLI | Executes CDK commands and coordinates synthesis and deployment. |
| CDK application | Contains infrastructure definitions. |
| Constructs | Reusable infrastructure building blocks. |
| Stack | Deployment unit mapped to a CloudFormation stack. |
| Cloud assembly | Synthesized output containing templates and deployment metadata. |
| CloudFormation | Provisions and updates AWS resources. |
| Bootstrap resources | Provide deployment infrastructure such as asset storage and publishing roles. |

## Installation and Version Management

### Install the CDK CLI

The CDK CLI is distributed as an npm package.

```bash
npm install -g aws-cdk
```

Verify the installation:

```bash
cdk --version
```

For reproducible development and CI/CD environments, prefer a project-local CLI dependency rather than relying exclusively on a globally installed version.

```bash
npm install --save-dev aws-cdk
```

Run the local CLI through:

```bash
npx cdk --version
```

For Python CDK applications, the CLI is still installed through npm. Python dependencies are managed separately.

### Check CLI and Library Versions

```bash
cdk --version
```

For a Python CDK project:

```bash
python -m pip show aws-cdk-lib
```

For a TypeScript project:

```bash
npm ls aws-cdk-lib
```

The CLI and CDK library versions should be compatible. Pin and review versions as part of the repository's dependency-management process.

## Common CDK CLI Commands

### Command Reference

| Command | Purpose |
|---|---|
| `cdk init` | Creates a new CDK project. |
| `cdk list` | Lists stacks in the CDK application. |
| `cdk synth` | Synthesizes CloudFormation templates. |
| `cdk diff` | Compares local infrastructure with deployed infrastructure. |
| `cdk bootstrap` | Prepares an AWS environment for CDK deployments. |
| `cdk deploy` | Deploys stacks to AWS. |
| `cdk destroy` | Deletes deployed stacks. |
| `cdk context` | Manages cached context values. |
| `cdk doctor` | Checks the CDK project and environment for common issues. |
| `cdk watch` | Watches source changes and applies supported deployment updates. |
| `cdk import` | Imports existing resources into a CloudFormation stack. |
| `cdk migrate` | Migrates supported existing infrastructure into a CDK application. |

Command options and behavior can vary across CLI releases. Check `cdk --help` and the command-specific help output for the installed version.

## Project Initialization

### Create a New CDK Application

```bash
mkdir backend-infrastructure
cd backend-infrastructure
cdk init app --language python
```

Other supported language templates include:

```bash
cdk init app --language typescript
cdk init app --language javascript
cdk init app --language java
cdk init app --language csharp
cdk init app --language go
```

The selected language must have its required runtime and build tooling installed.

### Python Project Setup

A typical Python CDK project contains:

```text
backend-infrastructure/
│
├── app.py
├── backend_infrastructure/
│   ├── __init__.py
│   └── backend_infrastructure_stack.py
│
├── tests/
├── cdk.json
├── requirements.txt
└── README.md
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Linux or macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the application entry point when needed:

```bash
python app.py
```

The CDK CLI normally uses the application command configured in `cdk.json`.

## Application Discovery and Stack Commands

### List Stacks

```bash
cdk list
```

Short form:

```bash
cdk ls
```

Useful when an application contains multiple stacks and only selected stacks should be deployed.

### List Stacks Verbosely

```bash
cdk list --long
```

This displays additional stack information, including environment details where available.

### Select a Stack

Many CDK commands accept stack names as positional arguments.

```bash
cdk synth BackendStack
```

Multiple stacks can be selected:

```bash
cdk synth NetworkStack ApplicationStack
```

Wildcards can be used for stack selection:

```bash
cdk synth "Backend*"
```

Quote wildcard expressions when shell expansion could otherwise interpret them.

## Synthesis Commands

### Synthesize a CloudFormation Template

```bash
cdk synth
```

Synthesize a specific stack:

```bash
cdk synth BackendStack
```

Write synthesized output to a file:

```bash
cdk synth BackendStack > backend-stack.yaml
```

The synthesis process evaluates the CDK application and generates CloudFormation templates and supporting deployment metadata.

### Synthesis Options

| Option | Purpose |
|---|---|
| `--output` | Specifies the cloud assembly output directory. |
| `--quiet` | Reduces nonessential output. |
| `--validation` | Controls supported synthesis validation behavior. |
| `--json` | Emits JSON output where supported. |
| `--path-metadata` | Controls construct path metadata in synthesized templates. |
| `--version-reporting` | Controls CDK version reporting metadata. |

Example:

```bash
cdk synth BackendStack --output cdk.out
```

Inspect the generated CloudFormation template:

```bash
ls cdk.out
```

For production infrastructure, review synthesized templates when changes involve IAM policies, networking, encryption, data retention, or resource replacement.

## Deployment Commands

### Deploy a Stack

```bash
cdk deploy BackendStack
```

Deploy all stacks in the application:

```bash
cdk deploy --all
```

Deploy multiple selected stacks:

```bash
cdk deploy NetworkStack ApplicationStack
```

### Deploy Without Interactive Approval

```bash
cdk deploy BackendStack --require-approval never
```

Approval modes include:

| Mode | Behavior |
|---|---|
| `never` | Does not require approval for security-sensitive changes. |
| `any-change` | Requires approval for any change that requires approval. |
| `broadening` | Requires approval when permissions are broadened. |

For interactive deployments, the default approval behavior is useful because it helps prevent accidental security changes.

In CI/CD, approval behavior should be selected deliberately. A pipeline that uses `never` should have independent review gates, deployment permissions, and change validation.

### Deploy with Asset Publishing

CDK can publish deployment assets such as container images and file assets before deploying the CloudFormation stack.

```bash
cdk deploy BackendStack
```

The CLI determines the required assets from the cloud assembly and publishes them using the bootstrap resources.

### Deploy Without Executing

```bash
cdk deploy BackendStack --method=prepare-change-set
```

This prepares a CloudFormation change set without executing it. Review the resulting change set through CloudFormation before execution.

The exact deployment method options depend on the installed CLI version.

## Infrastructure Difference Commands

### Compare Local and Deployed Infrastructure

```bash
cdk diff
```

Compare a specific stack:

```bash
cdk diff BackendStack
```

Compare all stacks:

```bash
cdk diff --all
```

The command compares the synthesized local template with the deployed stack state where available.

It is especially useful for detecting:

- Resource additions and removals.
- Configuration changes.
- IAM permission changes.
- Security group modifications.
- Resource replacement.
- Encryption configuration changes.

### Diff Against a Specific Environment

CDK environment selection can be configured in the application or through supported CLI context and environment mechanisms.

Example:

```bash
cdk diff BackendStack --profile production
```

The selected AWS profile determines the credentials used for AWS API calls. It does not automatically override an explicitly configured account or Region in the stack.

## Bootstrap Commands

### Bootstrap an AWS Environment

```bash
cdk bootstrap aws://123456789012/ap-south-1
```

Bootstrap prepares the target AWS account and Region for CDK deployments.

It typically creates or updates resources such as:

- An Amazon S3 bucket for file assets.
- An Amazon ECR repository for container assets.
- IAM roles used by the deployment process.
- Supporting bootstrap resources and metadata.

### Bootstrap with a Named Profile

```bash
cdk bootstrap aws://123456789012/ap-south-1 --profile production
```

### Bootstrap with a Qualifier

```bash
cdk bootstrap aws://123456789012/ap-south-1 --qualifier prod123
```

The qualifier distinguishes bootstrap environments and affects generated resource names and references. The CDK application and deployment environment must use compatible bootstrap configuration.

### Bootstrap with a Custom Execution Policy

```bash
cdk bootstrap aws://123456789012/ap-south-1 \
  --cloudformation-execution-policies \
  arn:aws:iam::aws:policy/AdministratorAccess
```

The execution policy controls permissions available to CloudFormation during deployment. Administrator access is shown only as an illustrative example and should not be used as a default production policy.

Use a custom least-privilege policy for production deployments.

### Bootstrap Considerations

- Bootstrap each target account and Region before deploying stacks that require it.
- Treat bootstrap resources as shared deployment infrastructure.
- Review bootstrap template changes before updating production environments.
- Restrict access to publishing and deployment roles.
- Keep the bootstrap qualifier consistent across the application and environment.
- Do not casually delete bootstrap resources; existing deployments may depend on them.

## Context Commands

CDK context stores environment-specific lookup results and user-defined configuration values.

### View Context

```bash
cdk context
```

### Clear Context

```bash
cdk context --clear
```

### Context File

A project can store context values in `cdk.json`:

```json
{
  "app": "python app.py",
  "context": {
    "environment": "development",
    "enableMonitoring": true
  }
}
```

Context values can also be supplied through supported CLI context options:

```bash
cdk synth -c environment=production
```

Read context values in Python:

```python
import aws_cdk as cdk

app = cdk.App()

environment = app.node.try_get_context("environment")
enable_monitoring = app.node.try_get_context("enableMonitoring")

if environment is None:
    raise ValueError("The environment context is required")

print(environment, enable_monitoring)
```

### Context Best Practices

- Commit stable context values when they are part of the infrastructure definition.
- Review generated context changes before committing them.
- Avoid placing credentials or secrets in context files.
- Keep environment-specific configuration explicit.
- Do not assume context values are automatically refreshed; cached lookup values may need deliberate updates.

## Environment and AWS Profile Commands

### Use a Named AWS Profile

```bash
cdk synth --profile development
cdk diff --profile staging
cdk deploy --profile production
```

### Configure the Default AWS Profile

```bash
aws configure
```

### Verify the Active AWS Identity

```bash
aws sts get-caller-identity
```

For deployment automation, use an appropriate IAM role or federated identity rather than long-lived IAM user credentials.

The AWS CLI profile and environment configuration must be consistent with the account and Region targeted by the CDK application.

## Destruction Commands

### Destroy a Stack

```bash
cdk destroy BackendStack
```

Destroy all stacks:

```bash
cdk destroy --all
```

Skip interactive confirmation where supported:

```bash
cdk destroy BackendStack --force
```

Destroying a stack can delete application infrastructure and data. CloudFormation deletion policies, resource retention settings, and service-specific deletion behavior determine what happens to individual resources.

Before destroying production infrastructure:

- Review the stack and dependent resources.
- Verify database and storage retention requirements.
- Confirm backups and recovery procedures.
- Check whether other stacks or applications depend on the resources.
- Require an explicit approval process.

## Development and Debugging Commands

### Run CDK Diagnostics

```bash
cdk doctor
```

This checks the local CDK environment and reports common configuration or compatibility issues.

### Watch for Changes

```bash
cdk watch
```

Watch a specific stack:

```bash
cdk watch BackendStack
```

`cdk watch` is useful during development because it can detect changes and apply supported updates. It is not a substitute for a controlled production deployment pipeline.

### Display Command Help

```bash
cdk --help
```

Get help for a specific command:

```bash
cdk deploy --help
cdk bootstrap --help
cdk synth --help
cdk diff --help
```

### Enable Debug Output

```bash
cdk deploy BackendStack --verbose
```

Use verbose output when investigating:

- Synthesis failures.
- Asset publishing problems.
- Bootstrap role assumptions.
- CloudFormation deployment errors.
- Environment and context resolution.

Avoid sharing verbose logs without checking them for account identifiers, resource names, and other operational details.

## Asset and Cloud Assembly Commands

### Specify the Output Directory

```bash
cdk synth --output cdk.out
```

The output directory contains the cloud assembly, including synthesized templates and asset metadata.

### Inspect the Assembly

```bash
find cdk.out -maxdepth 2 -type f
```

Typical output includes:

```text
cdk.out/
├── BackendStack.template.json
├── manifest.json
├── tree.json
└── asset.<hash>/
```

The exact contents depend on the application and assets.

### Why the Cloud Assembly Matters

The cloud assembly is the deployment input consumed by the CDK CLI. It separates application synthesis from deployment execution.

This separation is useful in CI/CD pipelines:

1. Build and test the CDK application.
2. Synthesize the cloud assembly.
3. Review templates and deployment differences.
4. Publish or retain the assembly as a pipeline artifact.
5. Deploy the approved assembly.

For stronger release reproducibility, deploy the reviewed cloud assembly rather than rebuilding infrastructure definitions independently in a later deployment stage.

## Import and Migration Commands

### Import Existing Resources

```bash
cdk import BackendStack
```

This command supports importing eligible existing resources into a CloudFormation stack.

Import operations require careful resource mapping and CloudFormation-compatible resource definitions. Not every AWS resource supports import.

Before importing:

- Confirm resource import support.
- Back up important resource configuration.
- Ensure the CDK definition matches the existing resource.
- Review the CloudFormation import plan.
- Validate the resulting stack after import.

### Migrate Existing Infrastructure

```bash
cdk migrate --from-scan
```

The migration workflow and supported source options depend on the installed CDK CLI version. Review the current command help before using migration commands in a production account.

Migration output should be treated as an initial infrastructure representation. Review generated constructs, dependencies, permissions, and lifecycle policies before adopting it as the maintained source of truth.

## Useful Command Combinations

### Development Workflow

```bash
cdk list
cdk synth
cdk diff
cdk deploy
```

### Production Deployment Review

```bash
aws sts get-caller-identity

cdk list

cdk synth BackendStack

cdk diff BackendStack --profile production

cdk deploy BackendStack --profile production
```

### Multi-Stack Deployment

```bash
cdk list

cdk synth NetworkStack
cdk synth DatabaseStack
cdk synth ApplicationStack

cdk diff --all

cdk deploy NetworkStack DatabaseStack ApplicationStack
```

Stack dependencies should be defined in the CDK application. CloudFormation deployment order is then coordinated through the generated dependency graph.

## CI/CD Integration

A production CDK pipeline should separate validation, synthesis, review, and deployment.

```mermaid
flowchart TD
    A[Git Push or Pull Request] --> B[Install Dependencies]
    B --> C[Run Unit Tests]
    C --> D[CDK Synthesis]
    D --> E[Template Validation]
    E --> F[CDK Diff and Review]
    F --> G{Approval Required?}
    G -->|Yes| H[Manual Approval]
    G -->|No| I[Deployment Stage]
    H --> I
    I --> J[CDK Deploy]
    J --> K[Post-Deployment Validation]
```

### Example GitHub Actions Workflow

The following example illustrates a basic deployment workflow for a Python CDK application. It assumes GitHub Actions is configured with AWS OIDC trust and the required deployment role permissions.

```yaml
name: CDK Deployment

on:
  push:
    branches:
      - main

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install CDK CLI
        run: npm install --global aws-cdk

      - name: Install Python dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOYMENT_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Verify AWS identity
        run: aws sts get-caller-identity

      - name: Synthesize CDK application
        run: cdk synth

      - name: Deploy CDK application
        run: cdk deploy --all --require-approval never
```

For production use:

- Pin GitHub Actions to reviewed commit SHAs.
- Pin CDK CLI and library versions.
- Use separate deployment roles for development, staging, and production.
- Restrict the OIDC trust policy to the intended repository and branch or environment.
- Add automated tests and template security checks.
- Introduce an approval gate for production.
- Review CloudFormation changes before execution.
- Keep deployment permissions separate from application runtime permissions.

## Security Considerations

The CDK CLI can deploy infrastructure with significant AWS permissions. Its execution identity is therefore part of the infrastructure security boundary.

Recommended controls:

- Use short-lived credentials through IAM roles or OIDC federation.
- Apply least-privilege permissions to deployment roles.
- Restrict CloudFormation execution roles.
- Review IAM policy changes in synthesized templates and diffs.
- Protect production deployment workflows with branch and environment controls.
- Do not store AWS access keys in source code or `cdk.json`.
- Protect bootstrap publishing and deployment roles.
- Audit deployments through CloudTrail and CloudFormation events.

A deployment role and a CloudFormation execution role serve different purposes:

| Role | Responsibility |
|---|---|
| CDK deployment role | Allows the CLI or pipeline to coordinate deployment operations. |
| CloudFormation execution role | Provides permissions for CloudFormation to create, update, and delete resources. |
| Application runtime role | Provides permissions used by the deployed application. |

Avoid granting application runtime permissions to the deployment role or using the deployment role as the application's execution identity.

## Operational Best Practices

### Version Consistency

- Pin the CDK CLI version in CI/CD.
- Pin `aws-cdk-lib` and language-specific dependencies.
- Review CDK upgrade notes before changing major versions.
- Test synthesis and deployment behavior after upgrades.

### Deployment Safety

- Run `cdk diff` before production deployments.
- Review resource replacements and destructive changes.
- Use CloudFormation change sets where additional deployment review is required.
- Protect stateful resources with appropriate retention and deletion policies.
- Avoid deploying unrelated stacks when only one stack needs changes.

### Environment Isolation

- Separate development, staging, and production accounts where practical.
- Use explicit account and Region configuration.
- Keep environment-specific context and configuration controlled.
- Bootstrap each target environment deliberately.

### Observability

Monitor deployments through:

- CDK CLI output.
- CloudFormation stack events.
- CloudTrail API events.
- AWS service metrics and logs.
- CI/CD job results.

A successful CLI command does not replace post-deployment validation. Verify that resources are available, correctly configured, and operational.

## Common Mistakes and Pitfalls

| Mistake | Impact | Recommended Practice |
|---|---|---|
| Deploying without running `cdk diff` | Unexpected infrastructure changes may reach production. | Review the diff before deployment. |
| Using a globally installed, unpinned CLI | Different environments may synthesize or deploy differently. | Pin the CLI version in the project or CI/CD environment. |
| Forgetting to bootstrap an account and Region | Deployment may fail because required bootstrap resources or roles are missing. | Bootstrap the target environment before deployment. |
| Using the wrong AWS profile | Infrastructure may be deployed into the wrong account. | Verify identity with `aws sts get-caller-identity`. |
| Treating `cdk synth` as deployment validation | Synthesis does not prove that AWS will successfully deploy the template. | Validate templates and test deployments in a non-production environment. |
| Using `--require-approval never` without safeguards | Security-sensitive changes may deploy without review. | Use independent review and approval gates. |
| Clearing context without understanding its effect | Lookup results may change and alter synthesized infrastructure. | Review context changes and commit intended updates. |
| Deleting bootstrap resources | Existing deployments may lose access to required publishing or deployment infrastructure. | Treat bootstrap resources as shared infrastructure. |
| Running `cdk destroy` against stateful stacks | Application data or critical resources may be deleted. | Verify retention policies, backups, and dependencies first. |
| Rebuilding the assembly between review and deployment | The deployed template may differ from the reviewed template. | Promote the same reviewed cloud assembly through pipeline stages. |

## Troubleshooting Reference

| Problem | Likely Cause | Investigation |
|---|---|---|
| `Need to perform AWS calls for account ...` | Environment is not explicitly configured or cannot be resolved. | Check stack environment configuration and AWS credentials. |
| Bootstrap version error | Target environment has an outdated bootstrap stack. | Review bootstrap version and update using `cdk bootstrap`. |
| Access denied during deployment | Deployment role or execution role lacks permissions. | Inspect IAM policies, trust relationships, and CloudFormation events. |
| Asset publishing failure | Missing bootstrap resources, insufficient permissions, or asset build failure. | Check S3/ECR publishing permissions and asset metadata. |
| Stack not found | Incorrect stack name or wrong AWS account/Region. | Run `cdk list` and verify the active AWS identity. |
| Unexpected template changes | Context, dependency, or CDK version changes. | Compare `cdk.context.json`, dependencies, and synthesized templates. |
| CloudFormation rollback | Resource configuration or deployment failure. | Inspect CloudFormation stack events and the failed resource. |
| CLI command not recognized | CLI is missing or not available on `PATH`. | Check `cdk --version` and installation configuration. |

## Official References

- [AWS CDK CLI Reference](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)
- [AWS CDK Getting Started](https://docs.aws.amazon.com/cdk/v2/guide/getting_started.html)
- [AWS CDK Bootstrapping](https://docs.aws.amazon.com/cdk/v2/guide/bootstrapping.html)
- [AWS CDK Environments](https://docs.aws.amazon.com/cdk/v2/guide/environments.html)
- [AWS CDK Context](https://docs.aws.amazon.com/cdk/v2/guide/context.html)
- [AWS CDK Pipelines](https://docs.aws.amazon.com/cdk/v2/guide/cdk_pipeline.html)
- [AWS CDK API Reference](https://docs.aws.amazon.com/cdk/api/v2/)

## Key Takeaways

- The CDK CLI synthesizes infrastructure into CloudFormation templates and coordinates deployment through AWS CloudFormation.
- Use `cdk synth`, `cdk diff`, and `cdk deploy` as distinct stages of the infrastructure deployment workflow.
- Bootstrap every target account and Region before deploying stacks that depend on CDK bootstrap resources.
- Use pinned dependencies, short-lived credentials, least-privilege deployment roles, and controlled production approvals.
- Promote the same reviewed cloud assembly through CI/CD stages and validate deployed resources after every deployment.