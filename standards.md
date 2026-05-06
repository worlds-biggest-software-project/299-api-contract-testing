# Standards & API Reference

> Project: API Contract Testing · Generated: 2026-05-03

## Industry Standards & Specifications

### OpenAPI Initiative Specifications

**OpenAPI Specification v3.1.0 / v3.2.0**
- Official URL: https://spec.openapis.org/oas/v3.1.0.html | https://spec.openapis.org/oas/v3.2.0.html
- The primary standard for describing RESTful HTTP APIs in a machine-readable format. OpenAPI 3.1 aligns fully with JSON Schema Draft 2020-12. Used as the canonical provider-side contract specification in bi-directional contract testing, schema-based contract validation (Dredd, Specmatic, Schemathesis), and as a source for generating consumer-side test stubs.

**Arazzo Specification v1.0.1**
- Official URL: https://spec.openapis.org/arazzo/latest.html
- GitHub: https://github.com/OAI/Arazzo-Specification
- A companion specification to OpenAPI that defines multi-step API workflows: sequences of calls with explicit dependencies and output chaining. Released by the OpenAPI Initiative in 2024/2025. Specmatic uses Arazzo for end-to-end workflow contract testing, enabling tests that span multiple API endpoints in a deterministic sequence.

### AsyncAPI Initiative

**AsyncAPI Specification v3.0.0 / v3.1.0**
- Official URL: https://www.asyncapi.com/docs/reference/specification/v3.0.0 | v3.1.0
- The industry standard for documenting event-driven and message-based APIs across protocols (Kafka, MQTT, AMQP, WebSocket, NATS, Google Pub/Sub, Amazon SQS/SNS). Functions as the contract specification for async API interactions in tools such as Specmatic and Microcks. AsyncAPI 3.x is backward compatible with 2.x in tooling that implements both.

### IETF RFC Standards

**RFC 7230–7235 — HTTP/1.1 (Hypertext Transfer Protocol)**
- URL: https://tools.ietf.org/html/rfc7231
- The foundational protocol standards for HTTP APIs. RFC 7231 defines HTTP methods, status codes, and content negotiation semantics that form the basis of all REST API contract testing. Contract test assertions on HTTP request methods and response status codes derive from this standard.

**RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format**
- URL: https://www.rfc-editor.org/rfc/rfc8259
- The canonical specification for JSON encoding, which is the wire format for the overwhelming majority of modern REST APIs and is used as the contract file format by Pact (pact JSON files) and most other contract testing tools.

**RFC 8927 — JSON Type Definition (JTD)**
- URL: https://www.rfc-editor.org/rfc/rfc8927.html
- An alternative to JSON Schema for defining the schema of JSON data, with simpler semantics. Relevant as a potential data model for API contract definitions in contexts where full JSON Schema complexity is undesirable.

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://tools.ietf.org/html/rfc6749
- Defines the OAuth 2.0 protocol that governs how API consumers authenticate and authorise API calls. Contract testing tools must support authenticated API calls during provider verification; understanding OAuth flows is essential for testing APIs that require Bearer tokens or client credentials.

**RFC 3986 — Uniform Resource Identifier (URI): Generic Syntax**
- URL: https://tools.ietf.org/html/rfc3986
- Defines URI syntax that underpins all API endpoint addressing. OpenAPI uses RFC 3986 URI template syntax for path parameters and servers.

**IETF HTTPAPI Working Group — REST API Media Types (draft-ietf-httpapi-rest-api-mediatypes)**
- URL: https://datatracker.ietf.org/doc/draft-ietf-httpapi-rest-api-mediatypes/
- An active IETF draft standardising the media types for REST API description documents (OpenAPI, etc.), aiming to establish `application/openapi+json` and `application/openapi+yaml` as registered IANA media types relevant to tooling that publishes or exchanges contract/spec files.

### W3C Standards

