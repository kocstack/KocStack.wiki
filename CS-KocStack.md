# KocStack — společná dokumentace Core a Web

[Čeština](CS-KocStack) · [English](EN-KocStack-Core-and-Web-documentation) · [Home](Home)

Tato wiki popisuje knihovny **KocStack.Core** a **KocStack.Web**, jejich zapojení do aplikace a zavedené způsoby použití. Dokumentace je společná pro oba moduly.

| Chci udělat | Začít zde |
|---|---|
| Připojit konzoli k DB a logovat | [První konzolová aplikace](CS-Zaciname-Konzole) |
| Vystavit tabulku jako web a API | [První CRUD](CS-Zaciname-Web-a-API) |
| Změnit nastavení bez nového buildu | [Konfigurace](CS-Konfigurace) |
| Dohledat kdo a co změnil | [Historie změn](CS-Historie-zmen) |
| Upravit filtr nebo výstup seznamu | [Gridy](CS-Gridy) |
| Přidat dávkové zpracování | [Úlohy na pozadí](CS-Ulohy-na-pozadi) |
| Najít konkrétní třídu | [Reference Core](CS-Reference-Core), [Reference Web](CS-Reference-Web) |

## Co je v kterém modulu

**Core** poskytuje konfiguraci, databázové příkazy, logování, cache, services, XML, serializaci, resources a další pomocné funkce. Některé jeho namespace obsahují `.Core`, jiné nikoli; používejte názvy z příkladů a reference, nikoli odhad podle názvu balíčku.

**Web** přidává controllery, společné CRUD API, gridy, formuláře, lokalizaci a **EF audit**. Pro audit tedy potřebuje balíček Web i konzolová aplikace. Web závisí na Core.

**Projektová vrstva** doplňuje kontext uživatele, oprávnění, business pravidla, vlastní `AdminEFController<T>`, konkrétní databázový model, služby a renderování XLS/PDF. Tyto třídy nejsou automaticky součástí KocStacku.

## Jak číst příklady

Základní návody cílí na moderní ASP.NET Core a EF Core. Výslovně rozlišujeme stávající API od rozpracované ochrany **Sensitive 1.1.0**. Výběr balíčků a rozdíly sestavení popisuje [kompatibilita](CS-Architektura-Verze-a-kompatibilita).

SQL názvy `dbo.Product`, `dbo.datahistory` a spojení `db` jsou součástí ukázkového modelu. Přizpůsobte je databázi projektu; nejde o automaticky vytvořené tabulky. Úryvky ukazují konkrétní rozšiřovací bod, ucelené soubory jsou v [ověření příkladů](CS-Reference-Overeni-prikladu).
