# 01- AWS CLI and Boto3 Configuration

## Overview

Amazon Kinesis Data Streams can be managed and accessed through two primary interfaces:

- **AWS CLI:** A command-line interface for creating streams, configuring capacity, managing consumers, publishing records, and inspecting stream state.
- **Boto3:** The AWS SDK for Python, used to integrate Kinesis operations into backend services, data pipelines, automation scripts, and distributed applications.

Both interfaces communicate with AWS service APIs and use AWS credentials, IAM authorization, regional endpoints, and request signing through AWS Signature Version 4.

For backend engineers, understanding both interfaces is important:

- AWS CLI is useful for administration, troubleshooting, deployment scripts, and operational verification.
- Boto3 is useful for implementing producers, consumers, stream-management automation, and integration with Python applications.
- Infrastructure as Code should remain the primary mechanism for managing long-lived production resources. CLI commands and SDK calls are better suited to controlled operations and application runtime interactions.

## AWS CLI Architecture

AWS CLI translates terminal commands into AWS API requests.

```mermaid
flowchart TD
    USER[Developer or Automation] --> CLI[AWS CLI]
    CLI --> CRED[Credential Provider Chain]
    CLI --> REGION[Region and Endpoint Resolution]
    CLI --> SIGN[Signature Version 4]
    SIGN --> API[Kinesis API Endpoint]
    API --> IAM[IAM Authorization]
    IAM --> KDS[Kinesis Data Streams]
    KDS --> RESP[API Response]
```

A typical command lifecycle:

1. AWS CLI parses the command and parameters.
2. It resolves credentials from the configured credential provider chain.
3. It determines the AWS Region and service endpoint.
4. It signs the request using SigV4.
5. It sends the request to the Kinesis API.
6. AWS authenticates and authorizes the request.
7. Kinesis executes the operation and returns a response.

## Installing AWS CLI

AWS CLI version 2 is recommended for modern AWS administration.

Verify whether it is installed:

```bash
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x.x Windows/10 exe/AMD64
```

The exact version and runtime details depend on the installed release.

Official installation documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

### Windows installation

Using the official AWS CLI MSI installer:

```powershell
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

Verify the installation:

```powershell
aws --version
```

### Linux installation

AWS provides a bundled installer for Linux:

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

aws --version
```

For ARM64 environments, use the corresponding ARM64 installer.

### Upgrade AWS CLI

Use the official installer or the installation mechanism appropriate to the operating system.

Verify the installed version after upgrading:

```bash
aws --version
```

Avoid mixing multiple installation methods without checking which executable appears first in `PATH`.

## AWS CLI Configuration

AWS CLI configuration determines how commands authenticate and which Region and output format they use.

The primary configuration files are:

| File | Purpose |
|---|---|
| `~/.aws/config` | Region, output format, profiles, role configuration |
| `~/.aws/credentials` | Access key credentials for configured profiles |

On Windows, the default directory is:

```text
C:\Users\<username>\.aws\
```

On Linux and macOS:

```text
~/.aws/
```

### Configure credentials interactively

Run:

```bash
aws configure
```

The CLI prompts for:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example:

```text
AWS Access Key ID: AKIAEXAMPLE
AWS Secret Access Key: EXAMPLE_SECRET
Default region name: ap-south-1
Default output format: json
```

Use a dedicated IAM identity with minimum required permissions when static credentials are unavoidable.

For production workloads, prefer IAM roles and temporary credentials over long-lived access keys.

### Configure a named profile

Named profiles allow different AWS accounts and environments to be accessed from the same workstation.

```bash
aws configure --profile development
```

```bash
aws configure --profile production
```

Use a profile explicitly:

```bash
aws sts get-caller-identity --profile development
```

Example:

```bash
aws kinesis list-streams --profile development --region ap-south-1
```

### AWS CLI configuration example

`~/.aws/config`:

```ini
[default]
region = ap-south-1
output = json

[profile development]
region = ap-south-1
output = json

[profile production]
region = ap-south-1
output = json
```

`~/.aws/credentials`:

```ini
[default]
aws_access_key_id = EXAMPLE_ACCESS_KEY
aws_secret_access_key = EXAMPLE_SECRET_KEY

[development]
aws_access_key_id = EXAMPLE_ACCESS_KEY
aws_secret_access_key = EXAMPLE_SECRET_KEY
```

Do not commit these files to Git or copy credentials into application source code.

### Verify the active identity

