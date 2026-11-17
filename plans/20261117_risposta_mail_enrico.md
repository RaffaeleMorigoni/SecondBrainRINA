# Risposta alla mail di Enrico Cogorno — 17/11/2026

**A:** Enrico Cogorno, Emanuela
**Oggetto:** R: Agente MMD — evidenze sull'uso del PDF ed esiti delle verifiche

---

Ciao Enrico, ciao Emanuela,

sì, abbiamo le evidenze che chiedi, e abbiamo anche altro da riportare: rivedendo i feedback
dei tester abbiamo trovato alcuni difetti reali, ne abbiamo corretti sei e ne abbiamo
individuato un settimo, più serio, che non è ancora risolto. Vado con ordine.

## 1. Come il PDF viene usato nelle risposte

Il documento **viene letto e usato, e l'agente lo cita**: nel pannello di controllo ogni
risposta che si appoggia alla guida riporta il riferimento al file.

La prova più chiara è questa. Alla domanda sui lavori di straordinaria manutenzione sui solai
di **un ufficio in affitto**, l'agente risponde **CAPEX**, spiegando che si tratta di migliorie
su beni di terzi con miglioramento sostanziale degli elementi strutturali. È la formulazione
della guida, ed è una risposta controintuitiva: senza quel documento il ragionamento ovvio
porterebbe a dire OPEX, visto che l'immobile non è di proprietà.

Abbiamo poi verificato il comportamento **ai limiti** del documento, che è la parte che ci
interessava di più:

- alla domanda su quale sia la soglia in euro oltre la quale un mobile diventa CAPEX, risponde
  che **la guida non indica soglie numeriche**, riporta la distinzione fra dotazioni e
  dotazioni "di modesto valore" e rimanda a Finance;
- alla domanda sull'aliquota di ammortamento di un PC dice di non avere quel dato, e cita le
  percentuali più comuni **solo per precisare che non le fornirà** senza una conferma di
  Finance.

In tutte le risposte compaiono la precisazione che si tratta di una sintesi operativa e non
della policy AFC, e il rimando a Finance per i casi dubbi.

**Un punto da chiarire sulle aspettative:** la guida è usata come *conoscenza*. L'agente ne
applica il contenuto ma non può allegarla né inviarla: alla richiesta "me lo puoi mandare?"
risponde che non è in grado di consegnare il file. È il comportamento corretto, ma chi ha
fornito il documento si aspetta naturalmente di poterlo rivedere: se volete che gli utenti
possano consultarlo, va reso disponibile per un'altra via.

Ti allego il documento con le prove per esteso, comprese le risposte integrali.

## 2. La nota sugli articoli PS e SE

È **fatta e attiva in UAT**: quando la risposta contiene articoli di quel tipo, l'agente
aggiunge una riga che segnala la natura del codice.

La richiesta di Roberto era ben fondata: esistono `PS101003.0018 TRAINING` e
`SE356004.0001 Corsi formazione professionale`, descrizioni quasi identiche e destinazioni
diverse.

**Su come formulare la nota, però, abbiamo verificato una cosa che cambia l'impostazione.**

Abbiamo controllato la matrice di contabilizzazione (il foglio `MMD` di
`old_new_with_matrix.xlsx`, 591 codici), dove esiste la voce
**«7 - Beni destinati alla vendita»**. Incrociandola con i prefissi risulta che:

| prefisso | codici | di cui con «beni destinati alla vendita» |
|---|---|---|
| **PS** | 329 | **278** — quindi 51 PS **non** sono destinati alla rivendita |
| **SE** | 188 | **45** — fra cui tutte le manutenzioni edili e impiantistiche |
| MA | 40 | 33 |
| ME | 23 | 5 |

In altre parole: **il prefisso non è un criterio affidabile**, né per i PS né per i SE. Una nota
che dicesse *"PS = rivendita, SE = uso interno"* sarebbe imprecisa in entrambe le direzioni, e
lo sarebbe proprio sui casi di confine, che sono quelli in cui l'utente sbaglia.

**Il criterio esatto esisterebbe**, ed è un dato e non un'interpretazione: fra i tipi di
contabilizzazione configurati in Dynamics c'è il **«7 - Beni destinati alla vendita»**, che
direbbe caso per caso se l'articolo è destinato alla rivendita.

**Abbiamo però verificato che oggi quel dato è quasi vuoto.** Nella matrice caricata in
Dynamics il tipo 7 risulta configurato su **dieci categorie in tutto**, mentre nel file Excel
da cui la matrice proviene la stessa voce risulta valorizzata su oltre trecentocinquanta
codici. Le due fonti non coincidono, e l'agente legge Dynamics.

Vi chiediamo quindi due cose:

1. **una verifica sui dati** — è previsto che il tipo «Beni destinati alla vendita» sia
   configurato solo su quelle dieci categorie, oppure la matrice non è stata riversata
   integralmente in Dynamics? È una domanda sull'anagrafica, non sull'agente;
2. **come procediamo nel frattempo**: lasciamo la nota per prefisso come l'abbiamo pubblicata,
   accettando che sia imprecisa sui casi di confine, oppure preferite che la sospendiamo
   finché il dato non è completo? Se la matrice venisse completata, potremmo far dare
   all'agente l'indicazione esatta articolo per articolo, che è la soluzione pulita.

