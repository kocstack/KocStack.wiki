# Versions and compatibility

[Čeština](CS-Architektura-Verze-a-kompatibilita) · [English](EN-Versions-and-compatibility) · [Home](Home)

SDK version, target framework, KocStack package version and EF version are separate decisions. A .NET 10 target does not by itself identify the EF runtime or available KocStack APIs.

| Source variant | Important distinction |
|---|---|
| Core .NET Framework 4.0/4.8 | Historical Windows and conditional API paths |
| Core .NET Core 2.0/3.1, .NET 6/8/10 | Shared sources with target-specific dependencies |
| Web N46 and Core 3.1/6/8/10 | MVC, EF and conditional feature availability |
| Web projects ending in P | Reference Core as a package rather than a source project |
| Source Web.Core.10 | The inspected project references EF Core 10.0.0 |
| Web.Core.10P | The inspected project references EF Core 8.0.15 |

The inspected KcsDbContext implementation is guarded by NET6_0_OR_GREATER, CRUD API by NET5_0_OR_GREATER, with no global Sensitive host registration. ClusterDB has the separate historical NETCOREAPP2 symbol. Check the project, imported projitems and actual package contents, not just the presence of a source file.

The baseline source versions are Core 1.0.5 and Web 1.0.6. Focused API/audit changes prepared on 7 December 2026 require a subsequent release. The earlier global host protection was reverted. Verify the exact artifacts and target-specific dependency groups you consume.

Before an upgrade record the working dependency graph; update compatible Core/Web packages together; align EF and providers across data libraries; and verify CRUD, validation, audit, dates, custom output and exports. Activate host-level features explicitly where required. Compilation on one modern target is not validation of every historical framework or package-oriented build.
