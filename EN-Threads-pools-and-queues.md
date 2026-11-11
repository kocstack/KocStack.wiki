# Threads, pools and queues

[Čeština](CS-Core-pomocne-funkce-Vlakna-a-fronty) · [English](EN-Threads-pools-and-queues) · [Home](Home)

NamedThreadPool provides an independent pool with a thread limit and priority queues. RegisteredThreadPool is a different globally configured path; RegisteredThread, PoolPriority, PrioritySelector and EQuedCalling support the lower-level implementation.

```csharp
using var pool = new KocStack.Threading.NamedThreadPool("demo", 2);
bool accepted = pool.QueueUserWorkItem(_ =>
    KocStack.Log.Logger.Info("Práce v poolu"));
```

Do not ignore a false enqueue result if it loses required work. Queues are process-local and disappear on restart. Configure waiting limits and priorities for the actual load.

The pool must outlive its jobs. The short using example illustrates API only, not immediate host disposal after scheduling. During shutdown stop accepting work and monitor GetCount, RunningThreads and GetPoolIsEmpty with a deliberate timeout.

**Observed limitation:** the inspected WaitForEmptyPool loop checks maxWait < DateTime.Now rather than the usual future-deadline condition. Do not treat it as a reliable drain guarantee. A code fix needs its own tests; this guide does not modify the implementation.

Use persistent task state and [background-work patterns](EN-Background-work-and-batches) for durable jobs. More threads can increase database contention rather than throughput. Use the host's standard asynchronous facilities for ordinary asynchronous I/O where appropriate.