**JSON-LD / JSON Schema (W3C adjacent)**
- JSON Schema (https://json-schema.org) is a widely used vocabulary for validating the structure of JSON documents. Although not a formal W3C standard, it is the validation vocabulary embedded in OpenAPI 3.1 and used by Pact matchers, Schemathesis, and virtually all contract testing tools for response body assertions.

### Data Model & API Specifications

**Protocol Buffers (Protobuf) v3**
- Official URL: https://protobuf.dev/
- Google's language-neutral binary serialisation format and IDL for defining gRPC service interfaces. Protobuf `.proto` files serve as the contract specification for gRPC APIs. The Pact Plugin Framework and Specmatic support contract testing against gRPC services using `.proto` files as the contract definition.

**GraphQL Specification**
- Official URL: https://spec.graphql.org/
- The query language and type system specification for GraphQL APIs. GraphQL SDL (Schema Definition Language) files serve as the contract definition for GraphQL APIs tested by Schemathesis (query generation from schema) and Microcks (mock generation from SDL + Postman Collection examples).

**Apache Avro Schema Specification**
- Official URL: https://avro.apache.org/docs/current/specification/
- A data serialisation framework widely used with Apache Kafka for defining message schemas. Used as a contract format for async event-driven API testing in Specmatic (Avro schema + AsyncAPI).

**Pact Specification v4**
- Official URL: https://github.com/pact-foundation/pact-specification
- The versioned, open interchange format for Pact contract files. Defines the JSON structure of HTTP interactions, message interactions, synchronous message interactions, and plugin-defined interactions. V4 introduced the Plugin Framework enabling gRPC, Protobuf, and Avro support. Any tool that reads or writes Pact contract files must implement this specification.

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) and OAuth 2.0 Security Best Current Practice (RFC 9700)**
- URL: https://tools.ietf.org/html/rfc6749 | https://www.rfc-editor.org/rfc/rfc9700
- Governs API authentication for provider verification flows that require authenticated HTTP calls. Contract testing frameworks need to support Bearer token injection or client credential flows when verifying provider implementations.

**OpenID Connect 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0; relevant for APIs that authenticate users via OIDC. Contract tests for such APIs need to simulate OIDC-authenticated consumers.

**OWASP Web Security Testing Guide (WSTG) — API Testing**
- URL: https://owasp.org/www-project-web-security-testing-guide/
- OWASP's comprehensive guide includes guidance on testing OAuth weaknesses (Section 4.5.5), authorisation, and API security. An AI-native contract testing tool could extend into OWASP-aligned security contract assertions — e.g. verifying that unauthenticated requests are rejected with 401/403 as specified in the contract.

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- Defines the top 10 API-specific security risks. Broken Object Level Authorisation (BOLA) and Broken Authentication are directly testable via contract assertions: a contract can assert that specific request shapes return specific error codes for unauthorised consumers.

### MCP Server Specifications

**Model Context Protocol (MCP)**
- Official URL: https://modelcontextprotocol.io/
- An emerging open protocol for exposing tool capabilities to AI coding assistants (Claude Code, GitHub Copilot, etc.). Specmatic has published an MCP server that exposes contract validation, mock server management, and compatibility checking capabilities to AI agents. An AI-native contract testing tool is a strong candidate for an MCP server implementation, enabling AI-driven development workflows to validate API contracts in real time.

---

## Similar Products — Developer Documentation & APIs

### Pact (pact.io)

- **Description:** The de-facto open-source consumer-driven contract testing framework. Consumers write test code that generates Pact contract files; providers run the Pact verifier against those files.
- **API Documentation:** https://docs.pact.io/pact_broker/advanced_topics/api_docs
- **SDKs/Libraries:**
  - JavaScript/Node: https://github.com/pact-foundation/pact-js
  - Java/JVM: https://github.com/pact-foundation/pact-jvm
  - Go: https://github.com/pact-foundation/pact-go
  - Python: https://github.com/pact-foundation/pact-python
  - Ruby: https://github.com/pact-foundation/pact-ruby
  - .NET: https://github.com/pact-foundation/pact-net
  - Swift: https://github.com/surpher/PactSwift
