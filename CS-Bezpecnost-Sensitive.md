# Sensitive — ochrana citlivých vlastností

[Čeština](CS-Bezpecnost-Sensitive) · [English](EN-Sensitive-data-protection) · [Home](Home)

**Stav:** rozpracovaná větev pracovních zdrojů Core/Web 1.1.0, nikoli funkce garantovaná ve starších balíčcích. Podklady a existující testy pokrývají .NET 8/10. Před aktivací ověřte skutečné balíčky a hostitele aplikace.

## Atribut a zapojení

```csharp
public class PrivateSettings
{
    public string Name { get; set; } = "";
    [KocStack.Reflection.Sensitive]
    public string? Secret { get; set; }
}
```

```csharp
using KocStack.Web.Security;
builder.Services.AddControllersWithViews();
builder.Services.AddSensitiveDataProtection(); // před builder.Build()
```

Atribut označuje vlastnost včetně dědičnosti. EF dál čte a ukládá původní hodnotu. Standardní JSON výstup ji vynechá; audit a diagnostický snapshot nahradí hodnotu `[REDACTED]`. Nejde o šifrování DB, zamezení vstupní deserializace ani kontrolu oprávnění ke změně.

Registrace doplní System.Text.Json pro MVC a HTTP JSON plus filtr vstupu/validace. Vlastní `JsonSerializerOptions` lze chránit `ProtectSensitiveValues()`. Newtonsoft výstup potřebuje `SensitiveContractResolver`, případně odpovídající ochranu vlastního resolveru. Samotný atribut nedonutí libovolný cizí serializer respektovat tento kontrakt.


Serializační helpery `SensitiveJson` a `SensitiveContractResolver` patří do **Web**, i když zachovávají namespace `KocStack.Runtime.Serialization`. Core obsahuje atribut a reflexní redakci bez nového balíčku. Logger nemá metodu `WriteData`: bezpečný snímek serializujte explicitně a předejte původnímu `WriteMessage`. Aplikace pouze s Core může předat `SensitiveData.Snapshot` svému stávajícímu serializéru.

## Ukládání, grid a formulář

Standardní CopyData s registrovanou HTTP ochranou rozlišuje vynechanou citlivou vlastnost od explicitně uvedené hodnoty včetně `null`. Vynechaná zachová starou hodnotu; mimo registrovanou vstupní cestu ji CopyData nepřepíše. Aplikace dál rozhoduje, kdo smí pole měnit.

`EFTableController<T>` chrání definici gridu před filtrem/řazením a výsledná data před výstupem. Automatický FormItems citlivé pole nevykreslí. Vlastní alias SQL, anonymní projekce, ruční HTML, samostatný export či neodvozený controller musí citlivost zachovat explicitně. Atribut původní entity se sám nepřenese na slovník nebo přejmenovaný SQL sloupec.

## Bezpečné logování a audit

```csharp
KocStack.Log.Logger.WriteMessage(KocStack.Log.Logger.LevelInfo,
    "Změna nastavení", KocStack.Runtime.Serialization.SensitiveJson.SerializeForLog(settings));
string diagnostic = KocStack.Runtime.Serialization.SensitiveJson.SerializeForLog(settings);
var metadata = KocStack.Web.Security.SensitiveHttpLog.Create(httpContext);
```

`settings` a `httpContext` jsou objekty aplikace. `SensitiveHttpLog` vrací omezená metadata; nepřebírá URL, hlavičky ani tělo. Běžný stringový `Logger.Info($"{settings.Secret}")` už nepozná citlivost hodnoty vložené do textu. Přizpůsobte proto i vlastní middleware a výjimky.

Audit rediguje hodnoty před hooky a znovu před finální serializací včetně komprese. Ruční AuditEntry bez spolehlivé znalosti typu rediguje všechny hodnoty. Vlastní sink/export musí bezpečný kontrakt zachovat.

## Aktivace v projektu

1. Připněte odpovídající Core/Web a případně generátor atributů.
2. Zapojte hostitele i případné vlastní serializéry.
3. Projděte vlastní logování, projekce, exporty, validaci a chybové odpovědi.
4. Vložte unikátní testovací tajnou hodnotu a hledejte ji v každém výstupu a logu; v DB má zůstat původní.
5. Ověřte vynechané pole, explicitní změnu, null, vložení/smazání a audit.

Pro aktivaci vždy ověřte odpovídající vydání Core/Web a hostitelské testy; samotný generátor atributů ochranu neposkytuje.
