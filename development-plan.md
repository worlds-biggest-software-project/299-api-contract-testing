# API Contract Testing — Phased Development Plan

> Project: 299-api-contract-testing · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four data-model suggestions. It adopts **data-model-suggestion-3 (Hybrid Relational + JSONB on PostgreSQL)** as the broker's persistence model, because contract testing spans multiple protocols (HTTP, gRPC, GraphQL, Kafka) with fundamentally different interaction shapes, and JSONB lets a stable relational envelope hold variable, protocol-specific payloads without per-protocol migrations.

The product is an **AI-native, open-source consumer-driven contract testing framework and broker**. It has three deliverable surfaces:

1. **Broker** — a server (REST/HAL API + web dashboard) that stores, versions, and gates contracts, exposing `can-i-deploy` and webhooks.
2. **CLI** — `actc` (API Contract Testing CLI), the primary CI/CD entry point: publish, verify, can-i-deploy, record-deployment, AI commands.
3. **Language SDKs** — consumer mock + provider verifier libraries for JavaScript/Node, Python, Java/JVM, and Go (MVP), producing **Pact Specification v4** JSON contract files.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Broker language | **TypeScript (Node.js 22 LTS)** | The broker is an API + dashboard + webhook engine — I/O-bound, not CPU-bound. TypeScript shares types between the broker API, the dashboard, and the JS SDK, and has first-class JSON Schema / OpenAPI tooling. Pact-spec v4 contracts are JSON, so a JSON-native runtime is the natural fit. |
| Broker API framework | **Fastify 5** | Fastest mature Node framework; native JSON Schema validation per route (we validate every contract on publish); built-in serialisation; first-class OpenAPI generation via `@fastify/swagger`. |
| Broker ORM / query | **Drizzle ORM** | Type-safe SQL with explicit JSONB column support and zero runtime magic; migrations are plain SQL files we control (matches the hybrid model's reliance on JSONB + GIN indexes that ORMs often hide). |
| Database | **PostgreSQL 16** | The hybrid model needs JSONB, GIN indexes, partial indexes, and generated columns. PG16 has all of these and is the operationally familiar choice for self-hosted teams. SQLite is offered only as a zero-ops dev/test fallback via Drizzle's dialect switch. |
| Cache / queue | **Redis 7** | Caches hot `can-i-deploy` results and the matrix; backs the webhook + AI job queue via **BullMQ** (async, retryable, long-running LLM calls must not block the request thread). |
| Job queue library | **BullMQ** | Durable, Redis-backed, supports retries/backoff/rate-limiting — required for webhook delivery and AI analysis which call external systems. |
| Dashboard | **React 19 + Vite + TanStack Query**, **D3** for the contract network graph | The contract network visualisation is a force-directed graph; D3 is the standard. TanStack Query matches the HAL/REST API. Served as static assets by the broker (single deployable). |
| CLI language | **Go** | Single static binary, no runtime to install on CI agents, trivial cross-compilation (Linux/macOS/Windows, amd64/arm64). The CLI is the most-distributed artefact and must be dependency-free. Uses **Cobra** for commands and **Viper** for config. |
| LLM access | **Vercel AI SDK (`ai`)** with provider routing (Anthropic Claude default, OpenAI/local fallback) | Provider-agnostic so self-hosters can point at any model or a local one; structured-output (`generateObject` + Zod) gives us validated JSON for generated contracts, drift reports, and impact scores. |
| Contract spec | **Pact Specification v4** (JSON) | The open, versioned interchange format every Pact SDK already produces; using it grants instant compatibility with the existing Pact ecosystem and broker clients. |
| Provider-spec formats | **OpenAPI 3.1 / 3.2**, **AsyncAPI 3.0**, **Protobuf v3**, **GraphQL SDL** | For bi-directional contract testing (BDCT) and multi-protocol support per features.md v1.1. |
| Schema validation | **Ajv** (JSON Schema 2020-12) | OpenAPI 3.1 aligns with JSON Schema 2020-12; Ajv is the fastest compliant validator and powers both contract validation and BDCT comparison. |
| Output formats | **JUnit XML**, **JSON**, **SARIF 2.1.0** (for AI semantic-drift findings) | JUnit XML and JSON are CI table-stakes; SARIF lets drift/security findings surface in GitHub code-scanning UIs. |
| AI agent surface | **MCP server** (`@modelcontextprotocol/sdk`) | Exposes validate/generate/can-i-deploy to AI coding agents (Claude Code etc.), matching the emerging standard Specmatic pioneered. |
| Auth | **Bearer API tokens** (broker), optional **OIDC** for dashboard SSO | Pact Broker compatibility (token auth); OIDC for enterprise dashboard login. Provider verification supports OAuth2/Bearer injection (RFC 6749) when calling the provider under test. |
| Containerisation | **Docker** + **docker-compose** (broker+PG+Redis) and a **Helm chart** | Self-hosted is the primary deployment mode (README). Compose for dev/small installs, Helm for Kubernetes. |
| Broker testing | **Vitest** (unit/integration), **Supertest** (HTTP), **Testcontainers** (real PG/Redis), **Playwright** (dashboard e2e) | Standard, fast TS toolchain; Testcontainers gives real-DB integration tests in CI. |
| CLI testing | **Go `testing`** + **testify**, golden-file fixtures | Standard Go testing; golden files for machine-readable output stability. |
| SDK testing | Native per-language (Vitest, pytest, JUnit 5, Go test) + a **shared cross-language conformance suite** | A language-agnostic fixture suite asserts every SDK emits identical Pact v4 JSON for the same interaction. |
| Lint / format / types | Broker: ESLint + Prettier + `tsc --strict`. CLI: `golangci-lint` + `gofmt`. | Standard per ecosystem; CI enforces all three. |
| Package managers | `pnpm` (broker/SDK-JS), `go mod` (CLI), `uv`/pip (SDK-Py), Gradle (SDK-JVM) | Ecosystem standards. |
| Monorepo tooling | **pnpm workspaces + Turborepo** for the TS packages; CLI and non-JS SDKs live in sibling top-level dirs | Shared TS types (Pact v4 schema) across broker, dashboard, JS SDK, MCP server. |

### Project Structure

```
api-contract-testing/
├── README.md
├── LICENSE                          # Apache-2.0
├── docker-compose.yml               # broker + postgres + redis
├── turbo.json
├── pnpm-workspace.yaml
├── package.json
│
├── packages/                        # TypeScript monorepo
│   ├── pact-spec/                   # Pact v4 types + JSON Schema + matcher defs (shared)
│   │   ├── src/
│   │   │   ├── schema.ts            # Zod + JSON Schema for Pact v4
│   │   │   ├── matchers.ts          # matcher type definitions
│   │   │   └── index.ts
│   │   └── tests/
│   │
│   ├── broker/                      # Fastify broker server
│   │   ├── src/
│   │   │   ├── server.ts            # app bootstrap
│   │   │   ├── config.ts            # env/config loading + validation
│   │   │   ├── db/
│   │   │   │   ├── schema.ts        # Drizzle schema (hybrid relational + JSONB)
│   │   │   │   ├── migrations/      # SQL migration files
│   │   │   │   └── client.ts
│   │   │   ├── routes/
│   │   │   │   ├── pacticipants.ts
│   │   │   │   ├── versions.ts
│   │   │   │   ├── pacts.ts         # publish/retrieve contracts
│   │   │   │   ├── verifications.ts
│   │   │   │   ├── deployments.ts   # record-deployment, environments
│   │   │   │   ├── can-i-deploy.ts
│   │   │   │   ├── provider-contracts.ts  # BDCT specs
│   │   │   │   ├── webhooks.ts
│   │   │   │   ├── matrix.ts
│   │   │   │   └── ai.ts            # AI analysis endpoints
│   │   │   ├── domain/
│   │   │   │   ├── matrix.ts        # can-i-deploy resolution logic
│   │   │   │   ├── dedup.ts         # SHA-256 content dedup
│   │   │   │   ├── bdct.ts          # bi-directional comparison engine
│   │   │   │   └── selectors.ts     # version selectors (latest, tag, branch)
│   │   │   ├── jobs/
│   │   │   │   ├── queue.ts         # BullMQ setup
│   │   │   │   ├── webhook-worker.ts
│   │   │   │   └── ai-worker.ts
│   │   │   ├── ai/
│   │   │   │   ├── client.ts        # AI SDK provider routing
│   │   │   │   ├── generate-contract.ts
│   │   │   │   ├── semantic-drift.ts
│   │   │   │   └── impact-analysis.ts
│   │   │   ├── auth/
│   │   │   └── observability/
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/         # Testcontainers
│   │   │   └── fixtures/
│   │   └── Dockerfile
│   │
│   ├── dashboard/                   # React + Vite SPA (served by broker)
│   │   ├── src/
│   │   │   ├── pages/
│   │   │   ├── components/network-graph/   # D3 force graph
│   │   │   └── api/
│   │   └── tests/                   # Playwright e2e
│   │
│   ├── sdk-js/                      # JavaScript/Node SDK (consumer + provider)
│   │   ├── src/
│   │   │   ├── consumer/            # mock provider + interaction builder
│   │   │   ├── provider/            # verifier
│   │   │   └── matchers/
│   │   └── tests/
│   │
│   └── mcp-server/                  # MCP server exposing broker capabilities
│       └── src/
│
├── cli/                             # Go CLI (actc)
│   ├── cmd/actc/
│   ├── internal/
│   │   ├── client/                  # broker REST client
│   │   ├── commands/                # publish, verify, can-i-deploy, ...
│   │   ├── output/                  # junit, json, sarif formatters
│   │   └── config/
│   ├── go.mod
│   └── tests/
│
├── sdk-python/                      # Python SDK
│   ├── src/actc/
│   └── tests/
│
├── sdk-jvm/                         # Java/JVM SDK
│   ├── src/main/java/
│   └── src/test/java/
│
├── sdk-go/                          # Go SDK
│   ├── consumer/
│   ├── provider/
│   └── matchers/
│
├── conformance/                     # cross-language SDK conformance fixtures
│   ├── cases/                       # input specs + expected pact JSON
│   └── runner/
│
├── deploy/
│   ├── helm/
│   └── k8s/
│
└── docs/
```

---

## Phase 1: Foundation — Pact v4 Model, Repo, and Broker Skeleton

### Purpose
Establish the monorepo, the canonical Pact Specification v4 data model shared by every component, and a bootable but near-empty broker server with config, database connectivity, migrations, health checks, and CI. Nothing in later phases can be built without an agreed contract schema and a running server. This phase is foundational and small.

### Tasks

#### 1.1 — Monorepo scaffold and CI
**What**: Stand up the pnpm/Turborepo workspace, the Go CLI module, lint/format/type tooling, and a CI pipeline.

**Design**:
- `pnpm-workspace.yaml` includes `packages/*`. `turbo.json` defines `build`, `lint`, `typecheck`, `test` pipelines with dependency-aware caching.
- Root `package.json` scripts: `build`, `lint`, `test`, `typecheck`.
- ESLint flat config + Prettier + a shared `tsconfig.base.json` with `"strict": true`, `"noUncheckedIndexedAccess": true`.
- CLI: `cli/go.mod` (module `github.com/.../actc`), `golangci-lint` config.
- CI (GitHub Actions) jobs: `ts-ci` (install, lint, typecheck, test), `go-ci` (build, vet, golangci-lint, test). Matrix on Node 22 and Go 1.23.
- `LICENSE` = Apache-2.0 (per features.md legal summary — permissive, ecosystem-compatible).

**Testing**:
- `CI: pnpm install + turbo build → exit 0` on a clean checkout.
- `CI: go build ./... in cli/ → exit 0`.
- `Unit: a trivial placeholder test per package` to confirm the test runner is wired.

#### 1.2 — `pact-spec` package: Pact v4 schema, types, matchers
**What**: A shared TypeScript package defining Pact Specification v4 as Zod schemas, derived TS types, a compiled JSON Schema, and the matcher vocabulary.

**Design**:
- Model the four Pact v4 interaction kinds: `Synchronous/HTTP`, `Asynchronous/Messages`, `Synchronous/Messages`, and `V4/Plugin`.
- Core types (abbreviated):
```ts
export interface PactFileV4 {
  consumer: { name: string };
  provider: { name: string };
  interactions: InteractionV4[];
  metadata: {
    pactSpecification: { version: "4.0" };
    actc?: { sdk: string; sdkVersion: string };
  };
}

export type InteractionV4 =
  | HttpInteractionV4
  | AsyncMessageInteractionV4
  | SyncMessageInteractionV4;

export interface HttpInteractionV4 {
  type: "Synchronous/HTTP";
  key: string;                 // stable id for the interaction
  description: string;
  providerStates?: ProviderState[];
  pending?: boolean;
  request: HttpRequestV4;
  response: HttpResponseV4;
  comments?: Record<string, unknown>;
}

export interface HttpRequestV4 {
  method: string;
  path: string;
  query?: Record<string, string[]>;
  headers?: Record<string, string[]>;
  body?: BodyV4;
  matchingRules?: MatchingRules;
  generators?: Generators;
}

export interface MatchingRules {
  path?: MatchingRuleCategory;
  query?: Record<string, MatchingRuleCategory>;
  header?: Record<string, MatchingRuleCategory>;
  body?: Record<string, MatchingRuleCategory>; // keyed by JSONPath
}

export type Matcher =
  | { match: "type"; min?: number; max?: number }
  | { match: "regex"; regex: string }
  | { match: "datetime"; format: string }
  | { match: "include"; value: string }
  | { match: "equality" }
  | { match: "values" }                       // array-each-like / values
  | { match: "number" | "integer" | "decimal" | "boolean" | "null" };

export interface ProviderState { name: string; params?: Record<string, unknown>; }
```
- Export a `validatePactFile(json: unknown): { ok: true; value: PactFileV4 } | { ok: false; errors: string[] }` using the compiled Ajv validator.
- Export `interactionKey(interaction): string` — deterministic SHA-1 of normalised description+request shape, used by SDKs to dedupe.
- Build step compiles Zod → JSON Schema (via `zod-to-json-schema`) and emits `pact-v4.schema.json` for the broker and CLI.

**Testing**:
- `Unit: minimal valid HTTP pact → validatePactFile ok=true`.
- `Unit: pact missing metadata.pactSpecification → ok=false, error mentions "pactSpecification"`.
- `Unit: unknown matcher.match value → ok=false`.
- `Fixture: load 5 real Pact v4 files exported by pact-js → all validate ok`.
- `Unit: interactionKey is stable across header/query reordering` (same key for reordered equivalents).

#### 1.3 — Broker config, server skeleton, health, OpenAPI
**What**: A Fastify app that boots from validated config, connects to PostgreSQL and Redis, serves `/health` and an auto-generated OpenAPI spec, and nothing else.

**Design**:
- `config.ts`: load + validate via Zod. Env vars (defaults):
  - `ACTC_DATABASE_URL` (required), `ACTC_REDIS_URL` (default `redis://localhost:6379`), `ACTC_PORT` (8080), `ACTC_LOG_LEVEL` (`info`), `ACTC_AI_PROVIDER` (`anthropic`), `ACTC_AI_API_KEY` (optional — AI features disabled if absent), `ACTC_AUTH_TOKENS` (comma-separated bearer tokens; if empty, auth disabled in dev).
- Fastify plugins: `@fastify/swagger` + `@fastify/swagger-ui` at `/api-docs`; `@fastify/sensible`; structured logging (pino).
- `GET /health` → `{ status: "ok", db: "up"|"down", redis: "up"|"down", version }`. Returns 200 only if db is up.
- Global error handler maps domain errors to RFC 9457 problem+json.

**Testing**:
- `Unit: config with missing ACTC_DATABASE_URL → throws with field name`.
- `Integration (Testcontainers): GET /health with live PG → 200, db:"up"`.
- `Integration: GET /health with PG down → 503, db:"down"`.
- `Integration: GET /api-docs/json → valid OpenAPI 3.1 document`.

#### 1.4 — Database schema and migrations (hybrid relational + JSONB)
**What**: The full broker schema from data-model-suggestion-3, as Drizzle definitions plus SQL migrations.

**Design** (core tables; JSONB columns marked):
```sql
CREATE TABLE services (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL UNIQUE,
  display_name VARCHAR(255),
  repository_url VARCHAR(1024),
  main_branch VARCHAR(255),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE versions (
  id BIGSERIAL PRIMARY KEY,
  service_id BIGINT NOT NULL REFERENCES services(id),
  number VARCHAR(255) NOT NULL,          -- git SHA or semver
  "order" INTEGER NOT NULL,
  branch VARCHAR(255),
  build_url VARCHAR(1024),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (service_id, number)
);
CREATE INDEX idx_versions_service_order ON versions (service_id, "order" DESC);

CREATE TABLE tags (
  id BIGSERIAL PRIMARY KEY,
  version_id BIGINT NOT NULL REFERENCES versions(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (version_id, name)
);

-- deduplicated contract content; interactions stored as JSONB
CREATE TABLE contract_versions (
  id BIGSERIAL PRIMARY KEY,
  consumer_id BIGINT NOT NULL REFERENCES services(id),
  provider_id BIGINT NOT NULL REFERENCES services(id),
  sha VARCHAR(64) NOT NULL UNIQUE,        -- SHA-256 of canonical content
  content JSONB NOT NULL,                 -- full Pact v4 file (JSONB)
  specification VARCHAR(50) NOT NULL DEFAULT 'pact_v4',
  protocol VARCHAR(50) NOT NULL DEFAULT 'http',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_contract_content_gin ON contract_versions USING GIN (content jsonb_path_ops);

CREATE TABLE pact_publications (
  id BIGSERIAL PRIMARY KEY,
  consumer_version_id BIGINT NOT NULL REFERENCES versions(id),
  provider_id BIGINT NOT NULL REFERENCES services(id),
  contract_version_id BIGINT NOT NULL REFERENCES contract_versions(id),
  revision_number INTEGER NOT NULL DEFAULT 1,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (consumer_version_id, provider_id, revision_number)
);

CREATE TABLE provider_contracts (        -- BDCT specs
  id BIGSERIAL PRIMARY KEY,
  provider_version_id BIGINT NOT NULL REFERENCES versions(id),
  specification_type VARCHAR(50) NOT NULL,  -- openapi_v3 | asyncapi_v3 | protobuf | graphql_sdl
  content_type VARCHAR(100) NOT NULL,
  content TEXT NOT NULL,
  parsed JSONB,                              -- normalised parse for comparison
  sha VARCHAR(64) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE verifications (
  id BIGSERIAL PRIMARY KEY,
  contract_version_id BIGINT NOT NULL REFERENCES contract_versions(id),
  provider_version_id BIGINT NOT NULL REFERENCES versions(id),
  success BOOLEAN NOT NULL,
  build_url VARCHAR(1024),
  verification_type VARCHAR(50) NOT NULL DEFAULT 'consumer_driven', -- or 'bidirectional'
  test_results JSONB,                        -- per-interaction outcomes
  execution_date TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_verifications_contract ON verifications (contract_version_id);
CREATE INDEX idx_verifications_provider_version ON verifications (provider_version_id);

CREATE TABLE environments (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL UNIQUE,
  display_name VARCHAR(255),
  production BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE deployed_versions (
  id BIGSERIAL PRIMARY KEY,
  version_id BIGINT NOT NULL REFERENCES versions(id),
  environment_id BIGINT NOT NULL REFERENCES environments(id),
  currently_deployed BOOLEAN NOT NULL DEFAULT TRUE,
  deployed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  undeployed_at TIMESTAMPTZ
);
CREATE UNIQUE INDEX idx_deployed_current ON deployed_versions (environment_id, version_id)
  WHERE currently_deployed = TRUE;

CREATE TABLE webhooks (
  id BIGSERIAL PRIMARY KEY,
  consumer_id BIGINT REFERENCES services(id),
  provider_id BIGINT REFERENCES services(id),
  event_type VARCHAR(100) NOT NULL,         -- contract_published | verification_published | ...
  url VARCHAR(2048) NOT NULL,
  method VARCHAR(10) NOT NULL DEFAULT 'POST',
  headers JSONB,
  body_template TEXT,
  secret VARCHAR(255),                       -- HMAC signing secret
  enabled BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_executions (
  id BIGSERIAL PRIMARY KEY,
  webhook_id BIGINT NOT NULL REFERENCES webhooks(id),
  triggered_by_event_id BIGINT,
  request_body TEXT,
  response_status INTEGER,
  response_body TEXT,
  attempt INTEGER NOT NULL DEFAULT 1,
  success BOOLEAN NOT NULL,
  executed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ai_analyses (
  id BIGSERIAL PRIMARY KEY,
  analysis_type VARCHAR(100) NOT NULL,       -- impact_score | semantic_drift | test_generation
  consumer_id BIGINT REFERENCES services(id),
  provider_id BIGINT REFERENCES services(id),
  contract_version_id BIGINT REFERENCES contract_versions(id),
  provider_version_id BIGINT REFERENCES versions(id),
  risk_score NUMERIC(5,2),
  result JSONB NOT NULL,
  model VARCHAR(100),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```
- Migration runner: `drizzle-kit migrate` invoked at boot (guarded by `ACTC_AUTO_MIGRATE`, default true) or via `actc broker migrate`.
- `version.order` is assigned by counting existing versions for the service +1 inside the same transaction that inserts the version.

**Testing**:
- `Integration (Testcontainers): run all migrations on empty PG → 0 errors; expected tables exist`.
- `Integration: insert service + 3 versions → order is 1,2,3`.
- `Integration: duplicate (service_id, number) version → unique violation surfaced as 409`.
- `Integration: GIN index supports jsonb_path query content @> '{"provider":{"name":"x"}}'`.

---

## Phase 2: Consumer & Provider Core (JS SDK) — the Heart of CDC

### Purpose
Build the consumer-driven contract testing engine in the reference SDK (JavaScript/Node): a mock provider that records consumer expectations into a Pact v4 file, a matcher DSL, and a provider verifier that replays those interactions against a real provider. This is the core value proposition — once complete, a developer can write a consumer test and verify a provider locally without the broker. The JS SDK is the reference implementation against which all other SDKs are conformance-tested.

### Tasks

#### 2.1 — Matcher DSL
**What**: A fluent matcher API that produces Pact v4 `matchingRules` + example values.

**Design**:
```ts
export const like = <T>(example: T): Matched<T>;          // type matcher
export const eachLike = <T>(example: T, opts?: {min?: number; max?: number}): Matched<T[]>;
export const regex = (pattern: string|RegExp, example: string): Matched<string>;
export const datetime = (format: string, example: string): Matched<string>;
export const integer = (example?: number): Matched<number>;
export const decimal = (example?: number): Matched<number>;
export const includes = (substr: string, example: string): Matched<string>;
```
- A `Matched<T>` carries `{ __actcMatcher: Matcher; example: T; path?: string }`.
- `serializeBody(value)` walks an object tree, splitting it into `(exampleBody, matchingRules)` keyed by JSONPath (`$.user.id`, `$.items[*].sku`).

**Testing**:
- `Unit: like(42) → matcher {match:"type"}, example 42`.
- `Unit: eachLike({id:like(1)}, {min:2}) → body example has 2 elements; rule at $[*] is {match:"type",min:2} and at $[*].id {match:"type"}`.
- `Unit: regex(/^\d+$/, "10") → {match:"regex", regex:"^\\d+$"}; non-matching example throws at author time`.
- `Unit: nested serializeBody produces correct JSONPath keys`.

#### 2.2 — Consumer mock provider
**What**: An in-process HTTP mock server that the consumer's tests call; it records each configured interaction and asserts the requests it received matched expectations, then writes a Pact v4 file.

**Design**:
```ts
const pact = new PactConsumer({ consumer: "web-app", provider: "user-api" });
pact.addInteraction()
  .given("user 1 exists", { id: 1 })
  .uponReceiving("a request for user 1")
  .withRequest({ method: "GET", path: "/users/1" })
  .willRespondWith({ status: 200, body: { id: like(1), name: like("Ada") } });

await pact.executeTest(async (mockUrl) => {
  const res = await fetch(`${mockUrl}/users/1`);
  expect(res.status).toBe(200);
});
// on success → writes ./pacts/web-app-user-api.json
```
- Mock server (built on `node:http`) starts on an ephemeral port. Incoming requests are matched against configured interactions using the matching rules (type/regex/etc.); on match it returns the configured response, on miss it returns 500 and records a mismatch.
- `executeTest` fails the test if: any configured interaction was not called, OR any request mismatched. Only on full success is the pact file written/merged.
- Output merges interactions by `interactionKey` (dedup); file conforms to `pact-spec` and is validated before writing.

**Testing**:
- `Integration: configured GET /users/1, consumer calls it → test passes, pact file written, validates against pact-spec`.
- `Integration: configured interaction never called → executeTest throws "interaction not verified"`.
- `Integration: consumer calls unconfigured path → 500 from mock, executeTest throws with the unexpected request`.
- `Unit: two identical interactions → single entry in output (dedup by key)`.
- `Conformance: emitted JSON byte-equal (after canonicalisation) to the conformance golden for case http-basic`.

#### 2.3 — Provider verifier
**What**: Replays the interactions from a Pact v4 file against a running provider and reports per-interaction pass/fail.

**Design**:
```ts
await verifyProvider({
  provider: "user-api",
  providerBaseUrl: "http://localhost:3000",
  pactSources: ["./pacts/web-app-user-api.json"], // or { brokerUrl, selectors }
  stateHandlers: { "user 1 exists": async (params) => { await seed(params); } },
  requestFilter: (req) => { req.headers.authorization = `Bearer ${token}`; }, // OAuth/Bearer injection
  publishResults: { brokerUrl, providerVersion: "abc123", buildUrl },
});
```
- For each interaction: invoke `stateHandlers[state.name](state.params)` (setup), build the HTTP request, send it to `providerBaseUrl`, compare the actual response to the expected response **using the contract's matching rules** (status exact, headers/body per matchers).
- Comparison produces a structured `VerificationResult { interactionKey, success, mismatches: Mismatch[] }`. `Mismatch` = `{ path, expected, actual, rule }`.
- If `publishResults` set, POST results to the broker (Phase 3).
- Exit behaviour for CLI use: process exit code 1 if any interaction fails.

**Testing**:
- `Integration: provider returns matching body → all interactions pass`.
- `Integration: provider returns wrong status → mismatch {path:"$.status", expected,actual}`.
- `Integration: body field violates regex matcher → mismatch at correct JSONPath`.
- `Integration: state handler invoked with declared params before request`.
- `Integration: requestFilter injects Authorization header → provider sees Bearer token`.
- `Unit: type matcher passes when types match but values differ (like(1) vs 999 → pass)`.

---

## Phase 3: Broker Contract Lifecycle API

### Purpose
Make the broker useful: register services/versions, publish and retrieve contracts (with SHA dedup), publish verification results, and expose the HAL/REST API the SDKs and CLI consume. After this phase, multiple teams can share contracts through a central registry — the minimum for cross-team CDC. The API is designed for compatibility with existing Pact Broker clients where practical.

### Tasks

#### 3.1 — Pacticipant & version endpoints
**What**: CRUD for services (pacticipants), versions, and tags.

**Design** (selected routes; all bearer-auth when tokens configured):
- `PUT /pacticipants/:name` → upsert service `{ displayName?, repositoryUrl?, mainBranch? }` → 200/201.
- `GET /pacticipants/:name` → service + HAL `_links`.
- `PUT /pacticipants/:name/versions/:number` → create version `{ branch?, buildUrl?, tags?[] }`.
- `PUT /pacticipants/:name/versions/:number/tags/:tag` → tag a version.
- `GET /pacticipants/:name/latest-version{?tag,branch}` → resolve via selectors (Phase 3.4).

**Testing**:
- `Integration: PUT new pacticipant → 201; PUT again with changed displayName → 200, updated`.
- `Integration: create version with tags:["prod"] → version + tag rows created`.
- `Integration: GET nonexistent pacticipant → 404 problem+json`.
- `Integration: unauthenticated request when tokens configured → 401`.

#### 3.2 — Contract publish & retrieve (with dedup)
**What**: Publish a Pact v4 contract and retrieve contracts for an integration.

**Design**:
- `PUT /pacts/provider/:provider/consumer/:consumer/version/:consumerVersion`
  - Body = Pact v4 JSON. Validate against `pact-spec`; reject invalid with 400 listing errors.
  - Compute canonical content + `sha = sha256(canonical(content))`. Upsert `contract_versions` by sha (dedup). Create `pact_publications` row (incrementing `revision_number` if same consumer-version+provider already has a different content sha).
  - Response 200 with `_links` to verification-results and the contract.
- Newer publish endpoint `POST /contracts/publish` accepting multiple pacts + version metadata + tags atomically (matches modern `pact publish`).
- `GET /pacts/provider/:provider/consumer/:consumer/latest{/:tag}` → latest contract content.
- `GET /pacts/provider/:provider/for-verification` (POST with consumer version selectors) → list of pending/changed pacts a provider should verify, including `pending` flag.

**Testing**:
- `Integration: publish valid pact → 200; contract_versions + pact_publications rows created`.
- `Integration: publish identical content twice → second reuses same contract_versions.sha (no new content row)`.
- `Integration: publish different content for same consumer version → revision_number increments`.
- `Integration: publish invalid pact (bad matcher) → 400 with error list`.
- `Integration: GET latest pact → returns most recent by version order`.
- `Integration: for-verification returns pact with pending:true when never verified`.

#### 3.3 — Verification results endpoint
**What**: Providers publish pass/fail results against a contract version.

**Design**:
- `POST /pacts/provider/:provider/consumer/:consumer/pact-version/:sha/verification-results`
  - Body `{ success, providerVersion, buildUrl?, branch?, testResults?, verificationType }`.
  - Resolve/create the provider `versions` row, insert `verifications` row linked to `contract_versions.sha`.
  - Emit a `verification_published` domain event (consumed by webhook dispatcher, Phase 5).
- `GET /verification-results/...` for retrieval and the matrix.

**Testing**:
- `Integration: post success result → verifications row, success=true`.
- `Integration: post result referencing unknown sha → 404`.
- `Integration: posting result emits verification_published event onto the queue`.

#### 3.4 — Version selectors & resolution
**What**: A reusable selector engine that resolves "which versions" for queries (`latest`, `tag`, `branch`, `mainBranch`, `deployed`, `released`, explicit version).

**Design**:
```ts
type VersionSelector =
  | { latest: true; tag?: string; branch?: string }
  | { tag: string; latest?: boolean }
  | { branch: string; latest?: boolean }
  | { deployedOrReleased: true; environment?: string }
  | { pacticipant: string; version: string };
function resolveVersions(consumer: string, selectors: VersionSelector[]): Version[];
```
- Used by `for-verification`, `can-i-deploy`, and the matrix.

**Testing**:
- `Unit: {latest:true, tag:"prod"} → highest-order version carrying tag "prod"`.
- `Unit: {branch:"main", latest:true} → latest version on branch main`.
- `Unit: {deployedOrReleased:true, environment:"production"} → currently-deployed version in production`.
- `Unit: no matching versions → empty array (not error)`.

---

## Phase 4: Deployment Safety — Matrix, can-i-deploy, Environments

### Purpose
Deliver the marquee deployment-gate feature. The matrix joins consumer versions, provider versions, and verification outcomes; `can-i-deploy` answers whether a given version is safe to release into an environment given what is already deployed there. This is the feature teams actually adopt the broker for. Results are cached in Redis.

### Tasks

#### 4.1 — Environments & deployment recording
**What**: Manage environments and record/clear deployments and releases.

**Design**:
- `POST /environments` `{ name, displayName?, production }`; `GET /environments`.
- `POST /pacticipants/:name/versions/:number/deployed-versions` `{ environment }` → marks currently_deployed (and undeploys the previously deployed version of that service in that env in the same transaction).
- `POST .../released-versions` `{ environment }` → release (supported simultaneously with newer versions).
- CLI mirrors: `actc record-deployment`, `actc record-release`.

**Testing**:
- `Integration: deploy v2 to prod after v1 → v1.currently_deployed=false, v2=true (atomic)`.
- `Integration: deploy to unknown environment → 404`.
- `Integration: release allows multiple concurrent released versions`.

#### 4.2 — Matrix query
**What**: Compute the consumer/provider verification matrix used by can-i-deploy and the dashboard.

**Design**:
- Function `getMatrix(params: { pacticipant?, version?, environment?, latestby? }): MatrixRow[]` where
```ts
interface MatrixRow {
  consumer: string; consumerVersion: string;
  provider: string; providerVersion: string | null;
  pactSha: string;
  verificationSuccess: boolean | null;   // null = not yet verified
  verifiedAt: string | null;
  consumerDeployedTo: string[];
  providerDeployedTo: string[];
}
```
- Implemented as a parameterised SQL join across `pact_publications`, `contract_versions`, `verifications`, `deployed_versions`. `GET /matrix` exposes it; cached in Redis keyed by query hash with short TTL, invalidated on new verification/deployment.

**Testing**:
- `Integration: consumer v1 verified against provider v3 → one row, success=true`.
- `Integration: published but unverified → row with verificationSuccess=null`.
- `Integration: matrix filtered by environment=production returns only deployed pairs`.
- `Integration: cache invalidated after a new verification is published`.

#### 4.3 — can-i-deploy resolution
**What**: The gate: given a version to deploy and a target environment, return deploy/no-deploy with reasons.

**Design**:
- `GET /can-i-deploy?pacticipant=web-app&version=abc&environment=production`
  - Find all integration partners (providers this consumer depends on, and consumers depending on this provider) that are deployed in the target environment.
  - For each partner pair, find the relevant verification. **Deployable iff every required pair has a successful verification.**
  - Response:
```json
{
  "deployable": false,
  "summary": { "deployable": 2, "unverified": 0, "failed": 1 },
  "reasons": [
    { "consumer":"web-app","consumerVersion":"abc",
      "provider":"user-api","providerVersion":"prod-v9",
      "status":"failed","verificationUrl":"..." }
  ]
}
```
  - `--dry-run`/`--retry-while-unknown` semantics supported via query params (`retryWhileUnknown`, `retryInterval`).
- Exit code mapping handled by the CLI (Phase 6): deployable→0, not→1.

**Testing**:
- `Integration: all required pairs verified ok → deployable:true`.
- `Integration: one required pair failed verification → deployable:false, reason status:"failed"`.
- `Integration: required pair never verified → deployable:false, status:"unverified"`.
- `Integration: no integration partners deployed in env → deployable:true (nothing to break)`.
- `Integration: transitive — consumer depends on provider deployed in prod that itself failed → surfaced`.

---

## Phase 5: Webhooks & CI/CD Integration

### Purpose
Close the automation loop: when a contract is published or a verification recorded, trigger provider builds and notify Slack/GitHub. Webhooks run on the BullMQ queue with retries and HMAC signing. After this phase the broker drives the full publish→verify→gate cycle automatically.

### Tasks

#### 5.1 — Webhook subscriptions & templating
**What**: CRUD for webhooks plus a safe templating language for request bodies/URLs.

**Design**:
- `POST /webhooks` per the `webhooks` table. Template variables resolved from the triggering event: `${pactbroker.consumerName}`, `${pactbroker.providerName}`, `${pactbroker.consumerVersionNumber}`, `${pactbroker.verificationResultUrl}`, `${pactbroker.githubVerificationStatus}` (compatible names ease migration).
- Templating is allow-listed (only known variables interpolated; no arbitrary code).
- Event types: `contract_published`, `contract_content_changed`, `verification_published`, `provider_verification_failed`, `provider_verification_succeeded`.

**Testing**:
- `Unit: template "${pactbroker.consumerName} v${...consumerVersionNumber}" → "web-app v1.2.3"`.
- `Unit: unknown variable → left literal / rejected at create time`.
- `Integration: create webhook scoped to consumer+provider → stored`.

#### 5.2 — Webhook dispatcher worker
**What**: A BullMQ worker that consumes domain events, finds matching webhooks, and delivers them with retries and signing.

**Design**:
- On each domain event, enqueue jobs for matching webhooks. Worker performs the HTTP call, signs with `X-Hub-Signature-256: sha256=HMAC(secret, body)` when `secret` set, records a `webhook_executions` row.
- Retry policy: exponential backoff, max 5 attempts; final failure recorded with `success=false`. SSRF guard: deny private/loopback/link-local IPs unless `ACTC_WEBHOOK_ALLOW_PRIVATE=true`.

**Testing**:
- `Integration (mock HTTP server): verification_published event → webhook delivered, execution row success=true`.
- `Integration: target returns 500 → retried; after max attempts execution success=false`.
- `Integration: secret set → request carries valid HMAC signature`.
- `Unit (security): webhook URL pointing at 169.254.169.254 → rejected`.

#### 5.3 — CI provider templates & GitHub commit status
**What**: Ship ready-made CI integration: a GitHub Action, plus example Jenkins/GitLab/CircleCI snippets, and native GitHub commit-status updates.

**Design**:
- `deploy/ci/github-action/` composite action wrapping the CLI (`actc publish`, `actc can-i-deploy`, `actc record-deployment`).
- Built-in webhook recipe that posts a GitHub commit status (`POST /repos/{o}/{r}/statuses/{sha}`) on verification result.

**Testing**:
- `E2E (act or mocked): action runs actc can-i-deploy against a seeded broker → step passes/fails per result`.
- `Integration: verification result triggers GitHub-status webhook with state success|failure`.

---

## Phase 6: CLI (`actc`) and Machine-Readable Output

### Purpose
Deliver the primary CI/CD entry point as a single Go binary. The CLI wraps the broker API and the verifier invocation, and emits JUnit XML / JSON / SARIF for pipeline reporting. After this phase the whole product is usable from any pipeline without language-specific tooling.

### Tasks

#### 6.1 — CLI skeleton, config, broker client
**What**: Cobra command tree, layered config (flags > env > file), and a typed broker REST client.

**Design**:
- Global flags: `--broker-url`, `--broker-token`, `--output {table|json|junit|sarif}`, `--verbose`.
- Config file `.actc.yaml` discovered upward from cwd; env `ACTC_BROKER_URL`, `ACTC_BROKER_TOKEN`.
- `internal/client` wraps every broker endpoint with typed request/response structs and consistent error mapping.

**Testing**:
- `Unit: flag overrides env overrides file`.
- `Unit: missing broker-url for a broker command → clear error, exit 2`.
- `Integration (httptest): client publish maps 400 body to typed validation error`.

#### 6.2 — Core commands
**What**: `publish`, `can-i-deploy`, `record-deployment`, `record-release`, `create-version-tag`, `verify` (delegates to a language verifier or BDCT).

**Design**:
- `actc publish ./pacts --consumer-app-version $SHA --branch $BRANCH --tag prod` → calls `POST /contracts/publish`.
- `actc can-i-deploy --pacticipant web-app --version $SHA --to-environment production` → calls gate; **exit 0 if deployable, 1 if not**; honours `--retry-while-unknown --retry-interval`.
- `actc record-deployment --pacticipant web-app --version $SHA --environment production`.

**Testing**:
- `E2E (seeded broker via Testcontainers in CI): publish then can-i-deploy(unverified) → exit 1`.
- `E2E: after successful verification, can-i-deploy → exit 0`.
- `Golden: --output json of can-i-deploy matches committed golden`.

#### 6.3 — Output formatters (JUnit, JSON, SARIF)
**What**: Render verification/can-i-deploy/drift results in CI-consumable formats.

**Design**:
- JUnit: one `<testsuite>` per integration, one `<testcase>` per interaction; mismatches become `<failure>`.
- JSON: stable typed schema (versioned `schemaVersion`).
- SARIF 2.1.0: used for AI semantic-drift findings (Phase 7) and verification mismatches — each finding a `result` with `ruleId`, `level`, `message`, and a logical `location` (the contract path/interaction).

**Testing**:
- `Golden: verification with 2 failures → JUnit XML matches golden, validates against JUnit XSD`.
- `Golden: drift findings → SARIF validates against SARIF 2.1.0 schema`.
- `Unit: success run → JUnit with 0 failures, exit 0`.

---

## Phase 7: AI-Native Capabilities

### Purpose
Deliver the project's core differentiator: AI that removes the manual labour of CDC. All AI runs in the broker's `ai-worker` (async, retryable) via the provider-routed AI SDK with structured (schema-validated) output, so a malformed model response can never corrupt a contract. Every AI command degrades gracefully when no API key is configured.

### Tasks

#### 7.1 — AI consumer-test / contract generation
**What**: Generate a valid Pact v4 consumer contract (and idiomatic SDK test code) from (a) a provider OpenAPI spec, (b) recorded HTTP traffic (HAR), or (c) a plain-English description.

**Design**:
- `POST /ai/generate-contract` `{ consumer, provider, source: {type:"openapi"|"har"|"nl", content}, language?: "js"|"python"|"java"|"go" }`.
- Uses `generateObject` with the `pact-spec` Zod schema as the output schema → the model **cannot** return a non-conforming pact (re-prompt on validation failure, max 2 retries).
- System prompt skeleton:
  > "You generate Pact Specification v4 consumer contracts. Given the provider interface below, produce interactions covering each documented operation a typical consumer would call. Use type matchers (not literal values) for dynamic fields (ids, timestamps). Output must conform to the provided schema."
- Result stored in `ai_analyses` (`analysis_type=test_generation`); optional code rendering via per-language templates.

**Testing**:
- `Integration (mocked LLM): OpenAPI with 3 paths → pact with ≥3 interactions, validates against pact-spec`.
- `Integration (mocked LLM): model returns invalid pact once → re-prompt → valid`.
- `Integration: HAR with 2 recorded calls → 2 interactions with matchers on dynamic fields`.
- `Integration: no API key configured → 503 feature-disabled, clear message`.

#### 7.2 — Semantic drift detection
**What**: Compare a provider's current behaviour/spec against a consumer contract and surface behavioural regressions schema validation misses (enum value changes, altered pagination, changed error codes).

**Design**:
- `POST /ai/semantic-drift` `{ consumer, provider, providerVersion }` → runs structural diff first (cheap), then LLM analysis on the diff to classify semantic impact.
- Output schema:
```ts
interface DriftReport {
  findings: Array<{
    kind: "enum_changed"|"pagination_changed"|"error_code_changed"|"field_meaning_changed"|"removed_field"|"other";
    severity: "info"|"warning"|"breaking";
    location: string;       // JSONPath / operation
    explanation: string;
    affectedInteractions: string[]; // interactionKeys
  }>;
  overallSeverity: "none"|"warning"|"breaking";
}
```
- Findings render to SARIF 2.1.0 for CI surfacing. Stored in `ai_analyses` (`analysis_type=semantic_drift`).

**Testing**:
- `Integration (mocked LLM): enum {ACTIVE,INACTIVE}→{ACTIVE,SUSPENDED} → finding kind:"enum_changed", severity:"breaking"`.
- `Integration: identical specs → findings:[], overallSeverity:"none"`.
- `Integration: drift report renders to valid SARIF`.

#### 7.3 — Cross-service impact analysis & deployment risk score
**What**: When a provider proposes a change, identify all registered consumers, simulate compatibility, and produce a 0–100 deployment risk score with the riskiest consumers ranked.

**Design**:
- `POST /ai/impact-analysis` `{ provider, providerVersion }`.
- Build the dependency subgraph from `pact_publications` (all consumers of this provider). For each consumer's latest production contract, run the verifier/BDCT comparison (reusing Phase 2/8 engines) to get a deterministic pass/fail, then have the LLM weight blast radius (number of consumers, prod-deployed status, severity of mismatches) into a score and narrative.
- Output:
```ts
interface ImpactReport {
  riskScore: number;            // 0-100
  affectedConsumers: Array<{ consumer:string; deployedToProd:boolean; compatible:boolean; topRisks:string[] }>;
  summary: string;
}
```
- Stored in `ai_analyses` with `risk_score`. `actc impact-analysis` prints it and can fail the build above a `--max-risk` threshold.

**Testing**:
- `Integration (mocked LLM + real graph): provider with 3 consumers, 1 prod-deployed breaks → that consumer ranked first, riskScore high`.
- `Integration: no consumers → riskScore 0`.
- `E2E: actc impact-analysis --max-risk 50 with score 80 → exit 1`.

#### 7.4 — MCP server
**What**: Expose validate-contract, generate-contract, semantic-drift, and can-i-deploy as MCP tools for AI coding agents.

**Design**:
- `packages/mcp-server` using `@modelcontextprotocol/sdk` (stdio + HTTP transports). Tools: `validate_pact`, `generate_consumer_contract`, `check_semantic_drift`, `can_i_deploy`. Each proxies to the broker API with the configured token.

**Testing**:
- `Integration: MCP client lists tools → 4 tools with JSON Schemas`.
- `Integration: call validate_pact with invalid pact → structured error result`.
- `Integration: call can_i_deploy → mirrors REST gate result`.

---

## Phase 8: Bi-Directional Contract Testing (BDCT) & Multi-Protocol

### Purpose
Lower onboarding friction (BDCT: compare a provider's OpenAPI spec against tool/consumer-generated contracts statically, no provider verifier run) and extend beyond REST to gRPC and AsyncAPI/Kafka — the primary feature frontier identified in research. This phase can begin once Phase 3 (broker contracts) and Phase 2 (comparison engine) exist.

### Tasks

#### 8.1 — Provider spec ingestion & BDCT comparison
**What**: Accept provider OpenAPI/AsyncAPI specs and statically check whether a consumer contract is satisfiable by the provider spec.

**Design**:
- `PUT /pacticipants/:provider/versions/:version/provider-contracts` (OpenAPI/AsyncAPI/Protobuf/GraphQL) → stored + parsed to `provider_contracts.parsed`.
- BDCT engine `compareContractToSpec(pact: PactFileV4, spec: OpenAPI): BdctResult` — for each interaction, find the matching operation by method+path-template; verify request shape is permitted and the expected response schema is a subset of the spec's response schema (Ajv-based structural subset check honouring matchers).
- Result feeds the matrix as `verificationType:"bidirectional"` so `can-i-deploy` treats BDCT-passing pairs as compatible.

**Testing**:
- `Integration: consumer expects GET /users/{id}→200{id,name}; spec defines it → compatible:true`.
- `Integration: consumer expects field spec doesn't return → incompatible, mismatch path`.
- `Integration: consumer calls path absent from spec → incompatible "operation not found"`.
- `Integration: BDCT pass recorded → can-i-deploy treats pair as verified`.

#### 8.2 — gRPC / Protobuf contract support
**What**: Consumer/provider contract testing for gRPC services using `.proto` as the interface.

**Design**:
- Pact v4 plugin-style interaction `type:"V4/Plugin"` with `transport:"grpc"`; interaction stores method, request message, expected response message + matchers.
- Consumer SDK provides a gRPC mock; provider verifier issues the RPC against a real server and compares response messages by matchers. Protobuf parsing via `protobufjs` (JS) / native reflection (Go).

**Testing**:
- `Integration: unary RPC, matching response message → pass`.
- `Integration: response field type mismatch → mismatch with field path`.
- `Conformance: grpc-unary case identical across JS and Go SDKs`.

#### 8.3 — AsyncAPI / Kafka message contracts
**What**: Contract testing for event-driven interactions (message producer = provider, consumer = subscriber).

**Design**:
- Pact v4 `Asynchronous/Messages` interactions. Consumer test asserts it can handle a given message shape (matchers on payload); provider verification confirms the producer emits messages conforming to the contract (verified against an AsyncAPI 3.0 spec or a captured message).
- No live broker needed for verification by default (message-shape comparison); optional Kafka integration via Testcontainers.

**Testing**:
- `Integration: consumer message handler verified against contract payload → pass`.
- `Integration: provider AsyncAPI defines payload that omits a required field → mismatch`.
- `Integration (Testcontainers Kafka, optional/tagged): produce+consume round trip conforms`.

---

## Phase 9: Dashboard & Contract Network Visualisation

### Purpose
Give humans an at-a-glance view: the contract network graph, per-environment compatibility, verification history, and AI findings. This makes the broker adoptable by architects and platform teams, not just CI scripts. Depends on Phases 3–4 (data) and can parallel Phases 5–8.

### Tasks

#### 9.1 — Dashboard shell, auth, data layer
**What**: React SPA served by the broker, with OIDC login (optional) and TanStack Query data hooks over the broker API.

**Design**:
- Routes: `/` overview, `/network`, `/integrations/:consumer/:provider`, `/matrix`, `/ai`.
- Optional OIDC (`ACTC_OIDC_ISSUER`, client id/secret); falls back to token entry in dev.

**Testing**:
- `Playwright: load overview against seeded broker → service + integration counts render`.
- `Playwright: OIDC disabled → token-entry flow grants access`.

#### 9.2 — Contract network graph
**What**: D3 force-directed graph of services (nodes) and contracts (directed edges) coloured by verification/compatibility status per selected environment.

**Design**:
- Data from `GET /matrix?environment=`. Edge colour: green verified, red failed, grey unverified. Click edge → integration detail (interactions, latest verification, drift findings).
- Environment selector recomputes colours.

**Testing**:
- `Playwright: graph renders N nodes / M edges for seeded data`.
- `Playwright: failing integration edge is red; clicking opens detail panel`.
- `Playwright: switching environment recolours edges`.

#### 9.3 — Matrix, history, and AI panels
**What**: Tabular matrix with filters, verification history timeline, and an AI findings panel (drift reports, impact scores).

**Design**:
- Matrix table backed by `/matrix`; filter by pacticipant/environment. AI panel lists `ai_analyses` with severity badges and SARIF-style detail.

**Testing**:
- `Playwright: filter matrix by environment=production → only deployed pairs shown`.
- `Playwright: AI panel shows breaking-drift finding with severity badge`.

---

## Phase 10: Multi-Language SDKs & Cross-Language Conformance

### Purpose
Deliver the Python, JVM, and Go SDKs at parity with the JS reference, governed by a single cross-language conformance suite so every SDK emits byte-identical (canonicalised) Pact v4 contracts. This realises the polyglot promise that differentiates the product from JVM-only tools. Each SDK can be built in parallel once Phase 2 (reference) and the conformance suite exist.

### Tasks

#### 10.1 — Conformance suite
**What**: A language-agnostic fixture set: input interaction definitions (in a neutral DSL/JSON) + expected canonical Pact v4 output, plus a runner each SDK plugs into.

**Design**:
- `conformance/cases/<case>/input.json` + `expected.pact.json` (canonicalised). Cases: http-basic, matchers-all, eachLike-min, provider-states, async-message, grpc-unary.
- Each SDK exposes a `--conformance <case>` test entry producing its output for byte comparison after canonicalisation (sorted keys, normalised whitespace).

**Testing**:
- `Meta-test: JS reference SDK passes every conformance case`.
- `CI: conformance job runs all SDKs against all cases`.

#### 10.2 — Python SDK
**What**: Consumer mock + provider verifier in Python (pytest-friendly).

**Design**: Mirror the JS API: `PactConsumer`, matcher functions (`like`, `each_like`, `regex`, ...), `verify_provider(...)`. Package `actc` on PyPI; mock server via `http.server`/`aiohttp`.

**Testing**:
- `Conformance: Python SDK passes all conformance cases`.
- `Integration: pytest fixture publishes pact, verifies provider → matches JS behaviour`.

#### 10.3 — JVM SDK
**What**: Consumer + provider for Java/Kotlin with JUnit 5 integration.

**Design**: `PactConsumerExtension` (JUnit 5), fluent matcher API, Gradle/Maven artefacts. Provider verifier annotation `@VerifyProvider`.

**Testing**:
- `Conformance: JVM SDK passes all conformance cases`.
- `Integration: JUnit 5 consumer test writes valid pact`.

#### 10.4 — Go SDK
**What**: Consumer + provider in idiomatic Go.

**Design**: `consumer.New(...)`, matcher funcs, `provider.Verify(...)`; integrates with `go test`.

**Testing**:
- `Conformance: Go SDK passes all conformance cases`.
- `Integration: go test consumer writes valid pact; verifier runs against httptest provider`.

---

## Phase 11: Packaging, Security, Deployment & Backlog Differentiators

### Purpose
Make the product operable and secure for self-hosting, and land the highest-value backlog differentiators that no competitor offers well. Hardening and packaging gate any real adoption.

### Tasks

#### 11.1 — Docker, compose, Helm
**What**: Production-grade images and deployment manifests.

**Design**:
- Multi-stage `broker/Dockerfile` (build dashboard + broker, distroless runtime). `docker-compose.yml` = broker + PG16 + Redis7 with healthchecks and a one-shot migration container.
- `deploy/helm/` chart: broker Deployment, Service, Ingress, configurable PG/Redis (in-chart or external), secrets for tokens/AI keys, HPA.

**Testing**:
- `E2E: docker compose up → /health 200; publish+can-i-deploy round trip succeeds`.
- `CI: helm lint + helm template render with default and external-DB values`.

#### 11.2 — AuthN/Z, rate limiting, audit
**What**: Bearer tokens with scopes (read/write/admin), per-token rate limiting, audit log; SSRF/secret hardening review.

**Design**:
- Tokens stored hashed; scopes gate write vs read routes. `@fastify/rate-limit` (Redis store). Audit entries for publish/verify/deploy/token-admin. OWASP API Top-10 review checklist (BOLA on pacticipant-scoped resources, broken auth on token routes).

**Testing**:
- `Integration: read-scope token on PUT pact → 403`.
- `Integration: exceed rate limit → 429`.
- `Security: enumerate another tenant's pacticipant via id → denied (BOLA)`.

#### 11.3 — Backlog differentiators (semantic drift gate, third-party stubs, NL authoring)
**What**: Wire AI features into first-class CLI gates and add third-party API stub generation and NL contract authoring.

**Design**:
- `actc check-drift --to-environment production --fail-on breaking` → SARIF + exit 1 on breaking drift.
- `actc generate-stub --from-openapi <url|file>` → produce a consumer-side mock for an external API with no Pact ecosystem (reuses 7.1 generation + mock server).
- NL authoring exposed in the dashboard (text box → generated contract preview → save), backed by 7.1.

**Testing**:
- `E2E: breaking drift → check-drift exits 1, emits SARIF`.
- `Integration: generate-stub from public OpenAPI → runnable mock returns spec-conformant responses`.
- `Playwright: NL authoring "GET /orders returns a list of orders with id and total" → valid contract preview`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (spec, repo, broker skeleton, DB)   ─── required by everything
    │
Phase 2: Consumer/Provider Core (JS SDK)                ─── requires Phase 1 (pact-spec)
    │
Phase 3: Broker Contract Lifecycle API                  ─── requires Phase 1; consumes Phase 2 output
    │
    ├── Phase 4: Deployment Safety (matrix, can-i-deploy) ── requires Phase 3
    │       │
    │       └── Phase 5: Webhooks & CI/CD               ─── requires Phase 3 (events) + 4
    │
    ├── Phase 6: CLI                                    ─── requires Phase 3,4 (parallel with 5)
    │
    ├── Phase 7: AI Capabilities                        ─── requires Phase 2 (compare) + 3 (data); parallel with 5,6
    │
    ├── Phase 8: BDCT & Multi-Protocol                  ─── requires Phase 2 (compare) + 3; parallel with 5,6,7
    │
    └── Phase 9: Dashboard                              ─── requires Phase 3,4; parallel with 5–8

Phase 10: Multi-Language SDKs                           ─── requires Phase 2 (reference) + conformance suite;
                                                            the four SDKs build in parallel
Phase 11: Packaging, Security, Backlog                 ─── requires the features it packages (4,5,7);
                                                            hardening is final
```

Parallelism opportunities:
- After Phase 4: Phases **5, 6, 7, 8, 9** can proceed concurrently (distinct subsystems).
- Within Phase 10: Python, JVM, and Go SDKs are independent once the conformance suite (10.1) lands.

---

## Definition of Done (per phase)

Every phase must satisfy all of the following before it is considered complete:

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`turbo test` for TS, `go test ./...` for CLI/Go SDK, native runners for Python/JVM).
3. Linting and formatting pass (ESLint + Prettier; `golangci-lint` + `gofmt`; ruff/black; spotless).
4. Type checking passes (`tsc --strict`; `go vet`; mypy where applicable).
5. Docker build succeeds for any component changed (broker image builds; compose stack boots).
6. The phase's feature works end-to-end against a real PostgreSQL + Redis (Testcontainers in CI) — not only with mocks.
7. New configuration options documented in `docs/` and surfaced in `.actc.yaml`/env reference.
8. New broker endpoints appear in the auto-generated OpenAPI document at `/api-docs/json` and validate as OpenAPI 3.1.
9. Database migrations created, reversible where feasible, and applied cleanly on an empty database and on the previous phase's database.
10. For SDK phases: the component passes the cross-language conformance suite for all applicable cases.
11. For AI phases: features degrade gracefully (clear "feature disabled" response) when no AI API key is configured, and structured outputs are schema-validated.
12. Machine-readable outputs (JUnit XML, SARIF 2.1.0, JSON) validate against their respective schemas via committed golden-file tests.
```
