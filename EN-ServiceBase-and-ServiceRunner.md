# ServiceBase and ServiceRunner

[Čeština](CS-Ulohy-na-pozadi-ServiceBase-a-ServiceRunner) · [English](EN-ServiceBase-and-ServiceRunner) · [Home](Home)

**Core, KocStack.AppServer.** Put work in DoWork, check AllowRun between safe steps and expose concise diagnostics.

```csharp
using KocStack.AppServer;
public sealed class DemoWorker : ServiceBase
{
    private long processed;
    public override void DoWork()
    {
        // A small demonstration batch without a database dependency.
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

The protected ResetConfiguration(bool,Type,TimeSpan) overload manages a worker and its interval. It is distinct from the parameterless abstract method. The worker type must be constructible as required by the runner.

The host calls StartService at startup and StopService during shutdown. RunDoWorkSingleStep supports a controlled development execution. An application can implement role loading from its own server/applicationrole/serverrole schema, but the generic runner does not automatically know those tables.

Finish or roll back the current transaction before stopping. Shutdown waiting has a timeout and cannot guarantee that a remote operation completed. Keep work units bounded and configure network/database timeouts.

An interval is not a guarantee to execute exactly at a wall-clock time. Restarts affect timing, and the runner does not guarantee one execution across every server. Use persistent reservations and [idempotence](EN-Reservations-retries-and-restart-recovery).
