# Riscrittura delle istruzioni dell'agente — esito

04/12/2026. Agente *Procurement & MMD Assistant*, ambiente UAT `rina-uat-clm`.

## Perche'

Nella batteria con l'utenza di Chiara i tool `Check Vendor` e
`Item Purchase History` avevano **zero esecuzioni**: l'agente non li chiamava
mai e rispondeva "non e' possibile confermare dai dati disponibili".

I tool erano a posto — abilitati, senza errori, descritti bene, input
corretti. Il problema stava nelle **istruzioni**: le sezioni SCOPE,
SOURCE SELECTION e F&O OPERATIONAL DATA non nominavano ne' i fornitori ne'
lo storico acquisti, quindi l'orchestratore non aveva motivo di selezionare
quei due tool e cadeva sulla regola di ripiego.

## Backup

| File | Cosa |
|---|---|
| `plans/backup/20261204_istruzioni_agente_PRIMA.txt` | testo integrale prima della modifica, 7.824 caratteri |
| `plans/backup/20261204_istruzioni_agente_DOPO.txt` | testo integrale pubblicato |

Per tornare indietro basta incollare il PRIMA nell'editor e ripubblicare.

## Cosa ho cambiato

**Aggiunto**

- in `IN_SCOPE`: esistenza fornitore, dati di registrazione, stato di blocco e
  utilizzabilita' per un acquisto; storico acquisti dell'articolo con
  fornitore, stato, quantita' e prezzo;
- in `SOURCE SELECTION`: l'elenco dei dati operativi ora cita fornitori e
  storico acquisti, con la regola esplicita *"quando una capability copre la
  richiesta, chiamala prima di rispondere: mai dire che una cosa non si e'
  potuta verificare senza averci provato"*;
- in `F&O OPERATIONAL DATA`: la distinzione fra assenza verificata e verifica
  fallita, scritta per i due casi nuovi ("nessun ordine in questa societa'" e
  "lo storico non si e' potuto recuperare" sono risposte diverse; cosi' come
  "non registrato" e "non verificabile");
- in `VERIFIED CODES ONLY`: anche il codice fornitore fra i valori da non
  inventare;
- in `ANSWER CONTENT`: come si risponde su un fornitore (ragione sociale e se
  e' utilizzabile, e se no perche') e su uno storico (ordini con fornitore,
  quantita', prezzo, stato).

**Spazio recuperato** — il limite e' 8.000 caratteri e l'editor **conta i
fine riga come CRLF**: un testo di 7.886 caratteri su 114 righe segna
8000/8000 e viene troncato in silenzio. Ho compattato in prosa i punti
elenco di `FINAL CHECK`, `CRITICAL — LEGACY MMD` e `CONVERSATIONAL`, fuso
`MISSING INFORMATION & CONTINUITY` dentro `AMBIGUOUS` lasciando una
`CONTINUITY` breve, e tolto quattro frasi ridondanti.

**Tolto l'elenco di parole**: la regola sui messaggi conversazionali elencava
"ciao", "grazie", "ok", "hello", "bye". Ora dice *"saluti, ringraziamenti,
conferme, commiati e brevi messaggi sociali, in qualunque lingua"*. Stessa
copertura, nessuna lingua privilegiata.

**Generalizzato**: `GlobalLegalEntity` va passato come `CompanyId` a
*qualunque* tool lo accetti, non solo alla ricerca articoli.

Ho verificato con uno script che tutte e venti le regole preesistenti siano
ancora presenti.

## Verifica dopo la pubblicazione

Pubblicato il 04/12. Riprovate con l'utenza di Chiara le tre domande che
fallivano:

| Domanda | Prima | Dopo |
|---|---|---|
| Il fornitore SUP000024191 e' attivo e utilizzabile? | "non e' possibile confermare dai dati disponibili" | "ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI risulta registrato, ma non e' attualmente utilizzabile perche' e' bloccato per tutte le transazioni" |
| Storico acquisti di MA101036.0001 | stessa frase di ripiego | "non risultano acquisti precedenti nella societa' corrente" |
| Storico acquisti di Nptelco111 | stessa frase di ripiego | 20 righe su 2 ordini, con fornitore, data, quantita', prezzo, categoria e stato |

La seconda riga e' la piu' istruttiva: e' un'assenza **verificata**, detta
come tale, non piu' una verifica fallita travestita da assenza. Era
esattamente la confusione che la nuova regola doveva togliere.

La terza porta dati reali — SUP00037394 FRANCESCO PRINCIPE e SUP00083729
VODAFONE ITALIA, con importi e stati — che nessuna altra fonte
dell'agente possiede: prova che il flusso e' stato eseguito davvero.

## Resta aperto

- rifare la batteria completa delle dieci domande con l'utenza di Chiara, per
  misurare il punteggio dopo la correzione (prima era 7/10);
- il modello in uso (GPT Chat Latest, ottobre 2026) va in ritiro il
  **23/12/2026**: va deciso il cambio.