Always verify the AWS identity before executing administrative operations.

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLE",
  "Account": "111122223333",
  "Arn": "arn:aws:iam::111122223333:user/development-user"
}
```

This command is useful for detecting accidental operations against the wrong account.

## AWS Credential Provider Chain

AWS CLI and Boto3 support multiple credential sources.

The provider chain determines which credentials are used for a request.

Common credential sources include:

- Environment variables.
- Shared credentials and configuration files.
- IAM Identity Center credentials.
- AssumeRole configurations.
- Web identity credentials.
- ECS task roles.
- EC2 instance profiles.

The exact provider order depends on the SDK or CLI version and configuration.

### Environment variables

Common environment variables:

```bash
export AWS_ACCESS_KEY_ID="EXAMPLE_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="EXAMPLE_SECRET_KEY"
export AWS_DEFAULT_REGION="ap-south-1"
```

For temporary credentials, also configure:

```bash
export AWS_SESSION_TOKEN="EXAMPLE_SESSION_TOKEN"
```

PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID = "EXAMPLE_ACCESS_KEY"
$env:AWS_SECRET_ACCESS_KEY = "EXAMPLE_SECRET_KEY"
$env:AWS_DEFAULT_REGION = "ap-south-1"
```

Environment variables are useful for temporary local development and controlled automation environments.

Avoid storing long-lived credentials in shell profiles, Docker images, CI/CD configuration files, or source repositories.

### IAM roles

For production workloads, use temporary credentials provided through IAM roles.

| Environment | Recommended credential mechanism |
|---|---|
| Local development | IAM Identity Center or AssumeRole |
| EC2 | Instance profile |
| ECS | Task role |
| EKS | EKS Pod Identity or IRSA |
| Lambda | Execution role |
| CI/CD | OIDC federation and AssumeRole |

Role-based authentication reduces the need to distribute and rotate static credentials manually.

### IAM Identity Center

For organizations using AWS IAM Identity Center:

```bash
aws configure sso
```

Authenticate:

```bash
aws sso login --profile development
```

Use the profile:

```bash
aws kinesis list-streams --profile development
```

This is generally preferable to creating long-lived IAM user access keys for individual developers.

## AWS CLI Profiles and AssumeRole

AssumeRole allows a principal to obtain temporary credentials for another IAM role.

This is useful when accessing multiple AWS accounts or separating deployment and runtime permissions.

Example configuration:

```ini
[profile development]
region = ap-south-1
output = json

[profile production]
role_arn = arn:aws:iam::444455556666:role/KinesisReadOnlyRole
source_profile = development
region = ap-south-1
output = json
```

Use the assumed role:

```bash
aws kinesis list-streams --profile production
```

The source identity must be allowed to call `sts:AssumeRole`, and the target role trust policy must trust the source principal.

Temporary credentials expire automatically. The CLI refreshes them when supported by the configured credential provider.

## Selecting the AWS Region

Kinesis Data Streams is a regional service.

A stream created in one Region is not automatically available in another Region.

Set the default Region:

```bash
aws configure set region ap-south-1
```

Override the Region for a command:

```bash
aws kinesis list-streams --region ap-south-1
```

Check the configured Region:

```bash
aws configure get region
```

Always use the intended Region when inspecting or modifying production streams.

A common operational mistake is creating a stream in the wrong Region because the CLI inherited a default profile configuration.

## AWS CLI Output Formats

AWS CLI supports multiple output formats.

| Format | Usage |
|---|---|
| `json` | Structured output for automation |
| `text` | Tab-delimited output |
| `table` | Human-readable terminal output |
| `yaml` | YAML output where supported |

Example:

```bash
aws kinesis list-streams --output json
```

For automation, JSON is generally the most predictable format.

Avoid parsing human-readable table output in shell scripts. Use JSON queries or structured output instead.

### Using JMESPath queries

AWS CLI supports JMESPath expressions through `--query`.

List stream names:

```bash
aws kinesis list-streams \
  --query 'StreamNames' \
  --output json
```

Retrieve the first stream name:

```bash
aws kinesis list-streams \
  --query 'StreamNames[0]' \
  --output text
```

JMESPath is useful for extracting fields without writing a separate parsing script.

## Kinesis Data Streams CLI Operations

The AWS CLI provides commands for managing streams, shards, records, and consumers.

The following examples use:

```text
Region: ap-south-1
Stream: orders-stream
```

### List streams

```bash
aws kinesis list-streams \
  --region ap-south-1
```

The command returns stream names visible to the caller.

For a larger account, use pagination rather than assuming a single response contains every stream.

### Create a stream

Create a provisioned stream with two shards:

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --shard-count 2 \
  --region ap-south-1
```

For an on-demand stream:

```bash
aws kinesis create-stream \
  --stream-name orders-stream \
  --stream-mode-details StreamMode=ON_DEMAND \
  --region ap-south-1
```

Provisioned mode requires capacity planning and shard management. On-demand mode reduces manual capacity management but does not remove service quotas or partition-key distribution concerns.

### Describe a stream

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

The summary provides information such as:

- Stream ARN.
- Stream status.
- Stream mode.
- Retention period.
- Encryption type.
- Open shard count.
- Enhanced monitoring configuration.

To inspect detailed shard information:

```bash
aws kinesis describe-stream \
  --stream-name orders-stream \
  --region ap-south-1
```

For operational automation, prefer `describe-stream-summary` when detailed shard metadata is unnecessary.

### Wait for stream activation

Stream creation is asynchronous.

A stream may initially be in `CREATING` state.

Use the CLI waiter:

```bash
aws kinesis wait stream-exists \
  --stream-name orders-stream \
  --region ap-south-1
