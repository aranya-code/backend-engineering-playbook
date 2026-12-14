# 03- Data Key Caching

## Overview

Data key caching is a performance optimization used in envelope encryption systems to reduce the frequency of AWS Key Management Service (AWS KMS) API calls. Instead of requesting a new data encryption key (DEK) from KMS for every encryption operation, an application temporarily reuses previously generated data keys under controlled security constraints.

In a typical envelope encryption workflow:

1. The application requests a plaintext data key and its encrypted representation from KMS using `GenerateDataKey`.
2. KMS generates the data key and encrypts it under a KMS key.
3. The application uses the plaintext data key to encrypt application data locally.
4. The application stores the encrypted data key alongside the ciphertext.
5. The plaintext data key is discarded or retained temporarily in a controlled cache.

Without caching, every encryption operation may require a KMS API request. For high-throughput backend systems, this introduces additional latency, request volume, and cost.

Data key caching reduces these costs by reusing data keys for multiple operations. However, it also increases the amount of data encrypted under a single key and extends the lifetime of plaintext key material in application memory.

The primary engineering challenge is balancing:

- KMS request reduction.
- Encryption throughput.
- Plaintext key exposure.
- Cryptographic usage limits.
- Key rotation and revocation requirements.
- Application availability and operational complexity.

AWS provides the AWS Encryption SDK with caching cryptographic materials managers (CMMs) to implement data key caching with configurable security thresholds.

## Why Data Key Caching Matters

Consider a document-processing backend that encrypts uploaded documents before storing them in Amazon S3.

A simplified architecture without caching looks like this:

```mermaid
flowchart TD
    A[Client Upload] --> B[FastAPI Service]
    B --> C[Request Data Key]
    C --> D[AWS KMS]
    D --> E[Plaintext and Encrypted DEK]
    E --> F[Encrypt Document Locally]
    F --> G[Store Ciphertext in S3]
    E --> H[Store Encrypted DEK]
```

If the application processes 10,000 documents, it may request 10,000 data keys from KMS.

This can introduce:

- Additional network round trips.
- Higher KMS API request volume.
- Increased encryption latency.
- Greater sensitivity to KMS throttling or temporary service failures.
- Higher KMS request costs.

With caching, the application can reuse a data key for multiple encryption operations when the cache policy permits it.

```mermaid
flowchart TD
    A[Client Uploads] --> B[Backend Service]
    B --> C{Cached Data Key Available?}
    C -->|Yes| D[Reuse Cached Key]
    C -->|No| E[Request New Data Key]
    E --> F[AWS KMS]
    F --> G[Populate Cache]
    G --> D
    D --> H[Encrypt Application Data]
    H --> I[Store Ciphertext and Encrypted Key]
```

The cache reduces calls to KMS, but it does not eliminate the need to protect data keys or retain the encrypted data key required for later decryption.

## Data Key Caching Architecture

A data key cache stores cryptographic materials temporarily in application memory or another controlled cache implementation.

A cached entry can contain:

- Plaintext data encryption key.
- Encrypted data key.
- Algorithm suite metadata.
- Encryption context.
- KMS key identity.
- Cache creation and expiration information.
- Usage counters.

The exact material stored and the cache matching behavior depend on the cryptographic library and caching implementation.

### Encryption lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant API as Backend API
    participant CMM as Cryptographic Materials Manager
    participant Cache as Local Data Key Cache
    participant KMS
    participant S3

    Client->>API: Upload document
    API->>CMM: Request encryption materials
    CMM->>Cache: Lookup compatible materials

    alt Cache hit
        Cache-->>CMM: Cached materials
    else Cache miss
        CMM->>KMS: GenerateDataKey
        KMS-->>CMM: Plaintext DEK and encrypted DEK
        CMM->>Cache: Store eligible materials
    end

    CMM-->>API: Encryption materials
    API->>API: Encrypt document locally
    API->>S3: Store ciphertext and encrypted materials
    API-->>Client: Upload result
