# KocStack — Core and Web documentation

[Čeština](CS-KocStack) · [English](EN-KocStack-Core-and-Web-documentation) · [Home](Home)

KocStack.Core and KocStack.Web share this guide. Choose a task rather than starting with a list of classes.

| Task | Start here |
|---|---|
| Connect a console application to a database | [First console application](EN-First-console-application) |
| Expose a table through MVC and an API | [First CRUD application](EN-First-MVC-CRUD-and-API-application) |
| Change operational settings without rebuilding | [Configuration](EN-Configuration-and-caching) |
| Find who changed a record | [Change history](EN-Change-history-and-auditing) |
| Customize lists, filters and columns | [Grids](EN-Grids-and-tabular-output) |
| Run recurring work | [Background work](EN-Background-work-and-batches) |
| Find a public type | [Core reference](EN-Core-API-catalog), [Web reference](EN-Web-API-catalog) |

Core provides configuration, database commands, logging, caching, background services, XML, serialization and utilities. Some namespaces contain `.Core` and others do not: use the exact names in the examples.

Web provides controllers, CRUD endpoints, grids, forms, localization and EF change auditing. An audited console application therefore also needs Web. Authentication, record ownership rules, business workflows, application-specific controller bases and XLS/PDF renderers belong to the application.

Examples use a small Product model. Database tables and connection strings must be prepared explicitly. [Compatibility](EN-Versions-and-compatibility) explains target-specific differences; [verification](EN-Verification-and-example-code) distinguishes compilation and memory tests from real database integration.
