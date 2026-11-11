# Historie změn a audit

[Čeština](CS-Historie-zmen) · [English](EN-Change-history-and-auditing) · [Home](Home)

**Modul Web**, namespace `KocStack.Web.EfCoreHistory`, také pro newebové aplikace. Audit spojuje změnu s uživatelem, operací a EF contextem. Jeho cílem je dohledat skutečně uložená data.

- [Zapojení contextu a tabulky historie](CS-Historie-zmen-Zapojeni).
- [Hooky, rozšiřování a komprese](CS-Historie-zmen-Hooky-a-rozsireni).

Automatický audit zachytí změny sledované daným EF contextem při `SaveChanges`. Nezachytí libovolný přímý SQL příkaz, změnu jiným procesem ani automaticky databázový trigger. Pro audit dat vznikajících mimo EF zvolte explicitní projektové řešení.

Nezaměňujte datahistory za provozní log: log vysvětluje průběh, historie popisuje změněná data. Obojí propojte přes ID operace.
