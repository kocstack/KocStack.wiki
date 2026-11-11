# Recipes and troubleshooting

[Čeština](CS-Recepty) · [English](EN-Recipes-and-troubleshooting) · [Home](Home)

## Add a table

Prepare and generate the EF model; add history catalog mapping and partials; derive a controller from the application base; configure SQL/key names, permissions, columns, labels and lookups. Test list, item, add, save, delete, audit and export.

## Add an operational setting

Create a documented typed property with default/bounds in SetValues. Obtain a snapshot per operation. After a database change verify LastLoadSuccessDate and the actual value; file and database settings are distinct inputs.

## Repair data

Use a worker console over normal application logic with an audited context. Log version, purpose, arguments and affected count. Inspect the intended IDs first, then verify persisted data and history. Raw SQL needs an explicit audit policy.

| Symptom | Check |
|---|---|
| Local setting ignored | hierarchy, locks, application directory and external config |
| Live setting unchanged | stale static snapshot, cache and last successful reload |
| Count differs from list | different WHERE/ACL or projection |
| Filter/sort fails | alias missing in SQL or value computed after query |
| Save fails | validation, action button contract, key, FindItem and permissions |
| History absent | ordinary context, disabled audit, zero catalog ID or raw SQL |
| Wrong audit actor | context created outside the user-aware factory |
| Unexpected editor | registration timing, field/table name and CLR type |
| Missing styles | assets, routes, base path or conflicting framework versions |
| Resource changes after deployment | development file-loading mode still enabled |
| Duplicate batch effect | reservation, idempotence and recovery policy |
| Secret in export | custom projection, alias or renderer bypassing protection |

At minimum verify valid insert/read/update/delete, rejected invalid input and a forbidden record ID. Compare actual database state with response, list and history. Successful compilation alone does not establish correct business behavior.
