# 03- Local Lambda Execution Commands

## Overview

AWS Serverless Application Model (AWS SAM) CLI provides commands for building, invoking, debugging, and testing serverless applications locally before deploying them to AWS.

Local Lambda execution is useful for validating application behavior without repeatedly deploying code to a cloud environment. SAM uses Docker containers to emulate the Lambda execution environment for supported runtimes, allowing developers to test handlers, API integrations, event payloads, and local service interactions.

Local execution is particularly useful for:

- Testing Python, Node.js, and other Lambda runtimes.
- Debugging Lambda handlers before deployment.
- Validating API Gateway request and response behavior.
- Testing event-driven functions using representative event payloads.
- Running local API endpoints for FastAPI or other Lambda-compatible applications.
- Integrating Lambda tests into CI pipelines.

Local execution does not reproduce every AWS-managed service behavior. IAM authorization, networking, service integrations, concurrency limits, and managed-service semantics must still be validated in an AWS environment.

## Local Execution Architecture

SAM uses the local machine, Docker, and the application build artifacts to execute Lambda functions.

```mermaid
flowchart TD
    A[Developer] --> B[SAM CLI]
    B --> C[Build Application]
    C --> D[Docker Lambda Container]
    E[Event JSON] --> B
    F[Environment Variables] --> B
    B --> G[Lambda Runtime Interface]
    G --> H[Lambda Handler]
    H --> I[Execution Result]
    I --> B
    B --> J[Developer Terminal]
```

The local invocation lifecycle is:

1. SAM identifies the function from the SAM template.
2. SAM prepares the function code and dependencies.
3. SAM starts or reuses an appropriate Docker container.
4. The event payload and configured environment variables are supplied to the runtime.
5. The Lambda runtime invokes the configured handler.
6. The handler result, logs, and errors are returned to the terminal.

## Prerequisites

Install and configure the following tools before running Lambda functions locally.

| Tool | Purpose |
|---|---|
| AWS SAM CLI | Builds and executes serverless applications locally. |
| Docker Desktop or Docker Engine | Runs Lambda-compatible local containers. |
| Python or another supported runtime | Executes application code and manages dependencies. |
| AWS CLI | Provides AWS credentials for commands that access AWS services. |
| IDE or editor | Supports development and debugging. |

Verify the installations:

```bash
sam --version
docker --version
aws --version
python --version
```

Verify Docker is running:

```bash
docker info
```

SAM local execution requires Docker for its Lambda container-based execution workflow. A successful SAM installation alone does not guarantee that local invocation will work.

## Prepare the Application

Consider a Python Lambda application with the following structure:

```text
orders-service/
│
├── template.yaml
├── events/
│   ├── order-created.json
│   └── api-request.json
│
├── src/
│   ├── app.py
│   └── requirements.txt
│
└── tests/
    └── test_app.py
```

Example SAM template:

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31

Description: Orders service local development example

Globals:
  Function:
    Runtime: python3.12
    Timeout: 30
    MemorySize: 512
    Environment:
      Variables:
        APP_ENV: local

Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Events:
        OrdersApi:
          Type: Api
          Properties:
            Path: /orders
            Method: POST
```

Example handler:

```python
import json
import logging
from typing import Any

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event: dict[str, Any], context: Any) -> dict[str, Any]:
    logger.info("Processing orders request")

    body = event.get("body")

    if isinstance(body, str):
        body = json.loads(body) if body else {}

    body = body or {}
    order_id = body.get("order_id")

    if not order_id:
        return {
            "statusCode": 400,
            "headers": {"Content-Type": "application/json"},
            "body": json.dumps({"error": "order_id is required"}),
        }

    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({
            "message": "Order accepted",
            "order_id": order_id,
        }),
    }
```

Build the application before invoking it:

```bash
sam build
```

The build command processes the template, prepares dependencies, and creates deployment-ready artifacts under `.aws-sam/build/`.

## Core Local Execution Commands

### `sam local invoke`

Invokes a Lambda function locally using a supplied event payload.

```bash
sam local invoke OrdersFunction
```

Invoke with an event file:

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json
```

Use a shorter event option:

```bash
sam local invoke OrdersFunction \
  -e events/order-created.json
```

Specify a template explicitly:

```bash
sam local invoke OrdersFunction \
  --template .aws-sam/build/template.yaml \
  --event events/order-created.json
```

Use the built template when testing the output of `sam build`. If no template is specified, SAM resolves the template according to its command defaults and project configuration.

### Example Event Payload

`events/order-created.json`:

```json
{
  "Records": [
    {
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "body": "{\"order_id\":\"ORD-1001\",\"customer_id\":\"CUST-501\"}"
    }
  ]
}
```

