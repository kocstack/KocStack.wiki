# Diagnostika a dohled

[Čeština](CS-Logovani-Diagnostika) · [English](EN-Diagnostics-and-health-checks) · [Home](Home)

Provozní dohled má rychle vrátit verzi aplikace, dostupnost závislostí a stav práce. Není vhodné tyto informace pokaždé rekonstruovat z tisíců řádků logu.

## Stav služby a měření

`ServiceBase.GetDiagnosticText()` vrací stav běhu a lze jej rozšířit o počty a aktuální ID. Pracovní vlákno aktualizuje malý stav, dohled jej čte; neprovádějte při dotazu celou dávku znovu. Příklady jsou v [úlohách](CS-Ulohy-na-pozadi-ServiceBase-a-ServiceRunner).

```csharp
var measure = new KocStack.Diagnostics.TimeMeasuring();
measure.Start();
// Měřená operace.
measure.Stop();
```

Pro standardní trvání lze použít i `Stopwatch`; KocStack má dále `AppInfoUtils`, `DeviceInfoUtils`, `CpuUsage` a pomocné zpracování výjimek. Konkrétní podpory výkonových čítačů se liší podle platformy.

## IsAlive

V Core je rodina `Diagnostics.IsAlive`: `IsAliveCommon`, `IsAliveConfig`, `IsAliveHelper` a `IsAliveBase`. Implementace zahrnuje verzi, aplikaci, DB datum, DB stav a také **zápisový test**. `IsAliveHelper.RegisterIsAlive(IMvcBuilder, Type[])` umí doplnit controllerové typy do hostitele; `CreateListener` je jiná hostitelská cesta.

Nezapínejte všechny akce automaticky jako veřejný health endpoint. Rozlišujte jednoduché potvrzení života procesu, čtení DB a zápisovou zkoušku. Pro zápis je nutná vhodná tabulka, práva a explicitní konfigurace. Zvenku publikujte pouze potřebnou odpověď a citlivé detaily ponechte dohledu.

Před zapojením projděte `IsAliveConfig.ConfigureDatabase` a konkrétní `DoDbWrite`, protože jde o projektově závislou DB kontrolu. V nové aplikaci lze stejné údaje vystavit vlastním omezeným health endpointem bez převzetí celé historické implementace.

## Jak řešit závadu

1. Ověřte celou verzi a konkrétní instanci.
2. Zkontrolujte původ configu a dostupnost DB.
3. Najděte request/context/task ID v logu a datahistory.
4. Porovnejte skutečný dotaz a data, nikoli jen zobrazení UI.
5. Proveďte opravu auditovanou cestou a ověřte výsledek v DB.