```

The waiter checks until the stream exists and is active according to the operation's waiter model.

For deployment automation, explicitly verify the stream status before publishing records.

### Delete a stream

```bash
aws kinesis delete-stream \
  --stream-name orders-stream \
  --enforce-consumer-deletion \
  --region ap-south-1
```

`--enforce-consumer-deletion` is relevant when registered enhanced fan-out consumers exist.

Deleting a production stream is destructive. Protect the operation through IAM permissions, deployment approvals, and infrastructure lifecycle controls.

## Managing Stream Capacity

### Update shard count

For a provisioned stream:

```bash
aws kinesis update-shard-count \
  --stream-name orders-stream \
  --target-shard-count 4 \
  --scaling-type UNIFORM_SCALING \
  --region ap-south-1
```

Shard scaling is an asynchronous operation and is subject to Kinesis scaling constraints.

Monitor the stream status and verify the resulting shard topology.

### Increase retention

```bash
aws kinesis increase-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 72 \
  --region ap-south-1
```

### Decrease retention

```bash
aws kinesis decrease-stream-retention-period \
  --stream-name orders-stream \
  --retention-period-hours 24 \
  --region ap-south-1
```

Retention controls how long records remain available for consumption.

Increasing retention can increase storage cost. Decreasing retention can remove older records from the stream.

Treat retention changes as operationally significant.

## Publishing Records with AWS CLI

Kinesis supports publishing records through `put-record` and `put-records`.

### Put a single record

```bash
aws kinesis put-record \
  --stream-name orders-stream \
  --partition-key order-1001 \
  --data '{"order_id":"order-1001","status":"created"}' \
  --region ap-south-1
```

The CLI expects record data in Base64-encoded form at the API level. AWS CLI performs the required handling for ordinary text input through its blob parameter processing.

For binary payloads or larger data, use an appropriate file-based workflow and verify the CLI binary parameter format.

### Put multiple records

```bash
aws kinesis put-records \
  --stream-name orders-stream \
  --records '[
    {
      "Data": "eyJvcmRlcl9pZCI6Im9yZGVyLTEwMDEifQ==",
      "PartitionKey": "order-1001"
    },
    {
      "Data": "eyJvcmRlcl9pZCI6Im9yZGVyLTEwMDIifQ==",
      "PartitionKey": "order-1002"
    }
  ]' \
  --region ap-south-1
```

The `Data` values in this request are Base64-encoded.

A `PutRecords` response can contain individual record failures even when the API call itself succeeds.

Inspect:

- `FailedRecordCount`.
- Each record's error code.
- Each record's error message.

Retry only failed records. Retrying the entire batch can duplicate successfully accepted records.

### Publish data from a file

For repeatable payloads, prepare a JSON file:

`record.json`:

```json
{
  "StreamName": "orders-stream",
  "PartitionKey": "order-1001",
  "Data": "eyJvcmRlcl9pZCI6Im9yZGVyLTEwMDEiLCJzdGF0dXMiOiJjcmVhdGVkIn0="
}
```

Publish:

```bash
aws kinesis put-record \
  --cli-input-json file://record.json \
  --region ap-south-1
```

The `Data` field must contain Base64-encoded record bytes when supplied through the low-level JSON request structure.

## Reading Records with AWS CLI

Kinesis consumers read records using shard iterators.

A shard iterator identifies a position in a shard from which records can be retrieved.

### List shards

```bash
aws kinesis list-shards \
  --stream-name orders-stream \
  --region ap-south-1
```

Record the shard ID returned by the command.

### Get a shard iterator

```bash
aws kinesis get-shard-iterator \
  --stream-name orders-stream \
  --shard-id shardId-000000000000 \
  --shard-iterator-type TRIM_HORIZON \
  --region ap-south-1
```

Common iterator types:

| Iterator type | Behavior |
|---|---|
| `TRIM_HORIZON` | Starts at the oldest retained record |
| `LATEST` | Starts with records arriving after iterator creation |
| `AT_SEQUENCE_NUMBER` | Starts at a specified sequence number |
| `AFTER_SEQUENCE_NUMBER` | Starts after a specified sequence number |
| `AT_TIMESTAMP` | Starts at or after a specified timestamp |

For production consumers, use durable checkpoints rather than relying on manually generated iterators.

### Get records

```bash
aws kinesis get-records \
  --shard-iterator "SHARD_ITERATOR_VALUE" \
  --limit 100 \
  --region ap-south-1
