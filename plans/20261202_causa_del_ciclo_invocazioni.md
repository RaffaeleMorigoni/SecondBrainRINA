# La causa del ciclo di invocazioni — 02/12/2026

Diagnosi del difetto osservato stamattina: l'agente invoca `Get Category Accounts`
decine di volte e non chiude la risposta. Utenza `C_110912@rina.org`, societa' RSPA.

## La domanda del test chiedeva una categoria che non esiste

Aperta una delle trenta run riuscite e letta l'azione `Lista categoria nome`:

```
table:   ProductCategories
$filter: ProductCategoryHierarchyName eq 'RINA' and CategoryName eq 'Carbon Credit'
$top:    1
```

Esito: `statusCode 200`, `Content-Length 304` — **array vuoto**. Il flusso gira,
risponde correttamente, e non trova niente.

Verificato su F&O via OData, con l'utenza amministrativa:

| Verifica | Esito |
|---|---|
| `ProductCategories` gerarchia RINA, `CategoryName eq 'Carbon Credit'` | 0 righe |
| 893 categorie della gerarchia RINA, ricerca di "carbon" su tutti i campi | **0 occorrenze** |
| 847 traduzioni italiane in `AVAEcoResCategoryTranslations`, ricerca su `FriendlyName` e `Description` | **0 occorrenze** |

**In UAT la categoria "Carbon Credit" non esiste**, ne' come codice ne' come
descrizione. Coerente con il fatto che "Carbon Credit in RSPA" e' una delle domande
ancora aperte con RINA: e' una categoria chiesta, non ancora creata.

Da notare anche che i `CategoryName` della gerarchia RINA **sono codici**
(`Npform110`, `Nptelco`, `Npprom100`…), non nomi descrittivi. Una domanda posta con
un nome descrittivo non ha quindi modo di risolversi su quel campo.

## La controprova

Stessa domanda, stessa utenza, stessa societa', ma con una categoria **che esiste**:

| Domanda | Invocazioni | Durata | Risposta |
|---|---|---|---|
| *"conti contabili della categoria **Carbon Credit**"* | **almeno 30** in 3 minuti | ~3 min di "Operazione in corso…" | alla fine: *"Per la categoria Carbon Credit non risulta configurato alcun conto contabile nella societa' RSPA"* |
| *"conti contabili della categoria **Npform110**"* | **1** | 23 secondi | *"Per la categoria indicata non risulta configurato alcun conto contabile nella societa' RSPA"* |

E la seconda risposta e' **vera**: in `AVACategoryLedgerMatrixEntity` la categoria
`Npform110` (`EcoResCategoryId 5637147705`) ha **una sola riga, per `LegalEntity = PATR`**.
Nessuna riga per RSPA, nessuna riga `ALL`.

## Conclusione

**Il ciclo non e' generale: si innesca sul caso "non trovato".** Quando il flusso
restituisce un esito negativo, l'orchestratore ritenta decine di volte prima di
arrendersi; quando trova la categoria risponde alla prima invocazione.

Due correzioni, di natura diversa:

1. **Il comportamento sull'esito negativo** — l'agente deve riferire "non trovata" e
   fermarsi, non ritentare. E' la stessa classe di difetto corretta ieri su
   `Check Vendor`: si interviene sulla descrizione dello strumento.
2. **Il merito della risposta** — oggi, davanti a un nome descrittivo, l'agente non
   dice all'utente che quella categoria non esiste: risponde *"non risulta configurato
   alcun conto contabile"*, che e' una frase diversa e fuorviante. Chi legge capisce
   che la categoria c'e' ma e' incompleta, mentre non c'e' affatto.

Il secondo punto e' il piu' importante per gli utenti: **la risposta e' plausibile e
sbagliata**, il modo peggiore in cui un assistente puo' fallire.

## Quello che questo *non* spiega

