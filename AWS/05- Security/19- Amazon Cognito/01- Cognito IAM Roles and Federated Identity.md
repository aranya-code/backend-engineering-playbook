# 01- Cognito IAM Roles and Federated Identity

## Overview

Amazon Cognito federated identity enables applications to exchange authenticated user identities for temporary AWS credentials. These credentials allow users to access selected AWS resources without embedding long-lived AWS access keys in frontend applications.

Cognito Identity Pools act as an identity broker between identity providers and AWS Security Token Service (STS). They accept identities from supported providers, associate them with an identity in the pool, and obtain temporary AWS credentials by assuming an IAM role.

This is distinct from Cognito User Pools:

- **User Pools** provide user registration, authentication, token issuance, and user-directory capabilities.
- **Identity Pools** provide AWS credentials for authenticated or guest identities.
- **IAM roles** define which AWS actions those temporary credentials can perform.
- **Federated identity providers** establish the external identity that Cognito uses when issuing credentials.

A common architecture uses a User Pool for application authentication and an Identity Pool to exchange the resulting User Pool tokens for temporary AWS credentials.

The central security principle is that authentication establishes who the user is; IAM authorization determines what the user's temporary AWS credentials can access.

## Cognito Identity Pools and IAM Roles

### Identity Pools

A Cognito Identity Pool accepts identities from configured identity providers and exchanges them for temporary AWS credentials.

Supported identity sources include:

- Amazon Cognito User Pools.
- Social identity providers such as Google and Apple.
- OpenID Connect (OIDC) providers.
- SAML identity providers.
- Developer-authenticated identities through a trusted backend.

An Identity Pool can support authenticated identities and, when enabled, unauthenticated guest identities.

An Identity Pool does not replace an application authorization system. It provides AWS credentials for direct access to AWS services. Application-specific authorization, such as whether a user can access a particular business record, must still be enforced by the backend or an appropriately designed resource policy.

### IAM Roles

An IAM role defines the AWS permissions available to a federated identity.

Identity Pools commonly use two roles:

| Role | Purpose | Typical access |
|---|---|---|
| Authenticated role | Assumed by identities authenticated through a configured provider | Restricted access to user-specific resources |
| Unauthenticated role | Assumed by guest identities when guest access is enabled | Minimal public or guest capabilities |

The Identity Pool selects the applicable role based on the identity's authentication state, provider configuration, and any configured role-mapping rules.

The role's trust policy determines whether Cognito Identity Pools can assume it. Its permissions policies determine which AWS resources and operations are accessible.

### Authentication and Authorization Flow

```mermaid
flowchart TD
    A["Application"] --> B["Identity Provider"]
    B --> C["Identity Token"]
    C --> D["Cognito Identity Pool"]
    D --> E["Resolve Identity and Role"]
    E --> F["AWS STS"]
    F --> G["Temporary AWS Credentials"]
    G --> H["AWS Service"]
    H --> I["Authorized Resource Operation"]
```

The credentials are temporary and scoped by the IAM role and applicable session restrictions. They are not equivalent to permanent IAM user access keys.

## Cognito Identity Pool Authentication Modes

### Authenticated Identities

An authenticated identity presents a valid identity-provider token to the Identity Pool.

For example, an application can authenticate a user with a Cognito User Pool and then pass the User Pool ID token to the Identity Pool.

The Identity Pool validates the provider identity, resolves the federated identity, and obtains credentials using the authenticated IAM role.

Use this mode when users need direct, controlled access to AWS services such as:

- Uploading files to a user-specific S3 prefix.
- Reading permitted objects from S3.
- Accessing application-specific resources through supported AWS service APIs.
- Invoking selected AWS services directly from a client application.

### Unauthenticated Identities

Unauthenticated identities allow an application to obtain temporary AWS credentials without a user signing in.

This is commonly called guest access.

Use guest access only when the application has a genuine requirement for anonymous clients to access AWS resources. The unauthenticated role should have extremely limited permissions.

Examples include access to explicitly public or guest-scoped application resources.

