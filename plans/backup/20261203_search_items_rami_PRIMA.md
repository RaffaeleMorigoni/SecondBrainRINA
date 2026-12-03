# Backup — flusso `RINA - Search Items`, rami di ricerca, stato PRIMA

Letto il 03/12/2026 dal Code view del designer, ambiente UAT `rina-uat-clm`.
Flow id `f9875f51-7db3-f111-aaac-70a8a537aa21`.

## Avvertenza sulla completezza

**Non e' un backup integrale del flusso.** L'esportazione non e' disponibile
(il flusso sta in una soluzione, e il menu *Export* offre solo "Learn how" e
"Get flow identifier"), e il Code view dell'intero scope e' un editor
virtualizzato da cui si estrae solo quello che e' a schermo.

Qui c'e' **la definizione esatta delle azioni che tocchiamo**, che e' quanto
serve per rimettere le cose come stavano. Le 35 azioni dello scope non
interessate non sono riportate e non vengono modificate.

## `Lista_prodotti_1` — definizione completa

```json
{
  "inputs": {
    "parameters": {
      "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
      "table": "ProductsV2",
      "$filter": "@concat('AVY0587_PurchaseNature eq Microsoft.Dynamics.DataEntities.AVYCR11352_ItemPurchaseNature''Hybrid'' and (', if(greater(length(body('Filtra_parole')), 0), if(contains(trim(string(body('Filtra_parole')[0])), '.'), concat('ProductNumber eq ''', trim(string(body('Filtra_parole')[0])), '*'''), if(lessOrEquals(length(trim(string(body('Filtra_parole')[0]))), 3), concat('ProductSearchName eq ''', trim(string(body('Filtra_parole')[0])), '*'' or ProductNumber eq ''', trim(string(body('Filtra_parole')[0])), '*'''), concat('ProductSearchName eq ''*', trim(string(body('Filtra_parole')[0])), '*'' or ProductNumber eq ''', trim(string(body('Filtra_parole')[0])), '*'''))), 'ProductNumber eq ''ZZNONEZZ'''), ')')",
      "$top": 40,
      "$select": "ProductNumber"
    },
    "host": {
      "apiId": "/providers/Microsoft.PowerApps/apis/shared_dynamicsax",
      "connection": "shared_dynamicsax",
      "operationId": "GetItems"
    }
  },
  "runAfter": {
    "Filtra_parole": [ "Succeeded" ]
  },
  "metadata": {
    "operationMetadataId": "d860a8f8-6e40-4158-ab1c-b39a94ae65dd"
  }
}
```

## `Lista_prodotti_2`, `_3`, `_4`

**Identiche alla prima**, cambiano solo due numeri, verificati uno per uno nel
Code view di ciascuna:

| Azione | Soglia | Indice della parola |
|---|---|---|
| `Lista_prodotti_1` | `greater(length(body('Filtra_parole')), 0)` | `[0]` |
| `Lista_prodotti_2` | `greater(length(body('Filtra_parole')), 1)` | `[1]` |
| `Lista_prodotti_3` | `greater(length(body('Filtra_parole')), 2)` | `[2]` |
| `Lista_prodotti_4` | `greater(length(body('Filtra_parole')), 3)` | `[3]` |

Tutte e quattro hanno `runAfter: { "Filtra_parole": ["Succeeded"] }`.
Gli `operationMetadataId` di 2, 3 e 4 non sono stati raccolti: sono
identificativi del designer, non servono al funzionamento.

## `Componi_clausole` — stato PRIMA

```json
{
  "type": "Select",
  "inputs": {
    "from": "@union(coalesce(outputs('Lista_prodotti_1')?['body/value'], json('[]')), coalesce(outputs('Lista_prodotti_2')?['body/value'], json('[]')), coalesce(outputs('Lista_prodotti_3')?['body/value'], json('[]')), coalesce(outputs('Lista_prodotti_4')?['body/value'], json('[]')))",
    "select": "@concat('ItemNumber eq ', decodeUriComponent('%27'), if(empty(item()?['ProductNumber']), 'ZZNONEZZ', item()?['ProductNumber']), decodeUriComponent('%27'))"
  },
  "runAfter": {
    "Lista_prodotti_1": [ "Succeeded" ],
    "Lista_prodotti_2": [ "Succeeded" ],
    "Lista_prodotti_3": [ "Succeeded" ],
    "Lista_prodotti_4": [ "Succeeded" ]
  },
  "metadata": {
    "operationMetadataId": "79f8ff07-a9ab-4c4e-a141-07f7da0691ab"
  }
}
```

## `Filtra_parole` — per contesto, non si tocca

```json
{
  "type": "Query",
  "inputs": {
    "from": "@split(replace(replace(replace(replace(replace(replace(trim(string(triggerBody()?['text'])), '''', ' '), '&', ' '), '*', ' '), ';', ','), '/', ','), '#', ' '), ',')",
    "where": "@greater(length(trim(item())),1)"
  },
  "runAfter": { "Serve_la_societa": [ "Succeeded" ] },
  "metadata": { "operationMetadataId": "42d95f5a-19af-44fb-ba20-62b6ab37e75c" }
}
```

## Due cose da notare, che contano per la correzione

1. **Il segnaposto e' gia' dentro l'espressione.** Quando la parola non c'e',
   il filtro diventa `ProductNumber eq 'ZZNONEZZ'`: la chiamata a F&O **parte
   lo stesso**, e va a vuoto. E' esattamente lo spreco da togliere.
2. **`Componi_clausole` sopporta gia' l'assenza di un output**, grazie a
   `coalesce(..., json('[]'))`. Quello che non sopporta e' il `runAfter`, che
   pretende `Succeeded` da tutte e quattro: se un ramo viene saltato o fallisce,
   l'azione non parte. Qualunque correzione deve toccare anche quel `runAfter`.