```

### Decryption lifecycle

During decryption, the application needs the encrypted data key associated with the ciphertext.

Depending on the SDK and caching configuration, the application may reuse cached decryption materials or request KMS to decrypt the encrypted data key.

```mermaid
sequenceDiagram
    participant API as Backend API
    participant S3
    participant CMM as Cryptographic Materials Manager
    participant Cache as Local Data Key Cache
    participant KMS

    API->>S3: Retrieve encrypted document
    S3-->>API: Ciphertext and encrypted DEK
    API->>CMM: Request decryption materials
    CMM->>Cache: Lookup compatible materials

    alt Cache hit
        Cache-->>CMM: Cached decryption materials
    else Cache miss
        CMM->>KMS: Decrypt encrypted DEK
        KMS-->>CMM: Plaintext DEK
        CMM->>Cache: Store eligible materials
    end

    CMM-->>API: Decryption materials
    API->>API: Verify and decrypt ciphertext
    API-->>API: Return plaintext
```

A cache hit must never bypass the cryptographic verification performed by the encryption format. For authenticated encryption, the application must still validate the authentication tag and associated authenticated data.

## AWS Encryption SDK and Data Key Caching

The AWS Encryption SDK provides client-side encryption capabilities and supports caching through a caching cryptographic materials manager.

A cryptographic materials manager (CMM) supplies the encryption or decryption materials required by the SDK.

A caching CMM wraps another materials manager and caches eligible materials to reduce calls to the underlying cryptographic key provider.

The underlying materials manager may use AWS KMS to generate or decrypt data keys.

### Main components

| Component | Responsibility |
|---|---|
| AWS Encryption SDK | Performs authenticated encryption and decryption |
| Cryptographic materials manager | Supplies cryptographic materials |
| Caching CMM | Reuses eligible cryptographic materials |
| Local cache | Stores materials temporarily |
| KMS keyring or master key provider | Obtains or decrypts data keys using KMS |
| AWS KMS | Protects data keys using a customer-managed or AWS-managed KMS key |

The Encryption SDK is different from directly calling `GenerateDataKey` through Boto3.

When using the Encryption SDK, the SDK manages the message format, encryption materials, and authenticated encryption workflow. A caching CMM adds controlled reuse of eligible materials.

### Caching configuration

A caching policy typically defines three important thresholds:

| Threshold | Purpose |
|---|---|
| Maximum age | Maximum time cached materials can be reused |
| Maximum messages | Maximum number of messages encrypted using cached materials |
| Maximum bytes | Maximum total plaintext bytes encrypted using cached materials |

A cached entry is eligible only while its configured security thresholds remain satisfied.

These limits reduce the risk of excessive key reuse.

For example:

```text
Maximum age:       300 seconds
Maximum messages:  100
Maximum bytes:     10 MiB
```

This means cached materials must not be reused beyond the configured age, message count, or byte count.

These are illustrative values, not universal production defaults. Appropriate thresholds depend on data sensitivity, encryption algorithms, throughput, and the security requirements of the application.

## Implementing Data Key Caching with Python

The AWS Encryption SDK for Python supports caching through its materials manager and local cache abstractions.

The following example illustrates the core configuration pattern. Pin and test compatible versions of the AWS Encryption SDK and its dependencies in the application environment.

### Install dependencies

```bash
pip install 'aws-encryption-sdk'
```

### Configure a KMS key provider

The example uses a KMS key ARN as the encryption key identifier.

```python
import aws_encryption_sdk
from aws_encryption_sdk import CommitmentPolicy
from aws_encryption_sdk.key_providers.kms import StrictAwsKmsMasterKeyProvider

KMS_KEY_ARN = (
    "arn:aws:kms:ap-south-1:123456789012:"
    "key/11111111-2222-3333-4444-555555555555"
)

key_provider = StrictAwsKmsMasterKeyProvider(
    key_ids=[KMS_KEY_ARN]
)

encryption_client = aws_encryption_sdk.EncryptionSDKClient(
    commitment_policy=CommitmentPolicy.REQUIRE_ENCRYPT_REQUIRE_DECRYPT
)
```

Use a strict key provider with explicitly configured key identifiers when the application must constrain which KMS keys can protect data.

Do not use unrestricted key discovery in a multi-tenant application unless the trust model explicitly permits it.

### Create a local materials cache

```python
from aws_encryption_sdk.caches.local import LocalCryptoMaterialsCache

CACHE_CAPACITY = 100

