For easy use of grids use:
`KocStack.Web.Mvc.EFTableController<T> `
override 
`public abstract DbContext GetDbContext();`

Table "Product" has to have the primary key "ProductID" (TableName + ID), int or long

Modify filter in: 
`public override GridDefinitionBase GetGridDefinition()`

Take look at:
- complicated data selection: Modify TableName
- GetWherePart
- see database query in GetDataTable*

Custom formating:
- SimpleFormatString
- [Custom columns](Web.WebGrid.CustomColums)
- [Composite columns](Web.WebGrid.CompositeColumns)