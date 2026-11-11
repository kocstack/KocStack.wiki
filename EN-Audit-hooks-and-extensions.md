# Audit hooks and extensions

[Čeština](CS-Historie-zmen-Hooky-a-rozsireni) · [English](EN-Audit-hooks-and-extensions) · [Home](Home)

## AuditMode

```csharp
[KocStack.Web.EfCoreHistory.AuditMode(
    LogObject = false, LogPropertyChange = true, LogStack = false)]
public partial class Customer { }
```

LogObject controls the entity snapshot, LogPropertyChange old/new values and LogStack the stack trace. LogIChangeTrigger controls rescanning changes made by hooks. LogHashProperties names fields whose values use the historical MD5 hash; it is neither encryption nor a general substitute for Sensitive. A full LogObject snapshot can still contain the value unless separately protected.

## Entity hooks

```csharp
public sealed class TrackedItem : KocStack.Web.EfCoreHistory.ISave
{
    public long ChangedBy { get; set; }
    public void BeforeSave(long DataUserID) { ChangedBy = DataUserID; }
}
```

ISave.BeforeSave receives the user ID. IChangeTrigger.BeforeChangeSave also receives the DbContext and EntityEntry. Use these hooks for technical metadata or deliberate denormalization. Keep business workflows explicit in application services so ordering and transactions remain understandable.

Creating entities inside a hook does not recursively trigger every hook on those entities. Verify the derived changes and their history. AuditChanges=false and SkipISave are different switches; disabling audit does not mean disabling every pre-save action.

IExtHistory.ExtHistoryID supports a second history link. IExtendHistoryColumns.GetCustomHistoryColumns extends the changed-column list. For domain IDs in additional history columns, override InsertAuditEntry(AuditEntry,string) and extend both the EF model and database schema.

ResetContextID creates a new operation identifier for an existing context. A human-readable description is not unique; pass a shared application correlation ID explicitly across multiple contexts.

## Compression and manual entries

```csharp
KocStack.Web.EfCoreHistory.AuditEntry.UseGZAuditEntry = true;
```

Readers must understand the GZ: format through GZipCompress.DecompressStringUTF8GZ. CreateUpdateFix and SetFixOldNewValue support explicit repair entries. Raw SQL does not gain automatic EF history by creating an AuditEntry elsewhere.

A separate history destination needs an explicit transaction and failure policy. Custom sinks and export hooks must preserve Sensitive redaction where applicable rather than leaking values during serialization.
