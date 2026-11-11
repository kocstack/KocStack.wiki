# Praktické recepty a řešení potíží

[Čeština](CS-Recepty) · [English](EN-Recipes-and-troubleshooting) · [Home](Home)

## Přidání nové tabulky

1. Připravte DB změnu a vygenerujte EF model podle [postupu](CS-Databaze-EF-a-generovani).
2. Doplňte auditní katalog a vlastní partial soubory.
3. Vytvořte controller nad projektovým `AdminEFController<T>` a nastavte TableName/PrimaryKey.
4. Nastavte oprávnění operace i dat, definici gridu, popisky a číselníky.
5. Ověřte list, Item, Add, Save a Delete, následně datahistory a export.

## Přidání provozního parametru

Přidejte typovanou vlastnost, komentář, default a případné meze do `SetValues`. Používejte snapshot `GlobalConfig.GetConfig()` pro jednu operaci. Po změně DB zkontrolujte `LastLoadSuccessDate` a skutečnou hodnotu; nezaměňujte parametr v souboru s databázovým klíčem.

## Oprava dat

Použijte WorkerConsole nad běžnou logikou Lib a auditovaným contextem. Zalogujte verzi, účel, argumenty a počet změn. Nejprve vyberte a ověřte dotčená ID. Po zápisu zkontrolujte skutečná data i historii. Přímý SQL update potřebuje vlastní auditní rozhodnutí; není rovnocenný běžnému SaveChanges.

## Typické příznaky

| Příznak | Co zkontrolovat |
|---|---|
| Config ignoruje lokální hodnotu | Hierarchie, lockItem, adresář aplikace, externí config |
| Parametr se za běhu nemění | Staticky uložený starý snapshot, cache, poslední úspěšné načtení |
| Grid vrací jiný počet než data | Count a list mají různá ACL/WHERE, jiná projekce |
| Filtr/řazení padá na sloupci | Alias není v SQL, C# výpočet vznikl až po dotazu |
| Záznam se neukládá | ModelState/DataState, akční tlačítko, klíč a FindItem, oprávnění |
| Chybí historie | Obyčejný DbContext, AuditChanges, AuditMode, katalog vrací 0, přímé SQL |
| Historie má špatného uživatele | Context vznikl mimo uživatelskou továrnu |
| Formulář nemá očekávaný editor | Pozdní registrace defaults, jiný název pole/tabulky, typ modelu |
| Web je bez stylů | Chybějící KcsInclude, route resources, base path nebo konflikt Bootstrapu |
| Resource se v nasazení mění | Omylem zapnutý vývojový režim načítání ze souborů |
| Dávka se provedla dvakrát | Chybí rezervace, idempotence nebo obnovovací pravidla |
| Citlivý údaj je v exportu | Vlastní projekce/alias/renderer obchází standardní ochranu |

## Minimální kontrola změny

Pro běžnou entitu ověřte vložení, načtení, úpravu, smazání a zamítnutý neplatný vstup. Přidejte případ cizího ID bez oprávnění. Porovnejte DB stav s odpovědí, gridem a historií. Změna, která se pouze zkompiluje, ještě nemusí mít správný provozní výsledek.
