# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: API Contract Testing (Candidate #299)
> Approach: Fully normalized relational schema in PostgreSQL

---

## Summary

A traditional normalized relational schema modeled after the proven Pact Broker data model, extended with first-class support for bi-directional contracts, multi-protocol interactions (gRPC, AsyncAPI, GraphQL), AI-generated artefacts, and environment-aware deployment tracking. All entities are stored in strongly typed, indexed PostgreSQL tables with foreign key constraints enforcing referential integrity.

This approach prioritizes data consistency, queryability, and mature tooling. It is the most operationally familiar pattern for teams running PostgreSQL in production.

---

## Key Entities and Relationships

### Entity-Relationship Overview

```
pacticipants (services/applications)
  |-- 1:N --> versions (tagged, ordered)
  |             |-- N:M --> tags
  |             |-- 1:N --> pact_publications (consumer side)
  |             |-- 1:N --> verifications (provider side)
  |
  |-- 1:N --> webhooks
  |-- N:M --> environments (deployed_versions junction)

pact_publications
  |-- N:1 --> pact_versions (deduplicated contract content)
  |-- N:1 --> consumer_version (versions table)
  |-- N:1 --> provider (pacticipants table)

pact_versions
  |-- 1:N --> pact_publications
  |-- 1:N --> verifications

verifications
  |-- N:1 --> pact_version
  |-- N:1 --> provider_version (versions table)

environments
  |-- 1:N --> deployed_versions
  |-- 1:N --> released_versions
```

### Core Schema

