# Backup — flusso `RINA - Item Purchase History`, stato PRIMA della correzione

Letto il 04/12/2026 sera dal Code view del designer, ambiente UAT `rina-uat-clm`.
Flow id `25dfc123-bac1-f111-aaaf-7ced8d12eeda`, soluzione
*Dynamics 365 F&O Procurement Expert*, stato **Published**, modificato
l'ultima volta il 27/11/2026.

## Avvertenza

Non e' un backup integrale: l'esportazione del flusso non e' disponibile
(sta in una soluzione) e il Code view e' leggibile un'azione alla volta.
Qui ci sono **le azioni che tocco**, per intero, piu' l'elenco completo
delle altre, che non vengono modificate.

## Le undici azioni dello scope `Leggi storico acquisti`, nell'ordine

1. `Lista utente` — OData `PersonUsers`
2. `Lista societa` — OData
3. **`Lista righe ordine`** — OData `PurchaseOrderLinesV2` ← **la correzione e' qui**
4. `Componi ordini` — Select
5. `Lista testate` — OData
6. `Componi fornitori` — Select
7. `Lista fornitori` — OData
8. `Testo righe` — Compose
9. `Testo testate` — Compose
10. `Testo fornitori` — Compose
11. `Rispondi all agente` — Response

Tutto il contenuto della risposta discende da `Lista righe ordine`: le azioni
da 4 a 10 non fanno altro che comporre quello che quella query ha restituito.
**Per questo basta intervenire su quell'unico punto.**

## `Lista utente` — definizione completa (non si tocca, serve per il parallelo)

```json
{
  "type": "OpenApiConnection",
  "inputs": {
    "parameters": {
      "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
      "table": "PersonUsers",
      "$filter": "@concat('UserEmail eq ', decodeUriComponent('%27'), trim(triggerBody()?['text_1']), decodeUriComponent('%27'))",
      "$top": 1
    },
    "host": {
      "apiId": "/providers/Microsoft.PowerApps/apis/shared_dynamicsax",
      "connection": "shared_dynamicsax",
      "operationId": "GetItems"
    }
  }
}
```

**Non ha `runAfter`**: e' la prima azione dello scope. E' il motivo per cui si
puo' aggiungere un ramo parallelo senza allungare la catena.

## `Lista righe ordine` — stato PRIMA

```json
{
  "type": "OpenApiConnection",
  "inputs": {
    "parameters": {
      "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
      "table": "PurchaseOrderLinesV2",
      "$filter": "@concat('dataAreaId eq ', decodeUriComponent('%27'), toLower(string(first(outputs('Lista_societa')?['body/value'])?['Company'])), decodeUriComponent('%27'), ' and ItemNumber eq ', decodeUriComponent('%27'), trim(triggerBody()?['text']), decodeUriComponent('%27'))",
      "$orderby": "PurchaseOrderNumber desc",
      "$top": 20,
      "$select": "PurchaseOrderNumber,LineNumber,ItemNumber,ProcurementProductCategoryName,OrderedPurchaseQuantity,PurchaseUnitSymbol,PurchasePrice,LineAmount,MainAccountIdDisplayValue,PurchaseOrderLineStatus,RequestedShippingDate,ConfirmedShippingDate,LineDescription"
    },
    "host": {
      "apiId": "/providers/Microsoft.PowerApps/apis/shared_dynamicsax",
      "connection": "shared_dynamicsax",
      "operationId": "GetItems"
    }
  },
  "runAfter": {
    "Lista_societa": [ "Succeeded" ]
  }
}
```

**Qui sta il difetto.** Il filtro e' `dataAreaId` + `ItemNumber`, e basta.
Nessun vincolo sulla natura d'acquisto: qualunque codice esista in
`PurchaseOrderLinesV2` restituisce righe, **anche un codice legacy** che il
catalogo MMD non dovrebbe mostrare. `Search Items`, sullo stesso ambiente,
filtra invece per `AVY0587_PurchaseNature eq ...'Hybrid'` e vede 606 articoli
su 1302.

## `Componi ordini` — stato PRIMA (non si tocca)

```json
{
  "type": "Select",
  "inputs": {
    "from": "@coalesce(outputs('Lista_righe_ordine')?['body/value'], json('[]'))",
    "select": "@concat('PurchaseOrderNumber eq ', decodeUriComponent('%27'), item()?['PurchaseOrderNumber'], decodeUriComponent('%27'))"
  },
  "runAfter": {
    "Lista_righe_ordine": [ "Succeeded" ]
  }
}
```

Gia' regge l'assenza di righe, grazie a `coalesce(..., json('[]'))`. E'
provato: la domanda 9 della batteria di stasera ha restituito zero righe e il
flusso e' andato a buon fine in 33 e in 2 secondi.

## Come rimettere le cose come stavano

1. Cancellare l'azione `Verifica natura`.
2. Rimettere in `Lista righe ordine` il `$filter` riportato qui sopra.
3. Riportare il suo `runAfter` al solo `Lista_societa`.
4. Pubblicare.
