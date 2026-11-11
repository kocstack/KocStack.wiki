# CRUD API a kontrakty

[Čeština](CS-Controllery-API) · [English](EN-CRUD-API-contracts) · [Home](Home)

**Web, moderní cíle:** API je implementováno na `EFTableController<T>` a používá stejné datové metody jako MPA. `[area]` a `[controller]` se nahrazují hodnotami routingu.

| HTTP | Trasa | Význam |
|---|---|---|
| GET | `Api/[area]/[controller]/List` | Stránkovaný seznam podle definice gridu |
| GET | `Api/[area]/[controller]/Add` | Nový model s defaulty, bez zápisu |
| GET | `Api/[area]/[controller]/Item/{id}` | Detail entity |
| PUT | `Api/[area]/[controller]/Save` | Vložení/úprava modelu |
| DELETE | `Api/[area]/[controller]/Delete/{id}` | Smazání entity |
| GET | `Api/[area]/[controller]/schema` | Popis sloupců listu |

List používá gridové parametry `page`, `rows`, `sidx`, `sord` a filtry. Výsledek `GridApiResponse` obsahuje `RowsCount`, `PageSize`, `PageNumber`, `SortColumn`, `sord`, `Data` a `gridStats`. Aktuální `ApiList` vrací předem serializovaný JSON string; klientský kontrakt a content type ověřte v hostiteli, zejména pokud přidáváte vlastní formatter. Nepředpokládejte automaticky stejný tvar jako jqGrid `ListData`.

## Volání z klienta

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

Příklad předpokládá autentizační kontext nastavený aplikací. Pokud používáte bearer token nebo antiforgery, doplňte jejich zavedený mechanismus. Pro operaci změny nadále platí serverová validace a oprávnění.

## Chyby a vlastní operace

`DataStateCls` sdružuje zprávy, validace a chybové stavy. `BLValidationException` vede do validace ModelState; `BLException` nese stavový kód. Pomocné API extension používají URL-escaped JSON v hlavičce **`X-API-WARNING`**. Při CORS musí být tato hlavička klientovi explicitně zpřístupněna. Nezaměňujte ji s projektovými hlavičkami `X-DP3-INFO`.

**Ověřené historické omezení:** obecný `GetErrorResult` vytvoří `ObjectResult(null)` bez vlastního StatusCode a `LoadErrorsFromModelState` nedoplní zprávám stavový kód. V lokálním MVC testu neplatného `Name` proto odpověď skončila **HTTP 204 + X-API-WARNING s VALIDATIONS**, nikoli očekávanou 400. Standardní neexistující `Item` vracel 404. Nespoléhejte tedy pouze na `response.ok` ani na JSON body každé chyby. Projektový základ má kontrakt explicitně sjednotit (stavový kód na výsledku a definované tělo) a ověřit jej integračním testem. Tato dokumentace knihovnu neopravuje. Sensitive má pro dotčené modely vlastní chráněnou chybovou cestu.

Prefix `Actions/[Area]/[Controller]` se v aplikacích používá pro business operace a `Sys/...` pro systémové cesty. Nejsou to automaticky přidané routy všech controllerů KocStacku. Také `History` a `LastChange` se nesmějí slibovat každému controlleru jen podle staré wiki: ověřte konkrétní projektovou implementaci.

CRUD řeší jednotlivou entitu. Operace typu „schválit a odeslat“ má vlastní explicitní endpoint a transakční pravidla. Nemá vzniknout nahodilou sekvencí uložených polí, pokud by tím šlo obejít business pravidla.
