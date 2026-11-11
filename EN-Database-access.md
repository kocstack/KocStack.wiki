# Database access

[Čeština](CS-Databaze) · [English](EN-Database-access) · [Home](Home)

Use EF for entity operations with automatic change auditing. Core's DbCommandWrapper supports SQL projections and batch commands. Sharing a connection string does not create a shared transaction or audit history.

- [SQL commands and providers](EN-SQL-commands-parameters-and-providers).
- [EF model generation](EN-EF-models-and-generation).
- [Historical ClusterDB support](EN-Historical-ClusterDB-and-failover).

Direct UPDATE commands outside the audited EF context do not invoke ISave, IChangeTrigger or standard datahistory. Prefer an audited worker using normal application logic for business data repairs.
