# 01- AWS CLI and Boto3 Configuration

## Overview

Amazon Simple Queue Service (SQS) can be managed through the AWS CLI and integrated into Python applications using the AWS SDK for Python (Boto3).

The AWS CLI is useful for provisioning queues, inspecting configuration, publishing test messages, receiving messages, and troubleshooting operational issues. Boto3 provides programmatic access to SQS from backend services, workers, scheduled jobs, and event-driven applications.

Both tools use AWS credential providers, IAM authorization, regional service endpoints, and request signing through AWS Signature Version 4.

This document covers:

- AWS CLI installation and configuration.
- AWS credential and profile management.
- Region and endpoint configuration.
- Boto3 installation and client configuration.
- IAM permissions for SQS operations.
- Secure credential handling.
- Connection and permission validation.
- Production configuration for Python applications.
- Common configuration and authentication failures.

## AWS CLI and Boto3 Architecture

AWS CLI and Boto3 use the same underlying AWS authentication and authorization model.

```mermaid
flowchart TD
    APP[Python Application / AWS CLI] --> C[Credential Provider Chain]
    C --> IAM[IAM User / IAM Role / Identity Center]
    APP --> REGION[AWS Region Configuration]
    APP --> SDK[Botocore Request Signing]
    SDK --> HTTPS[HTTPS Request]
    HTTPS --> SQS[Amazon SQS]
    SQS --> IAM
```

A typical request follows this sequence:

1. The CLI or Boto3 resolves AWS credentials.
2. The application determines the target Region.
3. The SDK constructs the SQS API request.
4. Botocore signs the request using AWS Signature Version 4.
5. The request is transmitted over HTTPS.
6. AWS evaluates IAM identity policies, resource policies, and applicable organization or endpoint restrictions.
7. SQS returns the API response.

Authentication and authorization are separate concerns:

- Authentication establishes which AWS principal is making the request.
- Authorization determines whether that principal can perform the requested operation.

## Install AWS CLI

AWS CLI v2 is recommended for local development and operational administration.

### Verify Installation

```bash
aws --version
```

Example:

```text
aws-cli/2.x.x Python/3.x.x Windows/10 exe/AMD64
```

### Install on Windows

Use the official AWS CLI v2 installer or Windows package manager.

```powershell
winget install Amazon.AWSCLI
```

Verify:

```powershell
aws --version
```

### Install on macOS

```bash
brew install awscli
```

### Install on Linux

Use the official AWS CLI v2 installation package appropriate for the Linux distribution and architecture.

Verify the executable:

```bash
aws --version
```

Use AWS CLI v2 consistently across development and deployment environments to avoid differences in credential-provider and command behavior.

## Install Boto3

Boto3 is the AWS SDK for Python. It provides high-level clients and resource abstractions for interacting with AWS services.

Install it in the application's virtual environment:

```bash
python -m pip install boto3
```

Verify the installation:

```bash
python -m pip show boto3
```

Check the installed version:

```bash
python -c "import boto3; print(boto3.__version__)"
```

For a project, declare the dependency in the dependency management system.

Example `requirements.txt`:

```text
boto3>=1.35,<2.0
```

Pin or constrain dependencies according to the application's release and security-update policy.

## AWS Credential Configuration

AWS credentials identify the principal used by CLI commands and Boto3 requests.

The preferred authentication mechanism depends on where the application runs.

| Environment | Recommended authentication |
|---|---|
| Local development | AWS IAM Identity Center or named profile |
| EC2 | Instance profile IAM role |
| ECS | Task IAM role |
| EKS | EKS Pod Identity or IRSA |
| Lambda | Lambda execution role |
| GitHub Actions | OIDC federation with an IAM role |
| Jenkins or external CI | Federated identity or short-lived role credentials |
| Cross-account application | STS role assumption |

Avoid embedding access keys in Python source code, Docker images, configuration files, or Git repositories.

## Configure AWS CLI Credentials

### Interactive Configuration

```bash
aws configure
```