```

The response contains:

- Records.
- Sequence numbers.
- Partition keys.
- Approximate arrival timestamps.
- A next shard iterator.
- Milliseconds behind latest.

The returned iterator should be used for the next read.

Shard iterators expire after a limited period. Consumers must obtain a new iterator when necessary.

### Decode Base64 record data

Kinesis returns record data encoded in Base64 in JSON responses.

Example:

```bash
echo 'eyJvcmRlcl9pZCI6Im9yZGVyLTEwMDEifQ==' | base64 --decode
```

PowerShell:

```powershell
[Text.Encoding]::UTF8.GetString(
    [Convert]::FromBase64String("eyJvcmRlcl9pZCI6Im9yZGVyLTEwMDEifQ==")
)
```

Do not assume every record contains UTF-8 JSON. Kinesis records are binary payloads and must be decoded according to the producer's serialization format.

## Enhanced Fan-Out Consumer Management

Enhanced fan-out provides dedicated read throughput for registered consumers.

Unlike shared-throughput consumers, each enhanced fan-out consumer receives dedicated read throughput per shard.

### Register a consumer

```bash
aws kinesis register-stream-consumer \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --consumer-name orders-analytics \
  --region ap-south-1
```

Consumer registration is asynchronous.

Inspect the consumer:

```bash
aws kinesis describe-stream-consumer \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --consumer-name orders-analytics \
  --region ap-south-1
```

Wait until the consumer reaches `ACTIVE` state before subscribing.

### List consumers

```bash
aws kinesis list-stream-consumers \
  --stream-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream \
  --region ap-south-1
```

### Deregister a consumer

```bash
aws kinesis deregister-stream-consumer \
  --consumer-arn arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream/consumer/orders-analytics:1234567890 \
  --region ap-south-1
```

Deregistering a consumer is a lifecycle operation. Ensure that active consumer applications no longer depend on it.

## Configuring Kinesis Encryption

Kinesis Data Streams supports encryption at rest through AWS KMS.

Inspect encryption settings:

```bash
aws kinesis describe-stream-summary \
  --stream-name orders-stream \
  --region ap-south-1
```

Enable server-side encryption using a customer-managed key:

```bash
aws kinesis start-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id arn:aws:kms:ap-south-1:111122223333:key/EXAMPLE-KEY-ID \
  --region ap-south-1
```

Disable server-side encryption:

```bash
aws kinesis stop-stream-encryption \
  --stream-name orders-stream \
  --encryption-type KMS \
  --key-id arn:aws:kms:ap-south-1:111122223333:key/EXAMPLE-KEY-ID \
  --region ap-south-1
```

KMS permissions must allow Kinesis to use the configured key and allow the relevant producers and consumers to perform their required operations.

Do not disable or schedule deletion of a key while stream records still depend on it.

## Installing Boto3

Boto3 is the official AWS SDK for Python.

It provides Python interfaces for AWS services, including Kinesis Data Streams.

Install it:

```bash
pip install boto3
```

For reproducible applications, declare dependencies in a project-managed dependency file.

Example `requirements.txt`:

```text
boto3>=1.40,<2.0
```

Use a lockfile or dependency-management tool to pin the resolved versions in production.

Verify the installed version:

```bash
python -c "import boto3; print(boto3.__version__)"
```

## Boto3 Architecture

Boto3 provides two primary interfaces:

- **Client:** A low-level interface closely aligned with AWS service API operations.
- **Resource:** A higher-level object-oriented interface available only for services that expose resource models.

Kinesis Data Streams is commonly accessed through the Boto3 client interface.

```mermaid
flowchart TD
    APP[Python Application] --> BOTO[Boto3]
    BOTO --> SESSION[Boto3 Session]
    SESSION --> CRED[Credential Provider Chain]
    SESSION --> CLIENT[Kinesis Client]
    CLIENT --> SIGN[SigV4 Signing]
    SIGN --> API[Kinesis API]
    API --> STREAM[Kinesis Data Streams]
```

The client handles:

- Request serialization.
- Credential resolution.
- SigV4 signing.
- HTTP communication.
- Response deserialization.
- AWS service error translation.

Application code should handle business-level retries, checkpointing, idempotency, and processing semantics.

## Creating a Boto3 Session

A session represents configuration and credential state used to create service clients.

### Default session

```python
import boto3

session = boto3.Session()

kinesis = session.client("kinesis")
```

The session uses the configured credential provider chain and Region.

### Explicit Region

```python
import boto3

session = boto3.Session(
    region_name="ap-south-1",
)

kinesis = session.client("kinesis")
```

### Named profile

```python
import boto3

session = boto3.Session(
    profile_name="development",
    region_name="ap-south-1",
)

kinesis = session.client("kinesis")
```

This is useful for local development and controlled administrative scripts.

Avoid hardcoding credentials in `boto3.Session`.

### Environment-based configuration

```python
import os
import boto3

session = boto3.Session(
    region_name=os.getenv("AWS_REGION", "ap-south-1"),
)

kinesis = session.client("kinesis")
```

In production, credentials should normally be provided by the workload's IAM role.

## Creating a Kinesis Client

```python
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
)
```

The client exposes service operations such as:

- `create_stream()`
- `describe_stream_summary()`
- `put_record()`
- `put_records()`
- `get_shard_iterator()`
- `get_records()`
- `list_shards()`
- `register_stream_consumer()`
- `subscribe_to_shard()`

### Configure client timeouts and retries

Production applications should configure connection behavior deliberately.

```python
import boto3
from botocore.config import Config

