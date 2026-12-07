# Sensitive: generation, outputs and auditing

[Čeština](CS-Bezpecnost-Sensitive) · [English](EN-Sensitive-data-protection) · [Home](Home)

`[KocStack.Reflection.Sensitive]` marks a property containing sensitive data. EF can still read and persist the original value. The attribute does not encrypt storage or authorize changes.

This guide covers the changes prepared on 7 December 2026. Generator, API and audit changes are in working sources and require a corresponding release before deployment. The baseline source versions are Core 1.0.5 and Web 1.0.6. The earlier global host registration and request filter were removed.

## Database metadata

Add a standalone line to the column description:

```text
@efmodeltools.attributes: [{"name":"Sensitive"}]
```

EFModelTools generates the corresponding CLR property attribute:

```csharp
[global::KocStack.Reflection.SensitiveAttribute]
public string? Secret { get; set; }
```

Physical column names can differ from CLR property names. Audit configuration uses CLR names; SQL projections use physical names.

## Existing audit configuration

The model generator adds configuration such as:

```csharp
[global::KocStack.Web.EfCoreHistory.AuditModeAttribute(
    LogHashProperties = "Secret", LogObject = false)]
public partial class Configuration { }
```

If a partial class with the same fully qualified name already has `AuditMode`, it updates that attribute instead of adding a duplicate. Otherwise it adds the attribute to the generated model. It searches the data project, excluding generated output, `bin` and `obj`. A data project using this audit feature must already reference KocStack.Web; the generator does not add dependencies.

Manual hash entries and other arguments are preserved. Sensitive names are merged without duplicates. The `// EFModelTools Sensitive audit: ...` comment tracks only generator-owned entries, allowing removed annotations to remove only managed names. Do not edit that comment. Nonliteral `LogHashProperties` expressions are rejected rather than guessed.

`LogObject = false` prevents a second copy of the complete entity from bypassing property hashes. It is also enforced on existing partial attributes. After the last sensitive annotation is removed, whole-object logging remains disabled until deliberately changed.

Disable automatic updates explicitly above the attribute when the application takes responsibility:

```csharp
#warning EFModelTools: sensitive-audit off
[AuditMode(LogHashProperties = "Secret", LogObject = false)]
public partial class Configuration { }
```

The comment form `// EFModelTools: sensitive-audit off` is also supported. Both leave the attribute untouched.

Dry-run does not change manual partial files. Apply publishes prepared partial updates in the same rollback operation as models and context. Ambiguous attributes or invalid expressions fail before publication.

Existing property hashes cover insert, update and, with the focused correction, delete. These are existing MD5 change fingerprints, not encryption or password hashing. Manual audit records, custom hooks and unrelated logging require explicit protection.

## Lists, grid schemas and exports

`CreateControllersFromDb` emits an explicit public-column projection for annotated models:

```csharp
TableName = "(SELECT [Id], [PublicValue] FROM [dbo].[Configuration]) AS [_sensitive]";
```

Sensitive columns never reach the standard grid source, including schema loading, paging and ordinary exports. Generated controllers retain the original table for updates and preserve the original base URL. SQL Server and PostgreSQL use separate identifier escaping. Sensitive primary keys are rejected.

Run `--update-generated --dry-run` first, inspect the output, then run `--update-generated`. Manual controllers are preserved. Custom SQL, joins, exports and constructor hooks can replace the source and require application-specific verification. An entity attribute does not automatically follow SQL aliases or dictionaries.

## Standard API and custom output

The updated `EFTableController<T>` uses the existing `SensitiveJson.Serialize` for annotated models returned by `ApiAdd`, `ApiItem` and `ApiSaveInternal`. Sensitive output properties are omitted without modifying the entity or input deserialization. Unannotated models retain their previous typed output. Caught exceptions for annotated models do not expose raw exception text.

A custom endpoint can serialize explicitly:

```csharp
using KocStack.Runtime.Serialization;

return Content(SensitiveJson.Serialize(entity), "application/json; charset=utf-8");
```

`SensitiveJson` and `SensitiveContractResolver` belong to KocStack.Web while retaining the namespace `KocStack.Runtime.Serialization`. This response uses the existing Newtonsoft helper contract; global System.Text.Json options and negotiation of other output formats do not apply. This is not global System.Text.Json registration. Custom endpoints, automatic MVC validation, middleware and Razor forms are outside this focused change.

`CopyData` does not automatically detect omitted sensitive fields. Applications must preserve hidden values through their input model or save override. Reading a filtered detail and posting the same JSON back is insufficient for safely updating sensitive configuration.

## Logging

```csharp
using KocStack.Log;
using KocStack.Runtime.Serialization;

Logger.WriteMessage(Logger.LevelInfo, "Konfigurace změněna",
    SensitiveJson.SerializeForLog(entity));
```

Diagnostic snapshots replace sensitive values with `[REDACTED]`. Logger has no new `WriteData` method. Core-only applications can pass `SensitiveData.Snapshot` to their existing serializer. Secrets already interpolated into text, request bodies, headers or exception messages are not detected automatically.

## Verification and release

Focused source checks passed on .NET 8 and .NET 10: insert/update/delete audit, original entity preservation, three standard API outputs, writable input, unchanged unannotated output and caught exception redaction. Model-generator regression tests cover partial attributes, merging, opt-out, invalid input and repeatability. Controller-generator tests cover physical mappings, both SQL dialects and identifier escaping.

Before enabling an actual column, publish and pin the corresponding tool and package versions, regenerate models and controllers, and verify the full application with a unique test value. Include custom forms, validation, SQL, logs and audit hooks. This change does not itself upgrade consumer packages or alter databases.