- **Developer Guide:** https://docs.pact.io/ (full documentation including consumer and provider guides)
- **Standards:** REST/JSON (Pact Specification v4); Pact Broker REST API
- **Authentication:** API Token (Pact Broker); OAuth/API Token (PactFlow)

---

### PactFlow (SmartBear)

- **Description:** Commercial hosted Pact Broker with bi-directional contract testing, environment-aware `can-i-deploy`, team access controls, and AI-assisted test generation.
- **API Documentation:** https://developer.smartbear.com/pactflow/default/getting-started
- **SDKs/Libraries:** Inherits all Pact language SDKs; `pactflow` CLI for platform management
- **Developer Guide:** https://support.smartbear.com/pactflow-on-premises/docs/en/user-guide.html
- **Standards:** REST/JSON; Pact Specification v4; OpenAPI 3.x for BDCT provider contracts
- **Authentication:** Bearer Token (API Key); OAuth for enterprise SSO

---

### Specmatic (specmatic.io)

- **Description:** Spec-first contract testing tool that uses OpenAPI, AsyncAPI, gRPC proto, GraphQL, Arazzo, and Avro specs as executable contracts — generating both consumer mocks and provider tests from the same spec.
- **API Documentation:** https://docs.specmatic.io/
- **SDKs/Libraries:**
  - JVM library: https://github.com/specmatic/specmatic
  - Docker image: `znsio/specmatic`
  - MCP Server: https://github.com/specmatic/specmatic-mcp-sample-with-spec-kit
- **Developer Guide:** https://docs.specmatic.io/contract_driven_development
- **Standards:** OpenAPI 3.x, AsyncAPI 2.x/3.x, gRPC/Protobuf, GraphQL SDL, Arazzo 1.x, Avro
- **Authentication:** Supports authenticated APIs via configurable request headers; OAuth token injection supported

---

### Microcks (microcks.io)

- **Description:** Cloud-native (CNCF Sandbox) multi-protocol API mocking and contract testing platform, deployed as a Kubernetes workload or Docker Compose stack.
- **API Documentation:** https://microcks.io/documentation/references/apis/open-api/
- **SDKs/Libraries:**
  - Testcontainers Java: https://github.com/microcks/microcks-testcontainers-java
  - Testcontainers Go: https://github.com/microcks/microcks-testcontainers-go
  - Testcontainers Python: https://github.com/microcks/microcks-testcontainers-python
  - Quarkus extension: https://quarkus.io/extensions/io.github.microcks.quarkus/quarkus-microcks/
- **Developer Guide:** https://microcks.io/documentation/tutorials/getting-started/
- **Standards:** OpenAPI 3.x, AsyncAPI 2.x/3.x, gRPC/Protobuf, GraphQL SDL, SOAP/WSDL, Postman Collection v2
- **Authentication:** Bearer Token; Keycloak/OIDC for the Microcks platform itself; arbitrary auth header injection for tested APIs

---

### Schemathesis (schemathesis.io)

- **Description:** Open-source property-based and fuzz testing tool that auto-generates HTTP test cases from OpenAPI or GraphQL schemas, targeting bugs invisible to manually written tests.
- **API Documentation:** https://schemathesis.readthedocs.io/
- **SDKs/Libraries:**
  - Python library: https://pypi.org/project/schemathesis/ (`pip install schemathesis`)
  - GitHub Action: https://github.com/schemathesis/action
  - Docker image: `schemathesis/schemathesis`
- **Developer Guide:** https://schemathesis.readthedocs.io/en/stable/getting-started/
- **Standards:** OpenAPI 2.x (Swagger), OpenAPI 3.x, GraphQL SDL; outputs JUnit XML and JSON
- **Authentication:** API Key, Bearer Token, Basic Auth, custom header injection

---

### Karate DSL (karatelabs.io)

- **Description:** BDD/Gherkin-style unified framework for API contract testing, integration testing, performance testing (via Gatling), and UI automation.
- **API Documentation:** https://karatelabs.github.io/karate/
- **SDKs/Libraries:**
  - JVM/Maven: `com.intuit.karate:karate-core`
  - GitHub: https://github.com/karatelabs/karate
  - VS Code extension for IDE support
