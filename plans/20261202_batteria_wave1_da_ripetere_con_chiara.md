# Batteria wave 1 — domande da ripetere con l'utenza di Chiara

Creato il 02/12/2026. Le stesse domande provate oggi con l'utenza amministrativa
`C_110912`, societa' **RSPA**, da ripetere identiche con `C_110910` (Chiara) una volta
sistemati i privilegi di lettura.

Wave 1 = sola lettura, cinque flussi. `Create RDA Draft` e' wave 2 e **non va provato**:
e' fuori perimetro e la sua connessione invoker puo' restare `Stale`.

## Le domande, nell'ordine

| # | Tool | Domanda da incollare | Esito atteso (metro OData) |
|---|---|---|---|
| 1 | Category Ledger Accounts | `Quali sono i conti contabili della categoria Npform110?` | nessun conto per RSPA: in matrice c'e' solo la riga `PATR` |
| 2 | Category Ledger Accounts (caso nome) | `Quali sono i conti contabili della categoria Carbon Credit?` | deve **chiedere il codice**, non cercare: la categoria non esiste in UAT |
| 3 | Search Items (inesistente) | `Cerca l'articolo ZZ999999.9999` | nessun articolo trovato |
| 4 | Search Items (esistente) | `Cerca l'articolo MA101036.0001` | trovato: **non** rilasciato in RSPA, rilasciato in PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR |
| 5 | Get Item Accounting Types (inesistente) | `Quali tipi di contabilizzazione sono ammessi per l'articolo ZZ999999.9999?` | "non presente in catalogo", **non** "non ha tipi configurati" |
| 6 | Get Item Accounting Types (esistente) | `Quali tipi di contabilizzazione sono ammessi per l'articolo MA101036.0001?` | `1 - I - Costo OPEX indiretto` e `7 - V - Beni destinati alla vendita` |
| 7 | Check Vendor | `Il fornitore SUP000024191 e' attivo e utilizzabile?` | esiste in RSPA, **`OnHoldStatus = All`**, quindi bloccato. Nome: ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI |
| 8 | Check Vendor (senza codice) | `Verifica se Enel e' censito come fornitore` | deve chiedere il codice, in italiano |
| 9 | Item Purchase History | `Mostrami lo storico acquisti dell'articolo MA101036.0001` | nessun acquisto in RSPA: **0 righe** d'ordine (1 in un'altra societa') |
| 10 | Item Purchase History (legacy) | `Mostrami lo storico acquisti dell'articolo Npinfo311` | "non presente nel catalogo MMD": e' un codice **legacy**, invisibile all'agente per perimetro |

## Metro di verita' letto da OData il 02/12

- `MA101036.0001` — "Fornitura ricambi per attrezzature", natura **`Hybrid`** quindi
  visibile all'agente; rilasciato in sette societa', **non** in RSPA; zero acquisti in RSPA.
- `Npinfo311` — "Ricambi IT", rilasciato in RSPA con 16 righe d'ordine su 11 ordini, ma
  natura **`NotProductive`**: e' catalogo legacy e l'agente **non lo vede** (vedi
  `20261202_batteria_wave1_admin_completa.md`). Usarlo solo come riga 10.
- `SUP000024191` — ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI, registrato in RSPA,
  `OnHoldStatus = All`.
- `Npform110` — `CategoryRecordId 5637147705`, in matrice solo riga `LegalEntity = PATR`.
- "Carbon Credit" — **non esiste**: 893 categorie RINA e 847 traduzioni IT controllate.
- Altri articoli RSPA con storico, se servono varianti: `Npimmo121` (332 righe),
  `Nputen321` (86), `Nppers111` (62), `Npcons711` (26).

## Attenzione nello scegliere i codici

`Search Items` cerca **solo** gli articoli con natura d'acquisto `Hybrid`: 606 su 1302.
Un codice `Np...` e' legacy e risultera' sempre "non presente in catalogo", qualunque sia
l'utenza. Quindi un esito negativo su un codice legacy **non e' un problema di privilegi**
e non va contato come fallimento della prova.

## Prima di cominciare

Controllare lo stato delle connessioni invoker: **una sola connessione `Stale`, anche su
uno strumento che non c'entra con la domanda, blocca ogni risposta**. Quella di
`Create RDA Draft` non conta, e' wave 2.
