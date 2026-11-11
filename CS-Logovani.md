# Logování a diagnostika

[Čeština](CS-Logovani) · [English](EN-Logging-and-diagnostics) · [Home](Home)

Záznam má říct, jaká operace proběhla, které položky se týkala a jak dopadla. Pro jeden běh používejte spojitelný identifikátor. `applicationlog` je provozní log, `datahistory` historie změn, `datalog` nebo projektový task log popis průběhu konkrétního záznamu.

- [Zapojení loggerů](CS-Logovani-Loggery): konzole, DB, soubor a více výstupů.
- [Diagnostika a dohled](CS-Logovani-Diagnostika): stav služby, verze, měření a IsAlive.

Logování má být použitelné i při nasazené aplikaci. Vývojové `Console.WriteLine` proto nahrazujte loggerem, případně přidejte konzolový výstup. U objektů s citlivými poli použijte [bezpečné logování](CS-Bezpecnost-Sensitive).
