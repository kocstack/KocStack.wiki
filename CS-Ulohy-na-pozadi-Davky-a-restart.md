# Rezervace, opakování a restart dávky

[Čeština](CS-Ulohy-na-pozadi-Davky-a-restart) · [English](EN-Reservations-retries-and-restart-recovery) · [Home](Home)

Nejdříve atomicky rezervujte práci, potom ji proveďte, zapište výsledek a uvolněte/uzavřete stav. Dva servery nesmějí rozhodovat jen podle předchozího SELECTu.

```sql
UPDATE dbo.WorkItem
SET State = 1, Owner = @owner, ReservedAt = CURRENT_TIMESTAMP
WHERE WorkItemID = @id AND State = 0;
```

Pokračujte jen pokud `ExecuteNonQuery()` vrátí přesně `1`. Schéma WorkItem je projektový příklad, nikoli tabulka automaticky dodaná KocStackem. Když rezervace selže, položku zpracovává někdo jiný nebo už změnila stav.

## Životní cyklus

1. Vyberte kandidáta a pokuste se jej rezervovat s kontrolou původního stavu.
2. Zaznamenejte ID operace a pracovníka; vytvořte auditovaný context.
3. Proveďte omezenou jednotku práce, chyby zachyťte pro konkrétní ID.
4. Uložte výsledek a finální stav tak, aby nevznikl falešný úspěch.
5. Při restartu najděte rozpracované rezervace a podle pravidel je obnovte.

Pro obnovení používejte vlastníka, čas rezervace, heartbeat nebo lease. Pouhý stav „zpracovává se“ může po pádu zůstat navždy. Vypršení času bez další kontroly může naopak dovolit dva současné pracovníky.

## Externí strana a idempotence

Pokud HTTP volání uspělo a lokální potvrzení selhalo, opakování může vytvořit duplicitu. Předejte externí idempotency key, ověřujte stav na druhé straně nebo použijte schválený outbox/inbox mechanismus. Lokální DB transakce nevrátí zpět již odeslaný e-mail či vzdálený zápis.

Projektové `bg_task`, `bg_task_log`, `bg_user_task` a `datalog` pomáhají evidovat průběh. Nejsou generickým schedulerem automaticky vytvořeným Core. U dlouhých běhů udržujte aktuální ID a počty pro `GetDiagnosticText` a detailní log konkrétní položky.

## Kontrola před nasazením

Otestujte dva pracovníky nad stejným řádkem, pád po rezervaci, po vzdáleném úspěchu a před lokálním commitem, ztrátu DB, restart hostitele i ukončování. U opakování zkontrolujte, že konečný výsledek nevznikl dvakrát. Obdobné scénáře ověřte ve vlastním izolovaném testu pracovníků.