This payload represents an SQS-style event structure. The handler must implement the corresponding event format; an event file does not create or connect an actual SQS queue.

### Invoke with a Custom Environment File

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --env-vars env.json
```

Example `env.json`:

```json
{
  "Parameters": {
    "APP_ENV": "local",
    "LOG_LEVEL": "DEBUG"
  },
  "OrdersFunction": {
    "APP_ENV": "development",
    "LOG_LEVEL": "INFO"
  }
}
```

The `Parameters` section provides global environment values, while the function-specific section overrides values for the selected function.

Do not commit credentials, access tokens, database passwords, or other secrets in environment files.

### Invoke with Container Reuse

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --warm-containers EAGER
```

Container reuse reduces repeated startup overhead during iterative development.

Supported warm-container modes include:

| Mode | Behavior |
|---|---|
| `EAGER` | Initializes containers for functions before invocation. |
| `LAZY` | Initializes containers when functions are first invoked. |
| `OFF` | Disables warm-container reuse. |

Container reuse is useful for faster development feedback, but local warm-container behavior should not be treated as an exact representation of Lambda execution environments.

### Invoke with Docker Options

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --docker-network local-dev-network
```

This allows the Lambda container to communicate with other containers attached to the same Docker network.

For example, a local Lambda function may need to connect to a PostgreSQL container or Redis instance.

### Specify a Docker Volume

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --docker-volume-basedir .
```

The volume base directory controls how local project paths are mounted into Docker containers. This is useful when the project is located on a mounted filesystem or when container path resolution requires explicit configuration.

## Local API Gateway Execution

### `sam local start-api`

Starts a local HTTP server that emulates API Gateway integration with Lambda functions.

```bash
sam local start-api
```

By default, the local API server listens on port `3000`.

Start on a custom port:

```bash
sam local start-api --port 8080
```

Specify a template:

```bash
sam local start-api \
  --template .aws-sam/build/template.yaml
```

Start with environment variables:

```bash
sam local start-api \
  --env-vars env.json
```

### Test the Local API

Start the server:

```bash
sam local start-api --port 3000
```

Send an HTTP request:

```bash
curl -X POST http://127.0.0.1:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"order_id":"ORD-1001"}'
```

Expected response:

```json
{
  "message": "Order accepted",
  "order_id": "ORD-1001"
}
```

The local API server routes matching requests to the appropriate Lambda function based on the SAM template's API event configuration.

### API Gateway Local Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant SAM as SAM Local API
    participant Docker as Lambda Container
    participant Handler as Lambda Handler

    Client->>SAM: POST /orders
    SAM->>SAM: Match API route
    SAM->>Docker: Prepare invocation
    Docker->>Handler: Invoke with API event
    Handler-->>Docker: Lambda response
    Docker-->>SAM: Invocation result
    SAM-->>Client: HTTP response
```

### Test Different HTTP Methods

```bash
curl http://127.0.0.1:3000/orders
```

```bash
curl -X POST http://127.0.0.1:3000/orders \
  -H "Content-Type: application/json" \
  -d '{"order_id":"ORD-1002"}'
```

```bash
curl -X DELETE http://127.0.0.1:3000/orders/ORD-1002
```

The methods and routes available locally depend on the API events defined in the SAM template.

## Local Lambda Runtime Options

### Use a Specific Runtime Image

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --invoke-image public.ecr.aws/lambda/python:3.12
```

This option allows a custom Lambda-compatible invocation image to be used for local execution.

Use an image compatible with the function runtime and architecture. A custom image must support the Lambda Runtime API expected by SAM.

### Use a Container Build Environment

Build the application using a Lambda-compatible build container:

```bash
sam build --use-container
```

This is useful when dependencies contain native extensions or require Linux-specific compilation.

For example, Python applications using packages with compiled dependencies may fail when built on Windows or macOS and then executed in a Linux Lambda runtime.

### Specify Build Images

```bash
sam build \
  --use-container \
  --build-image public.ecr.aws/sam/build-python3.12:latest
```

For a specific function:

```bash
sam build \
  --use-container \
  --build-image OrdersFunction=public.ecr.aws/sam/build-python3.12:latest
```

For reproducible builds, pin the image version or digest rather than relying on a mutable `latest` tag.

## Local Debugging

SAM supports debugging through IDEs by exposing a debug port inside the Lambda container.

### Enable Debugging

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --debug-port 5858
```

The debugger port must be configured to match the debugger used by the selected runtime.

### Debug with a Specific Container

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --debug-port 5858 \
  --debugger-path /path/to/debugger
```

The debugger path and configuration are runtime-specific. Use the appropriate debugger package and IDE configuration for the selected Lambda runtime.