config = Config(
    connect_timeout=5,
    read_timeout=30,
    retries={
        "mode": "standard",
        "total_max_attempts": 5,
    },
    max_pool_connections=50,
)

kinesis = boto3.client(
    "kinesis",
    region_name="ap-south-1",
    config=config,
)
```

Considerations:

- `connect_timeout` controls how long connection establishment can take.
- `read_timeout` controls how long the client waits for a response.
- Retry configuration controls SDK-level retry behavior.
- `max_pool_connections` controls the size of the underlying connection pool.

SDK retries do not guarantee exactly-once publishing. A request may be accepted by Kinesis while the response is lost. Application-level event identifiers and idempotent consumers remain necessary.

## Managing Kinesis Streams with Boto3

### Create a provisioned stream

```python
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")

response = kinesis.create_stream(
    StreamName="orders-stream",
    ShardCount=2,
)

print(response["ResponseMetadata"]["HTTPStatusCode"])
```

The response indicates that the request was accepted. It does not necessarily mean the stream is already active.

### Wait for stream activation

```python
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")

waiter = kinesis.get_waiter("stream_exists")

waiter.wait(
    StreamName="orders-stream",
    WaiterConfig={
        "Delay": 5,
        "MaxAttempts": 30,
    },
)

summary = kinesis.describe_stream_summary(
    StreamName="orders-stream",
)

print(summary["StreamDescriptionSummary"]["StreamStatus"])
```

Waiters are useful for deployment scripts that must wait for asynchronous resource creation.

### Describe a stream

```python
response = kinesis.describe_stream_summary(
    StreamName="orders-stream",
)

summary = response["StreamDescriptionSummary"]

print("Stream ARN:", summary["StreamARN"])
print("Status:", summary["StreamStatus"])
print("Mode:", summary["StreamModeDetails"])
print("Retention:", summary["RetentionPeriodHours"])
```

### List streams with pagination

```python
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")

paginator = kinesis.get_paginator("list_streams")

for page in paginator.paginate():
    for stream_name in page["StreamNames"]:
        print(stream_name)
```

Use paginators instead of assuming all resources are returned in one response.

### Delete a stream

```python
response = kinesis.delete_stream(
    StreamName="orders-stream",
    EnforceConsumerDeletion=True,
)

print(response["ResponseMetadata"]["HTTPStatusCode"])
```

The deletion operation is destructive and should be protected by operational approval and infrastructure controls.

## Publishing Records with Boto3

Boto3 accepts record data as bytes.

For JSON messages, serialize the Python dictionary and encode the resulting string.

### Put a single record

```python
import json
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_order(order: dict) -> dict:
    payload = json.dumps(order).encode("utf-8")

    return kinesis.put_record(
        StreamName="orders-stream",
        Data=payload,
        PartitionKey=order["customer_id"],
    )


response = publish_order({
    "order_id": "order-1001",
    "customer_id": "customer-501",
    "status": "created",
})

print("Sequence number:", response["SequenceNumber"])
print("Shard ID:", response["ShardId"])
```

### Choosing a partition key

The partition key determines the shard to which a record is routed.

A good partition key should:

- Distribute traffic evenly across shards.
- Preserve ordering for related records when required.
- Avoid a small number of extremely hot keys.
- Reflect the application's ordering requirements.

For example, `customer_id` can preserve per-customer shard ordering while distributing different customers across shards, assuming the key distribution is sufficiently uniform.

A poor partition key can create hot shards even when the overall stream has sufficient capacity.

### Put multiple records

```python
import json
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_orders(orders: list[dict]) -> dict:
    records = [
        {
            "Data": json.dumps(order).encode("utf-8"),
            "PartitionKey": order["customer_id"],
        }
        for order in orders
    ]

    return kinesis.put_records(
        StreamName="orders-stream",
        Records=records,
    )
```

`PutRecords` supports up to 500 records per request, subject to request-size limits.

The response can contain partial failures.

### Handle partial failures

```python
import json
import time
import boto3
from botocore.exceptions import BotoCoreError, ClientError

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def publish_batch(records: list[dict], max_attempts: int = 5) -> None:
    pending = [
        {
            "Data": json.dumps(record).encode("utf-8"),
            "PartitionKey": record["customer_id"],
        }
        for record in records
    ]

    for attempt in range(max_attempts):
        try:
            response = kinesis.put_records(
                StreamName="orders-stream",
                Records=pending,
            )
        except (BotoCoreError, ClientError):
            raise

        failed_records = []

        for record, result in zip(pending, response["Records"]):
            if "ErrorCode" in result:
                failed_records.append(record)

        if not failed_records:
            return

        pending = failed_records

        if attempt < max_attempts - 1:
            time.sleep(min(2 ** attempt, 10))

    raise RuntimeError(
        f"Failed to publish {len(pending)} records after retries"
    )
