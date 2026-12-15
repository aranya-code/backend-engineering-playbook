# 01- Parameter Store Integration with CloudFormation

## Overview

AWS Systems Manager Parameter Store provides centralized storage and retrieval of configuration values and secrets. AWS CloudFormation can integrate with Parameter Store to resolve parameter values during stack operations, reference existing parameters, and create or update parameters as infrastructure resources.

This integration separates application configuration from infrastructure templates. Instead of embedding environment-specific values directly in CloudFormation templates, teams can store configuration centrally and reference it during deployment.

Typical use cases include:

- Database endpoints, ports, and database names.
- Application feature flags and environment-specific settings.
- VPC IDs, subnet IDs, and security group IDs.
- AMI IDs and other deployment configuration.
- Secure values such as database passwords and API credentials.
- Shared configuration consumed by multiple CloudFormation stacks.

The integration requires understanding when CloudFormation resolves a parameter, how secure values are handled, and which IAM permissions are required by the deployment principal and runtime workloads.

## Parameter Store and CloudFormation Integration Models

CloudFormation supports multiple ways to interact with Parameter Store. The correct approach depends on whether a value is supplied by the deployment caller, retrieved from an existing parameter, or managed as part of the stack.

| Integration model | Mechanism | Typical use |
|---|---|---|
| CloudFormation parameter of type `AWS::SSM::Parameter::Value<String>` | Resolves an existing Parameter Store value during stack operations | Environment-specific configuration |
| Dynamic reference | Resolves a parameter value when CloudFormation processes a resource property | Configuration and supported secure values |
| `AWS::SSM::Parameter` resource | Creates or manages a Parameter Store parameter | Infrastructure-managed configuration |
| Runtime retrieval | Application retrieves parameters through the AWS SDK | Dynamic configuration and application secrets |

These models have different resolution times, permissions, update behavior, and secret-handling characteristics. They should not be treated as interchangeable.

## CloudFormation Parameter Types

CloudFormation provides SSM-specific parameter types that allow a template parameter to reference an existing Parameter Store parameter.

For example:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Application infrastructure using Parameter Store values

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

  DatabaseHost:
    Type: AWS::SSM::Parameter::Value<String>
    Default: /myapp/prod/database/host

  DatabasePort:
    Type: AWS::SSM::Parameter::Value<String>
    Default: /myapp/prod/database/port

Resources:
  ApplicationConfig:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub "/myapp/${Environment}/cloudformation/deployment-region"
      Type: String
      Value: !Ref AWS::Region
      Description: Region used by the application deployment
```

In this example:

- `DatabaseHost` resolves the value stored at `/myapp/prod/database/host`.
- `DatabasePort` resolves the value stored at `/myapp/prod/database/port`.
- `ApplicationConfig` creates a Parameter Store parameter managed by CloudFormation.

The `AWS::SSM::Parameter::Value<String>` type is a CloudFormation parameter type, not a resource type. Its default identifies the Parameter Store parameter name; CloudFormation retrieves the parameter value during stack processing.

### Supported SSM Parameter Value Types

| CloudFormation parameter type | Parameter Store value |
|---|---|
| `AWS::SSM::Parameter::Value<String>` | String |
| `AWS::SSM::Parameter::Value<List<String>>` | Comma-separated string list |
| `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` | AMI ID |
| `AWS::SSM::Parameter::Value<AWS::EC2::Subnet::Id>` | Subnet ID |
| `AWS::SSM::Parameter::Value<AWS::EC2::SecurityGroup::Id>` | Security group ID |
| `AWS::SSM::Parameter::Value<AWS::EC2::VPC::Id>` | VPC ID |

The AWS-specific value types allow CloudFormation to retrieve commonly used infrastructure identifiers from Parameter Store while retaining the relevant parameter validation semantics.

### When to Use SSM Parameter Value Types

Use SSM parameter value types when:

- The parameter already exists before stack deployment.
- The deployment needs to select an environment-specific value.
- The value should be resolved as part of CloudFormation parameter processing.
- The value is configuration rather than a runtime secret that must be fetched dynamically.

Avoid using them as a substitute for runtime configuration retrieval when applications need to observe parameter changes without a stack update or application restart.

## Dynamic References

Dynamic references allow CloudFormation resource properties to refer directly to values stored in Parameter Store.

The general syntax is:

```text
{{resolve:ssm:parameter-name:version}}
```

For example:

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

Resources:
  ApplicationConfig:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub "/myapp/${Environment}/cloudformation/config"
      Type: String
      Value: !Sub "region=${AWS::Region}"
      Description: Application deployment configuration

  ApplicationLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub "/myapp/${Environment}/application"
      RetentionInDays: 30
```

