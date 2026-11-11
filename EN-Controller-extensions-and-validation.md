# Controller extensions and validation

[Čeština](CS-Controllery-Rozsireni-a-validace) · [English](EN-Controller-extensions-and-validation) · [Home](Home)

Override the smallest useful extension point and keep generated code separate from handwritten partials.

| Extension point | Purpose |
|---|---|
| TableName / GetTableNameSelect | list SQL source |
| PrimaryKey | alternate key naming |
| GetGridDefinition | column/filter/output behavior |
| GetFixedWherePart | required list restriction |
| GetWherePart | custom filter |
| GetDataTable / GetRowCount | matching list and count behavior |
| DataAdd / DataItem / FindItem | defaults and entity loading |
| BeforeSaveItem | validation or changes before persistence |
| Save_SaveItem_Data with context | coordinated writes |
| Save_DeleteItemData | deletion rules |
| CopyData_IgnoreProperty | protect server-managed fields |

The following override belongs in the tutorial ProductController:

```csharp
protected override void BeforeSaveItem(bool isNew, Product dbItem, Product postSaveItem)
{
    if (dbItem.Price < 0)
        throw new InvalidOperationException("Cena nesmí být záporná.");
    base.BeforeSaveItem(isNew, dbItem, postSaveItem);
}
```

This illustrates where validation runs, not the final localized error contract. Use DataAnnotations and the application's DataState/ModelState contract for field errors. Do not expose SQL or internal stack traces to end users.

For multiple writes, an overridden Save_SaveItem_Data(T) can create one context and transaction, call the base context overload with saveChanges=false, add related changes, SaveChanges and commit. Roll back on exceptions. Multiple contexts and raw SQL do not automatically share one transaction.

Apply required data access rules to list and count, detail, save and delete. A list filter does not prevent access to another user's Item/{id}. Preserve parameterization in ACL-aware SQL. Explicitly exclude owner, role, state and other server-controlled fields from mass copying or use a dedicated input DTO and operation.
