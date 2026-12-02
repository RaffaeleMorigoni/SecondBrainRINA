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