A dynamic reference can be used in a resource property that supports it:

```yaml
Resources:
  ApplicationSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: !Sub "${AWS::StackName}-database-password"
      SecretString: "{{resolve:ssm-secure:/myapp/prod/database/password:5}}"
```

The example demonstrates the secure dynamic-reference syntax. The target resource property must support secure dynamic references, and the deployment identity must have the required access to the parameter and its KMS key.

### Standard and Secure Dynamic References

| Reference type | Syntax | Value |
|---|---|---|
| Standard SSM | `{{resolve:ssm:/path/to/parameter:version}}` | `String` or `StringList` |
| Secure SSM | `{{resolve:ssm-secure:/path/to/parameter:version}}` | `SecureString` |

Important differences:

- Standard dynamic references retrieve ordinary parameter values.
- Secure dynamic references retrieve encrypted `SecureString` values.
- Secure references have resource-property and service support restrictions.
- A version can be specified to make a deployment reproducible.
- Omitting the version selects the latest parameter version at resolution time.
- Dynamic references are resolved by CloudFormation; they do not create a live subscription to Parameter Store changes.

For production deployments, explicitly pinning a version can improve reproducibility. If the latest value is intentionally required, ensure the deployment process performs a stack update when the parameter changes.

## SecureString Integration

Parameter Store supports `SecureString` parameters encrypted using AWS KMS.

A secure parameter can be created using the AWS CLI:

```bash
aws ssm put-parameter \
  --name "/myapp/prod/database/password" \
  --type SecureString \
  --value "replace-with-secret-value" \
  --key-id alias/myapp-ssm-key \
  --description "Production database password" \
  --overwrite
```

Do not place actual production secrets in shell history, CI/CD logs, template files, source control, or command arguments where they may be exposed.

For CloudFormation, secure dynamic references use:

```text
{{resolve:ssm-secure:/myapp/prod/database/password:5}}
```

### KMS Permissions

SecureString parameters use KMS encryption. The identity retrieving or resolving the parameter needs the relevant Systems Manager permissions and, where applicable, KMS permissions.

Typical permissions include:

| Permission | Purpose |
|---|---|
| `ssm:GetParameter` | Retrieve an individual parameter |
| `ssm:GetParameters` | Retrieve multiple parameters |
| `ssm:GetParametersByPath` | Retrieve parameters under a path |
| `kms:Decrypt` | Decrypt a SecureString protected by a customer-managed key |

The exact permissions depend on the operation, encryption key, and CloudFormation integration.

Use a customer-managed KMS key when explicit control over key policy, cross-account access, and audit requirements is needed. Ensure the key policy and IAM policy both authorize the intended access.

## Parameter Store Resource Management with CloudFormation

The `AWS::SSM::Parameter` resource allows CloudFormation to create and manage Parameter Store parameters.

A parameter resource supports properties such as:

- `Name`
- `Type`
- `Value`
- `Description`
- `AllowedPattern`
- `Tier`
- `DataType`
- `Policies`

Example:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Manage application configuration in Parameter Store

Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