```sql
-- Services/applications that participate in contracts
CREATE TABLE pacticipants (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255),
    repository_url  VARCHAR(1024),
    main_branch     VARCHAR(255),
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Versions of a pacticipant (identified by git SHA or semver)
CREATE TABLE versions (
    id                  BIGSERIAL PRIMARY KEY,
    pacticipant_id      BIGINT NOT NULL REFERENCES pacticipants(id),
    number              VARCHAR(255) NOT NULL,       -- git SHA or semver string
    "order"             INTEGER NOT NULL,             -- computed sort order
    branch              VARCHAR(255),
    build_url           VARCHAR(1024),
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (pacticipant_id, number)
);
CREATE INDEX idx_versions_pacticipant_order ON versions (pacticipant_id, "order" DESC);

-- Tags applied to versions (e.g. "prod", "staging", "feat-xyz")
CREATE TABLE tags (
    id          BIGSERIAL PRIMARY KEY,
    version_id  BIGINT NOT NULL REFERENCES versions(id) ON DELETE CASCADE,
    name        VARCHAR(255) NOT NULL,
    created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (version_id, name)
);

-- Deduplicated contract content (same content published many times)
CREATE TABLE pact_versions (
    id                  BIGSERIAL PRIMARY KEY,
    consumer_id         BIGINT NOT NULL REFERENCES pacticipants(id),
    provider_id         BIGINT NOT NULL REFERENCES pacticipants(id),
    sha                 VARCHAR(64) NOT NULL,          -- SHA-256 of content
    content             TEXT NOT NULL,                  -- JSON contract body
    specification_type  VARCHAR(50) NOT NULL DEFAULT 'pact_v4',
    protocol            VARCHAR(50) NOT NULL DEFAULT 'http',
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (sha)
);

-- Each publication of a contract (consumer version + provider + revision)
CREATE TABLE pact_publications (
    id                  BIGSERIAL PRIMARY KEY,
    consumer_version_id BIGINT NOT NULL REFERENCES versions(id),
    provider_id         BIGINT NOT NULL REFERENCES pacticipants(id),
    pact_version_id     BIGINT NOT NULL REFERENCES pact_versions(id),
    revision_number     INTEGER NOT NULL DEFAULT 1,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE (consumer_version_id, provider_id, revision_number)
);

-- Provider-side OpenAPI/AsyncAPI/Protobuf specs for bi-directional testing
CREATE TABLE provider_contracts (
    id                  BIGSERIAL PRIMARY KEY,
    provider_version_id BIGINT NOT NULL REFERENCES versions(id),
    specification_type  VARCHAR(50) NOT NULL,  -- 'openapi_v3', 'asyncapi_v3', 'protobuf', 'graphql_sdl'
    content_type        VARCHAR(100) NOT NULL, -- 'application/json', 'application/yaml', etc.
    content             TEXT NOT NULL,
    sha                 VARCHAR(64) NOT NULL,
    created_at          TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Verification results: a provider version verifying a pact version
CREATE TABLE verifications (
    id                      BIGSERIAL PRIMARY KEY,
    pact_version_id         BIGINT NOT NULL REFERENCES pact_versions(id),
    provider_version_id     BIGINT NOT NULL REFERENCES versions(id),
    success                 BOOLEAN NOT NULL,
    build_url               VARCHAR(1024),
    execution_date          TIMESTAMP NOT NULL DEFAULT NOW(),
    test_results            TEXT,              -- JSON blob of detailed results
    verification_type       VARCHAR(50) NOT NULL DEFAULT 'consumer_driven',
    created_at              TIMESTAMP NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_verifications_pact_version ON verifications (pact_version_id);
CREATE INDEX idx_verifications_provider_version ON verifications (provider_version_id);

-- Named deployment environments
CREATE TABLE environments (
    id              BIGSERIAL PRIMARY KEY,
    name            VARCHAR(255) NOT NULL UNIQUE,    -- "production", "staging", etc.
    display_name    VARCHAR(255),
    production      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Track which version is deployed to which environment
CREATE TABLE deployed_versions (
    id                  BIGSERIAL PRIMARY KEY,
    version_id          BIGINT NOT NULL REFERENCES versions(id),
    environment_id      BIGINT NOT NULL REFERENCES environments(id),
    currently_deployed  BOOLEAN NOT NULL DEFAULT TRUE,
    deployed_at         TIMESTAMP NOT NULL DEFAULT NOW(),
    undeployed_at       TIMESTAMP
);
CREATE INDEX idx_deployed_current ON deployed_versions (environment_id, currently_deployed)
    WHERE currently_deployed = TRUE;

-- Webhook subscriptions for CI/CD integration
CREATE TABLE webhooks (
    id              BIGSERIAL PRIMARY KEY,
    consumer_id     BIGINT REFERENCES pacticipants(id),
    provider_id     BIGINT REFERENCES pacticipants(id),
    event_type      VARCHAR(100) NOT NULL,
    url             VARCHAR(2048) NOT NULL,
    method          VARCHAR(10) NOT NULL DEFAULT 'POST',
    headers         TEXT,                  -- JSON
    body_template   TEXT,
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_executions (
    id              BIGSERIAL PRIMARY KEY,
    webhook_id      BIGINT NOT NULL REFERENCES webhooks(id),
    triggered_by    VARCHAR(255),
    request_body    TEXT,
    response_status INTEGER,
    response_body   TEXT,
    success         BOOLEAN NOT NULL,
    executed_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

-- AI-generated artefacts linked to contracts
CREATE TABLE ai_analyses (
    id                  BIGSERIAL PRIMARY KEY,
    analysis_type       VARCHAR(100) NOT NULL,  -- 'impact_score', 'semantic_drift', 'test_generation'
    pact_version_id     BIGINT REFERENCES pact_versions(id),
    provider_version_id BIGINT REFERENCES versions(id),
    result              TEXT NOT NULL,           -- JSON result payload
    risk_score          NUMERIC(5,2),
    model_version       VARCHAR(100),
    created_at          TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### Key Views (The Matrix)

```sql
-- The "matrix" view: every consumer-provider version pair with verification status
CREATE VIEW matrix AS
SELECT
    pp.id                   AS pact_publication_id,
    c.id                    AS consumer_id,
    c.name                  AS consumer_name,
    cv.id                   AS consumer_version_id,
    cv.number               AS consumer_version_number,
    p.id                    AS provider_id,
    p.name                  AS provider_name,
    v.id                    AS verification_id,
    pv2.id                  AS provider_version_id,
    pv2.number              AS provider_version_number,
    v.success               AS verification_success,
    v.execution_date        AS verified_at
