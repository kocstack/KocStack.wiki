# Autentizace a projektová oprávnění

[Čeština](CS-Bezpecnost-Autentizace-a-opravneni) · [English](EN-Authentication-and-application-permissions) · [Home](Home)

KocStack neposkytuje jeden hotový univerzální login a ACL model pro všechny projekty. Web má pomocné identity (`UserInfo`, `UserKocPrincipal`), aplikace však přidávají vlastní cookie/JWT/Windows/JIP/NIA integraci, filtry a databázové role.

## Zapojení hostitele

V ASP.NET Core nastavte autentizační schéma v `builder.Services`, policy/authorization a v pipeline `UseAuthentication()` před `UseAuthorization()`. Pak chraňte controller `[Authorize]` nebo explicitní policy. Konkrétní provider a login cesta patří do aplikace; nepřebírejte vývojové přepínače jiné aplikace jako produkční chování.

```csharp
using Microsoft.AspNetCore.Authorization;
[Authorize]
public class SecuredProductController : ProductController { }
```

Příklad pouze ukazuje atribut. V reálném projektu jej dejte na skutečný controller nebo společný základ; nevystavujte zároveň nechráněný původní ProductController.

## Úroveň operace a záznamu

Ověřte právo číst seznam, číst detail, vložit, změnit a smazat. Nad tím zkontrolujte příslušnost úřadu, zákazníka či stav záznamu. Omezení seznamu samo nechrání detail podle ID ani Save zaslaný přímo z klienta.

Při hromadném kopírování modelu hlídejte serverové vlastnosti (vlastník, role, stav, auditní identita). Skryté nebo read-only pole lze v HTTP požadavku změnit. Použijte explicitní mapování, rozšiřovací body controlleru nebo vlastní operaci.

## Kontrakty a diagnostika

Pro cookie autentizované zápisy zvažte stávající antiforgery mechanismus. Pro jiný origin musí CORS odpovídat skutečnému klientu; není to autentizace. Technické chybové odpovědi a request logy nesmějí neřízeně obsahovat přihlašovací údaje či osobní data.

Prefix `Sys` není sám bezpečnostní kontrola. Totéž platí pro odebrání endpointu ze Swaggeru. Zvláštní vývojové endpointy musí mít explicitní omezení prostředí a přístupu podle pravidel projektu.
