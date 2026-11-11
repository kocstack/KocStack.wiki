# Change history and auditing

[Čeština](CS-Historie-zmen) · [English](EN-Change-history-and-auditing) · [Home](Home)

**Module: Web**, namespace KocStack.Web.EfCoreHistory, including for console applications. Change history identifies the user, operation, context and data actually persisted.

- [Audited context setup](EN-Setting-up-an-audited-context).
- [Hooks, extensions and compression](EN-Audit-hooks-and-extensions).

Automatic auditing covers changes tracked by that EF context during SaveChanges. It does not automatically cover raw SQL, other processes or database triggers. Application logs explain execution; datahistory records changed data. Correlate both through an operation identifier.
