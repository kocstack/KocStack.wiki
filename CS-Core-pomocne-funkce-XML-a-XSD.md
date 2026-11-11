# XML a XSD

[Čeština](CS-Core-pomocne-funkce-XML-a-XSD) · [English](EN-XML-and-XSD) · [Home](Home)

**Core**, namespace `KocStack.Xml`. Extension metody pracují s XmlElement, XmlDocument, XmlTextReader a textovým zápisem. Rozlišujte hledání podle local name a explicitního namespace.

```csharp
using System.Xml;
using KocStack.Xml;
var doc = new XmlDocument();
doc.LoadXml("<request><item code='A'>Ukázka</item></request>");
var item = doc.DocumentElement.FindSubElement("item");
string code = item.GetAttributeValue("code");
item.SetAttributeValue("code", "B");
```

`FindSubElementWithPath("a/b/c")` prochází cestu a `SubElementInnerText` vrací obsah. Typované varianty převádějí čísla a další hodnoty; ověřte jejich chování při neexistující nebo chybné hodnotě místo předpokladu, že vždy vyhodí výjimku. Pro stejnojmenné elementy v různých namespace použijte odpovídající přetížení.

## XSD validace

```csharp
var validator = KocStack.Xml.XsdValidator.CreateValidator(new[] { "contract.xsd" });
var result = validator.ValidateMessage("<request />");
bool valid = result.IsOk();
string messages = result.GetMessagesOneString(" | ");
```

Ukázka předpokládá dostupné schéma; XML musí odpovídat jeho kořenovému elementu a namespace. `CreateValidatorFromDirectory` načte sadu schémat a diagnostické metody pomáhají odhalit importy a kompilaci XSD. Pracujte s řízenou sadou schémat; návod neznamená povolení libovolných vzdálených importů.

`XsdUtils` a `XsdRestrictions` zpřístupňují vlastnosti schématu a omezení. `XmlNormalization` a `TextXmlHelper` jsou utility normalizace a zápisu, ne náhrada kryptografické XML canonicalization pro podepisování. Při vstupu zvenku nastavte parseru odpovídající omezení DTD/resolveru a velikosti podle požadavků aplikace.