crypto_cache = LocalCryptoMaterialsCache(
    capacity=CACHE_CAPACITY
)
```

The local cache is process-local. Each application worker or container maintains its own cache instance.

For example, if Kubernetes runs 10 API replicas and each replica has a cache capacity of 100 entries, the deployment can maintain up to 1,000 cache entries across those processes.

This does not mean all entries are populated or that all entries are eligible for reuse.

### Configure the caching materials manager

```python
from aws_encryption_sdk.materials_managers.caching import (
    CachingCryptoMaterialsManager,
)

caching_cmm = CachingCryptoMaterialsManager(
    master_key_provider=key_provider,
    cache=crypto_cache,
    max_age=300.0,
    max_messages_encrypted=100,
    max_bytes_encrypted=10 * 1024 * 1024,
)
```

The thresholds in this example are illustrative. Validate the supported constructor parameters and behavior against the pinned AWS Encryption SDK version.

The caching materials manager coordinates access to cached cryptographic materials and obtains new materials through the underlying key provider when necessary.

### Encrypt data

```python
def encrypt_document(
    plaintext: bytes,
    encryption_context: dict[str, str],
) -> tuple[bytes, dict[str, str]]:
    ciphertext, encrypted_header = encryption_client.encrypt(
        source=plaintext,
        materials_manager=caching_cmm,
        encryption_context=encryption_context,
    )

    return ciphertext, encrypted_header
```

Example usage:

```python
document = b"Confidential customer document"

context = {
    "application": "document-service",
    "environment": "production",
    "document_type": "invoice",
}

ciphertext, header = encrypt_document(
    plaintext=document,
    encryption_context=context,
)
```

The encryption context is authenticated metadata associated with the encrypted message. It is not secret and should not contain passwords, tokens, or other sensitive values.

### Decrypt data

```python
def decrypt_document(
    ciphertext: bytes,
) -> tuple[bytes, dict[str, str]]:
    plaintext, header = encryption_client.decrypt(
        source=ciphertext,
        materials_manager=caching_cmm,
    )

    return plaintext, header
```

The Encryption SDK reads the encrypted message metadata and uses the appropriate decryption materials.

The application should validate the returned encryption context against its expected application-level values before treating the decrypted content as authorized data.

```python
plaintext, header = decrypt_document(ciphertext)

expected_context = {
    "application": "document-service",
    "environment": "production",
    "document_type": "invoice",
}

if header.encryption_context != expected_context:
    raise ValueError("Unexpected encryption context")
