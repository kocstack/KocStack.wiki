# Caching and lookup refresh

[Čeština](CS-Konfigurace-Cache) · [English](EN-Caching-and-lookup-refresh) · [Home](Home)

The cache belongs to **Core** despite its namespace, `KocStack.Web.Caching`. It keeps a process-local snapshot and periodically invokes a loader delegate.

```csharp
object snapshot = KocStack.Web.Caching.Cache.GetAutoReloadObject(
    "demo:labels", 60,
    () => new Dictionary<int, string> { [1] = "Aktivní", [2] = "Ukončené" });
var labels = (Dictionary<int, string>)snapshot;
```

Use an unambiguous key that includes the source context. Do not reuse a key for different types or user-specific visibility. Build a new snapshot on refresh instead of mutating the returned shared object without synchronization.

ReloadData and ReloadAllData request refresh. GetCacheStatistics, GetCacheState, GetAllCacheDataKeys and GetCacheDataContainer support diagnostics. The global timer runs every five seconds, while each item has its own interval. A failed refresh preserves the previous data and logs the error.

For Web, SelectListSourceDB supplies complete combo choices and SearchListSourceDB supports searching large lists. Their cache wrappers have separate contracts. A lookup does not authorize the selected record: saving must enforce the same data access rules. See [field defaults and lookups](EN-Lookups-and-shared-field-defaults). When a caption appears stale, distinguish configuration cache, lookup cache and frontend cache.
