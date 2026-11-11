# Reservations, retries and restart recovery

[Čeština](CS-Ulohy-na-pozadi-Davky-a-restart) · [English](EN-Reservations-retries-and-restart-recovery) · [Home](Home)

Atomically claim work before processing it. Two servers must not decide ownership from an earlier SELECT alone.

```sql
UPDATE dbo.WorkItem
SET State = 1, Owner = @owner, ReservedAt = CURRENT_TIMESTAMP
WHERE WorkItemID = @id AND State = 0;
```

Continue only when ExecuteNonQuery returns exactly one. WorkItem is an example application table, not schema installed automatically by Core. If no row changed, ownership or state changed elsewhere.

1. Select a candidate and conditionally reserve it.
2. Record the operation and worker identity; create an audited context.
3. Perform a bounded unit, handling errors for that record ID.
4. Persist the result and final state without reporting false success.
5. Recover interrupted reservations after restart according to a defined policy.

Use owner, timestamps, heartbeats or leases as appropriate. A permanent processing flag can strand work after a crash; expiring it blindly can create two active workers.

When a remote operation succeeds but local confirmation fails, retrying can duplicate the effect. Use an external idempotency key, remote status lookup or an approved outbox/inbox design. A local transaction cannot undo a sent email or remote commit.

Application task/log tables can track run and record progress. They are not a generic scheduler automatically created by Core. Maintain live counters/current ID for diagnostics. Test two claimants, failure after reservation, remote success before local commit, database loss, restart and shutdown, and verify that the final business effect occurs only as intended.
