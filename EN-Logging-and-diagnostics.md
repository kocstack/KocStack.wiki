# Logging and diagnostics

[Čeština](CS-Logovani) · [English](EN-Logging-and-diagnostics) · [Home](Home)

A log should identify the operation, affected record and result. Use a correlation identifier to join messages from one run. Application logs, entity change history and per-record processing logs serve different purposes.

- [Logger setup](EN-Configuring-loggers): console, database, files and multiple sinks.
- [Diagnostics](EN-Diagnostics-and-health-checks): process information, service state and health checks.

Use logging during development so the same information is available after deployment. Add a console sink rather than replacing operational logs with Console.WriteLine. For sensitive objects use [safe object logging](EN-Sensitive-data-protection).
