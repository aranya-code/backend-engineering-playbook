# 02- SAM Templates and Transformations

## Overview

AWS Serverless Application Model (SAM) templates provide a declarative way to define serverless application infrastructure using YAML or JSON. They extend AWS CloudFormation with resource types and configuration abstractions designed for Lambda-based applications.

The SAM transformation process converts high-level serverless declarations into standard CloudFormation resources. CloudFormation then provisions and manages those resources.

Understanding templates and transformations is essential for diagnosing deployment behavior, reviewing generated infrastructure, controlling IAM permissions, and building maintainable serverless applications.

A SAM template is not an independent deployment format. It is a CloudFormation template that uses the `AWS::Serverless-2016-10-31` transform.

## SAM Template Anatomy

A SAM template follows the CloudFormation template structure with additional serverless-specific sections and resource types.

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: Orders API infrastructure

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - production

Globals:
  Function:
    Runtime: python3.12
    Timeout: 20
    MemorySize: 512

Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Environment:
        Variables:
          ENVIRONMENT: !Ref Environment

Outputs:
  OrdersFunctionArn:
    Description: Orders Lambda function ARN
    Value: !GetAtt OrdersFunction.Arn
```

### Template Sections

| Section | Responsibility | Typical Usage |
|---|---|---|
| `AWSTemplateFormatVersion` | Declares the CloudFormation template format version. | Template metadata. |
| `Transform` | Enables SAM resource transformation. | Required for SAM resource types. |
| `Description` | Describes the infrastructure stack. | Documentation. |
| `Metadata` | Associates additional metadata with template resources. | Build and tooling configuration. |
| `Parameters` | Defines deployment-time inputs. | Environment names, resource configuration. |
| `Mappings` | Defines static lookup structures. | Region-specific configuration. |
| `Conditions` | Controls conditional resource creation. | Optional resources and environment-specific behavior. |
| `Globals` | Defines shared configuration for supported SAM resources. | Lambda defaults and API configuration. |
| `Resources` | Defines SAM and native CloudFormation resources. | Application infrastructure. |
| `Outputs` | Exposes deployment results. | API URLs, resource ARNs, resource identifiers. |

SAM supports CloudFormation intrinsic functions such as:

- `!Ref`
- `!GetAtt`
- `!Sub`
- `!Join`
- `!If`
- `!FindInMap`
- `!ImportValue`

These functions are evaluated by CloudFormation as part of template processing and deployment.

## The SAM Transform

The SAM transform is a CloudFormation macro that expands SAM-specific resource declarations into standard CloudFormation resources.

The transform is enabled through:

```yaml
Transform: AWS::Serverless-2016-10-31
```

Without the transform, CloudFormation cannot interpret SAM resource types such as `AWS::Serverless::Function`.

### Why Transformation Exists

A Lambda-backed API requires several infrastructure resources and relationships:

- Lambda function.
- Lambda execution role.
- API Gateway integration.
- API Gateway method or route configuration.
- Lambda invocation permissions.
- Deployment and stage resources where applicable.

Defining all these resources manually introduces repetitive configuration and increases the chance of inconsistent infrastructure.

SAM provides higher-level declarations and generates the supporting CloudFormation resources.

### Transformation Lifecycle

```mermaid
flowchart TD
    A["SAM Template"] --> B["CloudFormation Template Processing"]
    B --> C["AWS SAM Transform"]
    C --> D["Expanded CloudFormation Template"]
    D --> E["CloudFormation Change Set"]
    E --> F["CloudFormation Stack Deployment"]
    F --> G["AWS Resources"]

    G --> H["Lambda"]
    G --> I["API Gateway"]
    G --> J["IAM"]
    G --> K["Event Source Mappings"]
```

The important distinction is that transformation and deployment are separate operations:

1. SAM resource declarations are processed.
2. The resulting CloudFormation template describes concrete infrastructure resources.
3. CloudFormation evaluates dependencies and creates a change set.
4. CloudFormation executes the change set to provision or update resources.

The transformed template is a useful debugging artifact because it exposes the infrastructure that CloudFormation will manage.

## SAM Resource Transformation

SAM resource types represent higher-level abstractions.

The transform expands them into CloudFormation resources and supporting configuration.

### AWS::Serverless::Function

`AWS::Serverless::Function` defines a Lambda function and can generate supporting resources based on its configuration.

Example:

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
      Timeout: 30
      MemorySize: 512
      Policies:
        - AWSLambdaBasicExecutionRole
```

The transformation produces a Lambda function and may generate an execution role when one is not explicitly supplied.

