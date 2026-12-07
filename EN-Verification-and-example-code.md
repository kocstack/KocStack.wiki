# Verification and example code

Update, 7 December 2026: previous test counts describe the pre-revert implementation. Current Sensitive support uses explicit serialization and generated audit configuration. Focused API/audit checks passed on .NET 8 and .NET 10; published packages were not verified.

[Čeština](CS-Reference-Overeni-prikladu) · [English](EN-Verification-and-example-code) · [Home](Home)

This guide was checked against inspected Core/Web shared sources. Public documentation omits private repository locations and application-specific deployment details.

The reference verification compiled C# snippets and MVC/Razor examples on .NET 10. Fifteen functional checks covered typed configuration, compression, XML, row mapping, serialization, workers, sensitive output, EF insert/update/delete auditing, grid settings and host registration. Local HTTP checks covered new-model output, an MVC form, embedded assets and CRUD over an isolated EF InMemory store. Validation behavior is documented explicitly in [API contracts](EN-CRUD-API-contracts).

The additional [field editor](EN-Custom-field-editor) and [grid renderer](EN-Custom-grid-column-rendering) were compiled with their real override signatures and tested for encoding/null/read-only behavior. Download their [example source archive](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip). The archive contains application-independent source and tests; reference the compatible KocStack.Web artifacts already used by your application as described in its README.

**Limits:** EF InMemory does not validate SQL dialects, relational transactions, constraints, database locking or real paging/count. External SOAP/WCF services, live failover, every historical target, IIS deployment and package publication were not validated by these checks. Development APIs such as Sensitive require their corresponding source/artifact version. Test your application's permissions, custom exports and serialization independently.