Do not treat an unauthenticated identity as a trusted user. A client can be modified or automated, so guest permissions must assume hostile input.

### Authenticated vs Unauthenticated Roles

| Area | Authenticated role | Unauthenticated role |
|---|---|---|
| Identity source | Configured authenticated provider | Guest identity |
| Login required | Yes | No |
| Typical permissions | User-scoped access | Minimal guest access |
| Sensitive operations | Only when explicitly authorized | Generally unsuitable |
| Common use | Private user uploads and application resources | Limited anonymous capabilities |
| Security posture | Least privilege with user isolation | Strictly restricted |

## IAM Role Trust Policies

An IAM role trust policy defines which principal is allowed to assume the role.

For Cognito Identity Pools, the trusted principal is typically the Cognito Identity service:

`cognito-identity.amazonaws.com`

The trust policy should restrict access to the intended Identity Pool and authentication state.

### Authenticated Role Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAuthenticatedIdentityPool",
      "Effect": "Allow",
      "Principal": {
        "Federated": "cognito-identity.amazonaws.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "cognito-identity.amazonaws.com:aud": "us-east-1:11111111-2222-3333-4444-555555555555"
        },
        "ForAnyValue:StringLike": {
          "cognito-identity.amazonaws.com:amr": "authenticated"
        }
      }
    }
  ]
}
```

Important conditions:

| Condition key | Purpose |
|---|---|
| `cognito-identity.amazonaws.com:aud` | Restricts the role to the intended Identity Pool ID. |
| `cognito-identity.amazonaws.com:amr` | Restricts access based on the identity's authentication method or status. |

For an authenticated role, the `amr` condition must match the authenticated identity classification.

### Unauthenticated Role Trust Policy

The unauthenticated role uses the same federated principal and action but restricts the authentication method to `unauthenticated`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUnauthenticatedIdentityPool",
      "Effect": "Allow",
      "Principal": {
        "Federated": "cognito-identity.amazonaws.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "cognito-identity.amazonaws.com:aud": "us-east-1:11111111-2222-3333-4444-555555555555"
        },
        "ForAnyValue:StringLike": {
          "cognito-identity.amazonaws.com:amr": "unauthenticated"
        }
      }
    }
  ]
}
```

**Production requirements:**

- Replace the example Identity Pool ID with the actual pool ID.
- Restrict trust to the intended pool.
- Keep authenticated and unauthenticated roles separate.
- Avoid wildcard trust conditions that allow unrelated Identity Pools.
- Review trust policies whenever Identity Pool configuration changes.

## IAM Permissions for Federated Users

The role's permissions policy determines which AWS operations temporary credentials can perform.

A common pattern is to allow authenticated users to access only their own S3 object prefix.

Cognito Identity Pools expose the federated identity ID through the `cognito-identity.amazonaws.com:sub` context key. This is the Identity Pool identity identifier, not the Cognito User Pool `sub` claim.

### User-Scoped S3 Access