Additional resources may be generated when the function uses event sources, API integrations, or other SAM features.

Common generated or associated resources include:

| Generated Resource | Purpose |
|---|---|
| `AWS::Lambda::Function` | Represents the deployed Lambda function. |
| `AWS::IAM::Role` | Provides the function's execution permissions when SAM generates a role. |
| `AWS::Lambda::Permission` | Allows an event source or service to invoke the function. |
| `AWS::Lambda::EventSourceMapping` | Connects supported stream or queue sources to the function. |
| API Gateway resources | Represent configured API integrations, methods, routes, and stages. |

The exact resource set depends on the SAM properties and event configuration.

### AWS::Serverless::Api

`AWS::Serverless::Api` defines an API Gateway REST API.

Example:

```yaml
Resources:
  OrdersApi:
    Type: AWS::Serverless::Api
    Properties:
      StageName: production
      EndpointConfiguration:
        Type: REGIONAL
      DefinitionBody:
        openapi: "3.0.1"
        info:
          title: Orders API
          version: "1.0"
        paths:
          /orders:
            get:
              responses:
                "200":
                  description: Successful response
```

SAM transforms the declaration into the API Gateway resources required by the configured API definition.

When a Lambda function references this API through an event, SAM also configures the corresponding integration and invocation permissions.

### AWS::Serverless::HttpApi

`AWS::Serverless::HttpApi` defines an API Gateway HTTP API.

Example:

```yaml
Resources:
  OrdersHttpApi:
    Type: AWS::Serverless::HttpApi
    Properties:
      StageName: production
      CorsConfiguration:
        AllowOrigins:
          - https://app.example.com
        AllowMethods:
          - GET
          - POST
        AllowHeaders:
          - Content-Type
          - Authorization
```

HTTP APIs are often appropriate for lightweight HTTP services where their feature set meets the application's requirements.

Do not assume HTTP APIs and REST APIs have identical capabilities. Evaluate authorization options, request validation, API management requirements, integrations, and pricing before selecting one.

### AWS::Serverless::SimpleTable

`AWS::Serverless::SimpleTable` provides a simplified DynamoDB table definition.

Example:

```yaml
Resources:
  OrdersTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey:
        Name: order_id
        Type: String
      ProvisionedThroughput:
        ReadCapacityUnits: 5
        WriteCapacityUnits: 5
```

For production applications requiring control over indexes, encryption, billing mode, streams, point-in-time recovery, or advanced table configuration, prefer the native `AWS::DynamoDB::Table` resource.

### AWS::Serverless::StateMachine

`AWS::Serverless::StateMachine` defines an AWS Step Functions state machine.

Example:

```yaml
Resources:
  OrderWorkflow:
    Type: AWS::Serverless::StateMachine
    Properties:
      Type: STANDARD
      Definition:
        StartAt: ValidateOrder
        States:
          ValidateOrder:
            Type: Pass
            Result:
              status: validated
            End: true
      Policies:
        - CloudWatchLogsFullAccess
```

SAM transforms this resource into the CloudFormation resources needed to create the state machine and its associated permissions.

For production workflows, use narrowly scoped IAM policies rather than broad managed permissions. Define logging, execution history retention, error handling, retries, and timeouts according to the workflow's operational requirements.

## Native CloudFormation Resources in SAM Templates

SAM templates can combine SAM resource types with native CloudFormation resources.

This is important because SAM does not provide a specialized abstraction for every AWS service or configuration.

Example:

```yaml
Transform: AWS::Serverless-2016-10-31

Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: order_id
          AttributeType: S
      KeySchema:
        - AttributeName: order_id
          KeyType: HASH
      SSESpecification:
        SSEEnabled: true
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: true

  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref OrdersTable
```

The SAM transform processes the SAM function while the native DynamoDB resource remains a standard CloudFormation resource.

This hybrid approach provides:

- Simplified Lambda and event definitions.
- Full access to CloudFormation resource properties.
- Explicit control over advanced infrastructure configuration.
- A single CloudFormation stack lifecycle.

## Globals Section

The `Globals` section defines shared defaults for supported SAM resource types.

It reduces repeated configuration across multiple functions and APIs.

Example:

```yaml
Globals:
  Function:
    Runtime: python3.12
    Timeout: 20
    MemorySize: 512
    Architectures:
      - arm64
    Tracing: Active
    Environment:
      Variables:
        LOG_LEVEL: INFO

Resources:
  CreateOrderFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.create_order

  GetOrderFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.get_order
      Timeout: 10
```

Both functions inherit the runtime, memory, architecture, tracing, and environment configuration. `GetOrderFunction` overrides the timeout.

