# Batteria di test con utenza finale e analisi delle regressioni — 29/11/2026, pomeriggio

Utenza `C_110912@rina.org`, pannello Copilot nativo di F&O, società RSSE e RSPA.
Confronto con i risultati documentati stamattina in `20261129_test_fo_cinque_tool.md`
(ore 10:15–10:21, tutti e cinque i tool funzionanti).

## La verità dei dati, misurata su F&O

Prima di giudicare le risposte ho interrogato F&O direttamente via OData, così il metro è il
dato e non un'altra risposta dell'agente.

**Articoli rilasciati** (`ReleasedProductsV2`, cross-company):

| Articolo | Società in cui è rilasciato |
|---|---|
| `SE152002.0001` | foee, fofi, fouk, fous, patr, prid, rbst, **rsse**, rtur |
| `SE153002.0001` | foee, fofi, fouk, fous, patr, **rsse**, rtur |
| `SE153005.0001` | foee, fofi, fouk, fous, patr, **rsse**, rtur |
| `SE105001.0001` | foee, fofi, fouk, fous, patr, prid, rent, **rsse**, rtur |
| `MA101036.0001` | foee, fofi, fouk, fous, patr, **rsse**, rtur |
| `SE152001.0001` | **solo patr** |

Nessuno di questi è rilasciato in **rspa**.

**Fornitore** `SUP000024191` (`VendorsV2`, cross-company): esiste in **17 società**, fra cui
**sia rspa sia rsse**.

**Società di default dell'utente** (`SystemUsers`, `UserID = C_110912`): **`Company = RSPA`**.

Quest'ultimo dato è la chiave di lettura di tutto il resto.

## Esiti dei test

| # | Test | Stamattina (10:15–10:21) | Adesso (12:00–12:25) | Confronto col dato | Verdetto |
|---|---|---|---|---|---|
| 1 | Search Items — **RSSE** | 6 disponibili + 1 da richiedere | **0 disponibili**, 4 da richiedere | i 6 **sono** rilasciati in rsse | **REGRESSIONE** |
| 2 | Search Items — **RSPA** | non provato | 0 disponibili, 7 da richiedere | nessuno è rilasciato in rspa | corretto |
| 3 | Check Vendor — **RSSE** | trovato, bloccato | trovato, bloccato | esiste in rsse | OK |
| 4 | Check Vendor — **RSPA** | non provato | *"Non è stato possibile verificare"* | **esiste anche in rspa** | **ERRATO** |
| 5 | Item Purchase History — RSSE | "nessun acquisto precedente" | **conversazione appesa**, flusso mai invocato | — | **REGRESSIONE** |
| 6 | Get Item Accounting Types — RSSE | `1` OPEX e `J` CAPEX | **appeso**, flusso invocato **4 volte in un minuto** | — | **REGRESSIONE** |
| 7 | Get Category Accounts | `411512` / `111600` | non raggiungibile (il passo 6 non chiude) | — | non testabile |

Sul test 1, il dettaglio che toglie ogni dubbio: l'agente elenca `SE152002.0001` e
`SE153005.0001` fra quelli *"non rilasciati nella tua società"*, mentre OData li dà
**rilasciati in rsse**. Non è una risposta vaga: è un'informazione **falsa**.

## Il percorso delle invocazioni, letto sui body dei trigger

| Ora | Tool | Società | Body del trigger | Percorso |
|---|---|---|---|---|
| 10:15 | Search Items | RSSE | `text`, `text_1`, **`text_2: "RSSE"`** | **sidecar** |
| 10:58 | Search Items | RSPA | `text`, `text_1` | agente custom |
| 11:01 | Search Items | RSPA | `text`, `text_1` | agente custom |
| 12:07 | Check Vendor | RSSE | `text`, `text_1` | agente custom |
| 12:10 | Search Items | RSSE | `text`, `text_1` | agente custom |
| 12:22 | Get Item Acc. Types | RSSE | **`text` soltanto** | **RDA Creation Assistant** |

Una sola invocazione in tutta la giornata è passata dal sidecar: quella delle 10:15.

## La deduzione

**La catena causale è questa, ed è verificata in ogni anello:**

1. L'orchestratore sceglie fra tre set di tool omonimi (sidecar, agente custom, RDA Creation
   Assistant). **La scelta non è governata da noi** e nel corso della giornata è scivolata dal
   sidecar agli agenti figli.