- **Developer Guide:** https://docs.karatelabs.io/
- **Standards:** REST/JSON, GraphQL, SOAP/XML; JUnit 5 for CI/CD output
- **Authentication:** All standard HTTP authentication schemes supported natively in Gherkin DSL

---

### Spring Cloud Contract (spring.io)

- **Description:** Spring ecosystem framework for provider-driven contract testing: provider authors Groovy/YAML contracts; framework generates WireMock stubs for consumers and acceptance tests for the provider.
- **API Documentation:** https://docs.spring.io/spring-cloud-contract/docs/current/reference/htmlsingle/
- **SDKs/Libraries:**
  - Maven plugin: `spring-cloud-contract-maven-plugin`
  - Gradle plugin: `spring-cloud-contract-gradle-plugin`
  - WireMock stubs distributed via Maven Central
- **Developer Guide:** https://docs.spring.io/spring-cloud-contract/reference/getting-started/introducing-spring-cloud-contract.html
- **Standards:** REST/JSON, Spring Messaging (async); outputs WireMock JSON stubs
- **Authentication:** Spring Security integration; WireMock stub supports arbitrary request matchers including auth headers

---

### Dredd (dredd.org)

- **Description:** Language-agnostic CLI tool that validates an API server against its OpenAPI or API Blueprint specification by making real HTTP calls and comparing responses.
- **API Documentation:** https://dredd.org/en/latest/
- **SDKs/Libraries:**
  - npm: `npm install -g dredd`
  - Hook servers: JavaScript, Python, Ruby, Go, PHP, Perl
  - GitHub: https://github.com/apiaryio/dredd
- **Developer Guide:** https://dredd.org/en/latest/quickstart.html
- **Standards:** OpenAPI 2.x, API Blueprint; TAP and XUnit output
- **Authentication:** Basic Auth, Bearer Token, custom header injection via hooks

---

### Pact Broker (open source, self-hosted)

- **Description:** The open-source contract registry for publishing, versioning, and retrieving Pact contracts between consumer and provider teams. Provides the `can-i-deploy` CLI and webhook system.
- **API Documentation:** https://docs.pact.io/pact_broker/advanced_topics/api_docs
- **SDKs/Libraries:**
  - Ruby Gem / Docker image: `pactfoundation/pact-broker`
  - `pact-broker` CLI: https://github.com/pact-foundation/pact-broker-client
  - Terraform provider: https://registry.terraform.io/providers/pactflow/pact/latest/docs
- **Developer Guide:** https://docs.pact.io/pact_broker
- **Standards:** REST/JSON HAL API; Pact Specification v4 contract format
- **Authentication:** Basic Auth (username/password); API Token for CI/CD integrations

---

## Notes

### Emerging Standards and Areas Still Evolving

- **AsyncAPI 3.x** is gaining adoption but tooling support (Specmatic, Microcks) is still maturing; 3.x introduced significant breaking changes from 2.x that not all tools have caught up with.
- **Arazzo Specification** (OpenAPI Initiative) is new (v1.0.0 in 2024, v1.0.1 in 2025) and tooling support is limited to Specmatic at present; broader ecosystem adoption is expected through 2026–2027.
- **MCP (Model Context Protocol)** is emerging as a standard interface for AI agents to consume developer tools. Specmatic's MCP server is an early example of exposing contract testing capabilities via MCP; this pattern is likely to become standard practice for developer tooling.
- **Buf (buf.build)** is emerging as the de-facto linter and breaking change detector for Protobuf APIs; not a contract testing tool per se, but an important complement for gRPC contract governance.
- **Pact Specification v5** has been discussed in the Pact Foundation community to address workflow testing, but was not finalised as of May 2026.
- **IETF HTTPAPI Working Group** continues work on standardising REST API media types and related tooling concerns; the `draft-ietf-httpapi-rest-api-mediatypes` draft is expected to reach RFC status in 2026.
