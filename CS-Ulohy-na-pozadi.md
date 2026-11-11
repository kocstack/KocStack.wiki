# Úlohy na pozadí a dávky

[Čeština](CS-Ulohy-na-pozadi) · [English](EN-Background-work-and-batches) · [Home](Home)

KocStack AppServer poskytuje spouštění opakované práce v procesu. Trvalý stav dávky, rezervace řádků, opakování a dohledatelnost výsledku zůstávají součástí aplikace.

- [ServiceBase a ServiceRunner](CS-Ulohy-na-pozadi-ServiceBase-a-ServiceRunner).
- [Dávky, rezervace a restart](CS-Ulohy-na-pozadi-Davky-a-restart).

WorkerConsole, Windows služba i webový hostitel mohou používat stejnou logiku Lib. Zvažte životnost hostitele: recyklace IIS může přerušit práci, proto u důležitých úloh musí být postup obnovitelný.