```

This implementation retries only records reported as failed.

For production use, also consider:

- Jitter in backoff intervals.
- Metrics for failed and retried records.
- A durable retry mechanism for exhausted records.
- Stable application event IDs.
- Duplicate processing protection.
- Payload-size validation before sending.

Do not assume that retrying records preserves the original ordering across different records.

## Consuming Records with Boto3

The basic Kinesis consumption workflow is:

1. Identify the stream and shard.
2. Obtain a shard iterator.
3. Call `GetRecords`.
4. Process returned records.
5. Persist the processing checkpoint.
6. Continue with the next iterator.

### List shards

```python
response = kinesis.list_shards(
    StreamName="orders-stream",
)

for shard in response["Shards"]:
    print(shard["ShardId"])
```

For streams with many shards, use pagination.

### Get a shard iterator

```python
response = kinesis.get_shard_iterator(
    StreamName="orders-stream",
    ShardId="shardId-000000000000",
    ShardIteratorType="TRIM_HORIZON",
)

shard_iterator = response["ShardIterator"]
```

### Retrieve records

```python
import base64
import json
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def read_records(shard_iterator: str) -> str | None:
    response = kinesis.get_records(
        ShardIterator=shard_iterator,
        Limit=100,
    )

    for record in response["Records"]:
        payload = base64.b64decode(record["Data"])
        event = json.loads(payload.decode("utf-8"))

        print(event)

    return response.get("NextShardIterator")
```

Boto3 returns record data as bytes. The explicit Base64 decoding commonly shown for CLI JSON output is not required when using the Boto3 client.

### Continuous polling

```python
import time
import boto3

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def consume_shard(
    stream_name: str,
    shard_id: str,
    max_idle_seconds: float = 1.0,
) -> None:
    iterator_response = kinesis.get_shard_iterator(
        StreamName=stream_name,
        ShardId=shard_id,
        ShardIteratorType="LATEST",
    )

    iterator = iterator_response["ShardIterator"]

    while iterator:
        response = kinesis.get_records(
            ShardIterator=iterator,
            Limit=100,
        )

        for record in response["Records"]:
            process_record(record["Data"])

        iterator = response.get("NextShardIterator")

        if not response["Records"]:
            time.sleep(max_idle_seconds)


def process_record(data: bytes) -> None:
    # Implement durable, idempotent processing.
    print(data.decode("utf-8"))
```

This example demonstrates basic polling, not a complete production consumer.

A production consumer must additionally implement:

- Durable checkpoints.
- Shard discovery.
- Parent-child shard lifecycle handling.
- Iterator expiration recovery.
- Retry and backoff.
- Idempotent processing.
- Concurrency controls.
- Monitoring and shutdown handling.

For complex production consumption, evaluate Kinesis Client Library (KCL) rather than implementing all shard coordination manually.

## Error Handling and Retries

AWS SDK operations can fail due to:

- Network errors.
- Request timeouts.
- Throttling.
- IAM authorization failures.
- Invalid stream configuration.
- Service-side errors.
- Expired shard iterators.

Boto3 exposes service errors through `ClientError` and transport or SDK errors through botocore exception classes.

Example:

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError

kinesis = boto3.client("kinesis", region_name="ap-south-1")


def describe_orders_stream() -> dict:
    try:
        return kinesis.describe_stream_summary(
            StreamName="orders-stream",
        )
    except ClientError as exc:
        error = exc.response.get("Error", {})
        code = error.get("Code", "Unknown")
        message = error.get("Message", "")

        if code == "ResourceNotFoundException":
            raise RuntimeError("Orders stream does not exist") from exc

        if code == "AccessDeniedException":
            raise RuntimeError("Insufficient Kinesis permissions") from exc

        raise RuntimeError(
            f"Kinesis operation failed: {code}: {message}"
        ) from exc
    except BotoCoreError as exc:
        raise RuntimeError("AWS SDK communication failed") from exc
```

Do not retry every error indiscriminately.

| Error category | Recommended behavior |
|---|---|
| Throttling | Retry with exponential backoff and jitter |
| Network timeout | Retry carefully; operation outcome may be ambiguous |
| Access denied | Correct IAM or resource permissions |
| Resource not found | Verify stream name, account, and Region |
| Invalid argument | Correct request parameters |
| Expired iterator | Obtain a new iterator from a durable checkpoint |

## IAM Permissions for Kinesis CLI and Boto3

The IAM identity used by AWS CLI or Boto3 must have permissions for the operations it performs.

### Producer permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublishRecords",
      "Effect": "Allow",
      "Action": [
        "kinesis:PutRecord",
        "kinesis:PutRecords",
        "kinesis:DescribeStreamSummary"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream"
    }
  ]
}
```

### Consumer permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsumeRecords",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:ListShards",
        "kinesis:GetShardIterator",
        "kinesis:GetRecords"
      ],
      "Resource": "arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream"
    }
  ]
}
```

### Enhanced fan-out permissions

