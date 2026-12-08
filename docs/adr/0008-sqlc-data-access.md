# ADR-0008: Generate GarudaPostgres queries with sqlc

Status: Accepted / 2026-12-08

## Context

The Garuda migration preserves PostgreSQL data and application transaction boundaries. Its initial implementation places parameterized SQL in Swift and uses a generic JSON insert helper. Swift compilation cannot check those SQL statements against the database schema.

The owner requires sqlc for SQL access. sqlc analyzes PostgreSQL schemas and named queries, but its built-in generators do not target Swift. The community Swift generator inspected during this decision has no declared license and targets a separate database abstraction. We have not found a licensed generator for GarudaPostgres that meets the application's requirements.

## Decision

- Keep `Database/schema.sql` and the named SQL under `Database/queries` as the inputs to sqlc. The initial implementation contains 62 named queries. Use explicit result projections and bound parameters.
- Pin sqlc 1.31.1 as a development tool. Download its official release and verify archive and executable checksums before execution.
- Use sqlc's process plugin interface with JSON messages. A repository-owned Python plugin generates Swift parameter types, result row types, and calls to GarudaPostgres from sqlc's analysis.
- Map generated result rows into existing domain record initializers. Keep explicit overrides for application enums and passkey public-key bytes. Reject unsupported PostgreSQL types and missing mapped columns. Swift compilation checks the resulting initializer calls.
- Commit the generated Swift file with its SQL inputs. Never edit generated code. CI regenerates the file and rejects a diff.
- Execute queries through the existing GarudaPostgres pool or transaction. Keep transaction boundaries, row locks, authorization predicates, and atomic writes in the services that own each operation.
- Replace generic JSON inserts with named SQL statements and explicit columns. Leave database defaults and generated columns to PostgreSQL.
- Keep Atlas as the owner of schema migrations. sqlc analyzes the schema and generates code. It does not apply migrations or connect to production during generation.

## Alternatives

- Keep SQL strings in Swift: parameter binding protects values, but SQL statements remain unchecked until execution.
- Use sqlc only for validation: this checks SQL syntax and types without making Swift callers use the analyzed parameter and result types.
- Use `sqlc-gen-from-template`: this MIT-licensed plugin exposes sqlc analysis to a Go template. The referenced Swift example targets SQLiteNIO, so GarudaPostgres type mappings and validation would still belong to this repository. The JSON plugin keeps those checks and rendering in one tested Python module without adding a Go build toolchain.
- Add the inspected community Swift generator: its license and GarudaPostgres integration are unresolved. Adding a separate runtime abstraction would also increase the scope of the Garuda migration.
- Generate Go or another supported language: this would add a service or language boundary to an API that remains implemented in Swift.

## Consequences

SQL changes have one editing location. Reviewers inspect SQL and generated Swift together. Schema and query errors can fail generation before the server starts. Service-backed tests remain necessary for authorization, transaction races, defaults, and PostgreSQL behavior that static analysis cannot prove.

The repository owns a small Swift generator and its regression tests. The plugin fails on unsupported types instead of emitting an untyped fallback. Changes to sqlc's plugin messages or GarudaPostgres's API require generator verification and a regenerated diff.

This decision extends ADR-0007's database access details. It does not change PostgreSQL's data ownership, Atlas migrations, or the code-first public HTTP contract.

## References

- [sqlc](https://github.com/sqlc-dev/sqlc)
- [sqlc language support](https://docs.sqlc.dev/en/v1.31.1/reference/language-support.html)
- [sqlc plugin interface](https://docs.sqlc.dev/en/v1.31.1/guides/plugins.html)
- [Swift sqlc example using templates](https://zenn.dev/iceman/articles/d5231b8b4658ad)
- [sqlc-gen-from-template](https://github.com/fdietze/sqlc-gen-from-template)
- [Inspected community Swift generator](https://github.com/theproducer/sqlc-gen-swift)
- [Garuda migration Issue](https://github.com/vinoguessr/vinoguessr-api/issues/440)
- [Garuda implementation PR](https://github.com/vinoguessr/vinoguessr-api/pull/441)
- [ADR-0007](0007-garuda-api.md)