Resources:
  DatabaseHostParameter:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub "/myapp/${Environment}/database/host"
      Type: String
      Value: database.internal.example
      Description: Database hostname
      Tier: Standard

  DatabasePortParameter:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub "/myapp/${Environment}/database/port"
      Type: String
      Value: "5432"
      Description: Database port
      Tier: Standard

Outputs:
  DatabaseHostParameterName:
    Description: Parameter Store name for the database hostname
    Value: !Ref DatabaseHostParameter
```

`Ref` on an `AWS::SSM::Parameter` resource returns the parameter name. It does not return the parameter value.

### Important Resource Limitation

`AWS::SSM::Parameter` does not support creating `SecureString` parameters. It supports `String` and `StringList`.

For secrets, use an appropriate secret-management workflow, such as:

- Create the SecureString parameter through a controlled deployment process using Systems Manager APIs.
- Use AWS Secrets Manager for credentials requiring managed rotation and richer secret lifecycle capabilities.
- Avoid placing secret values directly in CloudFormation templates or stack parameters.

When CloudFormation manages ordinary configuration parameters, avoid having another deployment process independently overwrite the same parameter. Competing ownership can cause drift and unexpected updates.

## Parameter Naming and Environment Isolation

A hierarchical naming convention makes parameters easier to organize, retrieve, authorize, and audit.

Example:

```text
/myapp/
├── dev/
│   ├── database/
│   │   ├── host
│   │   └── port
│   ├── redis/
│   │   └── endpoint
│   └── features/
│       └── enable-new-checkout
│
├── staging/
│   ├── database/
│   ├── redis/
│   └── features/
│
└── prod/
    ├── database/
    ├── redis/
    └── features/
```

Recommended conventions:

- Use a consistent application or platform prefix.
- Separate environments explicitly.
- Group parameters by service or responsibility.
- Keep parameter names stable across deployments.
- Avoid putting secret values or sensitive customer data in parameter names.
- Define ownership for shared parameters.
- Use IAM path restrictions to isolate environment access.

A deployment can select the parameter path through CloudFormation parameters:

```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues:
      - dev
      - staging
      - prod

  DatabaseHostParameterName:
    Type: String

Resources:
  ApplicationConfig:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub "/myapp/${Environment}/deployment/region"
      Type: String
      Value: !Ref AWS::Region
```

The parameter name passed through `DatabaseHostParameterName` can be used by an SSM value-type CloudFormation parameter in a separate template or deployment interface. Keep the distinction between a parameter's name and its resolved value explicit.

## Cross-Stack Configuration Sharing

Parameter Store is useful when independent CloudFormation stacks need to share configuration without tightly coupling their lifecycle.

For example:

- A networking stack creates a VPC and publishes its ID.
- An application stack retrieves the VPC ID.
- A database stack publishes an endpoint.
- An application deployment retrieves the endpoint.

A producer stack can publish a value:

```yaml
Resources:
  VpcIdParameter:
    Type: AWS::SSM::Parameter
    Properties:
      Name: /platform/prod/network/vpc-id
      Type: String
      Value: vpc-0123456789abcdef0
      Description: Shared production VPC ID
```

A consumer stack can reference it:

```yaml
Parameters:
  VpcId:
    Type: AWS::SSM::Parameter::Value<String>
    Default: /platform/prod/network/vpc-id

Resources:
  ApplicationSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Application security group
      VpcId: !Ref VpcId
