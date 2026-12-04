# ADR-0007: Use Garuda for the API and generate OpenAPI from Swift

Status: Accepted / 2026-12-04

## Context

The API uses Hummingbird, separate PostgreSQL and Valkey drivers, JWTKit, an external HTTP client, and Swift OpenAPI Generator. Its generated server interfaces couple handlers to one HTTP adapter. The owner has chosen a full Garuda migration, including code-first OpenAPI, while retaining existing business data and dedicated WebAuthn, cryptography, and telemetry libraries.

## Decision

- Use Garuda for HTTP routing and middleware, GarudaPostgres for PostgreSQL, GarudaRedis for Valkey, and Garuda's JWT and HTTP client facilities.
- Define public contracts in hand-owned Swift DTOs and typed routes. Generate OpenAPI 3.1 from those definitions, including explicit security, error responses, and constraints that inference cannot describe. Do not maintain a second editable YAML contract.
- Export the specification without connecting to external services. Validate operation coverage and generated schemas in CI and publish the reviewed specification for clients.
- Preserve existing business functions and stored data. Permit necessary contract changes, record their impact, and update affected clients together.
- Keep PostgreSQL as the business source of truth. Keep security challenges, OTPs, distributed limits, and revocation state in Valkey. Atlas continues to own versioned migrations; the application does not migrate at startup.
- Keep dedicated WebAuthn verification, cryptography, and OpenTelemetry libraries. Complete removal of indirect Foundation or SwiftNIO dependencies is not a requirement.
- Run one Garuda process per Cloud Run instance (`shards = 0`), with explicit thread and connection-pool limits. Keep TLS termination at the existing edge and verified TLS for production database and cache connections.
- Sanitize telemetry before export. Raw database errors, request credentials, emails, query values, and client addresses must not enter spans or logs.

## Alternatives

- Replace only Hummingbird: this retains multiple infrastructure APIs and does not meet the requested full migration.
- Retain YAML-first generation with a Garuda server adapter: this preserves the existing policy but introduces an adapter that Garuda does not provide and retains generated server interfaces.
- Replace WebAuthn and cryptography with application code: this increases security responsibility without a migration requirement.
- Use Garuda's in-memory security stores and limits: those cannot enforce single-use credentials or limits across Cloud Run instances.

## Consequences

Swift becomes the API contract's editing surface. Reviewers inspect both Swift behavior and generated OpenAPI diffs. Client generation remains possible from the published specification. Incomplete inferred schemas require explicit Swift schema definitions and tests.

Garuda's runtime, SQL mappings, middleware, shutdown, and telemetry integration require real Linux and service-backed verification. A passing framework probe is not evidence that the migrated API is complete. Production rollout retains the independent review, security review, GitHub Codex review, CI, and deployment gates.

This decision supersedes ADR-0001's API framework and OpenAPI-authoring details. It does not change its business-data ownership decision or the web application's framework.

## References

- [Garuda](https://github.com/grepjava/garuda)
- [Migration acceptance criteria](https://github.com/vinoguessr/vinoguessr-api/issues/440)
- [ADR-0001](0001-architecture.md)
