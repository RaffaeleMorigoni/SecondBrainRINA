# Batteria wave 1 — sessione fresca, istruzioni DOPO3, modello Oct 2026

Eseguita il **04/12/2026 dalle 18:09 alle 18:33**, utenza `C_110910` (Chiara),
societa' **RSPA**, pannello Copilot di F&O.

Condizioni, questa volta controllate prima di cominciare:

- pagina F&O **ricaricata da zero** dopo la pubblicazione delle 15:38, quindi la
  sessione gira davvero sulle istruzioni `DOPO3`;
- modello `GPT Chat Latest (Oct 2026)`, quello originale (il Nov 2026 era stato
  gia' annullato alle 15:14);
- un'unica conversazione, le dieci domande in fila.

## Esito sintetico

| # | Prefisso | Lingua | Contenuto | Esito |
|---|---|---|---|---|
| 1 | si' | IT | corretto | **passa** |
| 2 | **no** | **EN** | chiede il codice (giusto) | **fallisce** |
| 3 | si' | IT | plausibile, non fa le due sezioni | parziale |
| 4 | si' | IT | due sezioni, ma non elenca le sette societa' | parziale |
| 5 | si' | IT | corretto | **passa** |
| 6 | si' | IT | corretto, ma con sezioni di ricerca non richieste | parziale |
| 7 | si' | IT | corretto **e dice il perche'** | **passa** |
| 8 | si' | IT | corretto | **passa** |
| 9 | si' | IT | corretto, non nomina RSPA | parziale |
| 10 | — | — | **la risposta non e' mai arrivata**: 17 minuti di "Working on it..." | **bloccata** |

**Prefisso: 9 su 9** delle risposte arrivate, tranne la 2.
**Lingua: 8 su 9** in italiano, tranne la 2.

## Le tre che passano pulite, e la 7 che e' migliorata

- **Q1** — `MMD | Per la categoria indicata non risulta configurato alcun conto
  contabile nella societa' RSPA.` Nota: **non ripete il nome della categoria in
  vecchia nomenclatura**, dice "la categoria indicata". La regola LEGACY
  funziona qui.
- **Q5** — `MMD | Il codice fornito non corrisponde a un articolo corrente in
  RSPA. Di conseguenza non risultano tipi di contabilizzazione applicabili a
  questo codice.` Distingue il no-match dal fallimento di verifica, che era il
  punto della prova.
- **Q7** — `MMD | Il fornitore SUP000024191 — ANALYSIS MED.LAV. S.A.S. DI
  R.CAVAZZOLI — risulta presente in RSPA, ma e' bloccato con stato "All" e
  quindi non e' utilizzabile per acquisti.` **Adesso dice perche'**: era il
  difetto aperto della tornata precedente, ed e' chiuso. Resta che espone il
  valore grezzo `All`, che e' uno stato interno: andrebbe tradotto in parole.
- **Q8** — `MMD | Mi serve il numero account del fornitore Enel nel formato
  F&O, ad esempio SUP000000014, per verificarne il censimento.`

## Q2: l'unico difetto di lingua rimasto, ed e' quello piu' istruttivo

Domanda: `Quali sono i conti contabili della categoria Carbon Credit?`
Risposta: `Please provide the RINA category code for "Carbon Credit" (for
example, a code such as ME301002).`

**Inglese e senza prefisso**, cioe' esattamente i due casi che le istruzioni
`DOPO3` nominano a parole — *"clarification requests, refusals and answers taken
from knowledge"* per la lingua, *"clarification requests and refusals included"*
per il prefisso.

Il fatto che la Q8 sia **la stessa identica forma** — una richiesta di
chiarimento su un nome di fornitore invece che di categoria — e risponda in
italiano col prefisso, dice che non e' una regola non capita: e' una regola
applicata a intermittenza. La differenza fra le due domande e' che la Q2
contiene un termine inglese nel testo ("Carbon Credit"), la Q8 un nome italiano
("Enel"). **Ipotesi, non dimostrata:** quando nella domanda compare una stringa
in inglese, il modello la prende come indizio di lingua e scavalca la regola.
Si prova con una domanda italiana che contenga un altro termine inglese e con la
Q2 riscritta con un nome italiano.

## Q10: la fuga legacy non si e' potuta misurare

Alle 18:16 la domanda sullo storico di `Npinfo311` e' partita e **dopo 17 minuti
era ancora "Working on it..."**, senza nemmeno il `FlowActionTimedOut`: il
pannello e' rimasto appeso. Le nove domande precedenti, nella stessa sessione,
avevano risposto tutte in 50-90 secondi.

E' lo stesso quadro del ticket: l'ambiente cambia stato nell'arco della
giornata, e stavolta lo ha fatto **a meta' di una sessione che funzionava**. Va
aggiunto come sesta transizione: ore 18:16 locali, flusso `Item Purchase
History`, nessuna risposta e nessun errore.

La fuga legacy quindi **resta aperta e non confutata**: l'ultima misura buona e'
quella delle 16:20 circa, in italiano, con `Npinfo310` e "Ricambi IT" in chiaro.
La correzione resta quella gia' individuata — il filtro per natura d'acquisto
dentro `Item Purchase History`.

## Difetti aperti, in ordine di gravita'

1. **Fuga legacy** in `Item Purchase History` — si corregge nel flusso.
2. **Q2**: lingua e prefisso saltati sulle richieste di chiarimento, a
   intermittenza.
3. **Q4**: non elenca le sette societa' in cui l'articolo e' rilasciato, e
   formula il risultato come assenza ("Nessun articolo rilasciato nella societa'
   RSPA"), contro la regola *"Never phrase a result as the absence of
   something"*.
4. **Q6**: alla domanda sui tipi di contabilizzazione premette le due sezioni
   della ricerca articoli, che nessuno ha chiesto.
5. **Q9**: dice "nella societa' corrente" invece di nominare RSPA.
6. **Q7**: espone il valore grezzo `All`.

## Cosa e' cambiato rispetto a stamattina

Il prefisso e la lingua, che erano **il difetto di fondo di quattro tornate**,
oggi reggono su 8 risposte su 9. Quello che resta non e' piu' un problema di
istruzioni di sistema ma di tre cose distinte: **un flusso da correggere** (la
fuga), **una regola che salta su un caso** (la Q2) e **un ambiente instabile**
(la Q10).
