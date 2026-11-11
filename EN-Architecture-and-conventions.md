# Architecture and conventions

[Čeština](CS-Architektura) · [English](EN-Architecture-and-conventions) · [Home](Home)

A typical application has several executables but shares its domain logic and data model. Web handles the request; Lib performs the business operation; Data supplies EF models and contexts. A worker or console can invoke the same operation.

| Project | Responsibility |
|---|---|
| Data | Generated entities, mapping, partial extensions and auditing |
| Lib | Business operations, settings and batch processing |
| WebLib | Reusable application controller bases and UI behavior |
| Web / AdminWeb | Hosting, authentication, endpoints and views |
| DevConsole | Development experiments using the same libraries |
| WorkerConsole | Logged, audited imports and repairs |
| Service / AppServer | Hosting recurring work |

`AdminEFController<T>` is an application convention, not a ready-made class supplied by the package. Derive it from EFTableController<T> and centralize key naming, context creation, user identity and shared rules.

Keep database names consistent in generated models and API contracts. Put custom properties and interfaces in partial files outside generated directories; mark nonpersistent properties with NotMapped. Distinguish the CLR entity, its EF mapping, the controller's PrimaryKey and the SQL source used by the list.

Initialize file configuration, provider factories and logging before database work. Configure styles, field defaults and localization before rendering. The web host also supplies HTTP and URL helper integration. See [versions](EN-Versions-and-compatibility) before changing dependencies.