**Infine, per Roberto:** per gli articoli PS va indicato anche che è richiesto il riferimento
alla commessa? È un'informazione gestionale che dall'anagrafica non si ricava, e per ora la
nota non la riporta.

## 3. I feedback dei tester: cosa abbiamo trovato

**Due segnalazioni su tre non erano difetti dell'agente.** Abbiamo verificato articolo per
articolo sull'anagrafica di UAT: i codici che i tester si aspettavano non esistono nelle loro
società. Il catalogo nuovo oggi è popolato praticamente solo in RSSE, con 572 codici. In APPO
ce ne sono due, in RSPA uno, in RCSM nessuno.

**Il resto erano difetti veri, e sono corretti.** Sono sei, di natura diversa fra loro; i due
più rilevanti:

- la ricerca degli articoli veniva eseguita senza le regole che le avevamo scritto, per come
  era collegata internamente: è la ragione per cui l'agente proponeva codici di un'altra
  società presentandoli come utilizzabili — la segnalazione *"mi propone un articolo che poi
  non posso usare"*. Ora la risposta distingue sempre fra articoli disponibili e articoli da
  richiedere;
- parte del catalogo ha le descrizioni **solo in inglese**, mentre la ricerca lavorava solo con
  parole italiane: 48 codici nuovi risultavano introvabili. Ora la ricerca prova anche in
  inglese prima di dire che non ha trovato nulla.

Tutte le correzioni sono pubblicate in UAT e verificate con una prova prima e una dopo.

## 4. Un difetto più serio, trovato ieri pomeriggio e non ancora risolto

Questo è il motivo per cui ti confermo che **non è il momento di andare in produzione**, e
credo che la tua prudenza fosse giustificata.

Provando l'agente **in RSSE** — l'unica società con il catalogo completo, e quindi l'unica in
cui la verifica è significativa — abbiamo chiesto due articoli che **sono regolarmente
rilasciati in quella società**. L'agente li ha dichiarati *"non rilasciati nella tua società,
da richiedere"*. È falso, e manda l'utente a chiedere l'estensione di un articolo che ha già.

È la terza segnalazione dei tester, quella sugli *articoli dichiarati non disponibili ma
presenti*: non era stata risolta dalle sei correzioni perché ha un'origine diversa.

Non era emerso prima perché nelle altre società il catalogo nuovo è assente, quindi "non
disponibile" era comunque la risposta giusta e il difetto restava invisibile.

**La causa è individuata con buona probabilità, ma non ancora confermata al cento per cento:**
la società in cui l'utente sta lavorando non arriva fino alla ricerca, che quindi interroga
sempre la società predefinita dell'utenza. Stiamo completando la verifica.

Due cose utili da sapere:

- la correzione sembra essere **un intervento solo, a monte**, e non richiede di riscrivere la
  logica di ricerca, che è corretta;
- lo stesso intervento **recupera anche oltre venti secondi su ogni ricerca**, perché oggi il
  sistema spende quel tempo a ricostruire da sé l'informazione che non riceve. È il principale
  responsabile dei tempi di attesa segnalati dagli utenti.

## 5. Due punti che richiedono una vostra decisione

**Le società senza catalogo nuovo.** In RCSM, RSPA e APPO il catalogo nuovo è di fatto assente:
lì quasi ogni ricerca può solo rispondere "questo articolo esiste ma va richiesto". Gli
articoli che gli utenti di quelle società usano davvero sono codici della vecchia codifica, che
l'agente ha istruzione di non mostrare mai. Prima del rilascio va deciso se è il comportamento
voluto per questa prima fase, o se quelle società devono ricevere i codici nuovi.

**I tempi di risposta.** Anche al netto del punto precedente restano alti nei casi complessi.
La correzione al punto 4 dovrebbe migliorarli sensibilmente, ma è un aspetto da tenere
monitorato: è il primo motivo per cui un utente pensa che l'agente sia bloccato.

## Prossimi passi

Dalla nostra parte: completiamo la verifica sulla causa del punto 4, applichiamo la correzione
e la proviamo in RSSE, che è l'unica società in cui il risultato è significativo.

Per la call siamo a disposizione: ditemi quando vi è comodo.

Un saluto,
Raffaele

---

## Note per me, non per la mail

- **Enrico conferma la definizione dei PS** (rivendita a clienti esterni), ma su **SE la
  dicotomia non regge**: in parte interni, alcuni destinati alla rivendita. **La nota
  pubblicata oggi in UAT va corretta**: dice *"servizi per il funzionamento interno
  dell'azienda, costo indiretto"*, che è troppo netto. Da rivedere appena sappiamo se esiste
  un criterio per distinguerli.
- Il punto 4 è scritto **senza promettere che è risolto**, perché non lo è: causa probabile,
  verifica da completare. Se in call chiedono una data, non darla.
- Non ho nominato componenti interni (orchestratore, flusso, Power Automate): a loro serve
  causa ed effetto.
- Allegato: `20261117_test_pdf_capex_opex_per_enrico.md`.
