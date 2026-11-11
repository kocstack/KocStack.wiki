# ClusterDB a přepnutí databáze

[Čeština](CS-Databaze-ClusterDB) · [English](EN-Historical-ClusterDB-and-failover) · [Home](Home)

**Historický podmíněný kód Core:** `ClusterDB` může nahradit zdroj výchozích příkazů; `ClusterDBConfig` vybírá připojení ze skupiny. Oba soubory jsou v ověřených zdrojích pod nestandardním symbolem **`NETCOREAPP2`**, nikoli `NETCOREAPP2_0_OR_GREATER`. Běžný build .NET 8/10 tento symbol nedefinuje a typy v něm nejsou dostupné. Následující zapojení tedy platí pouze pro sestavení, které tento historický kód skutečně obsahuje; nepřidávejte symbol bez samostatného ověření celého cíle. Implementace obsahuje PostgreSQL specifické kontroly primary/standby a timeline, nejde o obecný transparentní failover každého provideru.

## Konfigurace a zapojení

Skupina `db` načítá connection string `db` a položky začínající `db.`, například `db.node1` a `db.node2`. Každý musí mít správný provider a kompletní connection string.

```csharp
#if NETCOREAPP2
KocStack.Data.ClusterDB.InitClusterDB();
using var db = KocStack.Data.DefaultDb.GetCommandWrapper();
db.CommandText = "select current_timestamp";
object timestamp = db.ExecuteScalar();
#endif
```

Nejdříve registrujte PostgreSQL provider a ověřte dostupnost všech uzlů. `InitClusterDB<T>` umožňuje vlastní typ wrapperu. `InvalidateDb(name)`, `ClusterDBConfig.InvalidateAll()` a `RealoadAllReloadConnectionStrings()` jsou prostředky invalidace; pro diagnostiku existuje `Dev_GetClusterState`. Vývojové metody `DEV_GoToInvalidDB` používejte pouze v řízeném testu.

## Co přepnutí nezajistí

Již běžící transakce se nepřenese. EF context vytvořený samostatně přes vlastní connection string se na ClusterDB automaticky nenapojí. Opakování zápisu může zdvojit operaci. Zdraví uzlu ani konzistence replikace se nedají odvodit jen z úspěšného TCP spojení.

Před použitím v konkrétní aplikaci otestujte ztrátu primary před příkazem, během transakce a po commitu před odpovědí, návrat uzlu, nepovolené čtení ze standby a nedostupnost všech uzlů. Vyhodnoťte oprávnění potřebná pro PostgreSQL kontrolní SQL. U tohoto průvodce byla ověřena implementace a názvy API; failover nebyl vyvoláván na skutečném clusteru.