Example IAM permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOwnUserPrefix",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::application-private-files",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "private/${cognito-identity.amazonaws.com:sub}/*"
          ]
        }
      }
    },
    {
      "Sid": "AccessOwnObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::application-private-files/private/${cognito-identity.amazonaws.com:sub}/*"
    }
  ]
}
```

This policy provides a separate S3 object namespace for each federated identity.

The `s3:ListBucket` permission applies to the bucket resource, while object operations apply to object ARNs. These resource types must not be confused.

The policy should be tested against actual requests, including prefix listing and object access. Bucket policies, KMS policies, permissions boundaries, service control policies, and explicit denies can further restrict access.

### Identity ID vs User Pool Subject

Two identifiers are commonly encountered in Cognito architectures.

| Identifier | Origin | Purpose |
|---|---|---|
| User Pool `sub` | Cognito User Pool token | Identifies a user in a User Pool |
| Identity Pool identity ID | Cognito Identity Pool | Identifies a federated identity for AWS credential issuance |

Do not assume these identifiers are interchangeable.

For S3 policies using `${cognito-identity.amazonaws.com:sub}`, the value is the Identity Pool identity ID in the relevant role session context.

If application data is keyed by the User Pool `sub`, resolve and validate that relationship in the backend rather than substituting one identifier for the other.

## Cognito Identity Pool Role Configuration

An Identity Pool must be configured with the IAM roles used for authenticated and, optionally, unauthenticated identities.

The configuration associates provider identities with roles and determines how Cognito selects a role.

### Basic Role Assignment

A simple Identity Pool configuration uses:

- An authenticated IAM role.
- An optional unauthenticated IAM role.
- Configured identity providers.
- Role trust policies restricted to the Identity Pool.

When role selection is not customized, Cognito uses the configured default role for the applicable identity state.

### Role Mapping

Role mapping allows an Identity Pool to select an IAM role based on information from a supported identity provider.

It is useful when different provider identities require different permission boundaries.

For example:

| Provider claim or rule | Assigned role |
|---|---|
| Standard authenticated user | Application user role |
| Verified enterprise group | Enterprise access role |
| Approved administrator claim | Restricted administrative role |
| Unrecognized or invalid claim | Default role or access denied, depending on mapping configuration |

Role mapping must be designed carefully. A claim is useful only when it is issued by a trusted provider and validated through the configured federation flow.

Do not allow users to choose arbitrary IAM role ARNs from frontend input.

### Token-Based Role Selection

Identity Pool role mapping can use provider token claims to select a role. Depending on the mapping configuration, role selection can use rules or token-based preferred roles.

A preferred role claim must be backed by a trusted identity-provider configuration and must refer to a role permitted by the Identity Pool's role-mapping configuration.

Role selection is not a substitute for IAM authorization. The selected role still needs a restrictive trust policy and permissions policy.

## Federated Identity and Role Mapping Architecture

```mermaid
flowchart TD
    A["User Signs In"] --> B["Identity Provider"]
    B --> C["Provider Token"]
    C --> D["Cognito Identity Pool"]
    D --> E["Evaluate Provider and Role Mapping"]
    E --> F{"Role Selection"}
    F -->|"Standard User"| G["Authenticated Application Role"]
    F -->|"Approved Group"| H["Restricted Enterprise Role"]
    F -->|"No Valid Mapping"| I["Default Role or Denial"]
    G --> J["AWS STS"]
    H --> J
    J --> K["Temporary Credentials"]
    K --> L["AWS Resource Access"]
```

A role mapping configuration should be treated as authorization-sensitive infrastructure. Changes to provider claims, role mappings, and IAM policies should go through review and deployment controls.

## Developer-Authenticated Identities

Developer-authenticated identities support custom authentication systems that are not directly supported as standard Identity Pool providers.

In this model, a trusted backend authenticates the user and supplies a developer-authenticated identity to Cognito.

The backend uses the Cognito Identity API to create or retrieve an identity and issue a developer-provided login token. The client exchanges that token with the Identity Pool for temporary AWS credentials.

### Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant API as Trusted Backend
    participant Auth as Application Authentication
    participant Cognito as Cognito Identity Pool
    participant STS as AWS STS

    Client->>API: Submit login credentials
    API->>Auth: Validate user
    Auth-->>API: Authenticated principal
    API->>Cognito: GetOpenIdTokenForDeveloperIdentity
    Cognito-->>API: Identity ID and OpenID token
    API-->>Client: Identity ID and token
    Client->>Cognito: GetCredentialsForIdentity
    Cognito->>STS: Assume configured IAM role
    STS-->>Cognito: Temporary credentials
    Cognito-->>Client: Temporary AWS credentials
```

The backend must authenticate the user before issuing the developer identity token. The developer provider name must match the configured provider in the Identity Pool.

### Backend Responsibilities

- Authenticate users through the application's trusted authentication system.
- Validate account status and authorization eligibility.
- Use a dedicated IAM role with narrowly scoped Cognito Identity API permissions.
- Never allow the frontend to assert an arbitrary user identity.
- Protect developer provider configuration and credentials.
- Handle identity linking and account migration deliberately.
- Avoid logging developer tokens or temporary AWS credentials.

