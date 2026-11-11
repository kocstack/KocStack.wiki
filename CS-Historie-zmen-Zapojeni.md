# Zapojení auditovaného contextu

[Čeština](CS-Historie-zmen-Zapojeni) · [English](EN-Setting-up-an-audited-context) · [Home](Home)

## 1. Entita historie a mapování

Vlastní tabulka historie implementuje `IDataHistory`. U generovaných lowercase sloupců vytvořte partial adaptér s `NotMapped` vlastnostmi nebo explicitním EF mapováním; nevytvářejte omylem druhou sadu sloupců.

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

Atribut vypne audit vlastní historie. Jinak by zápis historie mohl generovat další historii. Mapujte `DataHistoryID` jako klíč a zvolte dostatečně velké textové sloupce podle modelu projektu.

## 2. Context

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
        // Jen ukázkový pevný katalog jedné entity.
        if (tableName == nameof(Product)) return 1;
        throw new InvalidOperationException($"Chybí katalog tabulky: {tableName}");
    }
}
```

Produkční implementace `GetOrCreateDataTableID` vyhledá nebo bezpečně založí položku v projektovém katalogu `datatable`. Hodnota `1` v příkladu musí odpovídat připravenému katalogu. Vrácení nuly znamená, že výchozí implementace historii nevloží; není to vhodná tichá náhrada chybného mapování.

Pokud entity mapujete na jiné fyzické názvy, ověřte skutečný `AuditEntry.TableName` a podle něj adaptujte katalog. Vlastní vlastnosti typu `DataHistoryID` nejsou automatické DDL: schéma historie musí vzniknout schválenou databázovou změnou.

## 3. Uživatelský kontext a uložení

```csharp
// options mají správný provider a connection string.
using var db = new AuditedContext(options);
db.DataUserID = currentUserId;
db.AppContext = 1;
db.Description = "Změna názvu produktu";
var item = db.Products.Single(x => x.ProductID == productId);
item.Name = "Nový název";
db.SaveChanges();
string operation = db.GetContextID();
```

`options`, `currentUserId` a `productId` zde dodává aplikace. U controlleru použijte továrnu, která nastaví skutečného uživatele. U WorkerConsole nastavte definovanou systémovou identitu a popis účelu.

## 4. Ověření

Otestujte vložení, úpravu a smazání. V datahistory ověřte tabulku, ID, uživatele, hodnoty, seznam sloupců a spojení přes context ID. Zkontrolujte i entity s DB generovaným klíčem, jejichž finální audit se doplňuje až po uložení.

Audit může znamenat více než jeden zápis `SaveChanges`. Pokud business data a historie musejí být atomické, použijte explicitní transakci a ověřte chybovou cestu proti skutečnému provideru. Paměťový EF provider neověří relační transakci.
