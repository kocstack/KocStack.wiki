# Embedded resources a cesty

[Čeština](CS-Core-pomocne-funkce-Resources-a-cesty) · [English](EN-Embedded-resources-and-paths) · [Home](Home)

Resources umožní distribuovat šablonu spolu s knihovnou. Nastavte souboru v projektu `EmbeddedResource`; při nasazení pak není nutné doufat, že někdo ručně přikopíruje šablonu.

```xml
<ItemGroup>
  <EmbeddedResource Include="Templates\message.xml" />
</ItemGroup>
```

```csharp
string template = KocStack.Core.Reflection.AssemblyTools.GetResourceString(
    typeof(TransferItem).Assembly, "message.xml", true);
```

Typ musí být ze stejné assembly, ve které je resource vložený. `byEndFileName=true` hledá podle konce názvu; v assembly nesmí být nejednoznačné stejné konce. Pro přesné jméno použijte úplný manifest resource name a příslušné přetížení. `GetFromResource` vrací bajty, `GetResourceStringSafe` je varianta s jiným chováním při selhání.

## Úpravy za běhu při vývoji

```xml
<configuration>
  <appSettings>
    <add key="KocStack.EnableResourceDevelpment" value="true" />
    <add key="KocStack.ResourceDevelopmnetTopFolder" value="$DemoAplikace.sln" />
  </appSettings>
</configuration>
```

První klíč přepne načítání na zdrojové soubory, druhý určí horní adresář; `$` varianta vyhledá kořen podle souboru solution. Zachovejte historické překlepy **Develpment** a **Developmnet** přesně. Příklady v prezentacích je někdy mají jinak.

Pro produkci vývojový resource režim vypněte. Jinak se význam programu může měnit podle obsahu pracovního adresáře mimo distribuovanou assembly.

`KSEnvironment.FindRootDirectory` a `FindRootFileName` hledají směrem k předkům; nejsou vyhledáváním všech disků. `GetCurrentMachineName` a `GetKocstackEnvironment` pomáhají s identifikací prostředí. Při více instancích na serveru samotné jméno stroje nemusí stačit jako identita instance.
