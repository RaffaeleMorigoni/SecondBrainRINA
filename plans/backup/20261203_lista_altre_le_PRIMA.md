# Backup — azione `Lista altre LE` di `RINA - Search Items`, stato PRIMA

Letta il 03/12/2026 dagli input grezzi della run delle 15:57, ambiente UAT
`rina-uat-clm`, flow id `f9875f51-7db3-f111-aaac-70a8a537aa21`.

```json
{
  "host": {
    "connectionReferenceName": "shared_dynamicsax",
    "operationId": "GetItems"
  },
  "parameters": {
    "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
    "table": "ReleasedProductsV2",
    "$filter": "(ItemNumber eq 'MA101036.0001')",
    "$orderby": "ItemNumber",
    "$top": 500,
    "$select": "ItemNumber,SearchName,ProductType,ProjectCategoryId,dataAreaId",
    "cross-company": true
  }
}
```

Il `$filter` mostrato e' quello **risolto a runtime**: nella definizione del
flusso al posto del codice c'e' l'espressione che compone le clausole.

## Perche' la tocchiamo

E' l'unica azione che non chiude. Nella run delle 15:57, senza Express mode,
tutte le altre letture F&O hanno fatto 0 s; questa e' andata due volte in
**GatewayTimeout dopo esattamente 2 minuti**, e la run e' finita **Failed a
7:42**.

La stessa query interrogata in diretto dal browser, con la sessione
dell'utente:

| Variante | Tempo | Righe |
|---|---|---|
| esatta del flusso | 2.348 ms | 7 |
| senza `$orderby` | 1.341 ms | 7 |
| senza `cross-company` | 1.317 ms | 0 |

Quindi non e' il tempo di F&O. Le due cose che proviamo a togliere sono quelle
che fanno lavorare il connettore senza servire a niente: `$top` da 500, quando
le righe sono sette, e `$orderby`, che l'azione successiva non usa.
`cross-company` resta: e' il senso stesso dell'azione, che cerca in quali
altre societa' l'articolo e' rilasciato.
