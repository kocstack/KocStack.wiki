## For easy use of grids use:
`KocStack.Web.Mvc.EFTableController<T> `
override 
`public abstract DbContext GetDbContext();`

Table "Product" has to have the primary key "ProductID" (TableName + ID), int or long.
or set name of primary key in constructor.

#### Litle bit complicated example:
In costructor:

	TableName = @" (select user_id, firstname, lastname, company.name  from user left join company on user.company_id = company.company_id) my_view  "
	PrimaryKey = "user_id"



Modify filter and caption of columns in: 
`public override GridDefinitionBase GetGridDefinition()`

## Take look at:
- complicated data selection: Modify TableName
- GetWherePart
- see database query in GetDataTable*

## Custom formating:
- SimpleFormatString
- [Custom columns](Web.WebGrid.CustomColums)
- [Composite columns](Web.WebGrid.CompositeColumns)