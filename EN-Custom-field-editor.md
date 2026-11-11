# Custom field editor

[Čeština](CS-Formulare-Vlastni-editor) · [English](EN-Custom-field-editor) · [Home](Home)

The original wiki override no longer matched the inspected method signature. Modern RenderInputField also has a final `bool? attrBoxesToRow = null` argument.

## Implementation

This minimal editor returns a text input, encodes both name and value, and honors read-only rendering. It targets simple field names such as Name. Complex collection binding also requires the host's ID/label conventions.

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

FormItem supplies surrounding layout. This override only renders the input; it intentionally does not implement extInputClass, displayFormat or additional validation attributes. Add and encode those when needed. Delegating back through the same custom default can introduce recursion, so inspect the rendering path before doing so.

## Register at startup

```csharp
KocStack.Web.Bootstrap.FormItem.SetItemDefaults(new EncodedTextDefaults
{
    ColumnName = "Name",
    TableName = "Product",
    AllowEmptyValue = false
});
```

Register before the first FormItems.Create. TableName must match the lookup context used by the form; a global default affects every field with the same name. Read-only markup is not authorization, and AllowEmptyValue=false does not replace model validation.

Tests cover quote/HTML characters in name and value, null, and read-only mode. Also verify real Save binding in your host. The implementation and registration were compiled against the current shared Web sources. See [field defaults](EN-Lookups-and-shared-field-defaults).

[Download the source and checks](https://raw.githubusercontent.com/wiki/kocstack/KocStack/examples/KocStack-UI-examples.zip).