FROM pact_publications pp
JOIN versions cv           ON pp.consumer_version_id = cv.id
JOIN pacticipants c        ON cv.pacticipant_id = c.id
JOIN pacticipants p        ON pp.provider_id = p.id
JOIN pact_versions pv      ON pp.pact_version_id = pv.id
LEFT JOIN verifications v  ON v.pact_version_id = pv.id
LEFT JOIN versions pv2     ON v.provider_version_id = pv2.id;
```

---

## Pros and Cons

### Pros

- **Proven at scale.** The Pact Broker has run this general shape of schema in production for years across thousands of organisations. The pattern is battle-tested.
- **Strong referential integrity.** Foreign keys prevent orphaned records and enforce valid relationships between consumers, providers, versions, and contracts.
- **Powerful querying.** The "matrix" — the core query for `can-i-deploy` — is a standard SQL join that PostgreSQL optimizes well. Complex queries like "find all consumers of provider X that are deployed to production" are straightforward.
- **Content deduplication.** SHA-based deduplication of contract content (pact_versions) dramatically reduces storage for CI builds that republish identical contracts.
- **Mature tooling.** PostgreSQL backup, replication, monitoring, and migration tooling is the most mature in the industry.
- **Indexing flexibility.** GIN indexes on JSONB columns (for test_results, headers), B-tree indexes on foreign keys, and partial indexes on deployed_versions provide precise query optimization.

### Cons

- **Schema rigidity.** Adding support for a new protocol (e.g., WebSocket contracts) requires a migration. The schema must evolve with every new contract type or metadata field.
- **Large contract content in rows.** Storing full contract JSON as TEXT in pact_versions can lead to table bloat and TOAST overhead for large contracts. Contracts with hundreds of interactions can exceed several hundred KB.
- **Graph queries are expensive.** Answering "what is the transitive impact of changing service A?" requires recursive CTEs or multiple joins, which are slower than native graph databases.
- **Horizontal scaling limits.** PostgreSQL scales vertically well but horizontal sharding is complex. Very large installations (10,000+ services, millions of verifications) may hit limits.
- **Schema migrations during rolling deployments.** Adding columns or modifying tables requires careful migration planning to avoid downtime, especially under heavy write load.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ (JSONB, partial indexes, generated columns) |
| ORM / Query Builder | Sequel (Ruby), SQLAlchemy (Python), or Drizzle ORM (TypeScript) |
| Migrations | Flyway or golang-migrate for language-agnostic migration management |
| Connection pooling | PgBouncer in transaction mode for high-concurrency broker deployments |
| Full-text search | PostgreSQL tsvector for searching contract content and pacticipant names |
| Caching | Redis for hot-path queries (latest pact for a given integration, can-i-deploy results) |

---

## Migration and Scaling Considerations

### Initial Deployment
- Start with a single PostgreSQL instance. The Pact Broker itself runs on a single PostgreSQL database in production for most organisations.
- Use connection pooling (PgBouncer) from day one to handle CI/CD burst traffic during peak build times.

### Growth Path
- **Read replicas.** As read-heavy queries (matrix, can-i-deploy, dashboard) grow, add PostgreSQL streaming replicas and route read traffic to them.
- **Partitioning.** Partition verifications and webhook_executions by date (range partitioning) to keep query performance stable as historical data accumulates.
- **Archival.** Move old verifications and webhook executions to cold storage after a retention period (e.g., 90 days). The matrix view only needs recent verifications for deployment gating.
- **Content externalization.** If contract content becomes very large, move contract bodies to object storage (S3) and store only the SHA and a URL in pact_versions.

### Data Migration from Pact Broker
- The schema is designed to be compatible with the Pact Broker's data model, so migration scripts can map pacticipants, versions, pacts, and verifications directly. The main additions (provider_contracts, environments, ai_analyses) are new tables that do not conflict with the existing Pact Broker schema.
