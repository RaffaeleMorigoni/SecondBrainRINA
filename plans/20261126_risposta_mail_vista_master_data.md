# Risposta alla mail sulla vista Master Data

**Mail ricevuta** (business, via PM): «Lato business ci danno l'ok alla limitazione della
visibilità, ma mi chiedono se possiamo invece che usare l'excel usare la vista di Dynamics
dei Master Data che i richiedenti di RDA dovrebbero comunque poter navigare. È possibile?»

Basi: `20261125_vista_master_data_fattibilita_e_rischi.md` (misure e limiti OData) e
`20261126_cosa_fanno_davvero_i_file_di_conoscenza.md` (ispezione dell'agente del 26/11).

Seconda stesura. La prima chiedeva al business a cosa servisse l'Excel: domanda superata,
l'ho verificato nell'agente. Resta una sola domanda, diversa.

---

## Testo da inviare

**Oggetto:** R: Vista Master Data al posto del file Excel — cosa cambia davvero

Ciao,

ho verificato nell'agente prima di rispondere, e il quadro è un po' diverso da come la
domanda lo imposta.

**Dynamics lo usiamo già.** Per cercare gli articoli l'agente interroga direttamente i
Master Data di Dynamics, e le risposte sono già organizzate in due sezioni: gli articoli
rilasciati nella società dell'utente e quelli presenti in Dynamics che vanno richiesti. La
parte della richiesta che riguarda la navigazione del catalogo, quindi, è già in esercizio.

**I file non sono un'alternativa a Dynamics: fanno un altro lavoro.** Nell'agente sono
caricate tre fonti, non una: la tabella di corrispondenza fra vecchia e nuova codifica MMD,
l'elenco dei codici materiale, e un documento di sintesi su CAPEX/OPEX. La regola che
distingue le fonti è scritta nella configurazione dell'agente: i file per mappature,
classificazioni e informazioni funzionali, Dynamics per il dato operativo (esistenza,
rilascio, attributi, società).

**La conseguenza pratica, che è il punto che mi preme.** Una delle funzioni centrali
dell'agente è accettare una domanda posta con la *vecchia* codifica e rispondere con il
codice nuovo, senza mai mostrare all'utente la nomenclatura vecchia. Quella corrispondenza
esiste solo nel file: nella vista Master Data di Dynamics non c'è. Non è una questione di
prestazioni o di sintassi di ricerca, è che il dato non è presente. Se togliamo il file,
l'agente non perde qualità su quella funzione: la perde del tutto. Lo stesso vale per
CAPEX/OPEX, che oggi viene dal documento di sintesi e in Dynamics non esiste.

**Un punto da verificare insieme, che tocca proprio la visibilità.** Nelle mie letture del
catalogo ho trovato voci che non seguono la codifica nuova (p.es. «Npassi234 Medical
check-up», «Npasso111 Mandatory membership»). Oggi l'agente filtra e non le mostra. Se
invece l'idea è che il richiedente navighi la vista **di persona** in Dynamics, vedrebbe
anche quelle: la visibilità si allargherebbe, che è l'opposto dell'obiettivo su cui il
business ha appena dato l'ok.

Da qui la mia unica domanda: quando dite «navigare la vista», intendete che l'agente la
interroghi — e allora è già così — oppure che il richiedente vi acceda direttamente in
Dynamics? Sono due temi diversi, e il secondo va affrontato prima lato autorizzazioni e
pulizia dell'anagrafica.

Una nota di sequenza, che metto per iscritto perché condiziona i tempi. Restano due
problemi aperti a monte: l'agente in Teams è **attualmente bloccato dalla policy DLP** per
gli utenti finali (errore `DataLossPreventionViolation`, ultimo riscontro il 20/11) e la
società dell'utente non viene propagata alle ricerche, per cui le letture avvengono sulla
società predefinita dell'utenza. Intervenire sulla configurazione prima di aver chiuso
questi due punti, e senza un ambiente di pre-produzione, significa lavorare alla cieca.

Fatemi sapere e ci organizziamo.

Grazie,
Raffaele

---

## Prima però: chiarimento a Emanuela

Scelta del 26/11: non rispondere subito al business, ma chiedere a Emanuela cosa intenda
la richiesta. Il nodo è una sola ambiguità, e cambia completamente la risposta:

- **l'agente** interroga la vista Master Data → **è già così**, niente da fare;
- **il richiedente di RDA** naviga la vista **di persona** in Dynamics → tutt'altro tema:
  autorizzazioni, e il problema della vecchia codifica visibile.

### Testo del messaggio

Ciao Emanuela,

prima di rispondere al business volevo chiarire un punto della richiesta, perché a seconda
di come la leggo la risposta è molto diversa.

Quando dicono «usare la vista di Dynamics dei Master Data che i richiedenti di RDA
dovrebbero comunque poter navigare», intendono:

1. che **l'agente** interroghi quella vista invece dei file? In questo caso ti anticipo che
   già lo fa: l'agente cerca gli articoli direttamente nei Master Data di Dynamics, e i
   file servono ad altro (la corrispondenza fra vecchia e nuova codifica, e CAPEX/OPEX).
   Oppure
2. che sia **l'utente** ad andare a consultare la vista di persona in Dynamics, e quindi
   l'agente non c'entri?

Te lo chiedo perché nel secondo caso c'è una conseguenza che credo non abbiano presente:
nel catalogo ci sono ancora voci con la vecchia codifica, che oggi l'agente filtra e non
mostra. Se l'utente naviga la vista direttamente le vede, e la visibilità si allarga invece
di restringersi — l'opposto di quello su cui hanno appena dato l'ok.

Se mi dici qual è dei due preparo la risposta.

Grazie!