```

This pattern reduces direct stack coupling, but introduces an external configuration dependency.

Production considerations:

- Deploy the producer stack before the consumer stack.
- Ensure the parameter exists in the consumer's AWS account and Region.
- Restrict write access to shared parameters.
- Define compatibility and change-management rules for published values.
- Avoid deleting or renaming parameters while dependent stacks still reference them.
- Consider CloudFormation exports and imports when strong stack-level dependency tracking is preferable.

## Parameter Resolution Lifecycle

CloudFormation resolves SSM parameter values during stack operations. It does not continuously synchronize a deployed resource with Parameter Store.

```mermaid
sequenceDiagram
    participant CI as CI/CD Pipeline
    participant CFN as CloudFormation
    participant SSM as Parameter Store
    participant KMS as AWS KMS
    participant Resource as AWS Resource

    CI->>CFN: Create or update stack
    CFN->>SSM: Resolve parameter reference
    alt SecureString dynamic reference
        SSM->>KMS: Decrypt parameter value
        KMS-->>SSM: Plaintext value
    end
    SSM-->>CFN: Resolved value
    CFN->>Resource: Create or update resource
    Resource-->>CFN: Deployment result
    CFN-->>CI: Stack operation status
```

The lifecycle has important implications:

- Updating a parameter does not automatically trigger a CloudFormation stack update.
- A stack update may be required to apply a newly resolved value.
- A version-pinned reference continues to use the specified version.
- CloudFormation does not provide continuous runtime configuration refresh.
- A resource may retain the value supplied during its last successful stack operation.

For applications that need to retrieve updated configuration independently of infrastructure deployments, use runtime retrieval through the AWS SDK.

## Deployment and Operational Workflow

A typical deployment sequence is:

1. Create or update the Parameter Store parameters.
2. Validate parameter names, types, versions, and encryption configuration.
3. Ensure the deployment identity has the required SSM and KMS permissions.
4. Validate and package the CloudFormation template.
5. Review the stack change set.
6. Execute the deployment.
7. Verify stack outputs and the resulting resource configuration.
8. Monitor deployment events and application behavior.

Example commands:

```bash
aws ssm get-parameter \
  --name "/myapp/prod/database/host" \
  --query "Parameter.Value" \
  --output text
```

Retrieve a SecureString value:

```bash
aws ssm get-parameter \
  --name "/myapp/prod/database/password" \
  --with-decryption \
  --query "Parameter.Value" \
  --output text
```

Validate a CloudFormation template:

```bash
aws cloudformation validate-template \
  --template-body file://template.yaml
```

Create a change set:

```bash
aws cloudformation create-change-set \
  --stack-name myapp-prod \
  --change-set-name update-configuration \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM
```

Inspect and execute the change set:

```bash
aws cloudformation describe-change-set \
  --stack-name myapp-prod \
  --change-set-name update-configuration

aws cloudformation execute-change-set \
  --stack-name myapp-prod \
  --change-set-name update-configuration
```

`validate-template` checks template structure and syntax. It does not guarantee that referenced parameters exist, that permissions are sufficient, or that resource creation will succeed.

## IAM Security Model

The deployment principal and the application runtime role have different responsibilities.

| Identity | Typical responsibility |
|---|---|
| CI/CD deployment role | Create or update CloudFormation stacks and resolve required configuration |
| CloudFormation service role | Perform resource operations on behalf of CloudFormation |
| Application execution role | Retrieve runtime configuration when the application calls Parameter Store |
| KMS key policy | Authorize cryptographic operations for the customer-managed key |

For a deployment that retrieves standard parameters, a narrowly scoped policy may look like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationConfiguration",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": [
        "arn:aws:ssm:us-east-1:123456789012:parameter/myapp/prod/*"
      ]
    }
  ]
}
```

For a SecureString parameter encrypted with a customer-managed KMS key, the relevant identity may also require narrowly scoped `kms:Decrypt` permission.

Use separate policies for deployment and runtime access. Do not grant every application service unrestricted access to all parameters under the account.

For CloudFormation service-role deployments, verify which identity performs the SSM and KMS operations for the chosen reference mechanism. Do not assume that the deployment caller and CloudFormation execution role are interchangeable.

## CloudFormation Dynamic Reference Limitations

Dynamic references are convenient, but they have operational and security constraints.

