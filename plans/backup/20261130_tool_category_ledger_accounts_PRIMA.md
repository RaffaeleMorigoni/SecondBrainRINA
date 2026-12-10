# Backup — tool `RINA - Category Ledger Accounts` nella copia dentro il sidecar

Preso il 30/11/2026, subito prima di eliminare e ricreare il tool.

- **Sidecar (bot):** `679d8694-1250-4780-946e-6db1c2109ae1` — *Copilot for finance and operations apps*
- **Agente (copia del figlio):** `b4a1f29d-c9f8-4c8d-889c-f1906ea65b5f` — *RINA Procurement & MMD Assistant*
- **Tool:** `b6826668-0191-4198-b12b-e0c922e9c5e1`
- **Flusso chiamato:** `7fc8cecc-5cb7-f111-aaac-70a8a537aa21` — *RINA - Get Category Accounts*

## Code view integrale

```yaml
kind: TaskDialog
inputs:
  - kind: ManualTaskInput
    propertyName: text_1
    value: =System.User.PrincipalName
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
modelDisplayName: RINA - Category Ledger Accounts
modelDescription: Restituisce i tipi di contabilizzazione ammessi e i conti contabili di una categoria merciologica RINA o di un articolo, per la societa dell'utente.
outputs:
  - propertyName: found
  - propertyName: categoryname
  - propertyName: accountingtypes
  - propertyName: accounts
  - propertyName: company
action:
  kind: InvokeFlowTaskAction
  flowId: 7fc8cecc-5cb7-f111-aaac-70a8a537aa21
  connectionProperties:
    $kind: ConnectionProperties
    diagnostics:
    mode: Invoker
outputMode: All
```

## Come appare nella UI

| Campo | Valore |
|---|---|
| Name | `RINA - Category Ledger Accounts` |
| Description | *Restituisce i tipi di contabilizzazione ammessi e i conti contabili di una categoria merciologica RINA o di un articolo, per la societa dell'utente.* (148/1024) |
| Agent flow | RINA - Category Ledger Accounts |
| Available to | RINA Procurement & MMD Assistant |
| Enabled | si' |
| Completion → After running | Don't respond (default) |

### Inputs attesi (come erano prima che la scheda si svuotasse)

| Input | Fill using | Value |
|---|---|---|
| CategoryOrItem (`text`) | Dynamically fill with AI | — |
| UserEmail (`text_1`) | Custom value | `User.PrincipalName` |
| CompanyId (`text_2`) | Custom value | `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` |

Il terzo input e' quello aggiunto oggi; i primi due erano gia' presenti.

## Perche' viene ricreato

La scheda Inputs del tool si e' svuotata dopo l'aggiunta di `CompanyId` al trigger del
flusso: il tool non rilegge piu' lo schema e a runtime `text_2` arriva vuoto. Dettaglio
nell'Addendum 13 di `../20261129_flusso_puo_ricavare_societa.md`.
