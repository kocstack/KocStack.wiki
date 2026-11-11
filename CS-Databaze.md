# Práce s databází

[Čeština](CS-Databaze) · [English](EN-Database-access) · [Home](Home)

Použijte EF pro práci s entitami a automatický audit. Pro čtecí projekce a dávkové SQL poskytuje Core `DbCommandWrapper`. Obě cesty mohou používat stejný connection string, ale nemají automaticky společnou transakci ani historii.

- [SQL wrapper a providery](CS-Databaze-SQL-a-providery).
- [EF modely a generování](CS-Databaze-EF-a-generovani).
- [ClusterDB a failover](CS-Databaze-ClusterDB).

Přímý `UPDATE` mimo auditovaný EF context nevyvolá `ISave`, `IChangeTrigger` ani standardní datahistory. Při opravě obchodních dat proto preferujte WorkerConsole nad běžnou aplikační logikou.