### Global Configuration Behavior

SAM supports specific inheritance and merge behavior for global properties.

| Property Type | Behavior |
|---|---|
| Primitive values | Resource-level values override global values. |
| Maps | Resource-level entries are merged with global entries for supported properties. |
| Lists | Resource-level lists are generally appended to global lists. |

The exact behavior depends on the property and SAM specification. Consult the property-specific documentation rather than assuming all configuration is merged identically.

Important considerations:

- Only supported properties can be declared under `Globals`.
- Global defaults should represent safe common behavior.
- Avoid placing environment-specific values in global configuration when resources have different requirements.
- Review the effective resource configuration after transformation.

## Parameters and Environment-Specific Configuration

CloudFormation parameters allow the same SAM template to be deployed with different configuration values.

Example:

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - production

  LogLevel:
    Type: String
    Default: INFO
    AllowedValues:
      - DEBUG
      - INFO
      - WARNING
      - ERROR

Globals:
  Function:
    Runtime: python3.12
    Environment:
      Variables:
        ENVIRONMENT: !Ref Environment
        LOG_LEVEL: !Ref LogLevel
```

Deploy with parameter overrides:

```bash
sam deploy \
  --parameter-overrides \
    Environment=production \
    LogLevel=WARNING
```

For larger applications, keep environment configuration in deployment configuration files or controlled CI/CD variables.

Do not store secrets as plain-text CloudFormation parameters or commit them to source control.

## Conditions and Conditional Resources

CloudFormation conditions allow resources or resource properties to depend on deployment-time values.

SAM templates can use these conditions because they support CloudFormation template features.

Example:

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - production

Conditions:
  IsProduction: !Equals
    - !Ref Environment
    - production

Resources:
  ProductionAlarm:
    Type: AWS::CloudWatch::Alarm
    Condition: IsProduction
    Properties:
      AlarmDescription: Production Lambda error alarm
      Namespace: AWS/Lambda
      MetricName: Errors
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 1
      Threshold: 1
      ComparisonOperator: GreaterThanOrEqualToThreshold
      Dimensions:
        - Name: FunctionName
          Value: !Ref OrdersFunction
```

Conditions are useful when infrastructure differs by environment.

Avoid using conditions to hide substantial architectural differences in one oversized template. Separate stacks or templates may be easier to maintain when environments require materially different infrastructure.

## Intrinsic Functions and Resource References

CloudFormation intrinsic functions connect resources and resolve values during template processing or deployment.

### Ref

`!Ref` returns a resource-specific reference value or a parameter value.

```yaml
Environment:
  Variables:
    TABLE_NAME: !Ref OrdersTable
```

For a DynamoDB table, `!Ref` returns the table name.

### GetAtt

`!GetAtt` retrieves a resource attribute.

```yaml
Outputs:
  OrdersTableArn:
    Value: !GetAtt OrdersTable.Arn
```

### Sub

`!Sub` performs string substitution.

```yaml
Outputs:
  OrdersTableArn:
    Value: !Sub "arn:${AWS::Partition}:dynamodb:${AWS::Region}:${AWS::AccountId}:table/${OrdersTable}"
```

### Join

`!Join` combines strings.

```yaml
Environment:
  Variables:
    SERVICE_IDENTIFIER: !Join
      - "-"
      - - orders
        - !Ref Environment
```

### If

`!If` selects a value based on a condition.

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      Environment:
        Variables:
          FEATURE_FLAG: !If
            - IsProduction
            - "enabled"
            - "disabled"
```

Intrinsic functions help avoid hardcoded resource names, account IDs, and Region-specific values.

## Resource Dependencies

CloudFormation automatically identifies many dependencies through resource references.

For example, referencing a DynamoDB table from a Lambda policy creates a dependency relationship.

```yaml
Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: order_id
          AttributeType: S
      KeySchema:
        - AttributeName: order_id
          KeyType: HASH

  OrdersFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref OrdersTable
```

CloudFormation uses the dependency graph to determine resource creation, update, and deletion ordering.

### DependsOn

Use `DependsOn` when a dependency cannot be inferred through a resource reference.

```yaml
Resources:
  OrdersFunction:
    Type: AWS::Serverless::Function
    DependsOn:
      - OrdersTable
    Properties:
      CodeUri: src/
      Handler: handlers.orders.lambda_handler
      Runtime: python3.12