```

The encryption context does not replace application authorization. A valid encrypted message must still be checked against the authenticated user's permissions and the document's ownership.

## Cache Entry Matching

A cache should not return cryptographic materials merely because an entry exists.

The requested encryption operation must be compatible with the cached materials.

Compatibility can depend on:

- Key provider or keyring configuration.
- Encryption algorithm suite.
- Encryption context.
- Required cryptographic materials.
- Cache identifier and partitioning behavior.
- SDK-specific cache matching rules.

The Encryption SDK's caching CMM implements the matching behavior for its supported materials.

When designing a custom cache, do not implement matching using only a KMS key ARN. Two operations using the same KMS key may belong to different tenants, environments, or security domains.

### Encryption context and cache isolation

Encryption context can carry application-level attributes such as:

```python
encryption_context = {
    "tenant_id": "tenant-123",
    "environment": "production",
    "data_classification": "confidential",
}
```

The context is visible to authorized systems and may appear in CloudTrail records for relevant KMS operations. It must not contain confidential values.

Use the SDK's supported cache partitioning and matching behavior rather than assuming that adding a context field automatically creates the desired isolation boundary.

For multi-tenant systems, establish explicit cache isolation requirements:

- Prevent unintended cross-tenant reuse.
- Use tenant-aware encryption context.
- Avoid sharing plaintext key material across unrelated security domains.
- Ensure cache entries cannot be retrieved by unauthorized application components.
- Test cache behavior under concurrent requests.

## Security Boundaries and Plaintext Key Exposure

Data key caching introduces a sensitive security boundary: plaintext data keys remain available in application memory for longer than they would in a generate-and-discard workflow.

The security impact depends on the cache implementation, process isolation, operating system, and application architecture.

### Threat considerations

| Threat | Risk | Mitigation |
|---|---|---|
| Process memory compromise | Attacker may obtain cached plaintext keys | Harden workloads, restrict debugging access, isolate processes |
| Cross-tenant cache reuse | Materials may be reused across security domains | Use explicit cache isolation and tenant-aware context |
| Excessive key reuse | Larger impact if a key is compromised | Configure strict message and byte limits |
| Long-lived cache entries | Extends plaintext key exposure | Set conservative maximum age |
| Container compromise | Cached keys may be exposed from process memory | Restrict container privileges and runtime access |
| Sensitive logging | Plaintext keys or encrypted payloads may leak | Never log cryptographic materials |
| Stale key configuration | Old key material may continue to be reused | Define cache invalidation and deployment policies |

### Never log plaintext data keys

Avoid logging:

- Plaintext DEKs.
- Complete encryption materials.
- Full cryptographic cache entries.
- Sensitive plaintext payloads.
- Credentials or secrets embedded in application metadata.

Log operational metadata instead:

```python
logger.info(
    "Document encryption completed",
    extra={
        "document_id": document_id,
        "tenant_id": tenant_id,
        "encryption_algorithm": "AWS Encryption SDK managed",
    },
)
```

Ensure identifiers in logs are non-sensitive and comply with the application's privacy requirements.

### Cache invalidation is not key revocation

Removing an entry from a local cache prevents future reuse of that cached material by that cache instance. It does not:

- Revoke a plaintext key already copied elsewhere.
- Invalidate ciphertext previously encrypted with that key.
- Delete encrypted data keys stored with ciphertext.
- Disable or delete the KMS key.
- Guarantee immediate invalidation across all application replicas.

For security-sensitive workloads, define how cached materials are invalidated during key policy changes, tenant offboarding, incident response, and application deployment.

## Data Key Caching vs Redis Caching

A common design mistake is assuming that data key caching should use Redis because Redis is already available in the backend architecture.

This is generally not the right default.

Plaintext cryptographic materials should normally remain in a tightly controlled process-local cache rather than being distributed through a shared cache service.

| Consideration | Local in-memory cache | Redis cache |
|---|---|---|
| Key material location | Application process memory | Separate cache service |
| Network exposure | No cache network transfer | Requires network communication |
| Sharing across workers | No | Possible |
| Operational complexity | Relatively low | Higher |
| Cross-service isolation | Naturally process-scoped | Requires explicit controls |
| Failure dependency | Application process | Redis availability and connectivity |
| Plaintext key exposure | Process compromise | Redis compromise and network exposure |

Redis may be appropriate for ordinary application metadata, job state, or non-secret lookup information. It should not automatically become a shared plaintext DEK store.

If a distributed cryptographic cache is required, it needs a separately reviewed security design covering encryption at rest, transport security, access control, tenant isolation, key lifetime, memory handling, and compromise response.

## Cache Scope in Backend Deployments

A local cache has process-level scope.

This is important in Django, FastAPI, Celery, and Kubernetes deployments because these systems frequently run multiple processes and replicas.

Consider the following deployment:

```mermaid
flowchart TD
    LB[Load Balancer] --> A[FastAPI Replica 1]
    LB --> B[FastAPI Replica 2]
    LB --> C[FastAPI Replica 3]

    A --> CA[Local Cache 1]
    B --> CB[Local Cache 2]
    C --> CC[Local Cache 3]

    CA --> KMS[AWS KMS]
    CB --> KMS
    CC --> KMS

    A --> S3[Amazon S3]
    B --> S3
    C --> S3
```

Each replica has its own cache.

Consequences include:

- A cache hit on one replica does not imply a cache hit on another.
- Scaling out increases the number of independent caches.
- Restarting a container discards its in-memory cache.
- Rolling deployments temporarily create additional cache instances.
- KMS request volume depends on cache hit rates across all workers.

### Django integration

For Django, initialize the encryption client and cache once per worker process rather than recreating them for every request.

```python
# encryption_service.py

import aws_encryption_sdk
from aws_encryption_sdk.caches.local import LocalCryptoMaterialsCache
from aws_encryption_sdk.materials_managers.caching import (
    CachingCryptoMaterialsManager,
)
from aws_encryption_sdk import CommitmentPolicy
from aws_encryption_sdk.key_providers.kms import (
    StrictAwsKmsMasterKeyProvider,
)

KMS_KEY_ARN = "arn:aws:kms:ap-south-1:123456789012:key/example"

