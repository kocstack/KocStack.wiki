# Cache a obnovování číselníků

[Čeština](CS-Konfigurace-Cache) · [English](EN-Caching-and-lookup-refresh) · [Home](Home)

**Core**, namespace `KocStack.Web.Caching` navzdory názvu balíčku. Cache drží hodnotu v procesu a periodicky volá delegáta pro obnovu.

```csharp
object snapshot = KocStack.Web.Caching.Cache.GetAutoReloadObject(
    "demo:labels", 60,
    () => new Dictionary<int, string> { [1] = "Aktivní", [2] = "Ukončené" });
var labels = (Dictionary<int, string>)snapshot;
```

Použijte globálně jednoznačný klíč, zahrňte do něj kontext zdroje. Stejný klíč nesmí označovat dva typy dat nebo uživatelsky odlišné seznamy. Snapshot po vrácení bez synchronizace neměňte; při reloadu sestavte nový objekt.

`ReloadData(key)` a `ReloadAllData()` vynucují obnovu. `GetCacheStatistics()` a `GetCacheState()` jsou diagnostika; `GetAllCacheDataKeys()` a `GetCacheDataContainer()` umožní zkontrolovat konkrétní zdroj. Cache timer běží po pěti sekundách, položka má vlastní interval. Při neúspěšném reloadu zůstává poslední obsah a chyba se loguje.

## Webové seznamy

`SelectListSourceDB` poskytuje všechny položky pro combo; `SearchListSourceDB` vyhledává podle zadání a hodí se pro velké tabulky. Jejich cache obálky a `SelectListCache`/`SearchListCache` mají vlastní kontrakt. Výběr prvku není náhrada oprávnění k záznamu: stejnou kontrolu potřebuje endpoint ukládání.

Praktické zapojení je v [číselnících a formulářích](CS-Formulare-Ciselniky-a-vychozi-nastaveni). Při diagnostice starého zobrazeného popisku rozlište cache DB konfigurace, cache číselníku a cache frontendu.
