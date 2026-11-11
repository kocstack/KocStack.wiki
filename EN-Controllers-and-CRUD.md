# Controllers and CRUD

[Čeština](CS-Controllery) · [English](EN-Controllers-and-CRUD) · [Home](Home)

TableController supplies shared table-controller behavior. DbTableController adds SQL lists, filters, paging and grid definitions. DataTableController supports table-supplied data. EFTableController<T> adds entity CRUD and, on supported targets, the common API.

- [HTTP API contracts](EN-CRUD-API-contracts).
- [Controller extensions and validation](EN-Controller-extensions-and-validation).

An application-specific AdminEFController<T> centralizes identity, context creation, keys and common column rules. A convention such as TypeName + "_id" is application behavior, not the library's default TypeName + "ID" rule.