```

Do not add `DependsOn` indiscriminately. Unnecessary dependencies can serialize deployments and make stack updates slower.

## Inspecting SAM Transformations

Understanding the generated CloudFormation template is a core infrastructure debugging skill.

### Validate the Template

```bash
sam validate
```

This checks template validity against the SAM specification and supported template structure.

### Validate with Linting

```bash
sam validate --lint
```

This can perform additional CloudFormation linting when the required tooling is installed.

### Build the Application

```bash
sam build
```

The build process prepares function artifacts and a built template under `.aws-sam/build/`.

### Inspect the Built Template

```bash
cat .aws-sam/build/template.yaml
```

The built template is useful for reviewing build-time output, but it should not be confused with the fully processed CloudFormation template after the SAM transform.

### Package the Application

```bash
sam package \
  --template-file .aws-sam/build/template.yaml \
  --s3-bucket my-sam-artifacts \
  --output-template-file packaged.yaml
```

Packaging uploads local deployment artifacts and produces a template that references their uploaded locations.

### Deploy Without Executing Changes

```bash
sam deploy \
  --template-file packaged.yaml \
  --stack-name orders-service \
  --no-execute-changeset
```

This creates a CloudFormation change set without executing it. Review the change set in CloudFormation before deciding whether to deploy.

### Transformation Inspection

For direct inspection of the fully processed template, use CloudFormation's processed-template capabilities after a change set has been created.

For example, with the AWS CLI:

```bash
aws cloudformation get-template \
  --stack-name orders-service \
  --template-stage Processed
```

The processed template is especially useful for understanding the resources produced by transforms and diagnosing unexpected infrastructure behavior.

## Build-Time and Deployment-Time Processing

SAM applications pass through multiple processing stages. These stages have different responsibilities.

| Stage | Responsibility | Typical Output |
|---|---|---|
| Source definition | Defines SAM resources and application code. | `template.yaml`, source files. |
| Build | Resolves dependencies and prepares artifacts. | `.aws-sam/build/`. |
| Package | Uploads local artifacts and rewrites artifact references. | Packaged template. |
| Transform | Expands SAM resource types into CloudFormation resources. | Processed CloudFormation template. |
| Change set | Calculates infrastructure changes. | CloudFormation change set. |
| Deployment | Executes infrastructure changes. | Updated AWS resources. |

The SAM CLI may coordinate several stages during `sam deploy`. Understanding the distinctions helps isolate failures.

For example:

- A dependency installation failure is a build problem.
- An invalid artifact location is a packaging or deployment problem.
- An unsupported SAM property is a template or transform problem.
- An IAM authorization failure during provisioning is a CloudFormation or AWS permissions problem.
- A Lambda runtime exception is an application execution problem.

## SAM Template Reuse

Large applications should avoid duplicating infrastructure definitions across multiple templates.

SAM supports several approaches to template reuse.

### Nested Applications

`AWS::Serverless::Application` allows a SAM application to reference another serverless application.

Example:

```yaml
Resources:
  SharedMonitoring:
    Type: AWS::Serverless::Application
    Properties:
      Location:
        ApplicationId: arn:aws:serverlessrepo:ap-south-1:123456789012:applications/shared-monitoring
        SemanticVersion: 1.0.0
      Parameters:
        Environment: production
```

Nested applications are useful for reusable infrastructure components distributed through the AWS Serverless Application Repository or supported template locations.

Production considerations:

- Pin application versions.
- Review the nested application's resources and permissions.
- Validate ownership and maintenance responsibilities.
- Avoid uncontrolled dependencies on mutable external templates.

### Nested CloudFormation Stacks

A SAM template can also use native `AWS::CloudFormation::Stack` resources to organize infrastructure into nested stacks.

This is useful when different infrastructure areas need separate ownership or deployment boundaries.

Do not confuse nested CloudFormation stacks with `AWS::Serverless::Application`. They are related composition mechanisms but have different semantics and supported configuration.

## SAM Connectors

SAM connectors simplify supported resource-to-resource permission relationships.

They use `AWS::Serverless::Connector` to describe a source resource, destination resource, and permitted access patterns.

Example:

```yaml
Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: order_id
          AttributeType: S
      KeySchema:
        - AttributeName: order_id
          KeyType: HASH

  OrderWorkerFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: handlers.orders.process_order
      Runtime: python3.12

  OrderTableConnector:
    Type: AWS::Serverless::Connector
    Properties:
      Source:
        Id: OrderWorkerFunction
      Destination:
        Id: OrdersTable
      Permissions:
        - Read
        - Write