Developer-authenticated identities introduce additional identity lifecycle and account-linking responsibilities. Use them only when a custom identity provider is required.

## Temporary AWS Credentials Lifecycle

Cognito Identity Pools obtain temporary AWS credentials through STS role assumption.

The credential response includes:

- Access key ID.
- Secret access key.
- Session token.
- Expiration timestamp.

These credentials are temporary and must be refreshed before expiration.

```mermaid
stateDiagram-v2
    [*] --> NoCredentials
    NoCredentials --> IdentityResolved: Identity provider validated
    IdentityResolved --> CredentialsIssued: STS role assumption succeeds
    CredentialsIssued --> CredentialsActive
    CredentialsActive --> RefreshRequired: Expiration approaching
    RefreshRequired --> CredentialsIssued: Refresh succeeds
    RefreshRequired --> NoCredentials: Refresh fails
    CredentialsActive --> NoCredentials: Identity or session invalidated
```

### Credential Handling

- Keep temporary credentials in memory where practical.
- Never persist secret access keys or session tokens in application databases.
- Do not place credentials in URLs, logs, analytics events, or error messages.
- Use the SDK credential-provider mechanisms where possible.
- Refresh credentials before expiration.
- Handle expiration and refresh failures without creating uncontrolled retry loops.

A frontend application that directly accesses AWS services should use the temporary credentials returned by the Identity Pool, not credentials generated by a backend and embedded in client code.

## AWS CLI Configuration and Inspection

The following commands help inspect Identity Pool configuration and role assignments.

### List Identity Pools

```bash
aws cognito-identity list-identity-pools \
  --max-results 60 \
  --region us-east-1
```

### Describe an Identity Pool

```bash
aws cognito-identity describe-identity-pool \
  --identity-pool-id us-east-1:11111111-2222-3333-4444-555555555555 \
  --region us-east-1
```

### Inspect Role Assignments

```bash
aws cognito-identity get-identity-pool-roles \
  --identity-pool-id us-east-1:11111111-2222-3333-4444-555555555555 \
  --region us-east-1
```

### Inspect an IAM Role

```bash
aws iam get-role \
  --role-name CognitoAuthenticatedRole
```

### Inspect Role Policies

```bash
aws iam list-attached-role-policies \
  --role-name CognitoAuthenticatedRole
```

```bash
aws iam list-role-policies \
  --role-name CognitoAuthenticatedRole
```

These commands require appropriate AWS IAM permissions. Identity Pool administration and IAM role administration are separate authorization domains.

## Python Integration

Python backends commonly use Cognito Identity Pools indirectly. The backend authenticates users, validates application authorization, and may provide a short-lived operation or upload workflow. The frontend can then use Identity Pool credentials for explicitly permitted direct AWS access.

A backend should not issue temporary AWS credentials merely because a client submits a User Pool token. It must validate the token and enforce the application's authorization rules.

### Obtaining Credentials with Boto3

The following example demonstrates the Identity Pool API flow for an application that has already obtained a valid provider token.

```python
import boto3


def get_identity_credentials(
    *,
    identity_pool_id: str,
    provider_name: str,
    provider_token: str,
    region_name: str,
) -> dict:
    client = boto3.client(
        "cognito-identity",
        region_name=region_name,
    )

    identity_response = client.get_id(
        IdentityPoolId=identity_pool_id,
        Logins={
            provider_name: provider_token,
        },
    )

    identity_id = identity_response["IdentityId"]

    credentials_response = client.get_credentials_for_identity(
        IdentityId=identity_id,
        Logins={
            provider_name: provider_token,
        },
    )

    credentials = credentials_response["Credentials"]

    return {
        "identity_id": identity_id,
        "access_key_id": credentials["AccessKeyId"],
        "secret_access_key": credentials["SecretKey"],
        "session_token": credentials["SessionToken"],
        "expiration": credentials["Expiration"],
    }
```

The `provider_name` must match the configured provider identifier. For a Cognito User Pool provider, it is typically represented by the User Pool issuer/provider name expected by the Identity Pool configuration.

