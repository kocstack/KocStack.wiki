# Sensitive: generování, výstupy a audit

[Čeština](CS-Bezpecnost-Sensitive) · [English](EN-Sensitive-data-protection) · [Home](Home)

`[KocStack.Reflection.Sensitive]` označuje vlastnost s citlivou hodnotou. Backend ji dál čte a ukládá přes EF. Atribut nešifruje databázi ani nerozhoduje o oprávnění ke změně.

Tento návod popisuje doplnění podpory Sensitive z 7. 12. 2026. Úpravy generátoru, API a auditu jsou zatím v pracovních zdrojích; jejich přítomnost v nainstalovaném NuGet balíčku je nutné ověřit. Verze ve výchozích zdrojích jsou Core 1.0.5 a Web 1.0.6. Starší návrh s `AddSensitiveDataProtection`, `SensitiveRequestFilter` a automatickou ochranou formulářů byl odstraněn a nepoužívá se.

## Označení v databázovém modelu

Do metadat sloupce patří samostatný řádek:

```text
@efmodeltools.attributes: [{"name":"Sensitive"}]
```

EFModelTools přidá nad odpovídající CLR vlastnost:

```csharp
[global::KocStack.Reflection.SensitiveAttribute]
public string? Secret { get; set; }
```

Fyzický název sloupce a CLR název se mohou lišit. Audit používá CLR názvy, SQL projekce fyzické názvy.

## Audit přes existující AuditMode

Generátor připraví na entitě například:

```csharp
[global::KocStack.Web.EfCoreHistory.AuditModeAttribute(
    LogHashProperties = "Secret", LogObject = false)]
public partial class Configuration { }
```

Pokud existuje partial třída se stejným plným názvem a vlastním `AuditMode`, aktualizuje tento atribut místo přidání druhého. Jinak atribut umístí do generovaného modelu. Hledá v datovém projektu, mimo `ModelsGen`, `bin` a `obj`. Datový projekt používající audit musí odkazovat na KocStack.Web, kde `AuditModeAttribute` existuje; generátor závislost sám nepřidává.

Ruční názvy v `LogHashProperties` a ostatní argumenty zachová. Citlivé vlastnosti sloučí bez duplicit. Komentář `// EFModelTools Sensitive audit: ...` eviduje jen názvy přidané generátorem, takže po odznačení sloupce odstraní pouze jím spravované položky. Tento komentář ručně neupravujte. `LogHashProperties` musí být řetězcový literál; výraz nebo konstanta vyvolá chybu, aby se ruční nastavení nepřepsalo odhadem.

`LogObject = false` je pro citlivou entitu nutné: jinak by audit vedle hashovaných změn uložil také celý původní objekt. Automatika tuto hodnotu nastaví i v existující partial třídě. Po odstranění posledního Sensitive zůstane `LogObject = false`; obnovení ukládání celého objektu je vědomé ruční rozhodnutí.

Přímo nad atributem lze automatickou úpravu výslovně vypnout:

```csharp
#warning EFModelTools: sensitive-audit off
[AuditMode(LogHashProperties = "Secret", LogObject = false)]
public partial class Configuration { }
```

Podporovaný je i komentář `// EFModelTools: sensitive-audit off`. Vypnutí ponechá celý atribut beze změny a odpovědnost za ochranu přebírá aplikace.

Dry-run nemění ruční partial soubory. Při `--apply` se jejich změny publikují společně s modely a contextem se stejným obnovením původních souborů při chybě zápisu. Chybná či nejednoznačná definice se odmítne před publikováním.

Existující hashování auditu se používá pro vložení, změnu a po malé opravě také smazání. Jde o stávající MD5 otisk pro evidenci změny, nikoliv šifrování nebo bezpečné ukládání hesel. Ručně sestavené `AuditEntry`, auditní hooky a jiné logování musí aplikace chránit samostatně.

## Seznamy, schéma gridu a exporty

