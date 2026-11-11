# Setting up an audited context

[Čeština](CS-Historie-zmen-Zapojeni) · [English](EN-Setting-up-an-audited-context) · [Home](Home)

## History entity

Implement IDataHistory in the application's history model. When generated columns use different names, provide a partial adapter with NotMapped properties or explicit mapping rather than accidentally creating a second set of columns.

```csharp
using KocStack.Web.EfCoreHistory;

[AuditMode(LogObject = false, LogPropertyChange = false, LogStack = false)]
public class DemoHistory : IDataHistory
{
    public long DataHistoryID { get; set; }
    public int? DataTableID { get; set; }
    public long DataID { get; set; }
    public DateTime? Created { get; set; }
    public long? Data2ID { get; set; }
    public long? DataUserID { get; set; }
    public string OperationCode { get; set; } = "";
    public string Data { get; set; } = "";
    public string Description { get; set; } = "";
    public long Attributes { get; set; }
    public string StackTrace { get; set; } = "";
    public string Columns { get; set; } = "";
}
```

Disable auditing of the history entity itself to avoid recursively recording history writes. Configure its key and adequate text column sizes in the database model.

## Context

```csharp
using KocStack.Web.EfCoreHistory;
using Microsoft.EntityFrameworkCore;

public class AuditedContext : KcsDbContextT<DemoHistory>
{
    public AuditedContext(DbContextOptions<AuditedContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
    public DbSet<DemoHistory> History => Set<DemoHistory>();
    protected override void OnModelCreating(ModelBuilder model)
    {
        base.OnModelCreating(model);
        model.Entity<Product>().ToTable("Product", "dbo");
        model.Entity<Product>().HasKey(x => x.ProductID);
        model.Entity<DemoHistory>().ToTable("datahistory", "dbo");
        model.Entity<DemoHistory>().HasKey(x => x.DataHistoryID);
    }
    public override int GetOrCreateDataTableID(string tableName)
    {
        // Demo-only fixed catalog for a single entity.
        if (tableName == nameof(Product)) return 1;
        throw new InvalidOperationException($"Chybí katalog tabulky: {tableName}");
    }
}
```

The fixed catalog value 1 is only for the demo entity and must correspond to a prepared catalog row. Production GetOrCreateDataTableID should safely find/create the application's table catalog entry. Returning zero suppresses the default history insert; it is not an appropriate silent fallback for broken mapping. Check the actual AuditEntry.TableName when physical and CLR names differ.

Entity properties do not create approved database schema by themselves. Prepare the history table through the application's schema process.

## User context and saving

```csharp
// options use the required provider and connection string.
using var db = new AuditedContext(options);
db.DataUserID = currentUserId;
db.AppContext = 1;
db.Description = "Změna názvu produktu";
var item = db.Products.Single(x => x.ProductID == productId);
item.Name = "Nový název";
db.SaveChanges();
string operation = db.GetContextID();
```

The application supplies options, currentUserId and productId. Use a user-aware factory from controllers. Workers need a defined system identity and an operation description.

Test insert, update and delete, then inspect table ID, record ID, actor, values, changed columns and context correlation. Include database-generated keys, whose final history is completed after saving. Audit can involve multiple database saves. If business data and history must be atomic, use and test an explicit transaction with the real provider. EF InMemory does not validate relational transactions.