This example returns temporary credentials to the caller. Do not expose this response from a backend endpoint unless the application explicitly requires the backend to broker credentials and has designed the associated authorization and transport controls.

### Backend Authorization Boundary

A FastAPI or Django API should continue to validate application-level permissions independently of Identity Pool role selection.

For example:

- A user may have permission to upload a document but not delete it.
- A user may belong to a tenant but not access another tenant's records.
- An IAM role may allow S3 access to a user prefix, while the backend enforces document ownership and business workflow rules.

Do not use possession of an Identity Pool identity ID as proof of application authorization.

## S3 Access from a Frontend Application

A common use case is allowing authenticated users to upload files directly to S3.

The application authenticates the user through a trusted provider, obtains temporary Identity Pool credentials, and uses an AWS SDK to access the permitted S3 prefix.

```mermaid
sequenceDiagram
    participant UI as Web or Mobile Client
    participant IdP as Cognito User Pool
    participant Pool as Cognito Identity Pool
    participant STS as AWS STS
    participant S3 as Amazon S3

    UI->>IdP: Authenticate user
    IdP-->>UI: User Pool tokens
    UI->>Pool: Exchange token for identity credentials
    Pool->>STS: Assume authenticated IAM role
    STS-->>Pool: Temporary AWS credentials
    Pool-->>UI: Temporary credentials
    UI->>S3: Upload to identity-scoped prefix
    S3-->>UI: Upload result
```

For sensitive uploads, consider using a backend-generated presigned URL instead. This keeps AWS credentials out of the browser and allows the backend to validate file ownership, size, content type, and business rules before issuing upload permission.

Direct client access is appropriate when the IAM policy can safely express the required authorization boundary.

## Security Best Practices

### Least-Privilege Role Design

Separate roles by workload and trust boundary.

| Role | Example permissions |
|---|---|
| Authenticated user role | Access to the user's own S3 prefix |
| Guest role | Minimal read-only access to explicitly public resources |
| Enterprise role | Access to approved enterprise resources |
| Developer authentication role | Cognito Identity API operations required by the trusted backend |
| Administrative role | Identity Pool and IAM configuration management |

Do not attach broad managed policies such as `AdministratorAccess`, `PowerUserAccess`, or unrestricted S3 access to federated roles.

### Trust Policy Hardening

- Restrict `aud` to the exact Identity Pool ID.
- Require the correct `amr` value for authenticated or unauthenticated roles.
- Avoid wildcard principals and overly broad federation conditions.
- Review role mappings and provider configurations as authorization controls.
- Keep role trust policies under infrastructure-as-code management.

### Token Validation

A User Pool token should be validated using the appropriate issuer's JWKS and expected token claims.

For backend APIs, validate at least:

- Signature against the trusted public key.
- Issuer.
- Expiration.
- Token use (`token_use`).
- Expected app client ID or audience, according to token type and configuration.

Do not trust decoded JWT claims without signature and claim validation.

### Identity Isolation

For multi-tenant systems:

- Use stable, validated tenant membership from trusted application data.
- Do not trust a tenant ID supplied by the browser as an authorization decision.
- Restrict direct AWS access to identity-specific resources where possible.
- Use backend authorization for cross-user and cross-tenant operations.
- Review identity linking carefully to avoid unintended privilege inheritance.

### Credential and Session Protection

- Use HTTPS for all authentication and credential exchange.
- Avoid storing temporary credentials in persistent browser storage.
- Prevent credential leakage through frontend telemetry and debugging.
- Refresh credentials before expiration.
- Revoke or invalidate application sessions through the appropriate identity-provider mechanisms when users are disabled or compromised.
- Understand that already-issued temporary AWS credentials can remain usable until they expire unless an applicable explicit deny or other revocation mechanism blocks them.

## Scalability and Reliability

Identity Pools provide managed identity federation, but application design still determines the reliability of credential usage.

### Operational Recommendations

