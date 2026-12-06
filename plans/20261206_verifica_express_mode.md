# Verifica: Express mode e' applicabile a `RINA - Item Purchase History`?

**Data:** 06/12/2026
**Ambiente:** `rina-uat-clm` (`a485debc-a3ef-e411-8613-fcec887d964f`)
**Flusso:** `RINA - Item Purchase History` (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`)

## Risposta breve

**No, oggi non e' attivabile** — ma non per colpa del flusso. Il flusso
rispetta tutti i requisiti di forma; e' **l'ambiente** che non supporta
ancora la funzione.

E va detto subito, perche' cambia le aspettative: **Express mode non
sarebbe comunque la cura del guasto in corso**. Express accorcia il tempo di
esecuzione; il guasto attuale e' a monte dell'esecuzione (nessuna run viene
creata). Express sarebbe un margine di sicurezza sulla latenza, non una
riparazione.

## I requisiti, uno per uno

Dalla documentazione Microsoft
([Speed up agent flow execution with express mode (preview)](https://learn.microsoft.com/microsoft-copilot-studio/agent-flow-express-mode)):

| Requisito | Stato | Riscontro |
|---|---|---|
| Trigger `When an agent calls a flow` | **OK** | il trigger del flusso e' esattamente `When an agent calls the flow` |
| Azione di risposta `Respond to agent` | **OK** | ultima azione dell'ambito: `Rispondi all'agente` |
| Piano Copilot Studio associato al flusso | **NO** | la pagina dei dettagli riporta `Plan: The user who runs the flow` |
| Ambiente sulla nuova architettura Power Automate | **NO** | vedi sotto |

## Il test di disponibilita'

La documentazione indica un controllo preciso: aprire il flusso nel designer
e cercare l'interruttore Express mode sulla scheda del trigger. *"If express
mode doesn't appear, your environment doesn't support this feature yet."*

Aperto il designer e ispezionata la scheda del trigger `When an agent calls
the flow`, scheda per scheda:

- **Parameters**: solo `ItemNumber` e `UserEmail`;
- **Settings**: Concurrency control, Trigger conditions, Secure inputs,
  Secure outputs, Custom tracking ID;
- nessun interruttore Express mode, ne' sulla scheda ne' nel pannello
  Details del flusso.

Quindi `rina-uat-clm` **non e' ancora stato migrato alla nuova architettura**.
Microsoft sta effettuando la migrazione automaticamente e non e' prevista
nessuna azione da parte nostra; alcuni flussi dell'ambiente possono pero'
ritardarla (vedi [Power Automate environments move to new
architecture](https://learn.microsoft.com/power-automate/environment-architecture)).
E' l'unica leva su cui RINA potrebbe agire per anticipare i tempi.

## Se domani diventasse disponibile: il flusso sarebbe idoneo?

Sulla forma, si'. Struttura attuale, 12 azioni dentro l'ambito `Leggi
storico acquisti`:

```
When an agent calls the flow
  Leggi storico acquisti  (scope)
      Lista utente  ->  Lista societa        \  rami paralleli
      Verifica natura                        /
      Lista righe ordine
      Componi ordini
      Lista testate
      Componi fornitori
      Lista fornitori
      Testo righe
      Testo testate
      Testo fornitori
      Rispondi all'agente
```

Confronto con i limiti di Express:

- **Azioni**: 12, contro un tetto consigliato di 100. Ampio margine.
- **Delay e webhook**: assenti. Sono gli unici blocchi in fase di
  pubblicazione, e non ci riguardano.
- **Cicli**: nessun `Apply to each` ne' `Do until`.
- **Limite variabili (1.024 caratteri)**: non applicabile. `Componi ordini`,
  `Testo righe`, `Testo testate`, `Componi fornitori` e `Testo fornitori`
  sono azioni **Compose**, non variabili.
- **Tempo di esecuzione (2 minuti)**: oggi il flusso gira in 28-35 secondi.
  Dentro il limite, ma senza molto margine — ed e' proprio questo che
  renderebbe Express desiderabile.

**L'unico rischio reale e' il limite di 64 KB per risposta di connettore.**
La documentazione e' esplicita: Express conviene ai flussi *logic heavy* e
sconsiglia quelli *data heavy*. Questo flusso sta nel mezzo: la logica e'
leggera, ma `Lista righe ordine`, `Lista testate` e `Lista fornitori`
restituiscono righe da F&O. Su un articolo molto acquistato la risposta
di `Lista righe ordine` puo' superare i 64 KB, e in quel caso Express
fallisce a runtime.

Non e' un no: e' un "da misurare". Se Express diventasse disponibile, il
modo corretto di procedere sarebbe accenderlo, provarlo sugli articoli con
piu' storico e, se emergesse il limite, ridurre il payload — selezionando
esplicitamente i campi nelle azioni `Lista...` invece di riportare tutte le
colonne, e filtrando piu' stretto a monte. Sono interventi che hanno senso
comunque, Express o no.

## Conclusione operativa

1. Express mode non e' attivabile oggi: manca la migrazione dell'ambiente.
2. Non risolverebbe il guasto in corso neanche se lo fosse.
3. Resta valida e utile, indipendentemente da Express, la riduzione del
   payload delle azioni `Lista...`: meno colonne, filtri piu' stretti.
4. La strada per il guasto attuale resta l'escalation a Microsoft, con le
   prove raccolte in [20261203_ticket_microsoft.md](20261203_ticket_microsoft.md).

## Misura del payload di `Lista righe ordine` (06/12, pomeriggio)

Il rischio dei 64 KB che avevo segnalato **non regge**: l'azione e' gia'
limitata all'origine. Ecco la query vera, letta dagli input di una run.

```
table:    PurchaseOrderLinesV2
$filter:  dataAreaId eq 'rspa' and ItemNumber eq '<codice>'
$orderby: PurchaseOrderNumber desc
$top:     20
$select:  PurchaseOrderNumber, LineNumber, ItemNumber,
          ProcurementProductCategoryName, OrderedPurchaseQuantity,
          PurchaseUnitSymbol, PurchasePrice, LineAmount,
          MainAccountIdDisplayValue, PurchaseOrderLineStatus,
          RequestedShippingDate, ConfirmedShippingDate, LineDescription
```

Quindi `$top` e `$select` **ci sono gia'**, ed e' una correzione a quanto
avevo scritto stamattina: non c'e' nessun payload da ridurre, il lavoro era
gia' stato fatto.

### Misure diretto sui byte

Recuperato il contenuto `ActionOutputs` di due run e misurato:

| Run | Articolo | Righe | Body | Totale |
|---|---|---|---|---|
| 05/12 14:27 | `MA101036.0001` | 0 | 291 B | 1.263 B |
| 04/12 19:01 | (test agente) | 0 | 291 B | 1.263 B |

**Zero righe in entrambe.** Va detto chiaramente, perche' ridimensiona
anche la prova di controllo di ieri: quella run ha dimostrato che il flusso
*gira* e che il connettore *risponde*, non che restituisca dati.

Il motivo e' visibile in F&O: aperti gli ordini fornitore di RSPA, le righe
sono in larga parte **per categoria di approvvigionamento, senza numero
articolo** (l'ordine `RSPAPO24000877` ne e' un esempio). Un filtro
`ItemNumber eq '...'` su quelle righe non trova nulla.

### Il limite, per calcolo

Con `$top: 20` la risposta non puo' mai superare le 20 righe. Le 13 colonne
selezionate sono scalari corti — numeri d'ordine, quantita', prezzi, date,
stati — e l'unica potenzialmente lunga e' `LineDescription`. Per arrivare a
64 KB servirebbero circa **3,2 KB per riga**: impossibile, salvo descrizioni
di riga da migliaia di caratteri. Una stima realistica sta fra i 10 e i
15 KB nel caso peggiore, cioe' **un quarto abbondante di margine**.

**Conclusione: `Lista righe ordine` non e' un ostacolo a Express mode.**
Resterebbe da verificare, il giorno in cui Express fosse disponibile, il
peso di `Lista testate` e `Lista fornitori`, che non hanno un `$top`
altrettanto evidente.

### Dove sta davvero il tempo

Dai tempi per azione della run del 05/12 (35 s totali):

| Azione | Durata |
|---|---|
| `Verifica natura` | 27 s |
| `Lista utente` | 3,1 s |
| `Lista societa` | 0,5 s |
| **`Lista righe ordine`** | **0,8 s** |
| `Lista testate` | 0,5 s |
| tutte le Compose | 0 s |

L'azione che pesa e' `Verifica natura`, non la lettura delle righe. Se un
giorno si volesse accorciare il flusso, e' li' che bisogna guardare.

### Nota: l'ambiente e' peggiorato

La run lanciata a mano alle 14:55 del 06/12 su `MA101021.0001` era **ancora
in corso dopo oltre quattro minuti**, ferma nel ramo parallelo. Ieri gli
stessi identici input chiudevano in 35 secondi. Il degrado quindi **non
colpisce piu' solo le invocazioni dell'agente**: ora rallenta anche le
esecuzioni manuali. E' un peggioramento rispetto al quadro del mattino e va
riportato nel ticket.
