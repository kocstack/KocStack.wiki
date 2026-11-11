# Background work and batches

[Čeština](CS-Ulohy-na-pozadi) · [English](EN-Background-work-and-batches) · [Home](Home)

AppServer schedules recurring work within a process. Durable task state, record reservation, retry behavior and recovery remain application responsibilities.

- [ServiceBase and ServiceRunner](EN-ServiceBase-and-ServiceRunner).
- [Batches and restart recovery](EN-Reservations-retries-and-restart-recovery).

Workers, consoles and web hosts can share application logic. Host lifetime matters: an IIS recycle can interrupt processing. Important operations must be recoverable rather than relying on process-local state.
