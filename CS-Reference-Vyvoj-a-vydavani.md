# Vývoj a vydávání KocStacku

[Čeština](CS-Reference-Vyvoj-a-vydavani) · [English](EN-Developing-and-releasing-KocStack) · [Home](Home)

Core a Web mají samostatné zdroje a sdílené source projekty. Zdrojové varianty Web odkazují na Core projektem, balíčkové varianty s příponou P používají NuGet. Při práci se zdroji zachovejte požadované relativní uspořádání checkoutů.

Změnu sdíleného souboru zahrňte do projitems a ověřte na dotčených cílech. Vlastnosti balíčků a dependency skupiny nuspec musí souhlasit. Před spuštěním build skriptu rozlišujte sestavení, kopírování výstupů, vytvoření balíčku a jeho publikaci. Již vydaný balíček nepřepisujte pod stejným číslem.

Zkontrolujte zejména rozdíl EF mezi Web10 a Web10P. Aplikace aktualizujte explicitně, ne záměnou náhodných lokálních DLL. Testy konkrétní funkce nejsou úplná regrese všech oblastí frameworku.

Změna veřejného chování má doplnit návod, příklady a kompatibilitu v obou jazycích. Zachovávejte odkazy na stránky a zapisujte skutečný rozsah ověření: kompilaci, paměťový test, DB integraci či nasazení. Veřejná dokumentace nesmí obsahovat privátní connection stringy, interní URL repozitářů nebo přístupové údaje konkrétní aplikace.