key_provider = StrictAwsKmsMasterKeyProvider(
    key_ids=[KMS_KEY_ARN]
)

crypto_cache = LocalCryptoMaterialsCache(capacity=100)

caching_cmm = CachingCryptoMaterialsManager(
    master_key_provider=key_provider,
    cache=crypto_cache,
    max_age=300.0,
    max_messages_encrypted=100,
    max_bytes_encrypted=10 * 1024 * 1024,
)

encryption_client = aws_encryption_sdk.EncryptionSDKClient(
    commitment_policy=CommitmentPolicy.REQUIRE_ENCRYPT_REQUIRE_DECRYPT
)
```

Import and reuse the service from request handlers. Avoid constructing a new cache for each Django view invocation.

For deployments using prefork process managers, initialize process-local cryptographic clients and caches in each worker after process creation. Do not assume that a cache created in a parent process is safely shared across forked workers.

### FastAPI integration

The same principle applies to FastAPI.

Use application lifespan management to initialize process-level resources and clean them up when the application shuts down.

The exact lifecycle implementation should account for the ASGI server's worker model: each worker process has its own application instance and local cache.

Do not create a global cache in one process and assume it is shared by all Uvicorn or Gunicorn workers.

### Celery workers

Celery workers can also perform encryption and decryption for asynchronous jobs.

Each worker process should maintain its own local cache. Account for the worker concurrency model when estimating total cache capacity and KMS request volume.

For example, a Celery deployment with multiple prefork workers may create a separate cache per child process.

Do not serialize plaintext data keys into Celery task arguments or results. Pass encrypted data references and retrieve the required ciphertext from controlled storage.

## Cache Limits and Cryptographic Usage

Caching must be bounded by security thresholds.

The three main controls address different risks.

### Maximum age

Maximum age limits how long cached cryptographic materials remain eligible for reuse.

A short maximum age:

- Reduces plaintext key residency time.
- Limits reuse across long-running application sessions.
- Increases cache misses and KMS calls.

A long maximum age:

- Improves reuse.
- Reduces KMS traffic.
- Extends the lifetime of cached plaintext materials.

Choose the maximum age based on the sensitivity of the encrypted data and the application's operational requirements.

### Maximum messages

Maximum messages limits how many encryption operations can reuse eligible materials.

This constrains the number of messages protected using the same cached cryptographic materials.

A lower limit reduces key reuse but may increase KMS requests.

### Maximum bytes

Maximum bytes limits the total plaintext data encrypted using eligible cached materials.

This is important when payload sizes vary significantly.

For example, a service encrypting 1 KB metadata records and 50 MB documents should not use a message-count limit as its only reuse control.

The byte threshold helps constrain the amount of data encrypted under a cached key.

### Choosing initial limits

| Workload | Possible policy direction |
|---|---|
| Highly sensitive financial records | Short age and conservative message/byte limits |
| Small internal metadata objects | Moderate limits after security review |
| Large document uploads | Strict byte limits and careful workload-specific tuning |
| High-volume event processing | Measure cache behavior before increasing reuse |
| Multi-tenant encryption | Strong tenant isolation and conservative reuse |

Do not increase thresholds solely to improve benchmark results. A higher cache hit rate is not inherently a better security outcome.

## Performance and Cost Considerations

Data key caching primarily reduces calls to KMS. It does not remove the CPU cost of encrypting or decrypting application payloads.

The performance impact depends on:

- KMS network latency.
- Payload size.
- Encryption algorithm.
- Cache hit rate.
- Application concurrency.
- Worker count.
- Cache contention.
- KMS quotas and throttling.
- Deployment topology.

### Example request comparison

Assume a service encrypts 100,000 documents.

Without caching:

```text
Encryption operations: 100,000
Potential GenerateDataKey calls: 100,000
```

With caching:

```text
Encryption operations: 100,000
KMS calls: dependent on cache hits and security thresholds
```

The exact reduction cannot be determined from the number of documents alone. It depends on cache matching, message and byte thresholds, maximum age, worker distribution, and workload concurrency.

### Cost impact

KMS charges for applicable API requests according to the AWS pricing model and Region.

Caching can reduce billable KMS requests, but the overall savings depend on:

- Number of encryption and decryption operations.
- Cache hit rate.
- Number of independent worker caches.
- KMS key type and pricing.
- Other KMS operations performed by the application.

Measure actual KMS request volume and cost before and after introducing caching.

### Benchmarking

Compare at least these metrics:

| Metric | Why it matters |
|---|---|
| Encryption latency | Measures end-to-end encryption performance |
| Decryption latency | Measures end-to-end decryption performance |
| Cache hit rate | Indicates how effectively materials are reused |
| KMS API request count | Measures reduction in KMS dependency |
| KMS throttling | Identifies quota or traffic issues |
| CPU utilization | Detects local encryption bottlenecks |
| Memory utilization | Tracks cache and application memory pressure |
| Error rate | Detects failures introduced by caching |

Use representative payload sizes and concurrency levels. A benchmark using only small payloads may not represent a document-processing workload.

## Reliability and High Availability

A local data key cache is an optimization, not a durable dependency.

If the cache is lost, the application should be able to obtain fresh encryption materials from KMS, assuming the KMS key remains available and authorized.

This makes local cache loss an expected operational event rather than a data-loss event.

### Failure scenarios

| Failure | Expected behavior |
|---|---|
| Application restart | Local cache is lost; new materials are obtained when needed |
| Container replacement | New replica starts with an empty cache |
| Cache capacity reached | Existing entries may be evicted; new materials may be generated |
| KMS unavailable on cache miss | Operations requiring new materials may fail |
| KMS throttling | Retry with bounded exponential backoff and jitter |
| KMS key disabled | Operations requiring KMS access may fail |
| Cached plaintext key compromised | Treat as a cryptographic security incident |

Do not assume that caching makes encryption independent of KMS availability.

A cache hit may permit an operation to continue without an immediate KMS call, but cache misses and decryption of uncached materials still depend on KMS.

### Retry strategy

Use bounded retries for transient KMS errors.

A typical retry strategy includes:

- Exponential backoff.
- Random jitter.
- Maximum retry attempts.
- Request deadlines.
- Separate handling for throttling and authorization errors.
- Circuit-breaking or admission control where appropriate.

Do not retry invalid ciphertext, invalid encryption context, or access-denied errors indefinitely.

AWS SDK retry configuration should be reviewed alongside application-level retries to avoid multiplying retry attempts.

## Monitoring and Observability

Data key caching should be monitored as a cryptographic subsystem, not only as a performance optimization.

### Application metrics

Track:

- Cache hits.
- Cache misses.
- Cache evictions.
- Cache capacity utilization, where exposed.
- Encryption operations.
- Decryption operations.
- Encryption and decryption latency.
- KMS request failures.
- KMS throttling.
- Cache-related exceptions.

Metric names depend on the SDK and application instrumentation. The Encryption SDK does not automatically provide every application-specific cache metric in a standard CloudWatch namespace.

Instrument the application around the materials manager and encryption operations where supported.

### AWS monitoring

Use CloudWatch and CloudTrail to monitor relevant KMS activity.

| Service | Monitoring purpose |
|---|---|
| Amazon CloudWatch | KMS usage, throttling, application metrics, alarms |
| AWS CloudTrail | Audit KMS API activity |
| AWS X-Ray or OpenTelemetry | Trace encryption workflow latency |
| CloudWatch Logs | Application errors and structured operational events |

Useful operational signals include:

- Unexpected increases in `GenerateDataKey` requests.
- Increased `Decrypt` request volume.
- KMS throttling.
- Elevated encryption latency.
- Sudden changes in cache hit rate.
- Authorization failures following IAM or key policy changes.

Do not use raw plaintext key values, encrypted key blobs, or sensitive payloads as metric dimensions or log attributes.

## IAM and KMS Permissions

The application requires permissions appropriate to the operations it performs.

For example:

- Encryption using KMS-backed key material may require `kms:GenerateDataKey`.
- Decryption may require `kms:Decrypt`.
- Key administration and policy management should be separate from application runtime permissions.

A conceptual identity policy for a service that encrypts and decrypts data:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UseApplicationEncryptionKey",
      "Effect": "Allow",
      "Action": [
        "kms:GenerateDataKey",
        "kms:Decrypt"
      ],
      "Resource": "arn:aws:kms:ap-south-1:123456789012:key/11111111-2222-3333-4444-555555555555"
    }
  ]
}
```

