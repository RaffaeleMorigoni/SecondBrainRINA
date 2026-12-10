# Messaggio per Enrico Cogorno ed Emanuela — bozza del 17/11/2026

**Oggetto:** Agente MMD — esiti delle verifiche, evidenze sull'uso del PDF e punti aperti

---

Ciao Enrico, ciao Emanuela,

riprendo i due punti della tua mail, Enrico, e aggiungo quello che abbiamo trovato nel
frattempo rivedendo i feedback dei tester del 12 novembre.

## Sull'uso del PDF nelle risposte

Ho eseguito ieri e oggi una serie di prove mirate. **Il documento viene letto e usato, e
l'agente lo cita esplicitamente**: nel pannello di controllo ogni risposta che si appoggia
alla guida riporta il riferimento al file `Summary capex e opex 1.pdf`.

La prova più significativa è questa. Alla domanda sui lavori di straordinaria manutenzione
sui solai di **un ufficio in affitto**, l'agente ha risposto **CAPEX**, spiegando che si
tratta di migliorie su beni di terzi con miglioramento sostanziale degli elementi
strutturali. È la formulazione della guida, ed è una risposta **controintuitiva**: senza
quel documento, il ragionamento ovvio porterebbe a dire OPEX, visto che l'immobile non è di
proprietà. Questa risposta non può venire da altro che dal PDF.

Ho poi verificato il comportamento ai **limiti** del documento, che è la parte che mi
interessava di più:

- alla domanda su quale sia la soglia in euro oltre la quale un mobile diventa CAPEX, ha
  risposto che **la guida non indica soglie numeriche**, ha riportato la distinzione fra
  dotazioni e dotazioni "di modesto valore" e ha rimandato a Finance;
- alla domanda sull'aliquota di ammortamento di un PC, ha detto di non avere quel dato e
  ha citato le percentuali più comuni **solo per dire che non le avrebbe fornite** senza una
  conferma di Finance.

In tutte le risposte compaiono la precisazione che si tratta di una sintesi operativa e non
della policy AFC, e il rimando a Finance per i casi dubbi, come prevede il disclaimer in
seconda pagina.

**Un punto di aspettativa da chiarire.** La guida è usata come *conoscenza*: l'agente ne
applica il contenuto, ma non può allegarla né inviarla. Alla richiesta "me lo puoi mandare?"
risponde che non è in grado di consegnare il file. È il comportamento corretto, ma chi ha
fornito il documento si aspetta naturalmente di poterlo rivedere dall'agente: se volete che
gli utenti possano consultarlo, va reso disponibile per un'altra via.

Allego il documento con le quattro prove per esteso, comprese le risposte integrali.

## Sui feedback dei tester

Qui c'è una notizia buona e una che richiede una vostra decisione.

**Due segnalazioni su tre non erano difetti dell'agente.** Ho verificato articolo per
articolo sull'anagrafica di UAT: i codici che i tester si aspettavano **non esistono nelle
loro società**. Il catalogo nuovo oggi è popolato praticamente solo in RSSE, con 572 codici.
In APPO ce ne sono due, in RSPA uno, in RCSM nessuno. L'agente non li proponeva perché non
c'erano.

**Il resto erano difetti veri, e li abbiamo corretti.** Erano sei, di natura diversa fra
loro; i due più rilevanti:

- la ricerca degli articoli veniva eseguita senza le regole che le avevamo scritto, a causa
  di come era collegata internamente. È la ragione per cui l'agente proponeva codici
  **di un'altra società** presentandoli come utilizzabili: è la segnalazione "mi propone un
  articolo che poi non posso usare", e ora la risposta distingue sempre fra articoli
  disponibili e articoli da richiedere;
- parte del catalogo ha le descrizioni **solo in inglese**, mentre la ricerca lavorava solo
  con parole italiane: 48 codici nuovi risultavano quindi introvabili. Ora la ricerca prova
  anche in inglese prima di dire che non ha trovato nulla.

Tutte e sei le correzioni sono pubblicate in UAT e verificate con una prova prima e una
dopo. Il dettaglio è nel registro che posso condividere se vi è utile.

## Sulla richiesta di Roberto

La nota sugli articoli PS e SE è **fatta e attiva in UAT**. Quando la risposta contiene
articoli di quel tipo, l'agente aggiunge una riga che spiega che i **PS** sono servizi
acquistati per erogare attività a un cliente esterno, contabilizzati come costo diretto di
progetto, mentre i **SE** sono servizi per il funzionamento interno, quindi costo indiretto.
La riga compare solo per il prefisso che è effettivamente presente nella risposta.

**Roberto, una conferma.** Il significato dei due prefissi l'ho ricavato dall'anagrafica —
le descrizioni e le contabilizzazioni concordano — ma non da un documento ufficiale. Ti
chiedo di confermarmi che la formulazione sia corretta, e in particolare se per gli articoli
PS vada detto anche che è richiesto il riferimento alla commessa: è un'informazione
gestionale che dai dati non si ricava e che per ora la nota non afferma.

Aggiungo che la richiesta è ben fondata: esistono `PS101003.0018 TRAINING` e
`SE356004.0001 Corsi formazione professionale`, descrizioni quasi identiche e significati
opposti.

## Due punti su cui serve una decisione vostra

**1. I tempi di risposta.** Restano il problema più visibile per chi usa l'agente: nei casi
più complessi si arriva a un minuto e mezzo, e l'utente nel frattempo pensa che sia
bloccato. Abbiamo già guadagnato molto disattivando un componente che non rispondeva, ma le
regole aggiunte per correggere i difetti hanno un costo in secondi. È un compromesso fra
completezza e rapidità su cui mi farebbe comodo sapere cosa preferite.

**2. Le società senza catalogo nuovo.** È il punto più importante, e non si risolve
configurando l'agente. In RCSM, RSPA e APPO il catalogo nuovo è di fatto assente: lì quasi
ogni ricerca può solo rispondere "questo articolo esiste ma va richiesto". Gli articoli che
gli utenti di quelle società usano davvero sono codici della vecchia codifica, che l'agente
ha istruzione di non mostrare mai. Prima del rilascio va deciso se è il comportamento voluto
per questa prima fase, o se quelle società devono ricevere i codici nuovi.

## Prossimi passi

Per completare il quadro mi servirebbe poter provare le stesse domande **con un'utenza di
RCSM e di APPO**: l'utenza di test con cui lavoro è su RSPA, quindi i casi segnalati per
quelle due società oggi non sono riproducibili da me.

Per la call sono a disposizione: ditemi voi quando vi è comodo.

Un saluto,
Raffaele

---

## Note per me, non per la mail

- Non ho messo date di rilascio: la posizione di Enrico è di non procedere, e le verifiche
  gli hanno dato ragione.
- Non ho nominato i componenti interni (orchestratore, agente figlio, server MCP): per loro
  conta la causa, non l'architettura. Il dettaglio sta nel registro.
- Roberto non è fra i destinatari della mail di Enrico: se non è in copia, il paragrafo che
  lo riguarda va girato a lui separatamente o va chiesto a Emanuela di inoltrarlo.
- Allegato da unire: `20261117_test_pdf_capex_opex_per_enrico.md` (o la sua versione
  impaginata) e, se richiesto, `20261117_modifiche_e_verifiche_agente.md`.
