# Risposta alla mail sulla vista Master Data

**Mail ricevuta** (business, via PM): «Lato business ci danno l'ok alla limitazione della
visibilità, ma mi chiedono se possiamo invece che usare l'excel usare la vista di Dynamics
dei Master Data che i richiedenti di RDA dovrebbero comunque poter navigare. È possibile?»

Analisi tecnica alla base: `20261125_vista_master_data_fattibilita_e_rischi.md`.

Essendo una mail (e non una chat), la risposta è scritta per restare agli atti: niente
impegno su un «sì» secco, i due blocchi aperti messi per iscritto.

---

## Testo da inviare

**Oggetto:** R: Vista Master Data al posto del file Excel — fattibilità e condizioni

Ciao,

sì, tecnicamente è possibile, e in parte è già così: l'agente oggi interroga direttamente
i Master Data di Dynamics (entità prodotti) per cercare gli articoli. Leggere Dynamics non
è quindi una capacità nuova da costruire.

Proprio per questo, prima di confermare il cambio mi serve sapere **a cosa serve oggi il
file Excel**: a seconda della risposta l'impatto va da «già fatto» a un paio di settimane
di lavoro.

1. È solo l'**elenco dei codici ammessi**, quindi un filtro di visibilità?
2. Contiene anche **descrizioni, note o regole d'uso** che l'agente usa per interpretare la
   domanda dell'utente?
3. Serve a **colmare buchi dell'anagrafica** (articoli non censiti o non rilasciati su
   tutte le società)?

Nel caso 2 il passaggio ha un costo nascosto rilevante. Un file in base di conoscenza
consente la ricerca per significato: l'utente chiede «corso di aggiornamento» e trova
«formazione professionale». L'interrogazione diretta di Dynamics cerca invece solo per
corrispondenza letterale e dall'inizio della descrizione: ho verificato che cercare
«formazione» **non** trova «Corsi formazione professionale». Domande che oggi funzionano
smetterebbero di funzionare, e ce ne accorgeremmo in test utente.

Due punti su cui chiedo un ok consapevole:

- la vista Master Data contiene **anche la vecchia codifica** (p.es. «Npassi234 Medical
  check-up», «Npasso111 Mandatory membership»). Se l'Excel era un elenco curato, usare la
  vista **allarga** ciò che l'utente vede invece di restringerlo: l'opposto dell'obiettivo
  di limitazione della visibilità su cui il business ha appena dato l'ok;
- il catalogo nuovo risulta popolato in modo completo **solo su RSSE**; sulle altre società
  la vista è molto più povera e senza il file non avremmo modo di compensare.

**La mia proposta** è tenere le due fonti con ruoli distinti: il file per interpretare la
richiesta e individuare i candidati, Dynamics per verificare che l'articolo esista, sia
rilasciato e sia visibile alla società dell'utente. È il modo in cui l'agente già lavora,
mantiene la ricerca in linguaggio naturale e dà al business il controllo sulla visibilità
che ha chiesto.

Una nota sulla sequenza, che metto per iscritto perché condiziona i tempi: ci sono due
problemi aperti a monte di questo intervento. L'agente in Teams è **attualmente bloccato
dalla policy DLP** per gli utenti finali (errore `DataLossPreventionViolation`, ultimo
riscontro il 20/11), e la società dell'utente non viene propagata alle ricerche, per cui le
letture avvengono sulla società predefinita dell'utenza. Intervenire sulla fonte dati prima
di aver chiuso questi due punti, e senza un ambiente di pre-produzione, significa lavorare
alla cieca. Sbloccati quelli, questo si fa senza difficoltà.

Fatemi sapere e ci organizziamo.

Grazie,
Raffaele