The command requests:

```text
AWS Access Key ID
AWS Secret Access Key
Default region name
Default output format
```

Example:

```text
AWS Access Key ID: AKIAEXAMPLE
AWS Secret Access Key: example-secret
Default region name: ap-south-1
Default output format: json
```

For IAM Identity Center and role-based environments, use the corresponding authentication workflow instead of creating long-lived access keys.

### Credential File Location

The AWS CLI typically stores credentials in:

```text
~/.aws/credentials
```

Configuration settings are stored in:

```text
~/.aws/config
```

On Windows, the default directory is:

```text
C:\Users\<username>\.aws\
```

Example credentials file:

```ini
[default]
aws_access_key_id = EXAMPLE_ACCESS_KEY
aws_secret_access_key = EXAMPLE_SECRET_KEY
```

Example configuration file:

```ini
[default]
region = ap-south-1
output = json
```

Do not commit these files to source control or copy them into container images.

## Configure Named Profiles

Named profiles allow multiple AWS accounts, roles, or environments to be managed from one development machine.

Create a profile:

```bash
aws configure --profile development
```

Create another profile:

```bash
aws configure --profile staging
```

Example `~/.aws/config`:

```ini
[default]
region = ap-south-1
output = json

[profile development]
region = ap-south-1
output = json

[profile staging]
region = ap-southeast-1
output = json
```

Example `~/.aws/credentials`:

```ini
[default]
aws_access_key_id = EXAMPLE_DEFAULT_KEY
aws_secret_access_key = EXAMPLE_DEFAULT_SECRET

[development]
aws_access_key_id = EXAMPLE_DEV_KEY
aws_secret_access_key = EXAMPLE_DEV_SECRET

[staging]
aws_access_key_id = EXAMPLE_STAGING_KEY
aws_secret_access_key = EXAMPLE_STAGING_SECRET
```

Use profiles to separate local environments and AWS accounts. In production, prefer role-based credentials rather than static credentials in profile files.

### Execute Commands with a Profile

```bash
aws sqs list-queues \
    --profile development \
    --region ap-south-1
```

For staging:

```bash
aws sqs list-queues \
    --profile staging \
    --region ap-southeast-1
```

### Set a Default Profile for a Shell Session

Linux or macOS:

```bash
export AWS_PROFILE=development
```

Windows PowerShell:

```powershell
$env:AWS_PROFILE = "development"
```

Remove the environment variable when switching back to the default profile.

Linux or macOS:

```bash
unset AWS_PROFILE
```

Windows PowerShell:

```powershell
Remove-Item Env:AWS_PROFILE
```

## AWS IAM Identity Center Configuration

AWS IAM Identity Center provides centrally managed access to AWS accounts and permission sets.

For organizations using Identity Center, configure the CLI using:

```bash
aws configure sso
```

The configuration process collects the Identity Center start URL, Region, account, and permission set.

Authenticate:

```bash
aws sso login --profile development
```

Verify the identity:

```bash
aws sts get-caller-identity \
    --profile development
```

Use the profile with SQS commands:

```bash
aws sqs list-queues \
    --profile development \
    --region ap-south-1
```

Identity Center credentials are temporary. When the session expires, authenticate again.

## Verify AWS Authentication

### Check the Current Identity

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/backend-developer"
}
```

For role-based access, the ARN generally identifies an assumed role session.

### Verify a Named Profile

```bash
aws sts get-caller-identity \
    --profile development
```

### Inspect AWS CLI Configuration

```bash
aws configure list
```

For a named profile:

```bash
aws configure list \
    --profile development
```

This command displays the resolved configuration and its sources. It can help identify whether a value came from an environment variable, profile, or another provider.

### Inspect Available Profiles

```bash
aws configure list-profiles
```

Avoid printing secret values into terminal logs or CI/CD output.

## AWS Region Configuration

SQS queues are regional resources. A queue URL or ARN belongs to a specific AWS Region.

Configure the default Region:

```bash
aws configure set region ap-south-1
```

Use an explicit Region:

```bash
aws sqs list-queues \
    --region ap-south-1
