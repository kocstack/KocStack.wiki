# Controllery, CRUD a API

[Čeština](CS-Controllery) · [English](EN-Controllers-and-CRUD) · [Home](Home)

`TableController` poskytuje společné vlastnosti tabulkového controlleru. `DbTableController` řeší SQL seznam, filtr, stránkování a definici gridu. `DataTableController` je alternativa pro data poskytovaná tabulkou. `EFTableController<T>` navazuje práci s entitou a CRUD; v moderních cílech přidává API.

- [HTTP API a kontrakty](CS-Controllery-API).
- [Rozšíření a validace](CS-Controllery-Rozsireni-a-validace).

Vlastní základ `AdminEFController<T>` patří do projektu. V něm sjednoťte `PrimaryKey`, továrnu contextu, identitu a společná pravidla. Některé aplikace nastavují klíč na `typeof(T).Name + "_id"`; to není výchozí konvence knihovny.
