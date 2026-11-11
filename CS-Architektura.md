# Architektura a konvence

[Čeština](CS-Architektura) · [English](EN-Architecture-and-conventions) · [Home](Home)

Typická aplikace má více spustitelných částí, ale jednu sdílenou logiku a datový model. Web zpracuje request, Lib provede operaci, Data poskytuje EF model a kontext. Stejnou operaci může zavolat WorkerConsole nebo služba.

| Projekt | Odpovědnost |
|---|---|
| Data | Generované EF modely, mapování, partial rozšíření a audit |
| Lib | Business operace, konfigurace, dávkové zpracování |
| WebLib | Znovupoužitelný základ controllerů a UI konkrétní aplikace |
| Web / AdminWeb | Endpointy, views, hostitel a autentizace |
| DevConsole | Vývojářské pokusy nad stejnou logikou |
| WorkerConsole | Parametrizované opravy/importy, které mají log a audit |
| WinService / AppServer | Hostování opakovaných úloh |

`AdminEFController<T>` je název projektového základu odvozeného od `EFTableController<T>`. V něm centralizujte připojení, identitu, definice sloupců a společná pravidla. Nedávejte do každého controlleru jejich kopii.

## Data a názvy

Zachovávejte jména z DB i v modelu a kontraktu API. Konvence primárního klíče musí být deterministická. Generované modely neupravujte ručně: vlastní vlastnosti, atributy a rozhraní patří do partial souborů. `NotMapped` používejte pro vlastnosti, které EF nemá ukládat.

Rozlišujte tabulku, CLR typ, `PrimaryKey` a `TableName`: SQL dotaz gridu může obsahovat projekci nebo poddotaz, ale uložení přes EF stále pracuje s typem entity a jeho mapováním.

## Inicializace

Před první prací načtěte file config, registrujte providery a logger. Před renderováním nastavte vzhled, výchozí pole a lokalizaci. Hostitel Web doplní HTTP accessor a URL helper. Konkrétní postup je v [rychlém startu](CS-Zaciname-Web-a-API).

Kompatibilitu a rozdíl zdrojů proti NuGet balíčkům řeší [verze](CS-Architektura-Verze-a-kompatibilita).