| Area | Recommendation |
|---|---|
| Credential refresh | Refresh before expiration and handle failures with bounded retries. |
| API availability | Design application behavior for temporary federation or provider outages. |
| Client concurrency | Avoid unnecessary simultaneous credential refresh requests. |
| Role policy changes | Account for policy propagation and already-issued credentials. |
| Identity linking | Make linking and migration idempotent and auditable. |
| Multi-Region | Configure and test identity infrastructure in each required Region; do not assume Identity Pool configuration is globally shared. |
| Monitoring | Track authentication failures, credential issuance failures, and AWS authorization errors. |
| Incident response | Define procedures for compromised identities, role changes, and credential exposure. |

### Credential Refresh Strategy

A client should refresh credentials before their expiration time rather than waiting for an AWS service request to fail.

Use SDK credential providers where supported because they can manage credential retrieval and refresh behavior. Avoid implementing custom refresh logic unless the SDK integration requires it.

For custom implementations:

- Apply a refresh buffer before expiration.
- Use bounded exponential backoff with jitter for transient errors.
- Prevent concurrent refresh storms.
- Distinguish authentication failures from network failures.
- Require reauthentication when the provider token is invalid or expired.

## Monitoring and Auditing

Monitor both federation activity and resource access.

| Signal | What it indicates |
|---|---|
| Identity Pool authentication failures | Invalid provider tokens or provider configuration issues |
| Credential issuance failures | Identity resolution, role assumption, or STS authorization problems |
| `AccessDenied` responses | IAM permissions, trust policy, resource policy, or explicit deny issues |
| S3 access failures | Incorrect resource ARN, prefix condition, bucket policy, or KMS authorization |
| Unusual role usage | Potential credential misuse or unexpected application behavior |
| Identity linking changes | Potential account takeover or incorrect identity association |

Use CloudTrail to audit supported Cognito Identity and STS control-plane/API activity and AWS resource access where those services emit CloudTrail events.

For application-level auditing, record:

- Application user identifier.
- Identity Pool identity identifier when relevant.
- Tenant identifier resolved by the backend.
- Requested operation.
- Target resource identifier.
- Authorization outcome.
- Correlation or request ID.

Never include raw JWTs, access keys, secret keys, session tokens, or sensitive document contents in audit events.

## Cost Considerations

Cognito Identity Pools are generally not priced in the same way as compute services that charge per running instance. However, the overall federation architecture can introduce costs through related services.

Consider:

- Cognito User Pool usage and applicable pricing.
- AWS service requests made using federated credentials.
- S3 storage, requests, and data transfer.
- KMS requests when encrypted resources are accessed.
- CloudTrail data events and log storage.
- Backend authentication and identity-broker infrastructure.
- Monitoring, alerting, and log retention.

Evaluate costs based on actual authentication volume, AWS resource usage, logging configuration, and the services accessed by federated users.

## Common Mistakes and Production Pitfalls

| Mistake | Impact | Prevention |
|---|---|---|
| Confusing User Pools with Identity Pools | Authentication is implemented without a valid AWS credential federation design. | Define authentication and AWS authorization responsibilities separately. |
| Trusting every Identity Pool | An unintended pool may be able to assume a role. | Restrict the trust policy using the exact `aud` condition. |
| Omitting the `amr` condition | Authenticated and unauthenticated trust boundaries may become broader than intended. | Match the role trust policy to the intended identity state. |
| Granting broad S3 permissions | A compromised client can access data belonging to other users. | Use identity-scoped prefixes and restrictive bucket policies. |
| Confusing User Pool `sub` with Identity Pool `sub` | Resource paths and authorization rules can reference the wrong identifier. | Use the correct identifier for each identity system. |
| Trusting frontend role selection | A modified client may attempt to obtain elevated access. | Enforce role mapping through trusted provider configuration and IAM policies. |
| Treating temporary credentials as permanent | Expired credentials cause intermittent failures. | Use SDK-managed refresh or a tested refresh strategy. |
| Assuming role policy changes immediately revoke credentials | Previously issued sessions may retain effective access until expiration or another control blocks it. | Plan credential lifetime and incident-response controls. |
| Using guest access for private resources | Anonymous clients may obtain unintended access. | Keep unauthenticated permissions minimal or disable guest access. |
| Relying only on IAM for tenant authorization | IAM role permissions may not express all business-level access rules. | Enforce tenant and resource ownership in the backend. |
| Returning credentials without authorization checks | Clients may receive AWS access beyond their business entitlement. | Validate identity, account status, and operation eligibility before brokering credentials. |