- CloudFormation supports a limited number of dynamic references per template.
- Dynamic references are not supported in every resource property or every CloudFormation feature.
- Secure dynamic references have additional resource and service restrictions.
- Dynamic references cannot be used in template sections such as `Parameters`, `Outputs`, or resource metadata in the same way as ordinary resource properties.
- CloudFormation does not automatically update a resource when the referenced parameter changes.
- Parameter Store dynamic references do not provide the same secret rotation integration as Secrets Manager.
- Secure values should not be assumed to be safe merely because the source parameter is encrypted.

Consult the current CloudFormation dynamic reference documentation before using a reference in a specialized resource property or deployment workflow.

## Monitoring and Troubleshooting

Parameter Store and CloudFormation failures often result from missing parameters, incorrect versions, authorization failures, or deployment-order problems.

| Symptom | Possible cause | Recommended investigation |
|---|---|---|
| Parameter not found | Incorrect name, account, or Region | Verify the parameter with `aws ssm get-parameter` |
| Access denied | Missing SSM permission or restrictive resource policy | Inspect the deployment role and CloudFormation service role |
| KMS access denied | Missing decrypt permission or key-policy authorization | Review KMS key policy, IAM policy, and CloudTrail |
| Stack does not use updated value | No stack update or version-pinned reference | Review the reference and trigger an update |
| Stack update fails | Parameter type or value incompatible with resource property | Check parameter type and CloudFormation resource requirements |
| Consumer stack deployment fails | Producer parameter has not been created | Enforce deployment ordering |
| Secure reference rejected | Target property or resource does not support secure dynamic references | Verify CloudFormation support for the resource property |

Useful commands:

```bash
aws ssm describe-parameters \
  --parameter-filters "Key=Name,Option=BeginsWith,Values=/myapp/prod/"
```

```bash
aws ssm get-parameter-history \
  --name "/myapp/prod/database/host"
```

```bash
aws cloudformation describe-stacks \
  --stack-name myapp-prod
```

```bash
aws cloudformation describe-stack-events \
  --stack-name myapp-prod
```

CloudTrail can help identify calls such as `GetParameter`, `GetParameters`, and KMS decrypt operations. CloudFormation stack events provide resource-level deployment diagnostics.

## Production Best Practices

### Configuration Ownership

- Assign one authoritative owner to each parameter.
- Avoid managing the same parameter through both CloudFormation and independent automation.
- Treat shared parameter names as interfaces between infrastructure components.
- Use controlled changes for parameters consumed by multiple stacks.

### Security

- Store credentials as `SecureString` or use Secrets Manager where appropriate.
- Never commit secrets to templates, source control, or deployment manifests.
- Apply least-privilege SSM and KMS permissions.
- Restrict parameter access by path, account, and environment.
- Avoid returning decrypted secrets in CLI output or CI/CD logs.
- Audit access through CloudTrail.

### Reliability

- Create shared parameters before deploying dependent stacks.
- Pin versions when deterministic deployment behavior is required.
- Define rollback procedures for configuration changes.
- Avoid deleting parameters that are referenced by active stacks.
- Test parameter resolution in non-production environments before production rollout.

### Scalability and Cost

- Parameter Store is suitable for centralized configuration and moderate-volume retrieval.
- Standard and Advanced parameter tiers have different quotas and capabilities.
- Advanced parameters support additional features such as larger values and parameter policies, with different pricing.
- High-volume runtime retrieval can increase API request volume and latency.
- Cache configuration in application processes when appropriate, with an explicit refresh and expiry strategy.
- Use the appropriate Parameter Store throughput configuration for workloads that may approach API quotas.

### Disaster Recovery

- Parameter Store is regional. A parameter in one Region is not automatically available in another.
- Replicate required configuration to recovery Regions through controlled automation.
- Recreate required parameter hierarchies and permissions as part of recovery preparation.
- Ensure customer-managed KMS keys and their policies are available in the recovery Region.
- Test recovery deployments rather than assuming that a CloudFormation template alone reproduces external parameter dependencies.