```

Inspect the configured Region:

```bash
aws configure get region
```

For a named profile:

```bash
aws configure get region \
    --profile development
```

Set a Region through an environment variable:

```bash
export AWS_DEFAULT_REGION=ap-south-1
```

The AWS SDK and CLI can resolve Region configuration from different sources. Explicit configuration in application deployments reduces accidental cross-Region requests.

## SQS IAM Permissions

Boto3 and the AWS CLI do not bypass AWS authorization. The calling principal must have permission for the requested SQS operation.

Typical permissions include:

| Operation | IAM action |
|---|---|
| List queues | `sqs:ListQueues` |
| Create queue | `sqs:CreateQueue` |
| Inspect queue | `sqs:GetQueueAttributes` |
| Send message | `sqs:SendMessage` |
| Receive message | `sqs:ReceiveMessage` |
| Delete message | `sqs:DeleteMessage` |
| Change visibility timeout | `sqs:ChangeMessageVisibility` |
| Delete queue | `sqs:DeleteQueue` |
| Purge queue | `sqs:PurgeQueue` |
| Set queue attributes | `sqs:SetQueueAttributes` |

### Example Producer Policy

A producer that only publishes to a specific queue needs `sqs:SendMessage`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SendMessagesToOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

### Example Consumer Policy

A consumer requires permissions to receive, inspect, and delete messages.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeOrdersQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:123456789012:orders-queue"
    }
  ]
}
```

Separate producer and consumer permissions when they have different responsibilities.

For production systems, avoid granting `sqs:*` to application roles unless the workload genuinely requires broad queue administration.

### Inspect an IAM Role

```bash
aws iam get-role \
    --role-name orders-worker-role
```

List attached policies:

```bash
aws iam list-attached-role-policies \
    --role-name orders-worker-role
```

List inline policies:

```bash
aws iam list-role-policies \
    --role-name orders-worker-role
```

### Simulate IAM Permissions

```bash
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:role/orders-worker-role \
    --action-names sqs:ReceiveMessage sqs:DeleteMessage \
    --resource-arns arn:aws:sqs:ap-south-1:123456789012:orders-queue
```

Policy simulation is useful for diagnosing identity-policy decisions. It does not reproduce every runtime authorization condition, resource policy, service integration, or organizational restriction.

## Configure Boto3

Boto3 uses Botocore for request construction, credential resolution, endpoint selection, retries, and request signing.

### Create an SQS Client

The client is the recommended low-level interface for most backend integrations.

```python
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
)
```

The client provides direct access to SQS API operations.

Example:

```python
response = sqs.list_queues()

for queue_url in response.get("QueueUrls", []):
    print(queue_url)
```

### Create an SQS Resource

Boto3 also provides a higher-level resource interface.

```python
import boto3

sqs = boto3.resource(
    "sqs",
    region_name="ap-south-1",
)

queue = sqs.get_queue_by_name(
    QueueName="orders-queue"
)

print(queue.url)
```

### Client vs Resource

| Feature | Client | Resource |
|---|---|---|
| Abstraction | Low-level service API | Higher-level object abstraction |
| API coverage | Direct service operations | Resource-oriented interface |
| Response | Dictionary | Resource objects and collections |
| Control | More explicit | More abstract |
| Typical use | Backend services and infrastructure tooling | Object-oriented application workflows |

The Boto3 client is generally preferable for production SQS integrations because it closely follows the service API and provides explicit control over requests and responses.

## Boto3 Credential Resolution

Boto3 automatically searches supported credential providers.

Common sources include:

1. Explicit credentials passed to a client or session.
2. Environment variables.
3. Assume-role and web-identity providers.
4. AWS IAM Identity Center credentials.
5. Shared credentials and configuration files.
6. Container credential providers.
7. EC2 instance metadata credentials.

The exact resolution behavior depends on the provider chain and configuration.

### Use a Named Profile

