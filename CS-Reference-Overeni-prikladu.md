# Ověření příkladů a zdrojové ukázky

Aktualizace 7. 12. 2026: předchozí počty testů jsou historický záznam před revertem. Aktuální Sensitive používá explicitní serializaci a generované auditní nastavení. Cílené kontroly API/auditu prošly na .NET 8 a .NET 10; nejde o ověření publikovaných balíčků.

[Čeština](CS-Reference-Overeni-prikladu) · [English](EN-Verification-and-example-code) · [Home](Home)

Dokumentace byla porovnána se sdílenými zdroji Core/Web. Veřejná verze neobsahuje privátní umístění repozitářů ani postupy pro konkrétní interní nasazení.

Referenční ověření sestavilo C# úryvky a MVC/Razor ukázky na .NET 10. Patnáct funkčních kontrol zahrnovalo konfiguraci, kompresi, XML, mapování tabulek, serializaci, worker, citlivé výstupy, EF audit vložení/změny/smazání, grid a hostitelské registrace. Lokální HTTP test ověřil nový model, formulář, embedded soubory a CRUD nad izolovaným EF InMemory. Zvláštnost validační odpovědi popisuje [API](CS-Controllery-API).

Nové návody [vlastního editoru](CS-Formulare-Vlastni-editor) a [vlastního sloupce](CS-Gridy-Vlastni-sloupec) byly sestaveny proti skutečným podpisům metod a testují escapování, null a read-only. [Zdrojový archiv ukázek](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip) obsahuje obecné třídy a kontroly k zapojení do testovacího projektu s kompatibilním KocStack.Web; postup je v README.

EF InMemory neověřuje SQL dialekt, relační transakce, DB constraints, zámky ani skutečné stránkování/count. Externí SOAP/WCF integrace, reálný failover, všechny historické cíle, IIS nasazení a vydání balíčků těmito kontrolami ověřeny nebyly. Vývojové API jako Sensitive vyžaduje odpovídající artefakty. Oprávnění, vlastní exporty a hostitelskou serializaci otestujte v konkrétní aplikaci.
