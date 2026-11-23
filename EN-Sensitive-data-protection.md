# Sensitive data protection

[Čeština](CS-Bezpecnost-Sensitive) · [English](EN-Sensitive-data-protection) · [Home](Home)

**Availability:** these are development APIs described from an inspected Core/Web implementation. They are not guaranteed in older packages; confirm your actual release and host before activation. The documented host path targets .NET 8/10.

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
builder.Services.AddSensitiveDataProtection(); // before builder.Build()
```

Sensitive marks an inherited property without preventing EF reads/writes. Normal protected JSON output omits it, while audit/diagnostic snapshots redact the value. It is not database encryption, input deserialization prevention or authorization to modify the field.

Registration configures MVC/HTTP System.Text.Json and input/validation protection. ProtectSensitiveValues can protect custom JsonSerializerOptions. Newtonsoft requires SensitiveContractResolver or equivalent protection in the application's custom resolver; unrelated serializers do not automatically understand the attribute.

With registered HTTP protection, standard CopyData distinguishes omitted fields from explicitly supplied values, including null. Omitted sensitive fields retain their previous value. Outside the registered input path CopyData does not overwrite them. The application still decides who may change them.

Standard EFTableController protects grid definitions before filtering/sorting and data before output. Generated forms omit sensitive fields. SQL aliases, anonymous projections, custom controllers, handwritten editors and export renderers must carry the protection explicitly; entity attributes do not automatically transfer to dictionaries or renamed columns.

```csharp
KocStack.Log.Logger.WriteMessage(KocStack.Log.Logger.LevelInfo,
    "Změna nastavení", KocStack.Runtime.Serialization.SensitiveJson.SerializeForLog(settings));
string diagnostic = KocStack.Runtime.Serialization.SensitiveJson.SerializeForLog(settings);
var metadata = KocStack.Web.Security.SensitiveHttpLog.Create(httpContext);
```

The application supplies settings and httpContext. SensitiveHttpLog deliberately limits metadata rather than copying URLs, headers or bodies. A secret already interpolated into a string log cannot be detected by the original string logger. Review middleware and exception logging too.

Audit redacts values before hooks and final serialization, including compression. A manual entry with no reliable source type redacts values conservatively. Custom sinks must preserve the contract.

Pin compatible artifacts, register the host and serializers, inspect custom outputs/logs, then test with a unique dummy secret. Search every JSON response, validation/error output, grid, export, audit and log. Verify omitted versus explicit values, null, insert, update and delete while the original database value remains intact.

`SensitiveJson` and `SensitiveContractResolver` are implemented in **Web**, while retaining the `KocStack.Runtime.Serialization` namespace. Core keeps the attribute and reflection-based redaction without a new package. Logger does not add `WriteData`: serialize the safe snapshot explicitly and pass it to the existing `WriteMessage`. Core-only applications can pass `SensitiveData.Snapshot` to their existing serializer.