```python
import boto3

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

sqs = session.client("sqs")

response = sqs.list_queues()

print(response.get("QueueUrls", []))
```

A session is useful when an application needs to isolate configuration for a particular AWS account or role.

### Use Environment Variables

Boto3 can resolve credentials and Region settings from environment variables.

Linux or macOS:

```bash
export AWS_ACCESS_KEY_ID="EXAMPLE_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="EXAMPLE_SECRET_KEY"
export AWS_DEFAULT_REGION="ap-south-1"
```

Windows PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID = "EXAMPLE_ACCESS_KEY"
$env:AWS_SECRET_ACCESS_KEY = "EXAMPLE_SECRET_KEY"
$env:AWS_DEFAULT_REGION = "ap-south-1"
```

For temporary credentials, also configure the session token:

```bash
export AWS_SESSION_TOKEN="EXAMPLE_SESSION_TOKEN"
```

Environment variables are useful for local development and controlled CI/CD environments. Prefer temporary credentials and secure secret injection.

### Use an IAM Role in Production

When running on EC2, ECS, EKS, or Lambda, attach an appropriate IAM role to the workload.

Then create the client without explicitly passing access keys:

```python
import boto3

sqs = boto3.client("sqs")

response = sqs.list_queues()

print(response.get("QueueUrls", []))
```

Boto3 resolves credentials through the environment's supported role provider.

This avoids storing long-lived credentials in application configuration.

## Configure Boto3 Client Settings

Boto3 clients support configuration for retries, timeouts, connection pooling, and other HTTP behavior.

### Configure Retries and Timeouts

```python
import boto3
from botocore.config import Config

config = Config(
    region_name="ap-south-1",
    connect_timeout=3,
    read_timeout=10,
    retries={
        "mode": "standard",
        "total_max_attempts": 5,
    },
    max_pool_connections=50,
)

sqs = boto3.client(
    "sqs",
    config=config,
)
```

Important settings:

| Setting | Purpose |
|---|---|
| `connect_timeout` | Maximum time to establish a connection |
| `read_timeout` | Maximum time waiting for a response |
| `retries.mode` | Retry strategy |
| `total_max_attempts` | Total attempts, including the initial request |
| `max_pool_connections` | Maximum number of retained connections in the HTTP connection pool |

Use retry settings deliberately. Application-level retries combined with SDK retries can multiply total attempts and increase request latency.

### Configure Long Polling

SQS supports long polling to reduce empty receives.

Set the queue's `ReceiveMessageWaitTimeSeconds` attribute or specify `WaitTimeSeconds` in individual receive requests.

Example:

```python
response = sqs.receive_message(
    QueueUrl="https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue",
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20,
)
```

Long polling can reduce unnecessary API requests and improve consumer efficiency.

The read timeout should be greater than the long-poll wait duration, with additional time for network and service response overhead.

## Configure Local Development with .env

A local development environment can use environment variables to keep application configuration separate from source code.

Example `.env`:

```dotenv
AWS_REGION=ap-south-1
AWS_PROFILE=development
SQS_QUEUE_NAME=orders-queue
```

Load environment variables in Python:

```python
import os

from dotenv import load_dotenv

load_dotenv()

AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
AWS_PROFILE = os.getenv("AWS_PROFILE")
SQS_QUEUE_NAME = os.environ["SQS_QUEUE_NAME"]
```

Install the optional dependency:

```bash
python -m pip install python-dotenv
```

Create the Boto3 session:

```python
import boto3

session = boto3.Session(
    profile_name=AWS_PROFILE,
    region_name=AWS_REGION,
)

sqs = session.client("sqs")
```

The `.env` file should contain configuration, not production credentials.

Add it to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Example `.env.example`:

```dotenv
AWS_REGION=ap-south-1
AWS_PROFILE=development
SQS_QUEUE_NAME=orders-queue
```

## Build a Reusable SQS Configuration Module

A production backend should centralize AWS client construction rather than creating clients independently throughout the codebase.

Example project structure:

```text
backend/
├── app/
│   ├── config/
│   │   └── settings.py
│   ├── infrastructure/
│   │   └── sqs.py
│   ├── services/
│   │   └── order_events.py
│   └── main.py
├── tests/
├── .env.example
├── requirements.txt
└── .gitignore
```

### Settings

```python
import os
from dataclasses import dataclass


