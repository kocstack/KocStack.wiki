# Vlastní editor pole

[Čeština](CS-Formulare-Vlastni-editor) · [English](EN-Custom-field-editor) · [Home](Home)

Původní GitHub návod ukazoval vlastní `FormItemDefault`, ale jeho přepsaná metoda již neodpovídá současnému podpisu. Moderní `RenderInputField` má na konci také parametr `bool? attrBoxesToRow = null`. Následující příklad je ověřen proti aktuálním společným zdrojům Web.

## Implementace

Editor vrací obyčejný textový input, escapuje název i hodnotu a respektuje read-only zobrazení. Použijte jej pro jednoduché názvy polí jako `Name`; pro komplexní kolekční binding přizpůsobte také ID a vazbu labelu podle konvence hostitele.

```csharp
using System.Globalization;
using System.Text.Encodings.Web;
using KocStack.Web;
using KocStack.Web.Bootstrap;

public sealed class EncodedTextDefaults : FormItemDefault
{
    public override string RenderInputField(FormItem me, string name,
        WebInputType inputType, object value, string caption,
        string extInputClass = null, bool? readOnly = null,
        string displayFormat = null, bool? attrBoxesToRow = null)
    {
        string field = HtmlEncoder.Default.Encode(name ?? "");
        string text = HtmlEncoder.Default.Encode(
            Convert.ToString(value, CultureInfo.InvariantCulture) ?? "");
        string ro = readOnly == true ? " readonly" : "";
        return $"<input type=\"text\" id=\"{field}\" name=\"{field}\" value=\"{text}\" class=\"form-control\"{ro}>";
    }
}
```

`FormItem` zajišťuje okolní formátování; tato metoda řeší samotný vstup. Příklad záměrně nemění CSS podle `extInputClass`, formát hodnoty ani dodatečné validační atributy. Pokud je potřebujete, doplňte je podle pravidel aplikace a jejich hodnoty také escapujte. Při delegování zpět na `me.RenderInputField` dejte pozor na opětovné použití stejného custom defaultu a rekurzi.

## Registrace při startu

```csharp
KocStack.Web.Bootstrap.FormItem.SetItemDefaults(new EncodedTextDefaults
{
    ColumnName = "Name",
    TableName = "Product",
    AllowEmptyValue = false
});
```

Registraci proveďte před prvním `FormItems.Create`. `TableName` musí odpovídat jménu, podle kterého formulář hledá defaults; globální registrace bez TableName ovlivní všechna stejně pojmenovaná pole. Read-only HTML není serverové oprávnění. `AllowEmptyValue=false` nenahrazuje požadovanou validaci modelu.

## Ověření

Otestujte hodnotu s uvozovkou a `<script>`, prázdnou/null hodnotu, editovatelný i read-only režim a skutečné odeslání na Save. Text nesmí vytvořit nový HTML atribut nebo element. Pro složitější prvek zachovejte názvy pro binding a zvlášť ověřte vstupní typ.

Ukázka byla sestavena se sdílenými zdroji; funkční kontrola ověřila escapování jména i hodnoty, null a read-only chování. [Zdrojové soubory a kontroly](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip). Související postup: [výchozí nastavení](CS-Formulare-Ciselniky-a-vychozi-nastaveni).
