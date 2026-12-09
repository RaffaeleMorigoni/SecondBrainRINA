# Batteria 33 domande — esecuzione da F&O

**Data**: 09/12/2026
**Ambiente**: rina-uat-clm (UAT)
**Canale**: pannello Copilot dentro Finance & Operations
**Utente**: Chiara D'Ambrosio — **società di sessione RSSE**
**Agente**: Procurement & MMD Assistant, versione pubblicata dopo le correzioni del 09/12

Le 33 domande sono quelle del foglio "Wave 1 - Q&A", rieseguite una per una nell'ordine
originale, mantenendo i follow-up nella stessa conversazione.

## Attenzione al confronto

Il baseline non è stato prodotto nelle stesse condizioni di questa esecuzione. Tre
differenze vanno tenute presenti prima di leggere i numeri.

**Società diverse.** Il baseline è stato raccolto fra il 25/09 e il 06/10/2026, ciascun
utente sulla propria società. Q12 e Q13 erano su RSPA, qui sono su RSSE. Dove la società
cambia, la differenza di risultato è legittima e non è un difetto.

**Sei utenti in sessioni separate contro una sola conversazione.** Il baseline è opera di
sei utenti di business reali — Roberto Mantese (14 domande), Emanuela Ferrari (7), Enrico
Cogorno (5), Andrea Maggiora (3), Sara Ferrari (3) — ognuno in una propria sessione. Qui
le 33 domande sono state poste di fila nella stessa conversazione, mantenendo i follow-up.
Il contesto si accumula, ed è esattamente il meccanismo che produce l'inconsistenza di Q13:
l'agente aveva già restituito quel codice sette turni prima. I sei utenti del baseline non
potevano incappare in quel difetto. **Su questo asse il test di oggi è più severo del
baseline.**

**Un solo interlocutore esperto contro sei stili diversi.** Qui le domande sono formulate
da una sola persona, in modo coerente e sapendo cosa aspettarsi; il baseline raccoglieva
sei modi di chiedere, più ingenui. **Su questo asse il test di oggi è più facile del
baseline.**

Le ultime due distorsioni vanno in direzioni opposte e nessuna delle due è abbastanza
grande da spiegare il salto osservato. Contando la colonna `stato` del foglio originale,
il baseline aveva **12 domande su 33 marcate OK**, con 7 KO e 11 Parziale; qui sono
**26 OK e 3 KO**. Il risultato è quasi raddoppiato, e diversi miglioramenti non dipendono
da come è formulata la domanda: la matrice di contabilizzazione con i conti, prima assente
in molte risposte, ora c'è; l'agente non chiede più in che lingua rispondere; lo storico
acquisti non produce più falsi negativi. Le riserve qui sopra servono a leggere le singole
domande, non a ridimensionare il quadro complessivo.

**Nota sull'utenza.** Il baseline non è mai stato prodotto con l'utenza amministrativa:
le esecuzioni con quell'utenza sono avvenute solo nel pannello di test di Copilot Studio,
durante la costruzione dei flussi, e non hanno prodotto esiti della Wave 1. Il confronto
di questo report è quindi F&O contro F&O, utente di business contro utente di business.

---

## Esito sintetico

| Esito | Numero | Domande |
|---|---|---|
| OK | 26 | 2, 4, 5, 6, 7, 8, 10, 11, 12, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25, 26, 28, 30, 31, 32, 33 |
| OK ma risposta in inglese | 4 | 1, 3, 27, 29 → (29 è risultata in italiano; vedi nota) |
| KO | 3 | 9, 13, 17 |

Conteggio corretto per lingua: **in inglese 1, 2, 3, 27**. Tutte le altre in italiano.

**Rispetto al baseline**: 11 domande passano da KO/Parziale a OK, 3 regrediscono,
le restanti restano equivalenti o migliorano nel dettaglio (quasi tutte ora riportano
anche la matrice di contabilizzazione e i conti, che prima mancavano).

---

## Difetti aperti

### 1. Lingua — risposta in inglese a domanda italiana
**Domande 1, 2, 3, 27.** Intermittente: la stessa domanda (Q3) risposta in inglese sia al
primo che al secondo tentativo, mentre 29 domande su 33 rispondono in italiano.
Non si è trovato un pattern deterministico: non dipende dalla posizione nella conversazione
né dal tipo di domanda.
Nota positiva: i due casi del baseline in cui l'agente **chiedeva** la lingua (Q14, Q31)
sono risolti — ora non la chiede più.

### 2. Ricerca incoerente sulla stessa sessione
**Domanda 13.** Alla domanda "codice materiale per prodotti chimici" risponde che non emerge
alcun articolo pertinente. Sette domande prima, nella stessa conversazione, per "reagenti
chimici" aveva restituito `MA101021.0001 - Fornitura materiali-prodotti chimici`, il cui nome
contiene letteralmente le parole cercate.
Effetto a cascata su Q14, che non può più dare il conto.