Enhanced fan-out consumers may require additional actions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnhancedFanOutAccess",
      "Effect": "Allow",
      "Action": [
        "kinesis:DescribeStreamSummary",
        "kinesis:DescribeStreamConsumer",
        "kinesis:SubscribeToShard"
      ],
      "Resource": [
        "arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream",
        "arn:aws:kinesis:ap-south-1:111122223333:stream/orders-stream/consumer/orders-analytics:*"
      ]
    }
  ]
}
```

The exact permissions depend on whether the application also registers consumers or manages stream resources.

Separate administration permissions from runtime producer and consumer permissions.

## Boto3 Integration with FastAPI

A FastAPI service can publish business events to Kinesis.

Create the client once per application process rather than creating it for every request.

```python
import json
import os
import uuid
from contextlib import asynccontextmanager

import boto3
from botocore.config import Config
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel


class OrderEvent(BaseModel):
    order_id: str
    customer_id: str
    status: str


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.kinesis = boto3.client(
        "kinesis",
        region_name=os.environ["AWS_REGION"],
        config=Config(
            connect_timeout=5,
            read_timeout=10,
            retries={
                "mode": "standard",
                "total_max_attempts": 4,
            },
        ),
    )

    yield

    app.state.kinesis.close()


app = FastAPI(lifespan=lifespan)


@app.post("/events/orders", status_code=202)
def publish_order_event(event: OrderEvent):
    payload = {
        "event_id": str(uuid.uuid4()),
        "event_type": "order.updated",
        **event.model_dump(),
    }

    try:
        response = app.state.kinesis.put_record(
            StreamName=os.environ["KINESIS_STREAM_NAME"],
            Data=json.dumps(payload).encode("utf-8"),
            PartitionKey=event.customer_id,
        )
    except Exception as exc:
        raise HTTPException(
            status_code=503,
            detail="Unable to publish order event",
        ) from exc

    return {
        "event_id": payload["event_id"],
        "sequence_number": response["SequenceNumber"],
        "shard_id": response["ShardId"],
    }
```

The example uses a synchronous Boto3 client from a synchronous route handler.

For an `async def` route, synchronous Boto3 operations should not run directly on the event loop. Use a thread pool or an asynchronous AWS SDK when appropriate.

For business-critical event publishing, consider the transactional outbox pattern. A database transaction can persist both the business change and an outbox record, while a separate publisher delivers the event to Kinesis.

## Boto3 Configuration in Docker and Kubernetes

Applications running in containers should use workload identity rather than embedding AWS credentials in images.

### Docker

A local development container can use a mounted AWS configuration directory:

```bash
docker run --rm \
  -e AWS_PROFILE=development \
  -e AWS_REGION=ap-south-1 \
  -v "$HOME/.aws:/root/.aws:ro" \
  orders-service:latest
```

This pattern is intended for local development.

Do not copy `.aws` credentials into a production Docker image.

### ECS

Use an ECS task role to provide temporary credentials to application code.

The task role should contain only the Kinesis permissions required by the workload.

### EKS

Use EKS Pod Identity or IRSA to associate Kubernetes workloads with IAM roles.

This avoids distributing AWS access keys through Kubernetes Secrets.

### Environment configuration

Keep non-secret configuration separate from credentials.

Example:

```text
AWS_REGION=ap-south-1
KINESIS_STREAM_NAME=orders-stream
```

Credentials should be resolved through the workload's identity provider.

## AWS CLI and Boto3 in CI/CD

CI/CD pipelines often need to deploy Kinesis infrastructure, validate stream configuration, or run integration tests.

Use OIDC federation to obtain temporary AWS credentials from the CI/CD platform.

Recommended pipeline model:

```mermaid
flowchart TD
    CI[CI/CD Pipeline] --> OIDC[OIDC Identity Token]
    OIDC --> STS[AssumeRoleWithWebIdentity]
    STS --> TEMP[Temporary AWS Credentials]
    TEMP --> CLI[AWS CLI]
    TEMP --> SDK[Boto3]
    CLI --> KDS[Kinesis Data Streams]
    SDK --> KDS
```

### CI/CD security practices

- Use OIDC federation instead of long-lived access keys.
- Create separate deployment and runtime roles.
- Restrict role trust policies to approved repositories and branches.
- Limit IAM permissions to required Kinesis resources.
- Avoid printing environment variables or credentials.
- Separate development, staging, and production accounts.
- Require approval for destructive production operations.
- Store deployment configuration in version control.
- Use infrastructure as code for long-lived stream resources.

### Deployment validation

A pipeline can verify that a stream exists:

```bash
aws kinesis describe-stream-summary \
  --stream-name "$KINESIS_STREAM_NAME" \
  --region "$AWS_REGION"
```

A Python validation script can inspect the stream status:

```python
import os
import boto3

kinesis = boto3.client(
    "kinesis",
    region_name=os.environ["AWS_REGION"],
)

response = kinesis.describe_stream_summary(
    StreamName=os.environ["KINESIS_STREAM_NAME"],
)

status = response["StreamDescriptionSummary"]["StreamStatus"]

