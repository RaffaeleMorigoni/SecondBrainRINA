# Backup — RINA - Get Category Accounts, stato PRIMA della modifica del 30/11/2026

Flusso `7fc8cecc-5cb7-f111-aaac-70a8a537aa21` (ambiente `rina-uat-clm`).
Definizioni lette dalla Code view del dettaglio run `08584055771722986554350560974CU03`.

## Trigger — When an agent calls the flow

```json
{
  "type": "Request",
  "kind": "Skills",
  "inputs": {
    "schema": {
      "type": "object",
      "properties": {
        "text": {
          "description": "RINA category code (e.g. Npinfo210) or item code (e.g. Npinfo213) the user is asking about",
          "title": "CategoryOrItem",
          "type": "string",
          "x-ms-content-hint": "TEXT",
          "x-ms-dynamically-added": true
        },
        "text_1": {
          "description": "Email (UPN) of the user who is chatting. Filled automatically by the agent, never ask the user.",
          "title": "UserEmail",
          "type": "string",
          "x-ms-content-hint": "TEXT",
          "x-ms-dynamically-added": true
        }
      },
      "required": ["text", "text_1"]
    }
  },
  "metadata": { "flowSystemMetadata": { "flowKind": "Stateless" } }
}
```

## Azione — Lista matrice

```json
{
  "type": "OpenApiConnection",
  "inputs": {
    "parameters": {
      "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
      "table": "AVACategoryLedgerMatrixEntity",
      "$filter": "@concat('EcoResCategoryId eq ', string(outputs('Compose_categoria')), ' and (LegalEntity eq ''ALL'' or LegalEntity eq ''', toUpper(string(first(outputs('Lista_system_user')?['body/value'])?['Company'])), ''')')",
      "$top": 5
    },
    "host": {
      "apiId": "/providers/Microsoft.PowerApps/apis/shared_dynamicsax",
      "connection": "shared_dynamicsax",
      "operationId": "GetItems"
    }
  },
  "runAfter": { "Compose_categoria": ["Succeeded"] }
}
```

**Espressione della societa', da ripristinare in caso di rollback:**

```
toUpper(string(first(outputs('Lista_system_user')?['body/value'])?['Company']))
```

## Altre azioni (non toccate)

- Lista utente — `PersonUsers`, `UserEmail eq <text_1>`, top 1
- Lista system user — `SystemUsers`, `UserID eq <UserId>`, top 1
- Lista assegnazione — `ProductCategoryAssignments`, gerarchia `RINA` + `ProductNumber eq <text>`, top 1
- Lista tipi — `AccountingTypeConfigs`, nessun filtro
- Lista conti — `MainAccounts`, filtro costruito da `Seleziona conti`, top 20
