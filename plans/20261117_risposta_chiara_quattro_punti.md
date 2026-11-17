# Risposta a Chiara — i quattro punti dei feedback del 12/11

*(bozza interna, da rileggere e mandare tu)*

---

Ciao Chiara,

grazie, la rilettura dei feedback è stata utilissima: mi ha dato la traccia per andare a
verificare uno per uno. Ho passato la giornata su questo e ti rispondo nel tuo stesso ordine.

**In breve:** i punti 1 e 2 sono in buona parte risolti o spiegati; il **punto 3 era il più
importante** e ci ha portato a un difetto che non conoscevamo, più grave di quelli corretti;
il punto 4 è in parte spiegato e in parte da chiarire con Emanuela.

---

## Punto 1 — Articoli attesi ma non proposti

**Non sono difetti dell'agente: quei codici non ci sono nelle società dei tester.**

Ho contato i codici del catalogo nuovo società per società, direttamente in anagrafica:

| società | righe totali | codici nuovi (`XX######.####`) |
|---|---|---|
| RSSE | 1.101 | **572** |
| APPO | 346 | **2** |
| RSPA | 256 | **1** |
| RCSM | 344 | **0** |

Quindi:

- **`SE707501.0001` e `SE707501.0002`** (consulenze tecniche, RCSM/RSPA) — in RCSM non esiste
  nessun codice nuovo, in RSPA uno solo. In più: **`SE707501.0002` non esiste in nessuna legal
  entity**, l'ho cercato su tutte. Varrebbe la pena chiedere al Procurement da dove viene quel
  codice: o è previsto e non ancora creato, o il tester l'ha trascritto male.
- **`SE355501.0001`** (enti di accreditamento, RCSM) — stessa ragione: in RCSM il catalogo
  nuovo è vuoto.
- **`PS201021.0001`** (indagini geognostiche, APPO) — in APPO ci sono due codici nuovi in
  tutto.

**La conseguenza vera, che secondo me va portata in call:** in RCSM, RSPA e APPO l'agente può
quasi solo rispondere *"l'articolo esiste ma va richiesto"*, perché il catalogo nuovo lì non
c'è. E gli articoli che quegli utenti usano davvero sono codici della vecchia codifica, che
l'agente ha istruzione di non mostrare mai. Non è una cosa che si sistema lavorando
sull'agente: o si accetta per questa fase, o quelle società vanno popolate.

---

## Punto 2 — Articoli proposti diversi da quelli attesi

**Qui c'era un difetto vero, ed era grosso: la ricerca girava senza le sue regole.**

Lo strumento `RINA - Search Items` risultava collegato all'**orchestratore** invece che
all'agente specializzato. Conseguenza: girava senza nessuna delle regole che gli avevamo
scritto — niente separazione fra articoli disponibili e da richiedere, parole chiave grezze,
società non passata. È il motivo per cui proponeva codici di altre società presentandoli come
utilizzabili.

Corretto e pubblicato. Sul caso **FLUENT** l'effetto si vede bene:

| | risposta |
|---|---|
| prima | `MMD \| ME302001.0001 - Licenze Perpetue Software - Bene` |
| dopo | tre articoli — `ME302001.0001`, `SE303001.0001`, `SE302501.0001` — tutti marcati *non rilasciato, da richiedere*, **con la spiegazione che per una licenza nuova vale la perpetua mentre per un abbonamento serve un codice diverso**, più le contabilizzazioni |

Quindi sul merito il tester aveva ragione: mancava proprio la distinzione
perpetua/abbonamento, e ora c'è.

**Gli altri tre casi** (ispezione container, commissioning elettrico, supervisione
ingegneristica) **non li ho ancora rigiocati.** Sono tutti casi di pertinenza della ricerca,
cioè la stessa famiglia del difetto corretto sopra, quindi è plausibile che siano cambiati —
ma non voglio dirlo senza averlo provato. Li rifaccio e ti mando l'esito.

Ho corretto anche un secondo difetto che pesava qui: **parte del catalogo ha le descrizioni
solo in inglese** — 48 codici nuovi, tipo `FOOD INSPECTION` o `END OF WASTE` — mentre la
ricerca lavorava solo con parole italiane. Ora, quando la ricerca italiana non trova nulla di
pertinente, riprova in inglese prima di dire che non c'è niente.

---

## Punto 3 — Disponibilità nelle Legal Entity

**Questo era il punto più importante, e ci ha portato a un difetto che non conoscevamo.**

Ha due cause distinte, che vale la pena tenere separate.

### a) I quattro articoli di RSPA: sono codici della vecchia codifica

Li ho cercati in anagrafica. La tester ha ragione, in RSPA **esistono**, ma sono legacy:

- donazioni → `Npprom521 Charitable contributions`
- formazione → `Npform111 Professional qualification training` e simili

L'agente ha un'istruzione categorica che gli vieta di scrivere un codice legacy in qualunque
punto della risposta, e la regola di formato accetta solo `XX######.####`. Quindi **anche
trovandoli, non li può mostrare**: li seleziona a mano in F&O e giustamente segnala che
l'agente "non li trova".

Non è una cosa correggibile nel prompt: è la stessa decisione del punto 1 — cosa deve fare
l'agente nelle società dove il catalogo nuovo non c'è.