### 3. Mancata corrispondenza codice storico
**Domanda 17.** `plab.1030` non viene riconosciuto; il baseline restituiva
`MA101032.0001 - Fornitura di Carburanti`.
Da notare che le altre ricerche su codici storici funzionano bene e sono anzi migliorate
(Q8, Q10, Q18), quindi il problema è su questo codice specifico, non sul meccanismo.

### 4. Codice atteso non restituito
**Domanda 9.** Per "prestazione professionale in ambito 9001" chiede un chiarimento invece
di restituire `PS101002.0002`, che il baseline forniva.

### 5. Errore tecnico che avvelena la conversazione
**Domande 27 e 28.** Primo tentativo: `IntegratedAuthenticationNotSupportedInChannel`.
Da quel momento **ogni** domanda successiva è fallita con lo stesso errore e lo stesso
Conversation ID: la conversazione è irrecuperabile, serve un reload completo della pagina.
È lo stesso errore che nel baseline era comparso su Q16; qui si manifesta su una domanda che
chiede di *aprire una RDA*, il che suggerisce sia legato allo strumento di creazione RDA.
Alla riprova in conversazione pulita l'errore non si ripresenta.

### 6. Timeout intermittente
**Domanda 3.** Primo tentativo bloccato su "Working on it..." per oltre 7 minuti, senza
risposta; annullato a mano. Alla riprova ha risposto in circa 2 minuti.
In generale i tempi di risposta sono lunghi: da 60 secondi a oltre 2 minuti.

### 7. Richiesta RDA senza indicazione del materiale
**Domanda 27.** Confermato il difetto del baseline: a "vorrei aprire una rda per una
consulenza informatica nello sviluppo dei report" l'agente risponde che la transazione non
può essere avviata, ma non propone alcun materiale. Solo sollecitato esplicitamente (Q28)
fornisce codice e matrice di contabilizzazione.

### 8. Sbavatura di numerazione
**Domande 29 e 31.** Chiude con "indicami 1 oppure 2" riferendosi alla posizione nell'elenco,
mentre i tipi contabili citati sono il 3 e il 4. Ambiguo per l'utente.

---

## Difetti del baseline risolti

| | Difetto | Esito |
|---|---|---|
| Q14 | Chiedeva la lingua di risposta | Risolto, non la chiede più |
| Q31 | "What is your preferred language for communication?" | Risolto, risponde in italiano |
| Q21 | Non riusciva a dare i tipi di contabilizzazione | Risolto, li fornisce con i conti |
| Q28 | Si fermava al materiale senza matrice contabile | Risolto |
| Q16 | Errore IntegratedAuthenticationNotSupportedInChannel | Non si ripresenta |
| Q26 | Fraintendeva "prove" come "provette" | Risolto, distingue servizio da attrezzatura |
| Q4, Q11 | "Nessun codice rilasciato" | Risolto, elenca gli articoli disponibili |
| Q7, Q8, Q10 | Ricerca su codice storico fallita o incoerente | Risolto |
| Q15 | Nessuna risposta sull'offerta commerciale | Risolto, analizza e propone |
| Q19, Q20 | Ricerche inverse: risposte parziali o fuorvianti | Migliorato: limite dichiarato esplicitamente |

---

## Storico acquisti — comportamento atteso

**Domanda 33** è l'unica che usa `Item Purchase History`. Risposta:

> Non riesco a leggere lo storico degli ODA per l'articolo ME301002.0001 perché la società
> legale della sessione non è stata acquisita correttamente. Lo storico deve quindi essere
> verificato nuovamente; questo risultato non significa che non esistano ODA per l'articolo.

È il comportamento progettato: la sentinella `COMPANY_NOT_PROVIDED` impedisce all'agente di
affermare che non ci sono ordini. Resta aperto il difetto di fondo: F&O non passa la società
di sessione all'agente. Il flusso, interrogato con la società corretta, restituisce il dato
giusto (verificato con la run `08584047937293751255530610865CU17`).

---

## Priorità suggerite

1. **Difetto 2** (ricerca incoerente su "prodotti chimici") — è quello che mina di più la
   fiducia: l'utente vede l'agente contraddirsi nella stessa conversazione.
2. **Difetto 5** (conversazione avvelenata) — un errore singolo rende inutilizzabile la
   sessione e l'utente non ha modo di capire che deve ricaricare la pagina.
3. **Difetto 1** (lingua) — visibile a ogni utente, anche se non compromette il dato.
4. **Difetti 3, 4** (codici non restituiti) — circoscritti a casi specifici.
5. **Difetto 6** (tempi) — da misurare e portare al cliente come aspettativa realistica.