Generátor `CreateControllersFromDb` připraví pro model s citlivým sloupcem explicitní projekci místo celé tabulky, například:

```csharp
TableName = "(SELECT [Id], [PublicValue] FROM [dbo].[Configuration]) AS [_sensitive]";
```

Citlivý sloupec se do standardního zdroje gridu vůbec nedostane. Stejný zdroj používá načtení schématu, stránkování a běžné exporty. Generovaný controller zachová fyzickou tabulku pro aktualizace a původní základ URL. SQL Server a PostgreSQL používají vlastní escapování identifikátorů. Citlivý primární klíč generátor odmítne.

Nejdřív spusťte generátor s `--update-generated --dry-run`, zkontrolujte výstup a potom použijte `--update-generated`. Existující ruční controllery se nepřepisují. `PostConstructor`, vlastní SQL projekce, připojené tabulky a ruční exporty mohou standardní zdroj změnit; musí projít vlastní kontrolou. Atribut se nepřenáší na SQL alias ani slovník.

## Standardní API a vlastní výstupy

V upraveném `EFTableController<T>` používají `ApiAdd`, `ApiItem` a výsledek `ApiSaveInternal` pro citlivý model existující `SensitiveJson.Serialize`. Výstupní JSON citlivé vlastnosti vynechá, vstupní deserializace a původní EF entita se nemění. Neoznačené modely zachovávají původní výstup. Zachycené výjimky citlivého modelu se nevracejí se syrovým textem.

Vlastní endpoint může explicitně použít:

```csharp
using KocStack.Runtime.Serialization;

return Content(SensitiveJson.Serialize(entity), "application/json; charset=utf-8");
```

Helpery `SensitiveJson` a `SensitiveContractResolver` patří do KocStack.Web, i když namespace zůstává `KocStack.Runtime.Serialization`. Výstup používá kontrakt existujícího helperu Newtonsoft; globální nastavení System.Text.Json ani vyjednávání jiného výstupního formátu se na tuto odpověď neuplatní. Nejde o globální registraci System.Text.Json. Vlastní endpointy, předběžná validace MVC, middleware a Razor formuláře nejsou touto úpravou automaticky chráněné.

`CopyData` nemá automatické rozlišování vynechaného citlivého pole. Aplikace musí při editaci skryté hodnoty zachovat původní hodnotu a explicitní změny řešit vlastním vstupním modelem nebo přepsáním ukládání. Prosté načtení detailu a odeslání jeho JSON zpět není bezpečný způsob aktualizace citlivé konfigurace.

## Logování

```csharp
using KocStack.Log;
using KocStack.Runtime.Serialization;

Logger.WriteMessage(Logger.LevelInfo, "Konfigurace změněna",
    SensitiveJson.SerializeForLog(entity));
```

Diagnostický snímek nahradí citlivé hodnoty `[REDACTED]`. Logger se nerozšiřuje o `WriteData`. Samotný Core nabízí `SensitiveData.Snapshot`, který lze předat stávajícímu serializéru aplikace. Hodnotu již vloženou do textu, request body, hlaviček nebo výjimky logger automaticky nerozpozná.

## Ověření před nasazením

Ověřeno proti upraveným zdrojům na .NET 8 a .NET 10: audit vložení/změny/smazání, zachování backendové hodnoty, tři standardní API odpovědi, vstupní deserializace, chování neoznačeného modelu a zachycená výjimka. EFModelTools má regresní testy partial tříd, slučování, vypnutí, chyb a opakovatelnosti. Generátor controllerů testuje fyzické názvy, SQL Server/PostgreSQL a escapování.

Před aktivací konkrétního pole publikujte a připněte odpovídající verze nástrojů a balíčků, přegenerujte modely i controllery a otestujte celou aplikaci s unikátní testovací hodnotou. Vlastní formuláře, validace, SQL, logy a auditní hooky patří do tohoto ověření. Tato změna sama neaktualizuje balíčky ani databáze spotřebitelských aplikací.
