# Historical ClusterDB and failover

[Čeština](CS-Databaze-ClusterDB) · [English](EN-Historical-ClusterDB-and-failover) · [Home](Home)

The inspected ClusterDB and ClusterDBConfig files are guarded by the nonstandard **NETCOREAPP2** symbol. Ordinary .NET 8/10 builds do not define it, so these types are absent. Do not enable the symbol merely to make a snippet compile without validating the whole target.

The implementation selects grouped connections and includes PostgreSQL primary/standby and timeline checks. It is not universal provider-independent failover. A group named db reads db and db.* connection entries.

```csharp
#if NETCOREAPP2
KocStack.Data.ClusterDB.InitClusterDB();
using var db = KocStack.Data.DefaultDb.GetCommandWrapper();
db.CommandText = "select current_timestamp";
object timestamp = db.ExecuteScalar();
#endif
```

Register the PostgreSQL provider first. InitClusterDB<T> selects a custom wrapper. InvalidateDb, InvalidateAll and RealoadAllReloadConnectionStrings support invalidation; Dev_GetClusterState reports state. DEV_GoToInvalidDB is for controlled tests.

An in-flight transaction is not moved to another server. An EF context created independently does not automatically use ClusterDB. Retrying a write can duplicate it, and a working TCP connection does not establish replica consistency.

Before application adoption test primary loss before a command, during a transaction and after commit but before response; node return; standby routing; total unavailability; and permissions for PostgreSQL inspection queries. This documentation inspected the code but did not trigger a real cluster failover.
