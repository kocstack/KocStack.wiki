# XML and XSD

[Čeština](CS-Core-pomocne-funkce-XML-a-XSD) · [English](EN-XML-and-XSD) · [Home](Home)

**Core, KocStack.Xml.** Extensions operate on XML elements/documents/readers and text output. Distinguish local-name lookup from namespace-qualified lookup.

```csharp
using System.Xml;
using KocStack.Xml;
var doc = new XmlDocument();
doc.LoadXml("<request><item code='A'>Ukázka</item></request>");
var item = doc.DocumentElement.FindSubElement("item");
string code = item.GetAttributeValue("code");
item.SetAttributeValue("code", "B");
```

FindSubElementWithPath follows a slash-separated path; SubElementInnerText reads content. Check the typed helpers' behavior for missing or malformed values instead of assuming every method throws. Use a namespace-qualified overload when identical names exist in different namespaces.

## Schema validation

```csharp
var validator = KocStack.Xml.XsdValidator.CreateValidator(new[] { "contract.xsd" });
var result = validator.ValidateMessage("<request />");
bool valid = result.IsOk();
string messages = result.GetMessagesOneString(" | ");
```

Provide an actual contract.xsd; the input root and namespace must match it. Directory-based loading and diagnostic methods help inspect schema sets and imports. Use a controlled schema set rather than allowing arbitrary remote imports.

XsdUtils and XsdRestrictions expose schema metadata. XmlNormalization/TextXmlHelper are text/XML utilities, not cryptographic XML canonicalization. Configure parser DTD/resolver and size limits for untrusted input according to the application.