```

The transform generates supported IAM permissions based on the connector declaration.

Connectors reduce repetitive policy configuration, but generated permissions must still be reviewed.

Use explicit IAM policies when connectors do not express the required permission model or when more precise control is necessary.

## Template Testing

SAM templates should be tested independently from application business logic.

Infrastructure tests can verify:

- Resource existence.
- Runtime configuration.
- Memory and timeout settings.
- Environment variables.
- IAM policies.
- Event source mappings.
- API authorization.
- Encryption configuration.
- Resource retention settings.

Python example using `pytest` and `aws_cdk.assertions` is not appropriate here; SAM templates are commonly tested with `aws-sam-translator` output inspection, CloudFormation Guard, cfn-lint, and tools such as `cfn-lint` or `taskcat`. A practical pytest test can inspect the YAML structure directly.

```python
from pathlib import Path

import yaml


def test_orders_function_configuration():
    template_path = Path("template.yaml")

    with template_path.open(encoding="utf-8") as template_file:
        template = yaml.safe_load(template_file)

    function = template["Resources"]["OrdersFunction"]

    assert function["Type"] == "AWS::Serverless::Function"
    assert function["Properties"]["Runtime"] == "python3.12"
    assert function["Properties"]["Timeout"] == 30
```

This test verifies source-template configuration. It does not validate the complete transformed infrastructure.

For stronger validation:

- Run `sam validate --lint`.
- Build the application.
- Inspect the transformed CloudFormation template.
- Assert critical generated resources and IAM permissions.
- Deploy to a test account for integration validation.

## Production Design Recommendations

### Keep Templates Maintainable

- Group resources by application responsibility.
- Use meaningful logical IDs.
- Avoid excessively large templates.
- Extract reusable infrastructure when it has clear ownership and stable interfaces.
- Use parameters for controlled deployment configuration.
- Prefer explicit resource properties for security-sensitive behavior.

### Control Infrastructure Changes

- Review transformed templates for unexpected resources.
- Review CloudFormation change sets before production deployment.
- Understand resource replacement behavior.
- Protect stateful resources with appropriate retention policies.
- Use stack policies or deployment controls where necessary.
- Keep infrastructure changes under version control.

### Manage IAM Deliberately

- Review generated execution roles.
- Avoid broad policy templates when narrower permissions are practical.
- Separate function execution roles by responsibility.
- Avoid sharing one highly privileged role across unrelated functions.
- Review resource policies and cross-account access.

### Optimize Deployment and Runtime Behavior

- Keep deployment packages small.
- Pin dependencies.
- Build for the correct runtime and architecture.
- Use layers or container images when appropriate.
- Set memory and timeout based on workload measurements.
- Avoid unnecessary resource dependencies.
- Monitor CloudFormation deployment duration and Lambda cold-start behavior.

## Common Mistakes and Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Omitting the SAM transform | SAM resource types cannot be processed correctly. | Declare `AWS::Serverless-2016-10-31`. |
| Assuming SAM resources are native CloudFormation resources | Leads to confusion when inspecting templates and deployment behavior. | Understand the transform-generated resources. |
| Treating the build template as the fully transformed template | Can lead to incomplete infrastructure inspection. | Inspect the processed CloudFormation template. |
| Using unsupported properties under `Globals` | Template validation or transformation fails. | Check supported global properties for each resource type. |
| Assuming all global values are overridden identically | Unexpected configuration can be inherited or merged. | Verify property-specific merge behavior. |
| Hardcoding resource names and ARNs | Reduces portability across accounts and Regions. | Use parameters, references, and intrinsic functions. |
| Adding unnecessary `DependsOn` relationships | Can slow deployment and complicate dependency graphs. | Rely on implicit references wherever possible. |
| Using broad generated IAM permissions | Expands the function's attack surface. | Inspect and restrict generated policies. |
| Duplicating infrastructure across templates | Increases maintenance and configuration drift. | Use nested applications or stacks where appropriate. |
| Deploying without reviewing change sets | Can cause unintended replacement or deletion. | Review infrastructure changes before execution. |
| Assuming template validation proves runtime correctness | Does not validate all AWS service integrations or application behavior. | Combine static checks, unit tests, and AWS integration tests. |

## Key Takeaways

- SAM templates extend CloudFormation with serverless-specific resource abstractions and require the SAM transform.
- The transform expands high-level declarations into standard CloudFormation resources, permissions, integrations, and supporting infrastructure.
- `Globals`, parameters, conditions, intrinsic functions, and resource references enable reusable and environment-aware templates.
- Inspect processed CloudFormation templates and change sets to understand actual deployment behavior and identify unintended infrastructure changes.
- Production templates require explicit security controls, infrastructure testing, dependency management, and reviewed deployment workflows.