@dataclass(frozen=True)
class AWSSettings:
    region: str
    profile: str | None
    queue_name: str

    @classmethod
    def from_environment(cls) -> "AWSSettings":
        return cls(
            region=os.getenv("AWS_REGION", "ap-south-1"),
            profile=os.getenv("AWS_PROFILE"),
            queue_name=os.environ["SQS_QUEUE_NAME"],
        )
```

### SQS Client Factory

```python
import boto3
from botocore.config import Config

from app.config.settings import AWSSettings


def create_sqs_client(settings: AWSSettings):
    session = boto3.Session(
        profile_name=settings.profile,
        region_name=settings.region,
    )

    config = Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
        max_pool_connections=50,
    )

    return session.client(
        "sqs",
        config=config,
    )
```

This design provides:

- Centralized AWS configuration.
- Consistent retry and timeout behavior.
- Easier dependency injection.
- Better unit-test isolation.
- A clear boundary between application logic and AWS infrastructure.

For Lambda or container workloads using IAM roles, leave `AWS_PROFILE` unset and let the SDK resolve role credentials.

## Resolve a Queue URL

Most SQS operations require a queue URL.

Retrieve it using the queue name:

```python
response = sqs.get_queue_url(
    QueueName="orders-queue"
)

queue_url = response["QueueUrl"]

print(queue_url)
```

For a queue owned by another account, provide the account ID:

```python
response = sqs.get_queue_url(
    QueueName="orders-queue",
    QueueOwnerAWSAccountId="123456789012",
)
```

For applications, resolve the queue URL during initialization or deployment and cache it when appropriate rather than repeatedly calling `GetQueueUrl` for every message.

## Validate Boto3 Connectivity

### List Queues

```python
import boto3

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
)

response = sqs.list_queues()

for queue_url in response.get("QueueUrls", []):
    print(queue_url)
```

### Inspect Queue Attributes

```python
queue_url = "https://sqs.ap-south-1.amazonaws.com/123456789012/orders-queue"

response = sqs.get_queue_attributes(
    QueueUrl=queue_url,
    AttributeNames=["All"],
)

print(response["Attributes"])
```

### Validate the Current AWS Identity

Boto3 can also call STS:

```python
import boto3

sts = boto3.client("sts")

identity = sts.get_caller_identity()

print(identity["Account"])
print(identity["Arn"])
```

For production diagnostics, log the account ID and assumed role identity when appropriate, but never log credentials or session tokens.

## Local SQS Development with Docker and LocalStack

LocalStack can provide a local AWS-compatible environment for development and integration testing.

It allows developers to test SQS interactions without using a production AWS account.

Example Docker Compose configuration:

```yaml
services:
  localstack:
    image: localstack/localstack:latest
    container_name: localstack
    ports:
      - "4566:4566"
    environment:
      SERVICES: sqs
      AWS_DEFAULT_REGION: ap-south-1
    volumes:
      - localstack-data:/var/lib/localstack

volumes:
  localstack-data:
```

Start the service:

```bash
docker compose up -d
```

Create a local SQS client:

```python
import boto3
from botocore.config import Config

sqs = boto3.client(
    "sqs",
    region_name="ap-south-1",
    endpoint_url="http://localhost:4566",
    aws_access_key_id="test",
    aws_secret_access_key="test",
    config=Config(
        retries={
            "mode": "standard",
            "total_max_attempts": 3,
        }
    ),
)
```

Create a queue:

```python
response = sqs.create_queue(
    QueueName="orders-queue",
)