## Testing Strategy

Federation and role authorization should be tested as infrastructure and application behavior.

### IAM and Trust Policy Tests

Validate:

- The role trusts only the intended Identity Pool.
- Authenticated roles require the authenticated identity classification.
- Guest roles require the unauthenticated identity classification.
- No unintended provider or pool can assume the role.
- The permissions policy grants only the required AWS actions.
- Resource policies and KMS key policies do not accidentally broaden access.

### Integration Tests

Test with real or isolated AWS resources in a non-production environment:

- Valid authenticated identity obtains credentials.
- Invalid or expired provider tokens are rejected.
- Guest access is disabled or restricted as expected.
- User A cannot access User B's S3 prefix.
- A user cannot access another tenant's resources.
- Credentials refresh before expiration.
- Missing permissions produce expected authorization failures.
- Role mapping selects only approved roles.

### Infrastructure Validation

Use infrastructure-as-code and policy validation tools to review:

- Identity Pool provider configuration.
- Authenticated and unauthenticated role assignments.
- IAM trust policies.
- IAM permissions policies.
- S3 bucket policies.
- KMS key policies when encrypted resources are accessed.

Do not rely exclusively on successful deployment. Validate the effective authorization behavior with both positive and negative tests.

## Interview Questions

### What is the difference between Cognito User Pools and Identity Pools?

User Pools provide user authentication and issue tokens. Identity Pools federate identities from supported providers and exchange them for temporary AWS credentials through IAM roles and STS.

### What is the purpose of authenticated and unauthenticated IAM roles?

The authenticated role provides permissions to identities authenticated through configured providers. The unauthenticated role provides restricted permissions to guest identities when guest access is enabled.

### Why does a Cognito IAM role need a trust policy?

The trust policy allows the Cognito Identity service to assume the role for an eligible federated identity. The permissions policy separately determines which AWS actions the resulting credentials can perform.

### What does the `aud` condition do in a Cognito role trust policy?

It restricts role assumption to a specific Cognito Identity Pool ID, preventing unrelated Identity Pools from using the role.

### What is the purpose of the `amr` condition?

It distinguishes authenticated and unauthenticated identities so that each identity state can assume only its intended role.

### How does Cognito provide temporary AWS credentials?

The Identity Pool resolves the identity and role, then obtains temporary credentials through STS role assumption. The application receives credentials with an expiration time.

### What is the difference between User Pool `sub` and Identity Pool identity ID?

User Pool `sub` identifies a user in the User Pool. The Identity Pool identity ID identifies a federated identity used for AWS credential issuance. They are different identifiers and should not be interchanged.

### How can users access only their own S3 objects?

Use an IAM policy that scopes object ARNs to the Cognito Identity Pool identity identifier and restricts bucket listing with an appropriate `s3:prefix` condition. Validate the design with cross-user access tests.

### When should an application use presigned URLs instead of Identity Pool credentials?

Use presigned URLs when the backend should control a specific upload or download operation without exposing AWS credentials to the client. Identity Pool credentials are useful when clients legitimately need direct AWS service access within a carefully restricted role.

### Does changing an IAM role policy immediately invalidate credentials already issued?

Not necessarily. Temporary credentials can remain valid until expiration, although explicit denies and other applicable controls may block access sooner. Incident response must account for already-issued sessions.

## Key Takeaways

- Cognito User Pools authenticate users; Identity Pools federate identities and provide temporary AWS credentials through IAM roles and STS.
- IAM role trust policies should restrict the exact Identity Pool using `aud` and the intended authentication state using `amr`.
- Use least-privilege permissions and identity-scoped resource policies to isolate federated users.
- User Pool `sub` and Identity Pool identity IDs are different identifiers and must not be treated as interchangeable.
- Temporary credentials require secure handling, refresh planning, monitoring, and explicit application-level authorization.