This policy is only one part of KMS authorization. The KMS key policy, grants, and applicable organizational controls must also permit the requested operations.

Use workload identity rather than static AWS credentials:

- IAM roles for EC2.
- IAM roles for ECS tasks.
- IAM roles for service accounts or EKS Pod Identity for Kubernetes workloads.
- Appropriate execution roles for other AWS compute services.

Avoid wildcard KMS permissions in production.

### Encryption context conditions

KMS key policies and IAM policies can enforce encryption context conditions for supported KMS operations.

For example, a policy may restrict key usage to an expected application context.

Ensure that policy conditions match the actual encryption context supplied by the application. A mismatch can cause authorization failures even when the principal has otherwise valid KMS permissions.

Remember that encryption context is authenticated but not secret.

## Key Rotation and Cached Materials

KMS key rotation and data key caching solve different problems.

KMS key rotation changes the backing cryptographic key material used by a KMS key according to the applicable rotation mechanism.

Data key caching reuses plaintext data encryption keys temporarily to reduce KMS calls.

Automatic rotation of a KMS key does not automatically:

- Replace cached plaintext DEKs.
- Re-encrypt existing application ciphertext.
- Rewrap all encrypted data keys.
- Invalidate every cached cryptographic material.

For security-sensitive workloads, define a cache policy that accounts for key changes and security incidents.