## Common Mistakes and Interview Considerations

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Confusing a parameter name with its value | `Ref` on an SSM parameter resource returns its name | Understand the return behavior of each CloudFormation construct |
| Expecting automatic stack updates | Parameter changes do not automatically redeploy dependent resources | Trigger a controlled stack update |
| Assuming `SecureString` works with every CloudFormation mechanism | Secure dynamic references have support restrictions | Verify resource-property compatibility |
| Storing secrets in ordinary CloudFormation parameters | Values can be exposed through deployment interfaces or logs | Use secure references or a dedicated secret-management workflow |
| Granting broad `ssm:*` permissions | Increases the impact of compromised deployment identities | Scope permissions to required actions and parameter paths |
| Ignoring KMS key policies | IAM permission alone may not authorize decrypt operations | Validate both IAM and key-policy authorization |
| Sharing parameters without ownership rules | Multiple stacks or pipelines can overwrite each other's values | Establish a single source of truth |
| Assuming cross-Region availability | Parameter Store parameters are regional | Replicate configuration and encryption dependencies |
| Using Parameter Store as a live configuration bus | CloudFormation resolution is not continuous runtime synchronization | Use runtime SDK retrieval and caching when dynamic refresh is required |

Interviewers commonly distinguish between:

- SSM parameter value types and dynamic references.
- Standard parameters and SecureString parameters.
- CloudFormation-managed parameters and externally managed parameters.
- Deployment-time resolution and runtime retrieval.
- IAM authorization and KMS key-policy authorization.
- Parameter Store and Secrets Manager.

## Official References

- [AWS Systems Manager Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [CloudFormation SSM Parameter Types](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-supplied-parameter-types.html)
- [CloudFormation Dynamic References](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/dynamic-references.html)
- [CloudFormation SSM Parameter Resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-parameter.html)
- [Using SecureString Parameters](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html)
- [Systems Manager IAM Policies](https://docs.aws.amazon.com/systems-manager/latest/userguide/security_iam_service-with-iam.html)

## Key Takeaways

- CloudFormation integrates with Parameter Store through SSM parameter types, dynamic references, and the `AWS::SSM::Parameter` resource.
- Parameter resolution occurs during stack operations; changing a parameter does not automatically update deployed resources.
- SecureString values require appropriate SSM and KMS authorization, and secure dynamic references have resource-property restrictions.
- Parameter naming, ownership, versioning, and deployment ordering are essential when sharing configuration across stacks.
- Production deployments should enforce least privilege, audit access, plan regional replication, and validate configuration changes through controlled releases.
````**Corrections to the document above:** The `ssm-secure` example using `AWS::SecretsManager::Secret.SecretString` is not a supported CloudFormation integration. Replace that example with the following supported RDS example:

```yaml
Resources:
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      Engine: postgres
      DBInstanceClass: db.t3.micro
      AllocatedStorage: 20
      MasterUsername: appadmin
      MasterUserPassword: '{{resolve:ssm-secure:/myapp/prod/database/password:5}}'
```

Also apply these accuracy notes:

- `ssm-secure` is supported only for documented resource properties, including RDS `MasterUserPassword`; it is not a generic mechanism for injecting secrets into arbitrary resource properties. <Cite refs={["turn303323search1"]}/>
- CloudFormation cannot retrieve Parameter Store values from another AWS account using these dynamic references. Parameter labels are also unsupported. <Cite refs={["turn303323search1","turn303323search3"]}/>
- Standard `ssm` dynamic references do not support drift detection. Update dependent stacks after changing an unpinned parameter value. <Cite refs={["turn303323search3"]}/>
- `AWS::SSM::Parameter` creation requires `ssm:PutParameter` and `ssm:AddTagsToResource`; tag updates can also require `ssm:RemoveTagsFromResource`. <Cite refs={["turn303323search2"]}/>
- CloudFormation supports up to 60 dynamic references per stack template. <Cite refs={["turn303323search4"]}/>