### Debugging Considerations

- Ensure the debugger is installed and compatible with the Lambda runtime.
- Expose only the required local debugging port.
- Avoid binding debugger ports to public interfaces.
- Use breakpoints to inspect handler input, execution flow, and exceptions.
- Remove debugging configuration before committing deployment settings.

## Local Event Payload Testing

Lambda handlers receive event objects whose structure depends on the invoking AWS service.

Using realistic event payloads is important because local invocation does not automatically generate production event structures.

### API Gateway Event

`events/api-request.json`:

```json
{
  "version": "2.0",
  "routeKey": "POST /orders",
  "rawPath": "/orders",
  "headers": {
    "content-type": "application/json"
  },
  "requestContext": {
    "http": {
      "method": "POST",
      "path": "/orders"
    }
  },
  "body": "{\"order_id\":\"ORD-1001\"}",
  "isBase64Encoded": false
}
```

Invoke:

```bash
sam local invoke OrdersFunction \
  --event events/api-request.json
```

### SQS Event

`events/sqs-event.json`:

```json
{
  "Records": [
    {
      "messageId": "message-1001",
      "receiptHandle": "local-receipt-handle",
      "body": "{\"order_id\":\"ORD-1001\"}",
      "attributes": {
        "ApproximateReceiveCount": "1",
        "SentTimestamp": "1730000000000"
      },
      "messageAttributes": {},
      "md5OfBody": "example-md5",
      "eventSource": "aws:sqs",
      "eventSourceARN": "arn:aws:sqs:ap-south-1:123456789012:orders-queue",
      "awsRegion": "ap-south-1"
    }
  ]
}
```

Invoke:

```bash
sam local invoke OrdersFunction \
  --event events/sqs-event.json
```

### S3 Event

`events/s3-event.json`:

```json
{
  "Records": [
    {
      "eventSource": "aws:s3",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": {
          "name": "orders-documents"
        },
        "object": {
          "key": "incoming/order-1001.json",
          "size": 1024
        }
      }
    }
  ]
}
```

Invoke:

```bash
sam local invoke OrdersFunction \
  --event events/s3-event.json
```

These payloads are representative test fixtures. Use AWS-generated event samples or captured, sanitized production events when validating service-specific behavior.

## Local AWS Service Integration

SAM local execution runs Lambda code locally, but it does not automatically emulate all AWS services.

A local Lambda function can connect to:

- Local PostgreSQL or MySQL containers.
- Redis containers.
- LocalStack or other AWS service emulators.
- Actual AWS services using configured AWS credentials.
- External HTTP APIs.

### Example Docker Network

```mermaid
flowchart TD
    A[Developer Machine] --> B[SAM CLI]
    B --> C[Lambda Docker Container]
    C --> D[PostgreSQL Container]
    C --> E[Redis Container]
    C --> F[External AWS APIs]
```

Create a Docker network:

```bash
docker network create local-dev-network
```

Start PostgreSQL:

```bash
docker run -d \
  --name local-postgres \
  --network local-dev-network \
  -e POSTGRES_USER=app \
  -e POSTGRES_PASSWORD=local-password \
  -e POSTGRES_DB=orders \
  -p 5432:5432 \
  postgres:16
```

Start Redis:

```bash
docker run -d \
  --name local-redis \
  --network local-dev-network \
  -p 6379:6379 \
  redis:7
```

Invoke the Lambda function on the same Docker network:

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --docker-network local-dev-network
```

Inside the Lambda container, use the Docker service names as hostnames:

```text
PostgreSQL host: local-postgres
Redis host: local-redis
```

Do not use `localhost` to access another container. Inside a container, `localhost` refers to that container itself.

## Local Environment Variables

SAM supports environment variable configuration through JSON files.

### Global and Function-Specific Variables

```json
{
  "Parameters": {
    "APP_ENV": "local",
    "LOG_LEVEL": "INFO"
  },
  "OrdersFunction": {
    "DATABASE_HOST": "local-postgres",
    "DATABASE_PORT": "5432",
    "REDIS_HOST": "local-redis"
  }
}
```

Run:

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --env-vars env.json
```

For API execution:

```bash
sam local start-api \
  --env-vars env.json
```

Environment configuration should be separated by environment:

```text
config/
├── local-env.json
├── development-env.json
└── test-env.json
```

Do not place production credentials in local environment files.

## Local Testing with Unit Tests

SAM local invocation complements unit tests; it does not replace them.

Use unit tests for fast validation of business logic and local invocation for validating runtime integration.

Example using `pytest`:

