# Piano: non inventare, e variare di meno — 10/12/2026

Obiettivo chiesto: **evitare che l'agente inventi** e **renderlo piu'
deterministico**. Sono due problemi distinti, con rimedi e probabilita' di
riuscita diverse. Tenerli separati e' meta' del lavoro.

## Cosa e' realisticamente ottenibile

| obiettivo | ottenibile? |
|---|---|
| Nessun codice in risposta che non venga dai dati | **si', quasi del tutto** |
| Stesso percorso (strumento invocato) a parita' di domanda | **in buona parte** |
| Stesso insieme di risultati a parita' di domanda | **in buona parte** |
| Stessa formulazione e stessa lingua | **no**, varianza residua |

Il precedente che autorizza l'ottimismo sul primo punto e' nostro: la sentinella
`COMPANY_NOT_PROVIDED` ha chiuso di netto la risposta falsa "non risultano
ordini" (`20261207_diagnosi_item_purchase_history.md`). Quando il dato sbagliato
e' *costruito* dal flusso, il flusso lo puo' impedire; quando dipende dalle sole
istruzioni, no ([[rina-sentinella-none-filtri]]).

---

## A — Togliere le fonti alternative (anti-invenzione, rischio basso)

Il modello inventa soprattutto quando **puo'**: se esiste una fonte di codici
diversa dalla ricerca, prima o poi la usa.

- **A1. Excel dei codici fuori dalla Knowledge.** E' documentato che facevano
  rispondere senza interrogare F&O ([[rina-knowledge-compete-con-la-ricerca]]).
  La correzione del 22/10 si e' limitata a spiegare "a cosa servono": e' una
  regola, non un vincolo. Toglierli dalla Knowledge li rende non interrogabili.
  *Rischio:* perdita di copertura sulle domande di mappatura vecchio-nuovo, che
  pero' hanno gia' la loro via ([[rina-knowledge-mapping-oldnew]]). Reversibile
  in un minuto.
- **A2. Spegnere i due server MCP.** Sono una seconda strada ai dati che
  scavalca flussi, traduzioni e filtro societa', e all'utente danno la card
  delle credenziali invece della risposta. Verificato il 10/12 che l'MCP
  Procurement e' **ancora registrato** sul figlio.
- **A3. Web Search:** gia' **Disabled** sul figlio, verificato il 10/12. Niente
  da fare.

**Effetto atteso:** se non c'e' un'altra fonte, l'agente o chiama lo strumento o
dichiara di non sapere. E' la leva con il miglior rapporto effetto/rischio.

---

## B — Vincolo di provenienza (anti-invenzione, rischio basso)

- **B1.** Regola nelle istruzioni del figlio, scritta **dentro la sezione ITEM
  SEARCH** e non in coda (la posizione conta ed e' dimostrata nei due sensi,
  [[rina-search-items-padre]]): *nessun codice articolo puo' comparire in
  risposta se non compare alla lettera nell'output dello strumento di questo
  turno; se lo strumento non ha restituito nulla, dirlo.*
- **B2.** La verifica di provenienza che **non e' mai stata fatta** (guida punto
  1.7, `20261103_punto_esatto.md` punto C.1): confrontare i codici in risposta
  con l'output di `Lista prodotti` su almeno tre casi, **uno dei quali con
  ricerca vuota**. Senza questa prova non sappiamo nemmeno quanto e' grave oggi.

**Nota onesta:** B1 e' una regola, e le regole reggono meno dei vincoli nel
flusso. Vale come secondo strato sopra ad A, non al posto di A.

---

## C — Ridurre i punti in cui il modello sceglie (anti-varianza, rischio medio)

Ogni scelta lasciata al modello e' una fonte di varianza. Oggi ce ne sono tre.

- **C1. Le parole chiave.** Le compone il modello e cambiano a ogni esecuzione
  ([[rina-keyword-non-deterministiche]]): insiemi di risultati diversi, quindi
  risposte diverse. E' la causa piu' probabile dei due elenchi di codici
  diversi visti oggi su Q3. **Rimedio:** spostare la normalizzazione dentro il
  flusso, passando il testo dell'utente invece delle parole scelte dal modello.
  Il flusso e' codice: stesso input, stesso filtro, stesso risultato.
  *E' la leva piu' efficace contro la varianza, ed e' anche la piu' invasiva.*
- **C2. Le registrazioni duplicate.** Search Items risultava registrato quattro
  volte su tre destinatari con stati incoerenti (11/11), poi cambiato il 17/11 e
  di nuovo il 28/11. Quale registrazione venga scelta e' un'altra variabile.
  **Rimedio:** una sola registrazione attiva per strumento. Cheap, e il
  censimento va fatto comunque.
- **C3. L'instradamento.** Tre ripetizioni identiche su cinque non hanno
  invocato lo strumento (`20261209_misura_tempi_risposta.md`): l'orchestratore
  decide ogni volta. **Rimedio da valutare:** per le intenzioni canoniche
  (cerca articolo, contabilizzazione, storico acquisti) usare topic con trigger
  espliciti invece di lasciare scegliere "based on description".
  *Rischio:* e' una modifica di architettura, non di prompt. Da non fare
  sottogamba e non prima di C1 e C2.

---

## D — Stabilita' nel tempo (non nella singola sessione)

`GPT Chat Latest` e' un'etichetta che Microsoft fa avanzare: il comportamento
puo' cambiare in un giorno senza che nessuno tocchi niente. Non risolve la
varianza dentro la sessione, ma e' l'unico modo di avere un comportamento
confrontabile fra una settimana e l'altra. Va comunque deciso **entro il
23/12**, ritiro della variante Oct 2026.

---

## E — La misura, che viene prima di tutto

Senza una baseline non sapremo se una modifica ha funzionato. E' l'errore da non
ripetere: i "23 secondi risparmiati" di Express mode erano misurati su **una**
coppia di run, e la misura successiva diceva il contrario.

**Protocollo:** 5 domande canoniche x 5 ripetizioni, ognuna in conversazione
pulita, registrando per ciascuna: strumento invocato si'/no, insieme di codici
restituiti, lingua, tempo. Si rifa' identico dopo ogni leva.
Costo: circa un'ora. Senza, qualunque conclusione successiva vale quanto quella
sui 23 secondi.

---

## Ordine consigliato

1. **E** — baseline di misura (sola lettura, nessun rischio)
2. **A1 + A2** — togliere le fonti alternative (reversibili)
3. **B1** — vincolo di provenienza nelle istruzioni, poi **B2** per verificarlo
4. **misura** — ripetere E e confrontare
5. **C2** — una sola registrazione per strumento
6. **C1** — parole chiave dentro il flusso
7. **C3** — instradamento per topic, solo se serve ancora

## Cosa non farei

- **Non toccare piu' leve insieme:** si perde il nesso causa-effetto, ed e'
  esattamente come ci siamo trovati con tre note che dichiaravano ognuna "la
  causa vera" del 2418.
- **Non mettere mano alle istruzioni del padre** per questo: ha 11 caratteri
  liberi su 8.000 e tronca in silenzio.
- **Non promettere determinismo** al cliente. Si promette che non inventa, e che
  le risposte sono ripetibili *entro una tolleranza*, misurata.
- **Ricordarsi che ogni modifica invalida il 26 su 33**: la batteria va rilanciata
  dopo, altrimenti non sappiamo piu' a cosa corrisponde quel numero.
