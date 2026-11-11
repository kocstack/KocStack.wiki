# First MVC CRUD and API application

[Čeština](CS-Zaciname-Web-a-API) · [English](EN-First-MVC-CRUD-and-API-application) · [Home](Home)

**Modules: Web and Core, plus the application's EF provider.** This is a local development administration example. Add [authentication and authorization](EN-Authentication-and-application-permissions) before exposing it to users.

## Entity and context

Create an ASP.NET Core MVC application and pin compatible KocStack.Web and EF SQL Server packages. Source Web10 and package-oriented Web10P may use different EF major versions; see [compatibility](EN-Versions-and-compatibility).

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

For an existing database generate the model database-first. For this isolated example create the table explicitly:

```sql
CREATE TABLE dbo.Product (
    ProductID bigint IDENTITY(1,1) NOT NULL PRIMARY KEY,
    Name nvarchar(200) NOT NULL,
    Price decimal(18,2) NOT NULL
);
```

This basic DbContext does not yet write audit history. [Audited context setup](EN-Setting-up-an-audited-context) adds that capability.

## Controller

Place the controller in `Areas/Demo/Controllers/ProductController.cs`:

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

The default key is the CLR type name plus ID, here ProductID. Override PrimaryKey for another naming convention and align the EF mapping. Standard CRUD expects a numeric int/long key. Composite and textual keys require custom handling.

## Host initialization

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

Merge these registrations into an existing host rather than duplicating its pipeline. Keep MVC tag helpers in `_ViewImports.cshtml`. Configure HTTP context access and URL helpers before rendering controls. Preserve JSON property names if the frontend uses database naming.

## Shared views

`Views/Shared/Index.cshtml`:

```cshtml
@model KocStack.Web.Mvc.SimpleModel
@KocStack.Web.Grid.KocTableTagHelper.RenderGridForm(Model)
```

`Views/Shared/Item.cshtml`:

```cshtml
@model Product
<form method="post" action="@Url.Action("Save")">
    @KocStack.Web.Bootstrap.FormItems.Create(Model, false)
    @(new KocStack.Web.Bootstrap.FormActionPanel())
</form>
```

Add `@(new KocStack.Web.KcsInclude(false))` to the layout head. Confirm that `/kocstackcontent/content/allAlways.js` and the chosen B5 assets load. Remove conflicting jQuery/Bootstrap copies from the MVC template. Use URL helpers when hosting below a virtual path.

Open `/Demo/Product`, create a record and inspect its actual database values. Then try the API:

```http
GET /Api/Demo/Product/List?page=1&rows=20&sidx=ProductID&sord=asc
GET /Api/Demo/Product/Add
PUT /Api/Demo/Product/Save
Content-Type: application/json

{"ProductID":0,"Name":"Ukázka","Price":125.50}
```

Add creates a new model without inserting it. Save inserts or updates. Use the real response ID for Item and Delete. See [API contracts](EN-CRUD-API-contracts), including the historical validation response caveat.
