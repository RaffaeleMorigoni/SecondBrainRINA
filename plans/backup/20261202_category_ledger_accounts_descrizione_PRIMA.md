# Backup — descrizione del tool `RINA - Category Ledger Accounts`, PRIMA della modifica del 02/12/2026

- **Sidecar (bot):** `679d8694-1250-4780-946e-6db1c2109ae1` — *Copilot for finance and operations apps*
- **Tool:** `7f22864b-d62d-4fec-b6ef-5ee1224f8b32`
- **Available to:** RINA Procurement & MMD Assistant (agente figlio)
- **Flusso chiamato:** `7fc8cecc-5cb7-f111-aaac-70a8a537aa21` — *RINA - Get Category Accounts*
- **Name (model display name):** `RINA - Category Ledger Accounts`

## Descrizione live (146 caratteri)

```
Restituisce i tipi di contabilizzazione ammessi e i conti contabili di una categoria merciologica RINA o di un articolo, per la societa dell'utente.
```

## Perche' viene modificata

Il ciclo di invocazioni del 02/12: con una categoria inesistente l'agente ha invocato il
flusso almeno trenta volte in tre minuti prima di rispondere, e la risposta finale
(*"non risulta configurato alcun conto contabile"*) non distingue una categoria
inesistente da una categoria senza conti. Diagnosi in
`../20261202_causa_del_ciclo_invocazioni.md`.

## Rollback

Rimettere il testo qui sopra nel campo Description del tool e ripubblicare l'agente.
