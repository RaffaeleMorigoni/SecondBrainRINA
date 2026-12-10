# Piano di lavoro dai due messaggi — 17/11/2026

Fonti: i feedback dei tester dal 12/11 (punti 1-4) e la mail di Enrico Cogorno.
Stato di partenza: il rilascio **non parte subito**, lo ha deciso Enrico. La call è dopo
lunedì 16/11, quindi questa settimana.

---

## Ordine di esecuzione

Prima le cose che dipendono da altri (hanno tempi di risposta che non controlliamo), poi il
lavoro nostro in ambiente, dal prerequisito in giù.

| # | cosa | chi | perché in questa posizione |
|---|---|---|---|
| 1 | Bozza del messaggio a Enrico ed Emanuela con gli esiti della verifica | io scrivo, manda Raffaele | la call è a giorni: deve partire dai fatti, non dalle impressioni |
| 2 | Le tre domande al Procurement / a Roberto | Raffaele | servono risposte altrui, prima si chiedono meglio è |
| 3 | Quale registrazione di `Search Items` lavora davvero | io | **prerequisito**: finché non è chiaro, ogni correzione rischia di non avere effetto |
| 4 | Baseline testuale e compattazione delle istruzioni del padre | io | senza spazio non entra nessuna richiesta nuova, inclusa quella di Roberto |
| 5 | Regola di ricerca indipendente dalla lingua | io | è il difetto vero dietro i punti 2 e 3 |
| 6 | Test sull'uso del PDF, con evidenze | io | risposta alla domanda esplicita di Enrico |
| 7 | Nota PS/SE richiesta da Roberto | io | realizzabile **solo dopo** il 4, e **solo dopo** la risposta del 2 |
| 8 | Domanda sul Managed Environment e checklist di rilascio manuale | Raffaele chiede, io scrivo la checklist | non dipende da noi, ma va chiesta comunque |

---

## 1. Messaggio a Enrico ed Emanuela

Da mandare prima della call. Contenuti, in quest'ordine:

- due segnalazioni su tre **non sono difetti dell'agente**: in RCSM, RSPA e APPO non esiste
  nessun codice `SE…` e uno solo `PS…`;
- il difetto vero è uno e ha una causa precisa: la ricerca in italiano su descrizioni in
  inglese;
- `SE707501.0002` non esiste a sistema e in RSPA non esiste nessun articolo per il Carbon
  Credit: servono decisioni del Procurement;
- il collaudo in quelle tre società non è rappresentativo finché non hanno il catalogo nuovo;
- sul PDF: proponiamo un test con evidenze invece di una dichiarazione.

Corto, in prima persona, senza tabelle.

## 2. Domande da fare

**A Roberto, sulla nota PS/SE:** in RCSM, RSPA e APPO non ci sono articoli `PS…` o `SE…`,
solo catalogo legacy `Np…`. Cosa deve dire l'agente quando propone un articolo legacy?
E: la distinzione interno/rivendita va usata solo come nota, o anche come criterio per
restringere la ricerca?

**Al Procurement:** `SE707501.0002` va creato? Serve un articolo per il Carbon Credit in
RSPA? Le società a catalogo legacy riceveranno i codici nuovi, e quando?

**A Emanuela:** cosa è stato comunicato internamente sul perimetro delle wave 1 e 2 e su
come si usa l'agente. È la radice del punto 4 dei feedback.

## 3. Quale `Search Items` lavora davvero

Lo strumento è registrato quattro volte con stati incoerenti: spento verso l'agente che
contiene le regole sulle parole chiave, acceso verso l'orchestratore padre, che quelle
regole non le ha. Si legge dalle run del flusso in Power Automate, guardando chi lo invoca.

Esito atteso: o si conferma la causa del non determinismo e si corregge, oppure si esclude e
si cerca altrove. In entrambi i casi è il prerequisito del punto 5.

## 4. Istruzioni del padre: baseline e compattazione

Oggi 7.989 su 8.000 caratteri, con troncamento silenzioso. Prima si versiona il testo nel
repo (oggi non esiste copia fuori dall'ambiente), poi si compatta sotto 7.000 a parità di
comportamento. Senza questo, i punti 5 e 7 non hanno spazio per esistere.

## 5. Ricerca indipendente dalla lingua

Regola generica: ogni termine va cercato anche nella traduzione inglese prima di dichiarare
un articolo non disponibile. Mai rispondere "non disponibile" senza aver provato entrambe.
Nessuna lista di parole hardcoded.

Verifica: i casi dei tester, `Npform…`, `Npprom521`, `PrENGtechass1502`, devono essere
trovati partendo dalle domande italiane originali.

## 6. Test sull'uso del PDF

Domande costruite su informazioni presenti **solo** nel PDF capex/opex; si registra se la
risposta le contiene e se cita la fonte. Esito: un documento con le domande, le risposte e il
verdetto, da allegare alla risposta a Enrico.

Da dire comunque: le knowledge non viaggiano nella solution, in produzione vanno ricaricate
a mano e riportate a *Ready*.

## 7. Nota PS/SE

`PS` = servizi per rivendita a clienti esterni, `SE` = servizi a uso interno. Implementabile
solo dopo il punto 4 (spazio) e il punto 2 (cosa dire per gli `Np…`).

## 8. Rilascio

Resta aperto quello che sapevamo: produzione da verificare come Managed Environment
(licenza, non dipende da noi), catena degli ambienti da decidere, checklist manuale di
configurazione da scrivere perché più di metà della configurazione non sta nella solution.