print(response["QueueUrl"])
```

The explicit endpoint and test credentials keep local development separate from real AWS credentials.

Do not use the LocalStack endpoint configuration in production.

## Configure SQS in FastAPI

A FastAPI application can initialize a reusable SQS client through application lifespan management.

Example:

```python
from contextlib import asynccontextmanager

import boto3
from fastapi import FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI):
    session = boto3.Session(
        region_name="ap-south-1",
    )

    app.state.sqs = session.client("sqs")

    yield

    app.state.sqs.close()


app = FastAPI(lifespan=lifespan)


@app.get("/health/aws")
def aws_health(request: Request):
    sqs = request.app.state.sqs

    return {
        "service": "sqs",
        "configured": sqs is not None,
    }
```

Boto3 is synchronous. Calling it directly from an `async def` route can block the event loop during network operations.

For asynchronous applications:

- Run synchronous Boto3 operations in a thread pool.
- Use an asynchronous AWS SDK such as `aiobotocore` when asynchronous I/O is required.
- Keep network operations outside latency-sensitive event-loop execution.

A configuration-only health endpoint should not be treated as proof that SQS permissions and connectivity are working. A separate readiness check can perform a low-impact operation against the required queue.

## Configure SQS in Django

Centralize client construction in an infrastructure module.

Example `settings.py`:

```python
import os

AWS_REGION = os.getenv("AWS_REGION", "ap-south-1")
AWS_PROFILE = os.getenv("AWS_PROFILE")

SQS_QUEUE_NAME = os.environ["SQS_QUEUE_NAME"]
```

Example `infrastructure/sqs.py`:

```python
import boto3

from django.conf import settings
from botocore.config import Config


session = boto3.Session(
    profile_name=settings.AWS_PROFILE,
    region_name=settings.AWS_REGION,
)

sqs_client = session.client(
    "sqs",
    config=Config(
        connect_timeout=3,
        read_timeout=10,
        retries={
            "mode": "standard",
            "total_max_attempts": 5,
        },
    ),
)
```

Use the client from a service layer rather than publishing messages directly from views or model methods.

For database-backed workflows, use a transactional outbox when message publication must be consistent with a database transaction.

## Retry and Connection Management

AWS SDK retries help handle transient service and network failures.

Common retryable conditions include:

- Throttling.
- Temporary service errors.
- Connection failures.
- Certain HTTP 5xx responses.

However, retries do not eliminate application-level reliability requirements.

### Recommended Configuration

```python
from botocore.config import Config

sqs_config = Config(
    connect_timeout=3,
    read_timeout=10,
    retries={
        "mode": "standard",
        "total_max_attempts": 5,
    },
    max_pool_connections=50,
)
```

### Operational Recommendations

- Reuse Boto3 clients instead of creating one for every request.
- Configure timeouts according to the operation.
- Avoid unbounded application-level retries.
- Use exponential backoff with jitter for application retry loops.
- Make message processing idempotent.
- Account for SDK retries when calculating end-to-end request latency.
- Close clients during application shutdown when appropriate.

For long polling, set the HTTP read timeout above the maximum SQS wait time.

## Security Best Practices

### Credential Management

- Prefer IAM roles and temporary credentials.
- Use IAM Identity Center for local organizational access.
- Never hardcode access keys in Python code.
- Never commit credentials or secret-bearing `.env` files.
- Avoid exposing credentials through application logs or exception messages.
- Rotate or revoke credentials immediately if exposed.

### IAM Permissions

- Separate producer, consumer, and administrator roles.
- Restrict actions to specific queue ARNs.
- Avoid wildcard resources where resource-level permissions are supported.
- Review queue resource policies for cross-account access.
- Use permissions boundaries and organization-level controls where required.

### Network Security

- Use HTTPS for AWS API communication.
- Use VPC endpoints for private network access where required.
- Restrict endpoint policies and security groups.
- Avoid exposing local emulation endpoints outside development environments.

### Encryption

- Enable SQS server-side encryption when required by the data classification.
- Understand the permissions required for customer-managed KMS keys.
- Review key policies and key lifecycle procedures.
- Avoid publishing sensitive information that consumers do not need.

## Common Configuration Errors

| Error | Likely cause | Resolution |
|---|---|---|
| `Unable to locate credentials` | No usable credential provider is configured | Configure a profile, Identity Center, or workload role |
| `ExpiredToken` | Temporary credentials expired | Refresh the session or role credentials |
| `AccessDenied` | IAM, queue policy, KMS, or organizational restriction | Inspect the effective authorization path |
| `QueueDoesNotExist` | Incorrect queue URL, account, or Region | Verify the queue URL and target Region |
| `InvalidClientTokenId` | Invalid or unavailable access key | Verify the active credential provider |
| `SignatureDoesNotMatch` | Credential, signing, or endpoint configuration issue | Verify credentials, Region, clock synchronization, and endpoint |
| `NoRegionError` | No Region could be resolved | Configure `AWS_REGION` or pass `region_name` |
| `EndpointConnectionError` | DNS, network, proxy, endpoint, or VPC routing problem | Verify network connectivity and endpoint configuration |
| `ReadTimeoutError` | Request exceeded configured read timeout | Review network conditions, operation duration, and timeout settings |
| `TooManyRequestsException` or throttling-related errors | Request rate exceeded service or account limits | Review throughput, retry behavior, and service quotas |

### Debug AWS CLI Credentials

```bash
aws configure list
```

```bash
aws sts get-caller-identity
```

### Debug Boto3 Credentials

```python
import boto3

