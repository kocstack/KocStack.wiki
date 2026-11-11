# Typovaná databázová konfigurace

[Čeština](CS-Konfigurace-Databazova-konfigurace) · [English](EN-Typed-database-configuration) · [Home](Home)

**Core:** vlastní potomek `GlobalConfigBase` převede řádky konfigurace do typovaných vlastností. Přepočty a parsování dělejte v `SetValues`, nikoli při každém použití hodnoty.

```csharp
public sealed class DemoConfig : KocStack.Configuration.GlobalConfigBase
{
    // Počet položek v jedné dávce; omezení chrání velikost transakce.
    public int BatchSize { get; private set; }
    public override void SetValues()
    {
        BatchSize = GetInt(nameof(BatchSize), 100, 1, 1000);
    }
    public static DemoConfig Current() =>
        KocStack.Configuration.GlobalConfigExt<DemoConfig>.GetConfig();
}

// Zachyťte aktuální konfiguraci pro jednu operaci, ne navždy do static pole.
int size = DemoConfig.Current().BatchSize;
```

Výchozí implementace čte `select * from dbo.Global_Config` a sloupce `name`, `value`. Dále poskytuje zápisové metody pracující s dalšími sloupci; nevytvářejte tabulku jen se dvěma sloupci, pokud je chcete používat. Při jiném schématu přepište `ReadFromDb`, případně zápisové metody. Příklad principu změny hodnoty v DB:

```sql
UPDATE dbo.global_config SET value = '250' WHERE name = 'BatchSize';
```

Přidání chybějícího řádku proveďte podle úplného modelu vašeho projektu. Nový parametr musí mít přijatelný default, takže aplikace zvládne i chybějící řádek.

## Obnovování a prefixy

`GlobalConfigExt<T>.CONFIG_REFRESH_INTERVAL` je standardně 120 sekund; skutečný okamžik obnovy ovlivní timer cache. `GetConfig()` vrací aktuální snapshot. Pro vynucení načtení použijte `ResetConfiguration()` a zkontrolujte návratovou hodnotu. `LastLoadSuccessDate` patří do diagnostiky.

Pokud načtení selže, implementace zachovává poslední úspěšný objekt; při prvním selhání vytvoří konfiguraci s defaulty. To nezaručuje dostupnost samotné DB pro ostatní operace.

`GetCurrentPrefixes()` standardně vychází ze jména serveru. Klíč `SERVER01|BatchSize` může překrýt obecný `BatchSize` pro daný server. Vlastní datacentrové prefixy přidejte přepsáním této metody. Pořadí prefixů je součást pravidel projektu.

`GetAppConfigUsing()` řídí kombinaci file configu a DB. Pokud měníte režim `BeforeDb`/`AfterDb`, ověřte zejména kolize a zamčené hodnoty; nespoléhejte na obecné pravidlo „DB vždy vítězí“.

`GetStringDirectly` a další přímé čtení použijte pro záměrnou jednorázovou potřebu; běžná logika má používat pojmenované typované vlastnosti. Mimo jiné tím udržíte dohledatelné popisy, defaulty a limity.