*(Il **Carbon Credit** invece in RSPA non esiste proprio: ho cercato carbon, CO2, emission su
tutte le descrizioni, zero risultati. Anche questo da chiedere al Procurement.)*

### b) L'articolo di APPO, e un difetto nuovo e serio

Qui la tester dice una cosa che non tornava con nessuna delle spiegazioni sopra: l'articolo
**è** rilasciato, e l'agente dice di no.

Sono andato a verificarlo in **RSSE**, che è l'unica società con il catalogo pieno e quindi
l'unica in cui la prova è significativa. Ho chiesto due articoli che **sono regolarmente
rilasciati in RSSE** (`SE356004.0001` e `PS101002.0033`, verificati in anagrafica): l'agente li
ha dichiarati entrambi **"non rilasciati nella tua società, da richiedere"**.

**È falso, ed è esattamente la segnalazione della tester.**

Non era mai emerso prima perché nelle altre società il catalogo nuovo è assente, quindi "non
disponibile" era comunque la risposta giusta e il difetto restava invisibile. **Solo RSSE lo
fa vedere.**

**Causa, individuata ma non ancora confermata al 100%:** la società in cui l'utente sta
lavorando non arriva fino alla ricerca, che quindi interroga sempre la **società predefinita
dell'utenza** invece di quella della sessione. Ho letto il filtro della query e usa la società
della sessione **se la riceve**, altrimenti ripiega su quella dell'utente — e nella traccia si
vede che esegue il ramo di ripiego.

Mi manca un'ultima verifica puntuale, che è questione di minuti.

**Due cose che rendono questo punto prioritario:**

1. la correzione sembra essere **un intervento solo, a monte**, e non tocca la logica di
   ricerca, che è scritta correttamente;
2. lo stesso intervento **recupera 21 secondi su ogni ricerca** — vedi punto 4.

---

## Punto 4 — Altri elementi dalle sessioni

### I `FlowActionTimedOut`: ora abbiamo i numeri

Misurato sull'esecuzione reale del flusso di ricerca:

| | durata |
|---|---|
| flusso completo | 23,3s |
| di cui l'azione che ricava la società dell'utente | **21,3s** |

**Il 91% del tempo se ne va a ricostruire un'informazione che il sistema dovrebbe già avere**
— la stessa del punto 3b. Correggendo quello, si guadagnano venti secondi su ogni ricerca.

Ho anche spento il **server MCP** collegato all'agente Procurement & MMD: risultava
*Not connected*, l'agente lo interpellava e aspettava a vuoto. Misure sulla stessa coppia di
domande: **con MCP 39-100 secondi, senza 15-40**, e risposte molto più regolari. Tolgo anche
creazione e cancellazione record dal perimetro, che in wave 1 non devono esserci.

Tempo misurato oggi su una ricerca da F&O: **53 secondi**. Alto, ma di questi almeno venti
sono recuperabili.

*(Approfitto per chiederti una cosa rimasta in sospeso dal 07/10: i quattro flussi storici
erano stati scollegati dall'agente di proposito quando hai introdotto l'MCP — cioè l'MCP
doveva sostituirli — o si sono persi in un aggiornamento? Te lo chiedo perché ora che l'MCP
risulta non connesso la domanda ha una risposta pratica, ma mi serve sapere se c'era una
scelta dietro.)*

### Connection Manager e richieste RDA

Su questi due non ho elementi nuovi: sono fuori dal perimetro di quello che ho toccato.

Sulle **richieste di RDA** concordo con te che va chiarito con Emanuela cosa è stato
comunicato ai tester: se continuano a chiedere RDA e a mettere in KO la segnalazione, il
problema è l'aspettativa, non l'agente. È utile saperlo prima della call, perché Enrico
probabilmente lo chiederà.

---

## Dove siamo

**Corretti e pubblicati oggi in UAT, sei difetti**, ognuno con una prova prima e dopo:
ricerca intestata all'agente sbagliato; server MCP non connesso; l'input con il testo
dell'utente che non veniva popolato; istruzioni dell'orchestratore troncate perché a 11
caratteri dal limite; ricerca solo italiana su un catalogo in parte inglese; la nota PS/SE
chiesta da Roberto.

**Non risolto:** il difetto del punto 3b, che è il più grave e che sovrasta gli altri —
finché c'è, la sezione *"articoli disponibili nella tua società"* è sempre vuota per tutti.

**Da riprovare:** i tre casi del punto 2 che non ho ancora rigiocato.

---

## Una cosa sul metodo delle prossime segnalazioni

Quando raccogli i casi, se riesci: **la società dell'utente** insieme al caso, e il **testo
esatto digitato**. Oggi su diversi casi ho dovuto tirare a indovinare la società, e dopo
quello che abbiamo scoperto al punto 3 quel dato è decisivo per distinguere un difetto vero
da un catalogo vuoto.

Grazie ancora,
Raffaele

---

## Note per me, non per il messaggio

- Il messaggio di Chiara è **interno**, quindi qui si può parlare di flussi, MCP e prompt.
  Nella mail a Enrico no: lì solo causa ed effetto.
- Il punto 3b è scritto **senza dire che è risolto**, perché non lo è.
- I tre casi del punto 2 non rigiocati: dichiarati come tali, non dedotti.
- La domanda sui flussi scollegati del 07/10 è stata agganciata qui perché l'occasione è
  giusta: vedi `rina-flussi-scollegati-dall-agente`.