A deployment or configuration change may require:

1. Preventing new operations from using an old key configuration.
2. Replacing or invalidating affected local caches.
3. Ensuring all replicas receive the new configuration.
4. Verifying that historical ciphertext remains decryptable.
5. Confirming that the new KMS key policy permits the required operations.

Do not assume that changing a KMS alias immediately changes the key associated with already cached materials. Validate the key resolution and cache behavior of the chosen SDK version.

## Disaster Recovery

Data key caching does not provide disaster recovery for encrypted data.

The recovery path depends on the encrypted data, its encrypted data key, the KMS key, and the metadata required by the encryption format.

For a recoverable encrypted object, preserve:

- Ciphertext.
- Encrypted data key or Encryption SDK message.
- Required encryption context.
- Algorithm and format metadata.
- Access to the appropriate KMS key.
- Required KMS key policy and IAM authorization.

### Regional recovery

KMS keys are Regional resources unless a supported multi-Region key configuration is used.

For cross-Region recovery:

- Plan how encrypted data keys will be decrypted in the recovery Region.
- Understand whether the workload uses a multi-Region KMS key or separate Regional keys.
- Replicate encrypted data and required metadata.
- Validate IAM and key policies in the recovery environment.
- Test decryption using the actual recovery infrastructure.

A local cache cannot be used as a disaster recovery mechanism because it is ephemeral and process-scoped.

## Testing Data Key Caching

Tests should validate both functional correctness and cache behavior.

### Unit tests

Test:

- Successful encryption and decryption.
- Encryption context validation.
- Rejection of unexpected context.
- Handling of malformed ciphertext.
- Behavior when cache entries expire.
- Behavior when message or byte limits are reached.
- Error handling when KMS requests fail.

### Integration tests

Use an isolated AWS test environment to validate:

- KMS permissions.
- Key policy behavior.
- Real encryption and decryption.
- Encryption context conditions.
- Cache behavior across repeated operations.
- Recovery after application restart.
- Behavior across multiple worker processes.

### Important test distinction

A unit test that successfully encrypts and decrypts data does not prove that caching is working.

To validate caching, instrument or mock the underlying key provider and verify that repeated compatible operations reduce calls to the provider while respecting configured thresholds.

For integration tests, inspect KMS API activity and application metrics rather than relying only on successful ciphertext round trips.

