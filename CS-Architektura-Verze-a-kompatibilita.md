# Verze, balíčky a kompatibilita

[Čeština](CS-Architektura-Verze-a-kompatibilita) · [English](EN-Versions-and-compatibility) · [Home](Home)

Číslo SDK, cílový framework, verze KocStacku a verze EF jsou čtyři různé údaje. Nestačí říct „máme .NET 10“.

| Varianta ve zdrojích | Zvláštnost |
|---|---|
| Core .NET Framework 4.0/4.8 | Historické větve podmíněného kódu, Windows a starší API |
| Core .NET Core 2.0/3.1, .NET 6/8/10 | Sdílené `KocStack.projitems`, rozdílné dependency a symboly |
| Web N46, Core 3.1/6/8/10 | MVC/EF a podmíněná dostupnost funkcí |
| Web projekty s příponou `P` | Používají Core jako balíček; zdrojové varianty mají ProjectReference |
| Web.Core.10 | Zdrojový projekt referencuje EF Core 10.0.0 |
| Web.Core.10P | Referencuje EF Core 8.0.15; balíčková dependency pro net10 také uvádí EF8 |

`KcsDbContext` v aktuálních společných zdrojích začíná pod `NET6_0_OR_GREATER`; nelze automaticky převzít moderní audit do historického cíle. Základní CRUD API je pod `NET5_0_OR_GREATER`. Sensitive hostitelská ochrana je pod `NET8_0_OR_GREATER`. Rozhodující je kombinace `.projitems`, symbolů a projektu, nikoli jen existence souboru.

## Stav dokumentace

Návody byly porovnány s dostupnými sdílenými zdroji. Vývojové změny Sensitive/1.1.0 nejsou zárukou vydání ani dostupnosti ve vašich balíčcích.

Existující aplikace mají různé připnuté balíčky. Před aktualizací zjistěte přímé i tranzitivní dependency, sjednoťte EF v datových projektech a ověřte API, audit i exporty. Nepřidávejte druhou verzi EF jen kvůli ukázce.

## Praktický postup změny verze

1. Zaznamenejte současné package reference a funkční build.
2. Aktualizujte Core/Web společně podle jejich dependency.
3. Sjednoťte provider a EF ve všech datových knihovnách.
4. Ověřte CRUD, validaci, datahistory, datum/čas a vlastní exporty.
5. Nové chování aktivujte explicitně, pokud to vyžaduje hostitel.

Samotná kompilace není důkaz shody chování všech historických variant. Starší WCF/ASP.NET Framework návody držte u jejich cílové verze.
