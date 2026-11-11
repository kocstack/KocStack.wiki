# Diagnostics and health checks

[Čeština](CS-Logovani-Diagnostika) · [English](EN-Diagnostics-and-health-checks) · [Home](Home)

Operational diagnostics should quickly report the application version, dependency availability and current work. Do not reconstruct the entire service state from a large log on every request.

ServiceBase.GetDiagnosticText can include the current record and counters. The worker updates small state that diagnostics can read independently. See [services](EN-ServiceBase-and-ServiceRunner).

```csharp
var measure = new KocStack.Diagnostics.TimeMeasuring();
measure.Start();
// Measured operation.
measure.Stop();
```

TimeMeasuring complements standard timing tools. AppInfoUtils, DeviceInfoUtils, CpuUsage and exception utilities provide other diagnostics; performance counter support is platform-dependent.

The Core Diagnostics.IsAlive family contains IsAliveCommon, IsAliveConfig, IsAliveHelper and IsAliveBase. It includes version/application queries, database date/status and a **database write probe**. RegisterIsAlive can add controller types to a host; CreateListener is a different hosting path.

Do not expose all actions automatically as public liveness checks. Separate process liveness, database reads and explicitly configured write probes. Review ConfigureDatabase and DoDbWrite, required tables and permissions. Publish only the response needed by callers and keep detailed diagnostics restricted. A custom minimal host health endpoint can be more appropriate than adopting the full historical implementation.

For incidents identify the exact version and instance, inspect configuration provenance and dependencies, join logs and audit by operation ID, inspect actual queries and data, then verify any audited repair against the database.