## Common Mistakes and Production Pitfalls

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Setting an unlimited cache lifetime | Extends plaintext key exposure | Configure a conservative maximum age |
| Reusing keys without message limits | Allows excessive key reuse | Set message thresholds |
| Ignoring payload size | Large payloads can consume a key's usage budget quickly | Configure byte limits |
| Sharing a cache across tenants | Can violate security boundaries | Enforce explicit tenant isolation |
| Storing plaintext DEKs in Redis | Expands the exposure and trust boundary | Prefer process-local caching |
| Creating a cache per request | Eliminates most reuse benefits | Reuse a process-level cache |
| Assuming cache hits eliminate KMS dependency | Cache misses still require KMS | Design for KMS availability |
| Assuming KMS rotation clears caches | Cached materials may remain eligible | Define invalidation and rollout procedures |
| Logging encryption materials | Exposes sensitive cryptographic information | Log only safe operational metadata |
| Treating cache invalidation as key revocation | Previously copied keys remain usable | Use incident-response and key lifecycle controls |
| Assuming replicas share local caches | Each process has independent state | Measure cache behavior per worker |
| Increasing thresholds to improve throughput without review | Weakens key reuse controls | Evaluate security and performance together |

## Production Best Practices

- Use the AWS Encryption SDK when its message format and key management model fit the application.
- Prefer a supported caching CMM over implementing custom cryptographic cache logic.
- Use process-local memory for plaintext key material unless a distributed design has undergone a dedicated security review.
- Configure maximum age, message count, and byte count based on the workload's security requirements.
- Keep cache capacity bounded.
- Initialize caches once per worker process, not once per request.
- Enforce tenant isolation and validate encryption context.
- Use strict KMS key selection and least-privilege IAM permissions.
- Use workload IAM roles rather than static AWS credentials.
- Never log plaintext DEKs or complete cryptographic materials.
- Monitor KMS request volume, throttling, encryption latency, and cache effectiveness.
- Treat cache loss as an expected event and verify that the application can recover by obtaining new materials.
- Define cache invalidation procedures for key changes and security incidents.
- Test encryption and decryption across application restarts and Regional recovery environments.
- Pin SDK versions and review compatibility before upgrading cryptographic dependencies.

## Interview Questions

### What is data key caching?

Data key caching is the temporary reuse of previously generated cryptographic materials to reduce calls to AWS KMS. It improves performance and reduces request volume, but increases plaintext key residency and the amount of data encrypted using reused materials.

### Why does data key caching reduce KMS costs?

Without caching, an application may call KMS for each encryption operation to obtain a data key. Reusing eligible cached materials reduces the number of KMS API requests, lowering request volume and potentially reducing KMS costs.

### What is a caching cryptographic materials manager?

A caching cryptographic materials manager is an AWS Encryption SDK component that wraps another materials manager and reuses eligible encryption or decryption materials from a cache. It applies configured age, message-count, and byte-count thresholds.

### What are the main security controls for data key caching?

The primary controls are:

- Maximum cache entry age.
- Maximum number of encrypted messages.
- Maximum total plaintext bytes encrypted.
- Cache capacity.
- Tenant and security-domain isolation.
- Protection of plaintext key material in memory.

### Does data key caching eliminate AWS KMS dependency?

No. Cache misses and operations requiring uncached materials still depend on KMS. Cache hits may avoid an immediate KMS request, but the application must still handle KMS failures and authorization changes.

### Should plaintext data keys be stored in Redis?

Not by default. Redis introduces a shared network-accessible security boundary. A process-local cache is generally preferable for plaintext cryptographic materials. A distributed cache requires a dedicated security architecture and review.

### Does KMS automatic key rotation invalidate cached data keys?

No. KMS key rotation does not automatically clear application caches or re-encrypt application data. Cache lifecycle and key rotation must be handled as separate operational concerns.

### What happens when an application instance restarts?

Its process-local cache is lost. The application obtains new encryption materials from KMS when required. Existing ciphertext remains decryptable if the required encrypted data key, KMS key, metadata, and permissions are available.

### How do you prove that caching is working?

Measure cache hits and misses where supported, instrument calls to the underlying materials manager or key provider, and compare KMS API request volume under representative workloads. Successful encryption and decryption alone do not demonstrate cache effectiveness.

## Key Takeaways

- Data key caching reduces KMS API calls by reusing eligible cryptographic materials, improving throughput and potentially reducing cost.
- The AWS Encryption SDK's caching CMM provides controlled reuse through maximum age, message-count, and byte-count thresholds.
- Plaintext data keys remain sensitive while cached; use bounded process-local caches, strict isolation, and least-privilege access.
- Cache instances are independent across application workers and replicas; cache loss must be treated as an expected operational event.
- KMS key rotation, cache invalidation, and disaster recovery are separate concerns that require explicit application-level procedures.