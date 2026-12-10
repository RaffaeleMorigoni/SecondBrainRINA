# Backup — `RINA - Get Item Accounting Types` prima della correzione societa'

Preso il 30/11/2026.

- **Flusso:** `d3be1245-df25-8bf4-323b-aefd5f6130ab`
- **Soluzione:** `f683086f-ebc7-0244-b535-210c469f3f81`
- **Tool sul sidecar:** `RINA - Get Item Accounting Types`, *Available to: Copilot for finance and operations apps*

## Trigger (prima)

```json
"text": {
  "description": "F&O released product number of one requisition line, e.g. Npcons111",
  "title": "ItemNumber",
  "type": "string"
}
"required": ["text"]
```

Un solo input: nessuna email, nessuna societa'.

## `Lista categoria` (invariata)

```json
"table": "ProductCategoryAssignments",
"$filter": "@concat('ProductNumber eq ''', trim(triggerBody()?['text']), ''' or ProductCategoryName eq ''', first(split(trim(triggerBody()?['text']), '.')), '''')",
"$top": 1
```

## `Lista matrice` (PRIMA — questo e' il punto che cambia)

```json
"table": "AVACategoryLedgerMatrixEntity",
"$filter": "@concat('EcoResCategoryId eq ', string(coalesce(first(outputs('Lista_categoria')?['body/value'])?['AVA_ProductCategoryRecId'], 0)), ' and LegalEntity eq ''ALL''')",
"$top": 1
```

## `Lista tipi` (invariata)

```json
"table": "AccountingTypeConfigs"
```
Nessun filtro: tabella di decodifica globale.

## `Filtra tipi` (invariata — ma spiega il vincolo)

```json
"from": "@outputs('Lista_tipi')?['body/value']",
"where": "@not(empty(first(outputs('Lista_matrice')?['body/value'])?[concat('CategoryItemGroup', string(item()?['AccountingType']))]))"
```

Usa `first(...)`: conta **solo la prima riga** restituita da `Lista matrice`. Per questo la
correzione deve garantire che la riga della societa' preceda quella `ALL`.

## Rollback

Rimettere in `Lista matrice` il filtro e il `$top` riportati sopra, togliendo `$orderby`.
Il parametro `CompanyId` del trigger, essendo facoltativo, puo' anche restare.
