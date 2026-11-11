# ServiceBase a ServiceRunner

[Čeština](CS-Ulohy-na-pozadi-ServiceBase-a-ServiceRunner) · [English](EN-ServiceBase-and-ServiceRunner) · [Home](Home)

**Core**, namespace `KocStack.AppServer`. Implementujte práci v `DoWork`, respektujte `AllowRun` a poskytujte stručnou diagnostiku.

```csharp
using KocStack.AppServer;
public sealed class DemoWorker : ServiceBase
{
    private long processed;
    public override void DoWork()
    {
        // Jedna malá ukázková dávka, bez závislosti na DB.
        for (int i = 0; i < 10 && AllowRun; i++)
            Interlocked.Increment(ref processed);
    }
    public override string GetDiagnosticText() =>
        $"{base.GetDiagnosticText()}, hotovo={Interlocked.Read(ref processed)}";
}

public sealed class DemoRunner : ServiceRunner
{
    protected override void ResetConfiguration()
    {
        ResetConfiguration(true, typeof(DemoWorker), TimeSpan.FromMinutes(1));
    }
}
```

`ResetConfiguration(bool create, Type, TimeSpan)` v potomku zajistí existenci a interval služby. Je to přetížení vedle bezparametrového abstraktního `ResetConfiguration()`. Typ musí být vhodný potomek ServiceBase s dostupným vytvořením instance.

Hostitel vytvoří runner, při startu volá `StartService()` a při ukončování `StopService()`. Pro řízený jednorázový vývoj je `RunDoWorkSingleStep()` na workeru. V aplikacích může `ResetConfiguration()` načítat role ze `server`, `applicationrole`, `serverrole`; tento DB model a resolver typů implementuje projekt, nejde o automatickou znalost tabulek v obecném runneru.

## Bezpečné ukončení

Kontrolujte `AllowRun` mezi bezpečnými kroky. Při ukončení dokončete nebo rollbackujte aktuální transakci. `StopService` má čekání a timeout; timeout sám nezaručí dokončení vzdálené operace. Udržujte malou dávku a nastavte síťové/DB timeouty.

Nezaměňujte interval s garancí provedení v konkrétní hodinu. Restart může posunout běh nebo přerušit práci. Runner navíc neslibuje jedinou instanci operace napříč všemi servery. Použijte [rezervace a idempotenci](CS-Ulohy-na-pozadi-Davky-a-restart).
