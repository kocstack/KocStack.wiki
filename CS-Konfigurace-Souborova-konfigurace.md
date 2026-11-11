# Souborová konfigurace

[Čeština](CS-Konfigurace-Souborova-konfigurace) · [English](EN-File-configuration) · [Home](Home)

**Core:** `KocStack.Configuration.ConfigurationManager`. Nastavení má XML strukturu podobnou app.config, ale načítá hierarchii adresářů od kořene k adresáři aplikace. Bližší definice obvykle přepíše vzdálenější; `lockItem="1"` může hodnotu uzamknout.

```xml
<configuration>
  <appSettings>
    <add key="ExternalSystem" value="url=https://example.invalid/api;timeout=30" />
    <add key="BatchSize" value="200" lockItem="1" />
  </appSettings>
</configuration>
```

```csharp
using KocStack.Configuration;
ConfigurationManager.SetConfigurationFileName("kocstack.config");
int batchSize = ConfigurationManager.AppSettingsInt("BatchSize", 100);
bool debugSql = ConfigurationManager.AppSettingsBool("DebugSQL", false);
string system = ConfigurationManager.AppSettingsString("ExternalSystem", "");
var parsed = new KocStack.Core.Configuration.ConnectionStringParser(system);
string url = parsed.GetValue("url", "https://example.invalid/api");
int timeout = parsed.GetValue("timeout", 30);
```

`ConnectionStringParser` je v namespace **KocStack.Core.Configuration**, zatímco ConfigurationManager je v **KocStack.Configuration**. Tento rozdíl zachovejte.

## Hostitel a externí soubor

V ASP.NET Core lze před prvním čtením předat `builder.Configuration` pomocí `SetNetCoreConfiguration`. Pravidla načtení z hostitelské konfigurace se nacházejí v `ConfigurationValues.LoadNetConfig`; nepředpokládejte libovolné mapování vlastního JSON objektu na XML sekce.

Klíč `__NEAREST_CONFIG_FILE` odkazuje na explicitní externí soubor. Je vhodný při mapování configu do kontejneru. Název klíče lze změnit přes `nearest_config_file_key_name`.

Pro izolované testy nastavte `SetUnitTestingDirectory(adresar)` před načtením. Jinak může test zdědit config z adresářů nad svým výstupem. Config je načítán a cachován; upravení souboru není obecnou náhradou mechanismu GlobalConfig pro živou změnu.

## Sekce a citlivé hodnoty

Vedle `appSettings` a `connectionStrings` implementace umí i `namedLists`. Základní hierarchii aplikujte na konkrétní položky, nikoli kopírováním všech konfigurací mezi prostředími. AES helper umožňuje substituce `{DECRYPT:...}`, ale heslo pro dešifrování musí dodat hostitel; nejde o správu tajemství sama o sobě.

`GetDebugInfo()` pomáhá zjistit původ hodnot, jeho úplný výstup nezveřejňujte bez kontroly citlivých údajů. Při problému ověřte adresář aplikace, soubory v předcích, `lockItem`, hostitelské nastavení a externí config v tomto pořadí.