2. Solo i tool del **sidecar** passano `CompanyId` al flusso. Gli altri no — quelli di RDA non
   passano nemmeno `UserEmail`.
3. Senza `CompanyId` il flusso applica il fallback documentato nella descrizione dell'input:
   *"Leave empty to fall back to the user default company"*. Il default di questa utenza è
   **RSPA**.
4. Ne segue che **le risposte sono corrette solo quando la sessione F&O è su RSPA**. Su
   qualunque altra società l'agente risponde con i dati di RSPA, **senza alcun segnale
   d'errore**.

Il test 1 e il test 2 insieme sono la dimostrazione: su RSPA la risposta è giusta, su RSSE la
stessa domanda dà la risposta **di RSPA**, che per RSSE è falsa.

**Il difetto latente descritto stamattina si è manifestato.** Non serve più la prova con una
seconda utenza per dimostrarlo: basta cambiare società con la stessa utenza.

**Un secondo difetto, distinto:** sui tool raggiunti attraverso RDA Creation Assistant l'agente
**non chiude mai la risposta**. Quattro invocazioni riuscite in un minuto, durata 400–900 ms
ciascuna, e la conversazione resta su *"Operazione in corso…"* per minuti. L'agente riceve una
risposta che non gli basta e ritenta in ciclo.

**Il test 4 è il caso più insidioso:** su RSPA — la società per cui il fallback sarebbe
*giusto* — Check Vendor non invoca affatto il flusso e dichiara di non poter verificare un
fornitore che **esiste in quella società**. Qui non c'è nemmeno la scusa del contesto: è il
tool che non viene chiamato.

## Attribuzione: queste regressioni non le hanno causate le modifiche di oggi

Va detto con precisione, perché la tentazione di collegarle ai miei interventi è forte:

- Le mie modifiche di configurazione sono iniziate alle **11:34** (spegnimento dei tool custom)
  e finite alle **12:05** (ripristino e pubblicazioni).
- Lo scivolamento al percorso custom è documentato già alle **10:58**, **prima** di qualunque
  modifica, e con lo stesso stato di configurazione delle 10:15 che funzionava.
- Lo stato di configurazione attuale è stato verificato **identico** a quello di stamattina.

Quindi l'instradamento è cambiato **da solo**. Quello che le mie modifiche non hanno fatto è
**rimediare**: l'ambiente è tornato come prima, e come prima non funziona in modo affidabile.

**Quello che non posso escludere** è che il loop sui tool RDA (test 6) sia stato innescato o
aggravato dalle tre pubblicazioni di oggi: alle 10:19 quel tool rispondeva correttamente, e non
l'ho riprovato nella finestra fra le 10:58 e le 11:34. Su questo punto resto senza prova.

## Conclusione

**Con l'utenza finale, oggi, l'agente non è affidabile su nessuna società diversa da quella di
default dell'utente.** Il risultato di stamattina — "cinque tool su cinque funzionano" — era
vero ma fragile: dipendeva dal fatto che l'orchestratore stesse scegliendo il percorso giusto
in quel momento.

La domanda da portare al cliente non è più "funziona?" ma **"come si rende deterministico
l'instradamento?"**. Finché tre agenti espongono tool omonimi e solo uno di essi riceve il
contesto, il comportamento resta una lotteria, e il caso sfavorevole produce **risposte
plausibili e sbagliate** — il modo peggiore in cui un assistente può fallire.

Le tre strade note, aggiornate con quanto appreso oggi:

| Strada | Stato |
|---|---|
| Spegnere i tool degli agenti figli | **Provata, fallita**: la catena si rompe, il flusso non viene più invocato |
| Dare ai tool dei figli il `CompanyId` di sessione | **Provata, impossibile**: la variabile non esiste nel figlio, Power Fx la rifiuta |
| Portare le regole di business dentro il sidecar | **Non provata.** È l'unica rimasta, ed è un intervento di sostanza |

C'è però una quarta possibilità, più economica, che oggi non ho esplorato: **passare la società
al flusso per una via che non dipenda dal contesto Copilot** — per esempio facendo risolvere al
flusso stesso la società di sessione dell'utente, invece di riceverla come parametro. Andrebbe
verificato se quell'informazione sia recuperabile lato Dynamics a partire dalla sola identità
dell'utente; in caso affermativo il difetto si chiuderebbe per tutti e tre i percorsi insieme,
senza toccare l'architettura degli agenti.