```python
import json

from src.app import lambda_handler


def test_orders_handler_accepts_valid_order():
    event = {
        "body": json.dumps({
            "order_id": "ORD-1001"
        })
    }

    response = lambda_handler(event, None)

    assert response["statusCode"] == 200

    payload = json.loads(response["body"])

    assert payload["order_id"] == "ORD-1001"


def test_orders_handler_rejects_missing_order_id():
    event = {
        "body": json.dumps({})
    }

    response = lambda_handler(event, None)

    assert response["statusCode"] == 400
```

Run unit tests:

```bash
pytest -q
```

Build and invoke locally:

```bash
sam build

sam local invoke OrdersFunction \
  --event events/api-request.json
```

A useful test strategy separates:

| Test Type | Tool | Purpose |
|---|---|---|
| Unit tests | `pytest` | Validate business logic and error handling. |
| Local runtime tests | `sam local invoke` | Validate handler execution in a Lambda-compatible container. |
| API integration tests | `sam local start-api` | Validate local HTTP routing and request handling. |
| Cloud integration tests | AWS test environment | Validate actual AWS service integrations and permissions. |
| Production smoke tests | Deployment pipeline | Validate critical behavior after deployment. |

## Local Logs and Output

SAM displays invocation output and application logs in the terminal.

For example:

```bash
sam local invoke OrdersFunction \
  --event events/order-created.json \
  --log-file local-lambda.log
```

Use application logging rather than printing sensitive request data.

Python logging example:

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)


def lambda_handler(event, context):
    logger.info(
        "Lambda invocation started",
        extra={
            "aws_request_id": context.aws_request_id
        },
    )

    return {"statusCode": 200}
```

Local logs help identify:

- Handler exceptions.
- Import errors.
- Dependency failures.
- Invalid event payloads.
- Environment configuration problems.
- Runtime initialization issues.

## Additional Local Commands

### `sam local start-lambda`

Starts a local endpoint that emulates the Lambda Invoke API.

```bash
sam local start-lambda
```

The default endpoint is:

```text
http://127.0.0.1:3001
```

This is useful when another application or test framework needs to invoke local Lambda functions through an AWS Lambda-compatible endpoint.

### Invoke Through the Local Lambda Endpoint

Start the endpoint:

```bash
sam local start-lambda
```

In another terminal, invoke the function using the AWS CLI:

```bash
aws lambda invoke \
  --function-name OrdersFunction \
  --endpoint-url http://127.0.0.1:3001 \
  --payload fileb://events/order-created.json \
  response.json
```

Inspect the response:

```bash
cat response.json
```

This workflow is useful for integration testing applications that use the AWS SDK to invoke Lambda functions.

### Validate the Template

```bash
sam validate
```

Validate with linting:

```bash
sam validate --lint
```

Template validation should be performed before local execution and deployment.

### Build the Application

```bash
sam build
```

Build with container support:

```bash
sam build --use-container
```

### View Local Logs

For a deployed function, SAM can retrieve logs from AWS:

```bash
sam logs \
  --stack-name backend-dev \
  --name OrdersFunction \
  --tail
```

This command retrieves deployed Lambda logs from CloudWatch Logs. It is not a replacement for inspecting logs produced by a local invocation.

## Local Execution Command Reference

| Requirement | Command |
|---|---|
| Invoke a function | `sam local invoke OrdersFunction` |
| Invoke with event file | `sam local invoke OrdersFunction -e events/event.json` |
| Invoke with environment variables | `sam local invoke OrdersFunction --env-vars env.json` |
| Reuse containers | `sam local invoke OrdersFunction --warm-containers EAGER` |
| Start local API | `sam local start-api` |
| Start API on custom port | `sam local start-api --port 8080` |
| Start local Lambda endpoint | `sam local start-lambda` |
| Use a Docker network | `sam local invoke OrdersFunction --docker-network local-dev-network` |
| Use custom invocation image | `sam local invoke OrdersFunction --invoke-image IMAGE` |
| Enable debugging | `sam local invoke OrdersFunction --debug-port 5858` |
| Build application | `sam build` |
| Build using Docker | `sam build --use-container` |
| Validate template | `sam validate` |
| Validate with linting | `sam validate --lint` |

## Key Takeaways

- `sam local invoke` executes Lambda functions locally using Docker-based Lambda runtime containers and representative event payloads.
- `sam local start-api` validates HTTP routing and API Gateway-style Lambda integrations, while `sam local start-lambda` provides a local Lambda Invoke API endpoint.
- Use realistic event fixtures, environment files, and Docker networks to test backend dependencies and service interactions.
- Local execution does not reproduce all AWS-managed service behavior, IAM authorization, networking, concurrency, or production infrastructure semantics.
- Combine unit tests, SAM local execution, and cloud integration tests to validate serverless applications across development and deployment environments.