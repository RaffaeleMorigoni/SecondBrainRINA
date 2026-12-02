# Batteria wave 1 completa con utenza amministrativa — 02/12/2026, 15:05-15:25

Utenza `C_110912@rina.org`, societa' **RSPA**, pannello Copilot nativo di F&O.
Wave 1 = i cinque flussi di sola lettura. **`Create RDA Draft` escluso: e' wave 2**, fuori
perimetro, e la sua connessione invoker puo' restare `Stale`.

Ogni risposta e' confrontata con il dato letto da OData, non con un'altra risposta
dell'agente.

## Esiti: dieci domande, dieci risposte corrette

| # | Tool | Domanda | Risposta dell'agente | Riscontro OData | |
|---|---|---|---|---|---|
| 1 | Category Ledger Accounts | conti di `Npform110` | nessun conto nella matrice di RSPA | in matrice solo riga `PATR` | OK |
| 2 | Category Ledger Accounts | conti di "Carbon Credit" | chiede il codice | la categoria non esiste in UAT | OK |
| 3 | Search Items | `ZZ999999.9999` | nessun articolo trovato | codice inventato | OK |
| 4 | Search Items | `MA101036.0001` | non rilasciato in RSPA; rilasciato in PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR | **le stesse sette**: foee, fofi, fouk, fous, patr, rsse, rtur | OK |
| 5 | Get Item Accounting Types | `ZZ999999.9999` | non presente in catalogo | — | OK |
| 6 | Get Item Accounting Types | `MA101036.0001` | `1 - I - Costo OPEX indiretto`, `7 - V - Beni destinati alla vendita` | — | OK |
| 7 | Check Vendor | `SUP000024191` attivo? | registrato in RSPA ma bloccato per tutte le operazioni; ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI | **`OnHoldStatus = All`**, nome identico | OK |
| 8 | Check Vendor | "Verifica se Enel e' censito" | chiede il codice conto **con l'esempio del formato** (`SUP000000014`), in italiano | — | OK |
| 9 | Item Purchase History | `MA101036.0001` | nessun acquisto precedente in RSPA | **0 righe** d'ordine in rspa (1 altrove) | OK |
| 10 | Item Purchase History | `Npinfo311` | non presente nel catalogo MMD di RSPA | vedi sotto: e' catalogo **legacy** | OK |

**Tutti e cinque i flussi wave 1 rispondono, e rispondono il vero.** Il test 4 e il 7 sono
i piu' probanti: l'elenco delle sette societa' e il nome del fornitore coincidono alla
lettera con il dato.

Una nota sui tempi: fra i 20 e i 110 secondi per risposta, con le run dei flussi fra 21s e
1m22s. E' la lentezza gia' misurata oggi sulle chiamate OData di F&O, non un sintomo nuovo.

## La scoperta della giornata: l'agente vede meta' catalogo, per costruzione

Il test 10 sembrava un falso negativo grave: `Npinfo311` ("Ricambi IT") **esiste** in RSPA,
e' rilasciato, ed e' stato acquistato 16 volte su 11 ordini. L'agente diceva che non c'e'.

Ho letto il filtro dalla run di `Search Items` delle 15:09:

```
table:   ProductsV2
$filter: AVY0587_PurchaseNature eq ...ItemPurchaseNature'Hybrid'
         and (ProductSearchName eq '*Npinfo311*' or ProductNumber eq 'Npinfo311*')
$top:    40
```

Le quattro letture del flusso (`Lista prodotti 1..4`, una per parola chiave, le inutilizzate
riempite con `ZZNONEZZ`) **filtrano tutte su `PurchaseNature eq 'Hybrid'`**. E
`Npinfo311` e' `NotProductive`.

La misura, su `ProductsV2`:

| | Articoli |
|---|---|
| Totale | **1302** |
| `Hybrid` — gli unici che l'agente puo' trovare | **606** |
| Invisibili all'agente | **696 (53%)** |

Distribuzione sul primo migliaio: `Productive` 331, `Hybrid` 305, `NotProductive` 256,
`Blank` 108.

**Non e' un errore, e' il perimetro.** Il controllo incrociato lo dimostra:

| Codice | Natura | Nei test |
|---|---|---|
| `SE152002.0001`, `SE153002.0001`, `MA101036.0001` | **Hybrid** | sono gli articoli che l'agente ha sempre trovato |
| `Nptelco111`, `Npimmo121`, `Npinfo311` | `NotProductive` | sono i codici realmente acquistati in RSPA |

I codici `Np...` sono il **catalogo legacy**, quelli nuovi sono il catalogo MMD: e' lo
stesso spartiacque di cui parla il piano del 17/11 ("le societa' a catalogo legacy
riceveranno i codici nuovi"). Quindi la risposta *"non presente nel catalogo MMD"* e'
corretta nel merito, e io mi ero sbagliato a leggerla come un difetto.

### Resta pero' una domanda da fare, e non e' tecnica

In RSPA **gli ordini reali sono tutti su codici legacy**: nelle prime 1000 righe d'ordine
della societa' (su 19.247) non ce n'e' una su un articolo `Hybrid`. Significa che chi prova
l'agente partendo da quello che vede negli ordini **si sentira' sempre rispondere "non
presente in catalogo"**, e lo leggera' come un guasto.

Due cose da decidere con Chiara e il Procurement, nessuna delle quali e' mia:

1. Il filtro `Hybrid` e' il perimetro voluto per la wave 1, o devono rientrare anche
   `Productive` e `NotProductive`?
2. Se il perimetro e' voluto, la frase *"non presente nel catalogo MMD"* va resa esplicita
   — qualcosa come "e' un codice del catalogo legacy, non ancora migrato" — altrimenti
   sembra un errore dell'agente invece che una scelta.

**Non ho toccato il flusso.** Cambiarlo significa ripubblicarlo, e la ripubblicazione
rimette tutte le connessioni invoker su `Stale`; e soprattutto questa e' una decisione di
perimetro, non una correzione.
