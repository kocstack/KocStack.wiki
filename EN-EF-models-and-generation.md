# EF models and generation

[Čeština](CS-Databaze-EF-a-generovani) · [English](EN-EF-models-and-generation) · [Home](Home)

Database-first generation starts with the approved database schema. Generate entities and mappings, then keep handwritten behavior in partial files outside generated output.

1. Make a compatible database model change.
2. Generate from the designated structural database.
3. Review key names, nullability, relationships, precision and inheritance.
4. Preserve the audited context base and handwritten partial files.
5. Build and test reads, writes, audit and API output for the changed entity.

A separate tool such as EF Core Power Tools or an application generator produces models; the KocStack runtime is not the entire generation pipeline.

```csharp
using System.ComponentModel.DataAnnotations.Schema;
public partial class Customer
{
    [NotMapped]
    public string DisplayName => $"{FirstName} {LastName}".Trim();
}
```

The example assumes a generated partial Customer with FirstName and LastName. NotMapped prevents persistence of DisplayName. Do not put this file where regeneration overwrites it.

Create and dispose a context per operation. Use the application's user-aware context factory so audit identity and description are correct. A general factory may lack context supplied by the controller base.

LocalTimeUtils, LocalTimeFixEnum and FixLocalTime support selected date conversions. Define whether values are UTC, local timestamps or zone-free dates, then test database and JSON behavior. Copying a legacy Npgsql timestamp compatibility switch is not a general date-model fix.