Le quattro invocazioni in un minuto osservate il 29/11 riguardavano
`Get Item Accounting Types` su un articolo **esistente**. Quel caso resta non spiegato
da questa diagnosi: puo' essere lo stesso meccanismo innescato da un esito negativo
diverso (per esempio la matrice vuota per quella societa'), ma non l'ho verificato.

---

# La correzione — 02/12/2026, 13:20

## Cosa ho cambiato

Un solo campo: la **descrizione** del tool `RINA - Category Ledger Accounts`
(`7f22864b-d62d-4fec-b6ef-5ee1224f8b32`, *Available to: RINA Procurement & MMD
Assistant*), che e' quello che risponde a questa domanda — il prefisso `MMD |` lo
identifica. Backup in `backup/20261202_category_ledger_accounts_descrizione_PRIMA.md`.

Da 146 a **798 caratteri**. La parte aggiunta dice tre cose:

```
L'input e' un codice, per esempio Npform110 per una categoria o SE707501.0002 per un
articolo: la ricerca non funziona con il nome descrittivo di una categoria. Se l'utente
nomina una categoria senza darne il codice, chiedi il codice invece di invocare lo
strumento. Se lo strumento risponde che la categoria non e' stata trovata, significa che
quella categoria non esiste nella gerarchia RINA: dillo subito all'utente e non invocare
di nuovo lo strumento con varianti del testo. Non confondere questo caso con una
categoria che esiste ma non ha conti configurati per la societa' dell'utente: sono due
risposte diverse e vanno dette in modo diverso.
```

Salvato (*"The tool was saved"*) e agente pubblicato: *Published 12/2/2026*.
**Nessuna modifica al flusso**, quindi nessuna connessione Invoker invalidata.

## Prova

Stessa domanda di stamattina, conversazione nuova, utenza `C_110912`, societa' RSPA.

| | Prima | Dopo |
|---|---|---|
| Invocazioni del flusso | **almeno 30** in 3 minuti | **zero** |
| Attesa | ~3 minuti di *"Operazione in corso…"* | **~15 secondi** |
| Risposta | *"non risulta configurato alcun conto contabile"* (fuorviante) | *"Per verificare i conti contabili della categoria Carbon Credit mi serve il codice della categoria RINA (ad esempio un codice categoria), perche' la ricerca dei conti non puo' essere eseguita dal solo nome descrittivo."* |

**Secondo turno**, rispondendo con il codice `Npform110`: il tool **viene invocato**
(una sola run, 13:27, 29 secondi, `Succeeded`) e l'agente risponde *"Per la categoria
Npform110 non risultano conti contabili configurati nella societa' RSPA"* — che e'
**vero**: in matrice quella categoria ha solo la riga `PATR`.

Quindi il ciclo e' chiuso e la continuita' fra i turni regge.

## Quello che resta da sistemare

1. **L'esempio nella risposta e' vuoto.** L'agente dice *"ad esempio un codice
   categoria"* invece di riportare il formato (`Npform110`), che pure e' nella
   descrizione. Per l'utente e' meno utile di quanto potrebbe essere. Difetto minore,
   si corregge con una riformulazione della descrizione.
2. **Gli altri tool hanno lo stesso rischio.** La correzione e' circoscritta a questo
   tool. `Get Item Accounting Types` e `Search Items` possono innescare lo stesso ciclo
   sul proprio caso "non trovato" — e le quattro invocazioni del 29/11 riguardavano
   proprio `Get Item Accounting Types`. Vanno riprovate una per una e, se si comportano
   allo stesso modo, trattate allo stesso modo.
3. **La correzione e' un suggerimento, non una garanzia.** La descrizione orienta
   l'orchestratore, non lo vincola. Regge su questa prova; va riverificata nel tempo.

---

# Verifica degli altri due tool sul caso "non trovato" — 02/12/2026, 14:45-15:05

Utenza `C_110912@rina.org` (amministrativa), societa' RSPA, pannello Copilot nativo di F&O.
Obiettivo: capire se `Search Items` e `Get Item Accounting Types` innescano lo stesso
ciclo di `Category Ledger Accounts` quando il dato non esiste.

Codice di prova inventato: `ZZ999999.9999`.

## Esito: il ciclo non si ripete su nessuno dei due

| Tool | Domanda | Run del flusso | Durata | Esito |
|---|---|---|---|---|
| `RINA - Search Items` | *"Cerca l'articolo ZZ999999.9999"* | **1** (14:53) | 1m22s | Succeeded |
| `RINA - Get Item Accounting Types` | *"Quali tipi di contabilizzazione sono ammessi per l'articolo ZZ999999.9999?"* | **1** (14:56) | 21s | Succeeded |

Nessuna invocazione ripetuta, nessuna conversazione appesa. **Il difetto del ciclo era
specifico di `Get Category Accounts` interrogato con il nome descrittivo di una
categoria**, e con la correzione alla descrizione e' chiuso.

Una nota sui tempi: la prima risposta ha richiesto circa 110 secondi di attesa in chat
contro 1m22s di run. La lentezza e' quella gia' misurata oggi sulle chiamate OData di
F&O (28s-1m28s), non un sintomo nuovo.

## Un difetto di sostanza, pero', c'era: `Get Item Accounting Types`

Prima risposta, verbatim:

> MMD | Per l'articolo ZZ999999.9999 non risultano tipi di contabilizzazione configurati

E' **falsa nel merito**. L'articolo non esiste: dire che "non ha tipi configurati"
suggerisce un articolo reale con la matrice incompleta, cioe' manda l'utente a cercare
una configurazione che non va fatta. E' la stessa confusione fra *non esiste* e *esiste
ma non e' configurato* gia' corretta stamattina sull'altro tool.

### Correzione

Tool `RINA - Get Item Accounting Types` dell'agente figlio
(`d2b91936-7825-47bc-bf20-66a56ba33ccc`, flusso `8a95aca8`), descrizione portata da
**371 a 740 caratteri**. Backup in
`backup/20261202_get_item_accounting_types_mmd_descrizione_PRIMA.md`. Parte aggiunta:

```
Se lo strumento non restituisce alcun tipo di contabilizzazione, non concludere subito
che l'articolo non ha tipi configurati: un codice articolo inesistente e un articolo
esistente ma senza configurazione sono due casi diversi e vanno detti in modo diverso.
In quel caso verifica prima che l'articolo esista con lo strumento di ricerca articoli,
e solo dopo rispondi.
```

Salvato (*"The tool was saved"*) e agente pubblicato alle **15:02**. Nessuna modifica ai
flussi, quindi nessuna connessione invoker invalidata.

### Prova della correzione

Stessa domanda, stessa utenza, stessa societa'. Risposta, verbatim:

> MMD | L'articolo ZZ999999.9999 non risulta presente nel catalogo MMD della societa'
> RSPA, pertanto non e' possibile determinare tipi di contabilizzazione ammessi per
> questo codice.

E il percorso delle invocazioni mostra che l'istruzione e' stata eseguita alla lettera:

| | Prima | Dopo |
|---|---|---|
| Flusso invocato | `Get Item Accounting Types` (14:56, 21s) | **`Search Items`** (15:03, 27s) |
| Invocazioni | 1 | **1** |
| Risposta | "non risultano tipi configurati" | "non risulta presente nel catalogo" |

L'agente **non ha piu' interrogato la matrice**: ha verificato prima l'esistenza
dell'articolo con la ricerca, non l'ha trovato, e si e' fermato li'. E' il
comportamento giusto anche dal lato del carico: una chiamata invece di due.

## Cosa resta

- `Search Items` risponde *"Nessun articolo trovato per il codice indicato nella
  societa' RSPA"*. Per un codice inventato va bene, ma la formula resta ambigua per un
  articolo che esiste e non e' rilasciato in quella societa': sono due casi diversi e la
  frase e' la stessa. Non l'ho toccato — e' un difetto minore e il tool funziona.
- L'esempio vuoto nella risposta di `Category Ledger Accounts` (*"ad esempio un codice
  categoria"* invece di `Npform110`) resta aperto.
