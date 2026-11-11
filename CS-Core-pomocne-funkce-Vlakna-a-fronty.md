# Vlákna, pooly a fronty

[Čeština](CS-Core-pomocne-funkce-Vlakna-a-fronty) · [English](EN-Threads-pools-and-queues) · [Home](Home)

`NamedThreadPool` vytváří samostatný pool s limitem vláken a prioritními frontami. `RegisteredThreadPool` je jiná registrovaná cesta s globálním nastavením. `RegisteredThread`, `PoolPriority`, `PrioritySelector` a `EQuedCalling` jsou související nízkoúrovňové typy.

```csharp
using var pool = new KocStack.Threading.NamedThreadPool("demo", 2);
bool accepted = pool.QueueUserWorkItem(_ =>
    KocStack.Log.Logger.Info("Práce v poolu"));
```

Vrácené `false` nesmí být ignorováno, pokud odmítnutí znamená ztrátu požadované práce. Fronta je v paměti procesu: restart ji nezachová. Limity počtu čekajících položek a priority nastavte podle skutečné zátěže.

Životnost poolu musí přesahovat práci: krátký `using` příklad ukazuje pouze API, nikoli doporučené spuštění a okamžité zničení hostitele. V aplikaci udržujte pool po dobu potřebné práce, při ukončování přestaňte přijímat a sledujte `GetCount`, `RunningThreads` a `GetPoolIsEmpty` s vlastním timeoutem.

## Známé omezení čekání

V ověřovaných zdrojích má `WaitForEmptyPool` podmínku `maxWait < DateTime.Now` uvnitř while, což neodpovídá běžnému očekávání čekání do budoucího deadline. Nespoléhejte na tuto metodu jako garanci vyprázdnění. Případnou opravu proveďte zvlášť s testem; tato wiki nemění implementaci.

Pro trvalé dávky použijte DB stav a [AppServer vzor](CS-Ulohy-na-pozadi), pro běžné asynchronní I/O používejte zavedený mechanismus hostitele. Více vláken nezaručí vyšší výkon DB a může násobit souběžné transakce a zámky.
