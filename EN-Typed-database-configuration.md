# Typed database configuration

[Čeština](CS-Konfigurace-Databazova-konfigurace) · [English](EN-Typed-database-configuration) · [Home](Home)

**Core:** derive from GlobalConfigBase and convert raw values into documented typed properties in SetValues. Perform parsing once per refreshed snapshot, not at every call site.

```csharp
public sealed class DemoConfig : KocStack.Configuration.GlobalConfigBase
{
    // Items per batch; the bound limits transaction size.
    public int BatchSize { get; private set; }
    public override void SetValues()
    {
        BatchSize = GetInt(nameof(BatchSize), 100, 1, 1000);
    }
    public static DemoConfig Current() =>
        KocStack.Configuration.GlobalConfigExt<DemoConfig>.GetConfig();
}

// Capture one operation snapshot rather than keeping it in a static field.
int size = DemoConfig.Current().BatchSize;
```

The default ReadFromDb executes `select * from dbo.Global_Config` and reads `name` and `value`. Write helpers require additional model columns. Override the read/write paths if your schema differs. For an existing row:

```sql
UPDATE dbo.global_config SET value = '250' WHERE name = 'BatchSize';
```

Insert missing rows according to your complete application schema. Every new setting needs an acceptable default so that deployment does not depend on a manually preinserted parameter.

GlobalConfigExt<T>.CONFIG_REFRESH_INTERVAL defaults to 120 seconds; the cache timer affects the actual refresh moment. Capture the current snapshot for an operation rather than storing it indefinitely in a static field. ResetConfiguration forces a reload and reports success; LastLoadSuccessDate is useful for diagnostics. A failed reload keeps the last successful object, and the first failed load falls back to defaults. Other database operations can still fail.

Server-specific keys such as SERVER01|BatchSize can override the general key through GetCurrentPrefixes and ResolveKeyPrefix. Override the prefix list for application-specific location rules and define its ordering. GetAppConfigUsing selects how file values combine with database values; test conflicts and locking when using BeforeDb or AfterDb rather than assuming the database always wins.

Direct read methods are available for deliberate one-off reads. Normal application logic should use named, typed properties with descriptions, defaults and bounds.