if status != "ACTIVE":
    raise RuntimeError(
        f"Kinesis stream is not active: {status}"
    )
```

Do not rely only on resource existence. Validate the required mode, encryption, retention, and consumer configuration as part of deployment checks.

## Operational Best Practices

### Client lifecycle

- Reuse Boto3 clients.
- Avoid creating a client for every request or message.
- Configure connection timeouts and retry behavior.
- Keep SDK versions updated.
- Use regional clients explicitly.

### Producer reliability

- Use stable partition keys.
- Validate payload sizes.
- Monitor partial `PutRecords` failures.
- Retry failed records rather than successful records.
- Use exponential backoff with jitter.
- Include application event IDs.
- Use an outbox when database-to-stream delivery must be reliable.

### Consumer reliability

- Persist checkpoints durably.
- Process records idempotently.
- Handle shard iterator expiration.
- Respect shard read-throughput limits.
- Handle shard splits and merges.
- Monitor `MillisBehindLatest`.
- Consider KCL for coordinated production consumption.

### Security

- Use least-privilege IAM policies.
- Prefer IAM roles over static credentials.
- Enable encryption at rest.
- Use TLS for API communication.
- Audit administrative changes.
- Protect stream deletion and configuration changes.
- Avoid logging sensitive record contents.

### Monitoring

Monitor:

- Incoming bytes and records.
- Write throttling.
- Read throttling.
- Iterator age.
- Consumer lag.
- Failed record publishing.
- Shard count and capacity.
- KMS errors.
- Stream status.

Use CloudWatch metrics and application-level telemetry together. AWS service metrics alone do not describe complete business processing success.

## Common Mistakes and Production Pitfalls

### Using the wrong AWS profile

A command may execute against the wrong account because the default profile is active.

**Avoidance:** Use named profiles and verify the identity with `aws sts get-caller-identity` before sensitive operations.

### Assuming Boto3 automatically selects the intended Region

Boto3 may inherit a default Region from environment variables or AWS configuration.

**Avoidance:** Configure the Region explicitly for production clients.

### Hardcoding AWS credentials

Static credentials in source code, Docker images, or CI/CD files create credential exposure risks.

**Avoidance:** Use IAM roles, IAM Identity Center, or OIDC federation.

### Retrying every failed `PutRecords` request

A batch can be partially successful. Retrying the entire batch can duplicate records.

**Avoidance:** Inspect individual response entries and retry only failed records.

### Assuming Kinesis provides exactly-once processing

Kinesis provides ordered records within shards, but consumer retries and checkpoint behavior can lead to repeated processing.

**Avoidance:** Use durable checkpoints and idempotent business operations.

### Using a single hot partition key

A small number of heavily used partition keys can overload individual shards.

**Avoidance:** Analyze key distribution and choose partition keys that balance ordering requirements with throughput distribution.

### Ignoring shard iterator expiration

Shard iterators are temporary and eventually expire.

**Avoidance:** Persist sequence-number checkpoints and obtain new iterators when required.

### Creating clients for every request

Repeated client creation wastes connection-pool resources and adds overhead.

**Avoidance:** Reuse clients for the lifetime of the application process.

### Treating CLI output as a stable scripting interface

Human-readable output can change and is difficult to parse reliably.

**Avoidance:** Use JSON output, JMESPath queries, and structured parsing.

### Managing production resources manually

Repeated CLI changes can create configuration drift between environments.

**Avoidance:** Use Terraform, CloudFormation, or CDK as the authoritative resource-management mechanism.

## Production Validation Checklist

- [ ] AWS CLI v2 is installed and updated.
- [ ] Named profiles or IAM role-based authentication are configured.
- [ ] The active AWS account and identity are verified.
- [ ] The intended Region is configured explicitly.
- [ ] Production workloads use temporary IAM credentials.
- [ ] Kinesis IAM policies follow least privilege.
- [ ] Boto3 clients are reused and configured with appropriate timeouts.
- [ ] SDK retry behavior is configured deliberately.
- [ ] Producer code handles partial `PutRecords` failures.
- [ ] Consumers implement durable checkpoints and idempotent processing.
- [ ] Partition keys are evaluated for distribution and ordering.
- [ ] Stream encryption and retention are verified.
- [ ] CI/CD uses OIDC or another approved temporary credential mechanism.
- [ ] Destructive CLI operations require appropriate safeguards.
- [ ] CloudWatch metrics and application telemetry cover producer and consumer health.

## Key Takeaways

- AWS CLI is primarily useful for operational management, troubleshooting, and automation, while Boto3 provides programmatic Kinesis integration for Python applications.
- Credentials should come from IAM roles, IAM Identity Center, or temporary AssumeRole credentials rather than hardcoded access keys.
- Kinesis producers must handle partial `PutRecords` failures, and consumers must implement durable checkpoints and idempotent processing.
- Boto3 clients should be reused and configured with deliberate timeouts, connection pooling, and retry behavior.
- Use infrastructure as code for production resource management and least-privilege IAM policies for runtime access.