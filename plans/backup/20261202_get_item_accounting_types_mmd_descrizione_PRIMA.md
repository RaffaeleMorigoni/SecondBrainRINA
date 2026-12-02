# Backup — descrizione del tool `RINA - Get Item Accounting Types` (agente MMD)

Data: 02/12/2026, ~15:00
Ambiente: rina-uat-clm
Agente: RINA Procurement & MMD Assistant (figlio del sidecar 679d8694)
Tool id: `d2b91936-7825-47bc-bf20-66a56ba33ccc`
Flusso: `RINA - Get Item Accounting Types` (`8a95aca8-56b0-f111-aaac-70a8a537aa21`)
Pagina: /bots/679d8694-1250-4780-946e-6db1c2109ae1/actions-adaptive/d2b91936-7825-47bc-bf20-66a56ba33ccc/details

## Descrizione live prima della modifica (371 caratteri)

```
Returns the accounting types (contabilizzazioni) allowed for one RINA item in Dynamics 365 F&O, read from the RINA category ledger matrix. Read-only. Call it once per item when you show the item information card. Returns AccountingTypeCount, AccountingTypes ('id - description' separated by '; ', e.g. '3 - I - Investimento CAPEX; 4 - L - Leasing') and AccountingTypeIds.
```

## Perche' la modifico

Alla domanda "Quali tipi di contabilizzazione sono ammessi per l'articolo
ZZ999999.9999?" (codice inesistente) l'agente ha risposto *"Per l'articolo
ZZ999999.9999 non risultano tipi di contabilizzazione configurati"*. E' la stessa
confusione fra "non esiste" e "esiste ma non e' configurato" gia' corretta sul
tool `RINA - Category Ledger Accounts`.
