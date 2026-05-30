# Data Model Suggestion 4: Graph-Based (Neo4j) for API Dependency Mapping

> Project: API Contract Testing (Candidate #299)
> Approach: Graph database (Neo4j) as the primary model for contract network topology, impact analysis, and deployment safety, with PostgreSQL for content storage

---

## Summary

A graph-native architecture where the contract network — services, versions, contracts, verifications, environments, and their relationships — is modeled as a property graph in Neo4j. This approach treats the service dependency graph as the central data structure rather than an afterthought, enabling native graph traversal for the queries that matter most in contract testing: transitive impact analysis ("if I change this provider, which consumers across the entire graph are affected?"), deployment safety checks across multi-hop dependencies, cycle detection, critical path identification, and contract network visualization.

The contract testing domain is fundamentally a graph problem: services are nodes, contracts are directed edges, verifications annotate those edges, and deployments position version-nodes in environment-nodes. The Pact Broker's "matrix" is a flattened projection of this graph. This approach models the graph natively rather than reconstructing it from relational joins.

PostgreSQL serves as a companion store for large contract content blobs and immutable verification result payloads, keeping the graph database focused on topology and relationships.

---

## Key Entities and Relationships

### Graph Model Overview

```
Node Types:
  (:Service)            -- a microservice or API
  (:Version)            -- a specific version of a service
  (:Contract)           -- a deduplicated contract document (by SHA)
  (:ProviderSpec)       -- a provider-side API specification
  (:Verification)       -- a verification execution record
  (:Environment)        -- a deployment environment
  (:Webhook)            -- a webhook subscription
  (:AIAnalysis)         -- an AI analysis result

Relationship Types:
  (:Service)-[:HAS_VERSION]->(:Version)
  (:Version)-[:TAGGED {name}]->(:Version)           -- self-ref tag
  (:Version)-[:PUBLISHED]->(:Contract)              -- consumer published this contract
  (:Version)-[:UPLOADED_SPEC]->(:ProviderSpec)       -- provider uploaded this spec
  (:Contract)-[:TARGETS]->(:Service)                 -- contract targets this provider
  (:Verification)-[:VERIFIES]->(:Contract)           -- verification checks this contract
  (:Verification)-[:BY_VERSION]->(:Version)          -- provider version that ran verification
  (:Version)-[:DEPLOYED_TO]->(:Environment)          -- currently deployed
  (:Service)-[:CONSUMES]->(:Service)                 -- derived: consumer-provider relationship
  (:Service)-[:DEPENDS_ON]->(:Service)               -- derived: transitive dependency
  (:Webhook)-[:WATCHES]->(:Service)                  -- webhook monitors this service
  (:AIAnalysis)-[:ANALYZES]->(:Contract)             -- AI analysis of a contract
  (:AIAnalysis)-[:IMPACTS]->(:Service)               -- AI-identified impacted service
```

### Graph Schema (Cypher)

```cypher
// ============================================================
// Node definitions with property constraints
// ============================================================

// Service nodes
CREATE CONSTRAINT service_name_unique FOR (s:Service) REQUIRE s.name IS UNIQUE;

// Version nodes
CREATE CONSTRAINT version_unique FOR (v:Version) 
  REQUIRE (v.service_name, v.number) IS UNIQUE;

// Contract nodes (deduplicated by content SHA)
CREATE CONSTRAINT contract_sha_unique FOR (c:Contract) REQUIRE c.sha IS UNIQUE;

// Environment nodes
CREATE CONSTRAINT env_name_unique FOR (e:Environment) REQUIRE e.name IS UNIQUE;

// Indexes for common query patterns
CREATE INDEX version_order FOR (v:Version) ON (v.service_name, v.order);
CREATE INDEX verification_date FOR (vr:Verification) ON (vr.executed_at);
CREATE INDEX contract_protocol FOR (c:Contract) ON (c.protocol);
CREATE INDEX analysis_type FOR (a:AIAnalysis) ON (a.analysis_type);

// ============================================================
// Example data creation
// ============================================================

// Register services
CREATE (order:Service {
    name: 'order-service', 
    display_name: 'Order Service',
    repository_url: 'https://github.com/acme/order-service',
    main_branch: 'main',
    created_at: datetime()
})

CREATE (payment:Service {
    name: 'payment-api', 
    display_name: 'Payment API',
    repository_url: 'https://github.com/acme/payment-api',
    main_branch: 'main',
    created_at: datetime()
})

// Create versions
CREATE (ov1:Version {
    service_name: 'order-service',
    number: 'abc123',
    order: 1,
    branch: 'main',
    tags: ['prod'],
    created_at: datetime()
})

// Publish a contract
CREATE (c1:Contract {
    sha: 'e3b0c44298fc1c149afbf4c8996fb924',
    protocol: 'http',
    specification: 'pact_v4',
    interaction_count: 3,
    content_ref: 'pg://contracts/e3b0c44298fc1c149afbf4c8996fb924',
    created_at: datetime()
})

// Wire up relationships
CREATE (order)-[:HAS_VERSION]->(ov1)
CREATE (ov1)-[:PUBLISHED {revision: 1, published_at: datetime()}]->(c1)
CREATE (c1)-[:TARGETS]->(payment)

// Derive the service-level dependency
MERGE (order)-[:CONSUMES {
    protocol: 'http',
    first_contract_at: datetime(),
    latest_contract_at: datetime()
}]->(payment)
```

### Key Query Patterns (Cypher)

```cypher
// ============================================================
// 1. can-i-deploy: Is it safe to deploy version X to environment Y?
// ============================================================
// Check that every consumer contract published by this version
// has been successfully verified by the provider version 
// currently deployed to the target environment.

MATCH (v:Version {service_name: $service, number: $version})
      -[:PUBLISHED]->(c:Contract)-[:TARGETS]->(provider:Service)
      <-[:HAS_VERSION]-(provider)
      -[:HAS_VERSION]->(pv:Version)-[:DEPLOYED_TO]->(env:Environment {name: $environment})
OPTIONAL MATCH (vr:Verification)-[:VERIFIES]->(c),
               (vr)-[:BY_VERSION]->(pv)
WHERE vr.success = true
RETURN provider.name AS provider,
       c.sha AS contract,
       pv.number AS deployed_provider_version,
       vr IS NOT NULL AS verified,
       vr.success AS success

// ============================================================
// 2. Transitive impact analysis: What breaks if I change provider X?
// ============================================================
// Traverse the full dependency graph to find all directly and 
// transitively affected services.

MATCH path = (changed:Service {name: $provider})<-[:CONSUMES*1..10]-(affected:Service)
RETURN affected.name AS affected_service,
       length(path) AS dependency_depth,
       [n IN nodes(path) | n.name] AS dependency_chain
ORDER BY dependency_depth

// ============================================================
// 3. Contract network visualization
// ============================================================
// Return the full service dependency graph with contract metadata.

MATCH (consumer:Service)-[r:CONSUMES]->(provider:Service)
RETURN consumer.name AS consumer,
       provider.name AS provider,
       r.protocol AS protocol,
       r.latest_contract_at AS last_contract

// ============================================================
// 4. Cycle detection: Find circular dependencies
// ============================================================

MATCH cycle = (s:Service)-[:CONSUMES*2..]->(s)
RETURN [n IN nodes(cycle) | n.name] AS cycle_services,
       length(cycle) AS cycle_length

// ============================================================
// 5. Critical node identification: Which service, if down, breaks the most?
// ============================================================

MATCH (s:Service)<-[:CONSUMES]-(consumer:Service)
WITH s, count(DISTINCT consumer) AS direct_consumers
MATCH path = (s)<-[:CONSUMES*1..10]-(transitive:Service)
WITH s, direct_consumers, count(DISTINCT transitive) AS total_dependents
RETURN s.name AS service,
       direct_consumers,
       total_dependents
ORDER BY total_dependents DESC
LIMIT 10

// ============================================================
// 6. Deployment status across environments
// ============================================================

MATCH (s:Service)-[:HAS_VERSION]->(v:Version)-[:DEPLOYED_TO]->(e:Environment)
RETURN s.name AS service,
       v.number AS version,
       e.name AS environment,
       v.tags AS tags
ORDER BY s.name, e.name

// ============================================================
// 7. AI impact scoring: Find high-risk provider changes
// ============================================================

MATCH (a:AIAnalysis {analysis_type: 'impact_score'})-[:IMPACTS]->(affected:Service)
WHERE a.risk_score > 0.7
RETURN a.provider_name AS changed_provider,
       a.risk_score,
       collect(affected.name) AS high_risk_consumers,
       a.created_at
ORDER BY a.risk_score DESC

// ============================================================
// 8. Find all unverified contracts for services deployed to production
// ============================================================

MATCH (consumer:Service)-[:HAS_VERSION]->(cv:Version)-[:DEPLOYED_TO]->(:Environment {name: 'production'})
MATCH (cv)-[:PUBLISHED]->(c:Contract)-[:TARGETS]->(provider:Service)
WHERE NOT EXISTS {
    MATCH (vr:Verification)-[:VERIFIES]->(c) WHERE vr.success = true
}
RETURN consumer.name AS consumer,
       provider.name AS provider,
       c.sha AS unverified_contract,
       cv.number AS consumer_version
```

### PostgreSQL Companion Store

```sql
-- Large contract content stored in PostgreSQL, referenced by SHA from Neo4j
CREATE TABLE contract_content (
    sha             VARCHAR(64) PRIMARY KEY,
    content         TEXT NOT NULL,
    content_type    VARCHAR(100) NOT NULL,
    specification   VARCHAR(50) NOT NULL,
    protocol        VARCHAR(50) NOT NULL,
    byte_size       INTEGER NOT NULL,
    stored_at       TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Full verification result payloads
CREATE TABLE verification_results (
    id                  BIGSERIAL PRIMARY KEY,
    neo4j_verification_id VARCHAR(255) NOT NULL UNIQUE,
    test_results        JSONB NOT NULL,
    interaction_results JSONB NOT NULL DEFAULT '[]',
    execution_log       TEXT,
    stored_at           TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Webhook execution history (append-heavy, partitioned by month)
CREATE TABLE webhook_executions (
    id              BIGSERIAL PRIMARY KEY,
    webhook_name    VARCHAR(255) NOT NULL,
    request         JSONB NOT NULL,
    response        JSONB,
    success         BOOLEAN NOT NULL,
    executed_at     TIMESTAMP NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (executed_at);

-- AI analysis detailed results
CREATE TABLE ai_analysis_details (
    id              BIGSERIAL PRIMARY KEY,
    neo4j_analysis_id VARCHAR(255) NOT NULL UNIQUE,
    analysis_type   VARCHAR(100) NOT NULL,
    full_results    JSONB NOT NULL,
    model_version   VARCHAR(100),
    stored_at       TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Pros and Cons

### Pros

- **Native graph traversal for impact analysis.** The highest-value AI feature in this project — cross-service deployment impact scoring — is a graph traversal problem. Neo4j handles multi-hop dependency chains in milliseconds, where a relational database would require expensive recursive CTEs.
- **can-i-deploy as a graph query.** The deployment safety check naturally maps to a graph pattern match: "find all contracts published by this version, check that the target providers' currently-deployed versions have successful verifications." This is a single Cypher query rather than a multi-join SQL query.
- **Contract network visualization is free.** The graph IS the visualization data model. Neo4j's built-in browser and Bloom tool render the service dependency graph without any application-side transformation.
- **Cycle detection and anti-pattern identification.** Detecting circular dependencies, hub-and-spoke architectures, and excessively deep dependency chains are native graph algorithms. These are computationally expensive in relational databases.
- **Critical path analysis.** Graph centrality algorithms (PageRank, betweenness centrality) identify which services are the most critical in the network — information that directly feeds the AI deployment risk scoring system.
- **Natural fit for the AI subsystem.** The AI impact analysis feature needs to traverse the contract graph, identify affected consumers, score risk based on dependency depth and fan-out, and annotate the graph with results. A graph database makes the AI's input (the dependency graph) and output (impact annotations) native data structures.
- **Relationship-first modeling.** In contract testing, the relationships (who consumes whom, which version verified which contract, what is deployed where) are more important than the entities themselves. A graph database puts relationships first.

### Cons

- **Operational complexity of two databases.** Running both Neo4j and PostgreSQL adds operational overhead: two backup strategies, two monitoring stacks, two sets of connection management, two failure modes.
- **Neo4j licensing.** Neo4j Community Edition is free (GPLv3) but lacks clustering, role-based access control, and hot backups. Neo4j Enterprise (required for production HA) requires a commercial licence. Alternatives like Memgraph (BSL) or Apache AGE (PostgreSQL extension) exist but have smaller ecosystems.
- **Transaction coordination.** Writes that must be atomic across Neo4j (graph relationships) and PostgreSQL (contract content) require application-level coordination or saga patterns. There is no native distributed transaction between Neo4j and PostgreSQL.
- **Limited ecosystem compared to PostgreSQL.** Neo4j has fewer ORMs, fewer hosting options, and a smaller pool of engineers with Cypher expertise compared to SQL/PostgreSQL.
- **Write throughput.** Neo4j's write throughput for high-concurrency scenarios (hundreds of CI builds publishing contracts simultaneously) is lower than PostgreSQL's. Graph databases are optimized for read-heavy, relationship-traversal workloads.
- **No native JSONB-style querying.** While Neo4j supports map properties, it lacks PostgreSQL's GIN-indexed JSONB containment queries. Querying into contract interaction details requires application-side logic or full-text search.
- **Migration complexity.** Migrating from an existing Pact Broker (PostgreSQL) to a Neo4j-based system requires a complete data transformation from relational rows to graph nodes and relationships.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Graph database | Neo4j 5.x (Enterprise for production HA) or Memgraph (alternative, Bolt-compatible) |
| Companion RDBMS | PostgreSQL 16+ for content storage and webhook history |
| Graph query language | Cypher (Neo4j native); consider GQL (ISO/IEC 39075) for future portability |
| Application driver | Official Neo4j drivers (JavaScript, Python, Java, Go) |
| Graph algorithms | Neo4j Graph Data Science (GDS) library for centrality, community detection, pathfinding |
| Visualization | Neo4j Bloom or custom D3.js/vis.js graph rendering from Cypher query results |
| Alternative: single-DB | Apache AGE extension for PostgreSQL (adds Cypher/openCypher on top of PostgreSQL, avoiding the two-database problem, but with less mature graph algorithm support) |

### Apache AGE Alternative

If the operational cost of two databases is unacceptable, Apache AGE provides graph query capabilities as a PostgreSQL extension:

```sql
-- Apache AGE: same graph queries, single PostgreSQL database
SELECT * FROM cypher('contract_graph', $$
    MATCH (changed:Service {name: 'payment-api'})<-[:CONSUMES*1..10]-(affected:Service)
    RETURN affected.name AS affected_service, length(path) AS depth
$$) AS (affected_service agtype, depth agtype);
```

This trades Neo4j's mature graph algorithms (GDS library) for operational simplicity (single PostgreSQL database with graph capabilities bolted on).

---

## Migration and Scaling Considerations

### Initial Deployment
- Deploy Neo4j Community Edition (single instance) alongside PostgreSQL. The graph handles topology; PostgreSQL handles content and history.
- For small installations (<100 services), Apache AGE on PostgreSQL may be sufficient and avoids the second database entirely.

### Growth Path (100s of services)
- **Neo4j causal clustering.** Move to Neo4j Enterprise with a 3-node causal cluster for high availability and read replicas.
- **Graph algorithm workloads.** Run Neo4j GDS algorithms (PageRank for critical service identification, Louvain for service community detection) as batch jobs on a read replica, not the primary.
- **Content externalization.** Move large contract content from PostgreSQL to S3. PostgreSQL stores only the SHA and metadata.

### Growth Path (1000s of services)
- **Graph sharding.** Neo4j Fabric (Enterprise) supports federated queries across multiple graph databases. Shard by organizational unit or business domain if the single-graph approach hits limits.
- **Materialized graph projections.** Pre-compute and cache common subgraphs (e.g., the production dependency tree) in memory using Neo4j GDS named graphs.
- **Event-driven graph updates.** Use Kafka to stream contract publication and verification events to the graph database, decoupling the API write path from graph updates.

### Migration from Pact Broker
- Extract pacticipants as `:Service` nodes, versions as `:Version` nodes, pact_versions as `:Contract` nodes.
- Create `:PUBLISHED` relationships from consumer versions to contracts, `:TARGETS` relationships from contracts to provider services, `:VERIFIES` relationships from verifications to contracts.
- Derive `:CONSUMES` relationships by aggregating contract publication data.
- Large contract content stays in PostgreSQL; the graph stores only SHAs and metadata.
- The migration can be scripted as a one-time ETL job using the Neo4j APOC import procedures or a custom script reading the Pact Broker PostgreSQL database and writing to Neo4j via the Bolt driver.
