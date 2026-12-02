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
