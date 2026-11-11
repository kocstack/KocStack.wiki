# CRUD API contracts

[Čeština](CS-Controllery-API) · [English](EN-CRUD-API-contracts) · [Home](Home)

Modern EFTableController<T> uses the same data methods for MVC and API access. Routing replaces [area] and [controller].

| Method | Route | Meaning |
|---|---|---|
| GET | Api/[area]/[controller]/List | paged grid-based list |
| GET | Api/[area]/[controller]/Add | new model without insertion |
| GET | Api/[area]/[controller]/Item/{id} | entity detail |
| PUT | Api/[area]/[controller]/Save | insert or update |
| DELETE | Api/[area]/[controller]/Delete/{id} | delete |
| GET | Api/[area]/[controller]/schema | list column metadata |

List accepts page, rows, sidx, sord and filters. GridApiResponse exposes RowsCount, PageSize, PageNumber, SortColumn, sord, Data and gridStats. The inspected ApiList returns a pre-serialized JSON string, so verify formatters and content type in the host. It is not necessarily the same shape as jqGrid ListData.

```javascript
const response = await fetch('/Api/Demo/Product/Save', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ ProductID: 0, Name: 'Nový produkt', Price: 125.5 })
});
if (!response.ok) throw new Error(`Uložení selhalo: ${response.status}`);
const warning = response.headers.get('X-API-WARNING');
if (warning) {
  const messages = JSON.parse(decodeURIComponent(warning));
  if (messages.some(x => x.type === 'VALIDATIONS' || x.type === 'DATA_ERROR' || x.type === 'SERVER_ERROR'))
    throw new Error(messages.map(x => x.msg).join('; '));
}
if (response.status === 204) throw new Error('Server nevrátil uložený objekt.');
const saved = await response.json();
```

The example assumes the application's authentication context. Add its established token/antiforgery handling. Every write still requires server-side validation and authorization.

## Errors and warnings

DataStateCls groups messages and validation state. BLValidationException maps ModelState errors; BLException carries a status. API helpers put URI-escaped JSON in **X-API-WARNING**. Expose this response header to the browser when using CORS. It is separate from other application information headers.

**Observed historical limitation:** the generic GetErrorResult returns ObjectResult(null) without setting the result's StatusCode, while LoadErrorsFromModelState leaves message statuses unset. In a local MVC test a missing required Name therefore returned **204 plus X-API-WARNING containing VALIDATIONS**, not 400. Missing Item returned 404. Do not rely only on response.ok or expect a JSON body for every error. An application base should explicitly standardize result status/body and test the contract. This guide documents the behavior rather than changing the library. Sensitive uses a separate protected error path for affected models.

Actions and Sys prefixes are application conventions, not automatic routes on every KocStack controller. History and LastChange are also not guaranteed merely because an older wiki listed them. A multi-step business action needs an explicit endpoint and transaction rules rather than an arbitrary series of CRUD updates.
