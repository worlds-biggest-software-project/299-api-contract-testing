# Data Model Suggestion 3: Hybrid Relational + JSONB/Document

> Project: API Contract Testing (Candidate #299)
> Approach: PostgreSQL with relational core and JSONB columns for flexible contract content and metadata

---

## Summary

A pragmatic hybrid approach that uses strongly typed relational columns for core entities (services, versions, environments, verification results) and PostgreSQL JSONB columns for inherently semi-structured data: contract bodies, interaction definitions, matching rules, provider state parameters, test results, and protocol-specific metadata. This design recognizes that contract testing spans multiple protocols (HTTP, gRPC, GraphQL, Kafka) with fundamentally different interaction shapes, and that the contract format itself evolves over time.

Rather than modeling every possible interaction type as a separate table (HTTP interactions, message interactions, gRPC interactions, GraphQL queries), the hybrid approach stores the structured envelope in relational columns and the variable payload in JSONB — queryable, indexable, and schema-flexible.

---

## Key Entities and Relationships

### Design Principle

```
Relational columns for:          JSONB columns for:
  - Identity and references        - Contract interaction bodies
  - Foreign keys and joins          - Matching rules and matchers
  - Status flags and enums          - Provider state parameters
  - Timestamps and ordering         - Protocol-specific metadata
  - Environment and deployment      - Test result details
  - Verification pass/fail          - Webhook request/response payloads
                                    - AI analysis results
```

### Core Schema

```sql
-- Services that participate in contracts
CREATE TABLE services (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    repository_url  VARCHAR(1024),
    main_branch     VARCHAR(255),
    metadata        JSONB NOT NULL DEFAULT '{}',   -- extensible service-level metadata
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Versions of a service
CREATE TABLE versions (
    id              BIGSERIAL PRIMARY KEY,
    service_id      BIGINT NOT NULL REFERENCES services(id),
    number          VARCHAR(255) NOT NULL,
    "order"         INTEGER NOT NULL,
    branch          VARCHAR(255),
    build_url       VARCHAR(1024),
    tags            JSONB NOT NULL DEFAULT '[]',    -- array of tag strings
    metadata        JSONB NOT NULL DEFAULT '{}',    -- build metadata, commit info
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (service_id, number)
);
CREATE INDEX idx_versions_service_order ON versions (service_id, "order" DESC);
CREATE INDEX idx_versions_tags ON versions USING GIN (tags);

-- Deduplicated contract content with JSONB interactions
CREATE TABLE contracts (
    id                  BIGSERIAL PRIMARY KEY,
    sha                 VARCHAR(64) NOT NULL UNIQUE,
    consumer_id         BIGINT NOT NULL REFERENCES services(id),
    provider_id         BIGINT NOT NULL REFERENCES services(id),
    
    -- Relational: protocol and specification type for filtering and routing
    protocol            VARCHAR(50) NOT NULL DEFAULT 'http',
    specification       VARCHAR(50) NOT NULL DEFAULT 'pact_v4',
    
    -- JSONB: the full contract content — interactions, matchers, metadata
    content             JSONB NOT NULL,
    
    -- JSONB: extracted interaction summaries for querying without parsing full content
    interactions        JSONB NOT NULL DEFAULT '[]',
    
    -- Computed: interaction count for quick statistics
    interaction_count   INTEGER GENERATED ALWAYS AS (jsonb_array_length(interactions)) STORED,
    
    created_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_contracts_consumer_provider ON contracts (consumer_id, provider_id);
CREATE INDEX idx_contracts_protocol ON contracts (protocol);
-- GIN index on interactions for querying specific interaction patterns
CREATE INDEX idx_contracts_interactions ON contracts USING GIN (interactions);

-- Each publication of a contract
CREATE TABLE publications (
    id                  BIGSERIAL PRIMARY KEY,
    consumer_version_id BIGINT NOT NULL REFERENCES versions(id),
    provider_id         BIGINT NOT NULL REFERENCES services(id),
    contract_id         BIGINT NOT NULL REFERENCES contracts(id),
    revision_number     INTEGER NOT NULL DEFAULT 1,
    
    -- JSONB: publication metadata (CI tool, pipeline URL, etc.)
    metadata            JSONB NOT NULL DEFAULT '{}',
    
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (consumer_version_id, provider_id, revision_number)
);

-- Provider-side specifications (OpenAPI, AsyncAPI, Protobuf, GraphQL SDL)
CREATE TABLE provider_specs (
    id                  BIGSERIAL PRIMARY KEY,
    provider_version_id BIGINT NOT NULL REFERENCES versions(id),
    sha                 VARCHAR(64) NOT NULL,
    
    -- Relational: type classification
    spec_type           VARCHAR(50) NOT NULL,   -- 'openapi_v3', 'asyncapi_v3', 'protobuf', 'graphql_sdl'
    content_type        VARCHAR(100) NOT NULL,
    
    -- JSONB: the spec content (parsed to JSONB for queryability)
    content             JSONB NOT NULL,
    
    -- JSONB: extracted endpoints/operations for quick querying
    operations          JSONB NOT NULL DEFAULT '[]',
    
    created_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_provider_specs_operations ON provider_specs USING GIN (operations);

-- Verification results
CREATE TABLE verifications (
    id                      BIGSERIAL PRIMARY KEY,
    contract_id             BIGINT NOT NULL REFERENCES contracts(id),
    provider_version_id     BIGINT NOT NULL REFERENCES versions(id),
    
    -- Relational: queryable status fields
    success                 BOOLEAN NOT NULL,
    verification_type       VARCHAR(50) NOT NULL DEFAULT 'consumer_driven',
    duration_ms             INTEGER,
    build_url               VARCHAR(1024),
    
    -- JSONB: detailed test results per interaction
    test_results            JSONB NOT NULL DEFAULT '{}',
    
    -- JSONB: individual interaction results with pass/fail per interaction
    interaction_results     JSONB NOT NULL DEFAULT '[]',
    
    -- Computed: failed interaction count
    failed_count            INTEGER GENERATED ALWAYS AS (
        (SELECT count(*) FROM jsonb_array_elements(interaction_results) elem 
         WHERE (elem->>'success')::boolean = false)
    ) STORED,
    
    executed_at             TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_verifications_contract ON verifications (contract_id);
CREATE INDEX idx_verifications_provider ON verifications (provider_version_id);
CREATE INDEX idx_verifications_success ON verifications (success, executed_at DESC);

-- Bi-directional compatibility checks
CREATE TABLE compatibility_checks (
    id                      BIGSERIAL PRIMARY KEY,
    consumer_contract_id    BIGINT NOT NULL REFERENCES contracts(id),
    provider_spec_id        BIGINT NOT NULL REFERENCES provider_specs(id),
    compatible              BOOLEAN NOT NULL,
    
    -- JSONB: detailed comparison results
    comparison_results      JSONB NOT NULL DEFAULT '{}',
    
    -- JSONB: list of breaking changes detected
    breaking_changes        JSONB NOT NULL DEFAULT '[]',
    
    checked_at              TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Environments and deployment tracking
CREATE TABLE environments (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    production      BOOLEAN NOT NULL DEFAULT FALSE,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE deployed_versions (
    id                  BIGSERIAL PRIMARY KEY,
    version_id          BIGINT NOT NULL REFERENCES versions(id),
    environment_id      BIGINT NOT NULL REFERENCES environments(id),
    currently_deployed  BOOLEAN NOT NULL DEFAULT TRUE,
    deployed_at         TIMESTAMP NOT NULL DEFAULT NOW(),
    undeployed_at       TIMESTAMP
);
CREATE INDEX idx_deployed_current ON deployed_versions (environment_id) 
    WHERE currently_deployed = TRUE;

-- Webhooks with flexible configuration
CREATE TABLE webhooks (
    id              BIGSERIAL PRIMARY KEY,
    consumer_id     BIGINT REFERENCES services(id),
    provider_id     BIGINT REFERENCES services(id),
    event_type      VARCHAR(100) NOT NULL,
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    
    -- JSONB: flexible webhook configuration
    config          JSONB NOT NULL,    -- { url, method, headers, body_template, retry_policy }
    
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_executions (
    id              BIGSERIAL PRIMARY KEY,
    webhook_id      BIGINT NOT NULL REFERENCES webhooks(id),
    triggering_event VARCHAR(255),
    success         BOOLEAN NOT NULL,
    
    -- JSONB: request and response details
    request         JSONB NOT NULL,     -- { url, method, headers, body }
    response        JSONB,              -- { status, headers, body }
    
    executed_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

-- AI analyses with flexible result payloads
CREATE TABLE ai_analyses (
    id                  BIGSERIAL PRIMARY KEY,
    analysis_type       VARCHAR(100) NOT NULL,
    
    -- Relational: key references for joining
    consumer_id         BIGINT REFERENCES services(id),
    provider_id         BIGINT REFERENCES services(id),
    contract_id         BIGINT REFERENCES contracts(id),
    provider_version_id BIGINT REFERENCES versions(id),
    
    -- Relational: queryable summary fields
    risk_score          NUMERIC(5,2),
    severity            VARCHAR(20),    -- 'low', 'medium', 'high', 'critical'
    
    -- JSONB: full analysis results (varies by analysis_type)
    results             JSONB NOT NULL,
    
    -- JSONB: affected consumers list for impact analysis
    affected_services   JSONB NOT NULL DEFAULT '[]',
    
    model_version       VARCHAR(100),
    created_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_ai_analyses_type ON ai_analyses (analysis_type, created_at DESC);
CREATE INDEX idx_ai_analyses_severity ON ai_analyses (severity) WHERE severity IN ('high', 'critical');
CREATE INDEX idx_ai_analyses_results ON ai_analyses USING GIN (results);
```

### Example: Querying JSONB Contract Interactions

```sql
-- Find all contracts that include a GET /users/{id} interaction
SELECT c.id, s1.name AS consumer, s2.name AS provider
FROM contracts c
JOIN services s1 ON c.consumer_id = s1.id
JOIN services s2 ON c.provider_id = s2.id
WHERE c.interactions @> '[{"method": "GET", "path": "/users/{id}"}]';

-- Find all verifications where a specific interaction failed
SELECT v.id, v.executed_at, elem->>'description' AS failed_interaction
FROM verifications v,
     jsonb_array_elements(v.interaction_results) elem
WHERE (elem->>'success')::boolean = false
  AND v.provider_version_id = 42;

-- Find all contracts using a specific matcher type
SELECT c.id, c.protocol, jsonb_array_length(c.interactions) AS interaction_count
FROM contracts c
WHERE c.content @> '{"matchingRules": {"body": {}}}';

-- Query provider specs for operations matching a path pattern
SELECT ps.id, ps.spec_type, elem->>'operationId' AS operation
FROM provider_specs ps,
     jsonb_array_elements(ps.operations) elem
WHERE elem->>'path' LIKE '/api/v2/%';
```

### The Matrix View (Hybrid Approach)

```sql
CREATE MATERIALIZED VIEW matrix AS
SELECT
    p.id                    AS publication_id,
    sc.name                 AS consumer_name,
    vc.number               AS consumer_version,
    sp.name                 AS provider_name,
    vp.number               AS provider_version,
    c.protocol,
    c.specification,
    c.interaction_count,
    v.success               AS verification_success,
    v.verification_type,
    v.executed_at           AS verified_at,
    v.test_results->'summary' AS result_summary,   -- JSONB extraction
    dc.environment_id       AS consumer_env,
    dp.environment_id       AS provider_env
FROM publications p
JOIN versions vc           ON p.consumer_version_id = vc.id
JOIN services sc           ON vc.service_id = sc.id
JOIN services sp           ON p.provider_id = sp.id
JOIN contracts c           ON p.contract_id = c.id
LEFT JOIN verifications v  ON v.contract_id = c.id
LEFT JOIN versions vp      ON v.provider_version_id = vp.id
LEFT JOIN deployed_versions dc ON dc.version_id = vc.id AND dc.currently_deployed
LEFT JOIN deployed_versions dp ON dp.version_id = vp.id AND dp.currently_deployed;

CREATE UNIQUE INDEX idx_matrix_pk ON matrix (publication_id, COALESCE(provider_version, ''));
```

---

## Pros and Cons

### Pros

- **Protocol flexibility without schema changes.** Adding support for a new protocol (WebSocket, MQTT) does not require a database migration. The new interaction shapes are stored in the same JSONB `interactions` column. Only the `protocol` enum value changes.
- **Queryable contract content.** PostgreSQL GIN indexes on JSONB enable fast queries into contract interactions, matching rules, and provider state parameters without extracting them into separate tables. "Find all contracts that test the GET /orders endpoint" is a single indexed query.
- **Strong relational backbone.** Core relationships (service-to-version, publication-to-contract, verification-to-contract) use foreign keys with referential integrity. The hybrid does not sacrifice consistency where it matters.
- **Natural fit for multi-format contracts.** Pact v4 JSON, OpenAPI YAML-parsed-to-JSON, AsyncAPI, Protobuf descriptors, and GraphQL SDL all store naturally as JSONB documents. Each has a different internal structure, but the relational envelope (consumer, provider, protocol, specification) is uniform.
- **Schema evolution for metadata.** New metadata fields (CI pipeline info, build tags, deployment labels) can be added to the JSONB `metadata` columns without migrations. Applications simply start writing new fields; older rows without them still work.
- **Single database technology.** PostgreSQL serves as both a relational database and a document store. No need to deploy a separate MongoDB or Elasticsearch instance for flexible document storage.
- **Generated columns for statistics.** PostgreSQL generated columns (interaction_count, failed_count) provide pre-computed statistics derived from JSONB content, avoiding expensive runtime calculations.

### Cons

- **TOAST overhead for large contracts.** JSONB values larger than ~2KB are moved to TOAST storage, adding I/O overhead. Large contracts (hundreds of interactions) stored as JSONB may perform worse than externalized content.
- **Partial indexing limitations.** While GIN indexes support containment queries (`@>`, `?`, `?|`), they do not support arbitrary JSON path expressions efficiently. Complex queries like "find contracts where the response body matcher for path X uses regex type Y" may require full scans.
- **Schema enforcement is application-side.** The database does not enforce the structure of JSONB columns. A malformed contract body or test result payload will be accepted by PostgreSQL. Validation must be enforced in the application layer or via CHECK constraints with jsonb_typeof.
- **Backup and restore complexity.** Large JSONB columns increase backup sizes and restore times compared to a normalized schema where contract content is stored externally.
- **Query debugging difficulty.** JSONB queries with nested path expressions and GIN index interactions are harder to debug and explain than simple relational joins. Query plan analysis requires PostgreSQL-specific expertise.
- **Mixed query patterns.** Some queries naturally span relational and JSONB concerns (e.g., "find all verified contracts for service X where the verification failed on interactions matching path /api/v2/*"). These cross-domain queries can be complex to write and optimize.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ (JSONB, GIN indexes, generated columns, materialized views) |
| ORM / Query Builder | Drizzle ORM (TypeScript) or SQLAlchemy (Python) — both support JSONB natively |
| JSONB validation | JSON Schema validation in application layer (ajv for JS, jsonschema for Python) |
| Materialized view refresh | pg_cron for periodic matrix refresh; LISTEN/NOTIFY for event-driven refresh |
| Contract content CDN | S3/MinIO for contract content > 500KB, with SHA reference in the contracts table |
| Search | PostgreSQL full-text search (tsvector) on service names; GIN indexes on JSONB for structured queries |
| Caching | Redis for can-i-deploy results and latest-pact lookups |

---

## Migration and Scaling Considerations

### Initial Deployment
- Single PostgreSQL instance with JSONB columns. The materialized matrix view handles can-i-deploy queries with periodic refresh (every 10-30 seconds via pg_cron).
- Application-layer validation ensures JSONB contract content conforms to the expected schema before insertion.

### Growth Path
- **Materialized view concurrency.** Use `REFRESH MATERIALIZED VIEW CONCURRENTLY` with a unique index to avoid locking read queries during refresh.
- **JSONB column compression.** PostgreSQL 16+ ZSTD TOAST compression reduces storage for large JSONB contract bodies by 60-80%.
- **Content externalization threshold.** Contracts exceeding 500KB in JSONB size are stored in S3/MinIO. The `contracts.content` column stores a `{"$ref": "s3://bucket/sha.json"}` pointer, and the application layer resolves it.
- **Read replicas.** Route matrix and dashboard queries to PostgreSQL streaming replicas. Write traffic (publication, verification) stays on the primary.
- **Partitioning.** Range-partition `verifications` and `webhook_executions` by month. Partition `ai_analyses` by analysis_type for isolated workload management.

### Migration from Pact Broker
- Map Pact Broker's `pacticipants` to `services`, `pact_versions.content` (TEXT) to `contracts.content` (JSONB with `::jsonb` cast). Extract interaction summaries into the `interactions` JSONB column during migration. Tags stored as `VARCHAR[]` on versions instead of a separate tags table.