session = boto3.Session()

credentials = session.get_credentials()

print("Credential provider available:", credentials is not None)
print("Region:", session.region_name)
```

Do not print credential access keys, secret keys, or session tokens during debugging.

### Enable Botocore Logging

For temporary diagnostics:

```python
import logging

logging.basicConfig(level=logging.INFO)

boto3_logger = logging.getLogger("botocore")
boto3_logger.setLevel(logging.DEBUG)
```

Debug logs can contain request metadata and sensitive operational information. Enable them only in controlled environments and review output before sharing it.

## CI/CD Configuration

CI/CD pipelines should use temporary credentials obtained through workload identity federation or an assumed IAM role.

For GitHub Actions, OIDC federation allows a workflow to assume an AWS IAM role without storing long-lived AWS access keys.

A typical workflow uses:

```yaml
permissions:
  id-token: write
  contents: read
```

Then configure AWS credentials through the official AWS credentials action using the role ARN and Region:

```yaml
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
    aws-region: ap-south-1
```

Restrict the IAM role trust policy to the expected repository, branch, or deployment environment.

Do not expose deployment credentials to untrusted pull-request workflows.

## Production Configuration Checklist

- [ ] AWS CLI v2 is installed in operational environments.
- [ ] Boto3 is declared in the Python dependency configuration.
- [ ] AWS credentials use IAM roles or temporary credentials wherever possible.
- [ ] Local development uses named profiles or Identity Center.
- [ ] AWS Region is explicitly configured.
- [ ] Producer and consumer permissions are separated.
- [ ] Queue access is restricted to the required IAM principals.
- [ ] Boto3 clients use deliberate retry and timeout settings.
- [ ] Clients are reused rather than created for every request.
- [ ] Long-polling consumers use suitable HTTP read timeouts.
- [ ] LocalStack configuration is isolated from production.
- [ ] Secrets are excluded from source control and container images.
- [ ] CI/CD uses short-lived federated credentials.
- [ ] Application logs do not expose credentials or sensitive payloads.

## Key Takeaways

- AWS CLI and Boto3 share AWS credential, Region, IAM authorization, and request-signing mechanisms.
- Use named profiles or IAM Identity Center for local development and IAM roles for deployed workloads.
- Reuse Boto3 clients and configure retries, connection pools, and timeouts according to the workload.
- Separate producer, consumer, and administrative IAM permissions using least privilege.
- Keep credentials out of source code, container images, logs, and version control; prefer short-lived credentials and workload identity.