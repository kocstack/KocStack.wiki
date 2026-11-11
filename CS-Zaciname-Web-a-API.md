# První webový CRUD a API

[Čeština](CS-Zaciname-Web-a-API) · [English](EN-First-MVC-CRUD-and-API-application) · [Home](Home)

**Modul:** Web + Core + EF provider aplikace. Ukázka je místní vývojová administrace nad SQL Serverem; přihlášení a autorizaci doplňte před zpřístupněním podle [bezpečnosti](CS-Bezpecnost-Autentizace-a-opravneni).

## 1. Model a DbContext

Vytvořte ASP.NET Core MVC projekt, přidejte připnutý `KocStack.Web` a EF SQL Server provider ve verzi kompatibilní s celým projektem. Při použití zdrojového Web10 je základem EF10, u balíčkového Web10P EF8; [podrobnosti](CS-Architektura-Verze-a-kompatibilita).

```csharp
using Microsoft.EntityFrameworkCore;
using System.ComponentModel.DataAnnotations;

public class Product
{
    public long ProductID { get; set; }
    [Required]
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}

public class DemoContext : DbContext
{
    public DemoContext(DbContextOptions<DemoContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
    protected override void OnModelCreating(ModelBuilder model)
    {
        model.Entity<Product>().ToTable("Product", "dbo");
        model.Entity<Product>().HasKey(x => x.ProductID);
        model.Entity<Product>().Property(x => x.Name).HasMaxLength(200);
        model.Entity<Product>().Property(x => x.Price).HasPrecision(18, 2);
    }
}
```

Pro existující DB vygenerujte model database-first. Pro tuto ukázku připravte tabulku explicitně:

```sql
CREATE TABLE dbo.Product (
    ProductID bigint IDENTITY(1,1) NOT NULL PRIMARY KEY,
    Name nvarchar(200) NOT NULL,
    Price decimal(18,2) NOT NULL
);
```

Tento jednoduchý context ještě nevede audit. [Auditovaný context](CS-Historie-zmen-Zapojeni) jej doplní v dalším kroku.

## 2. Controller

Soubor `Areas/Demo/Controllers/ProductController.cs`:

```csharp
using KocStack.Web.Mvc;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

[Area("Demo")]
public class ProductController : EFTableController<Product>
{
    public ProductController() { TableName = "dbo.Product"; }
    public override DbContext GetDbContext()
    {
        var cs = KocStack.Configuration.ConfigurationManager
            .ConnectionStrings["db"].ConnectionString;
        var options = new DbContextOptionsBuilder<DemoContext>()
            .UseSqlServer(cs).Options;
        return new DemoContext(options);
    }
}
```

Výchozí klíč je `ProductID`, tedy název CLR typu + `ID`. Pro tabulku s `product_id` nastavte `PrimaryKey = "product_id"` a přizpůsobte EF mapování. Obecný CRUD používá číselné `long`/`int` ID; složené nebo textové klíče potřebují vlastní obsluhu.

## 3. Inicializace v Program.cs

```csharp
using Microsoft.AspNetCore.Mvc.Routing;

KocStack.Configuration.ConfigurationManager.SetConfigurationFileName("kocstack.config");
KocStack.Log.Logger.SetLogWriter(new KocStack.Log.ConsoleLogger());
KocStack.Web.Bootstrap.BSEnvironment.SetUpStyle(
    KocStack.Web.Bootstrap.BSEnvironment.StyleChoice.B5);

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllersWithViews().AddJsonOptions(options =>
    options.JsonSerializerOptions.PropertyNamingPolicy = null);
builder.Services.AddHttpContextAccessor();
builder.Services.AddAuthorization();
var app = builder.Build();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapControllers();
app.MapControllerRoute("areas", "{area:exists}/{controller=Home}/{action=Index}/{id?}");
app.MapControllerRoute("default", "{controller=Home}/{action=Index}/{id?}");
KocStack.Core.Web.HttpContext.Configure(
    app.Services.GetRequiredService<IHttpContextAccessor>());
KocStack.Web.KSControlBase.urlHelperFactory =
    app.Services.GetRequiredService<IUrlHelperFactory>();
app.Run();
```

Nepřepisujte tyto registrace bez rozmyslu v existujícím hostiteli; doplňte je do jeho pipeline. Pro Razor ponechte generované `_ViewImports.cshtml` s MVC tag helpery.

## 4. Views a první ověření

V `Views/Shared/Index.cshtml`:

```cshtml
@model KocStack.Web.Mvc.SimpleModel
@KocStack.Web.Grid.KocTableTagHelper.RenderGridForm(Model)
```

V `Views/Shared/Item.cshtml`:

```cshtml
@model Product
<form method="post" action="@Url.Action("Save")">
    @KocStack.Web.Bootstrap.FormItems.Create(Model, false)
    @(new KocStack.Web.Bootstrap.FormActionPanel())
</form>
```

Do `<head>` layoutu vložte `@(new KocStack.Web.KcsInclude(false))`. Pro lokální resources se použije `KocStackContentController`; ověřte dostupnost `/kocstackcontent/content/allAlways.js` a příslušných B5 souborů. Nepřidávejte zároveň druhou nekompatibilní kopii jQuery/Bootstrap ze šablony MVC. Pokud aplikace běží pod virtuální cestou, používejte URL helpery.

Otevřete `/Demo/Product`, založte záznam a v DB ověřte jeho obsah. Poté vyzkoušejte API:

```http
GET /Api/Demo/Product/List?page=1&rows=20&sidx=ProductID&sord=asc
GET /Api/Demo/Product/Add
PUT /Api/Demo/Product/Save
Content-Type: application/json

{"ProductID":0,"Name":"Ukázka","Price":125.50}
```

`Add` vrací nový model, nezapisuje jej. `Save` vytvoří nebo upraví záznam. Uchovejte skutečné ID odpovědi pro `Item/{id}` a `Delete/{id}`. Přesné trasy a odpovědi popisuje [CRUD API](CS-Controllery-API).
