# Messaggio Teams per Giorgio e Chiara — 02/12/2026

Colleghi, non cliente: tono diretto, prima persona. Allegare il resoconto
`20261202_resoconto_test_utenza_non_admin.md`.

Versione del pomeriggio: aggiunto il secondo difetto (il ciclo di invocazioni),
emerso rifacendo i test con l'utenza amministrativa.

---

Ciao Giorgio, ciao Chiara,

ho fatto la prova dell'agente con un'utenza senza il ruolo Amministratore di
sistema, quella di cui vi avevo parlato. Sono venuti fuori **due problemi
distinti**, e il secondo non me lo aspettavo.

**1. Mancano i privilegi di lettura agli utenti non amministratori.**
Quattro funzioni su sei non arrivano a rispondere, e si fermano tutte sullo
stesso punto: il diritto di lettura sulle entità dati che i flussi interrogano.

Mi anticipo l'obiezione, perché me la sono fatta anch'io: *i test con Mantese
andavano bene*. Andavano bene perché fino al 27 novembre i flussi leggevano F&O
con la connessione amministrativa, uguale per tutti — il controllo di sicurezza
non si applicava mai. Il 27 ho spostato le letture sull'identità di chi fa la
domanda (serviva, altrimenti l'agente non vede la società giusta), e da lì il
problema è venuto a galla. I test di prima erano validi su quello che
verificavano, ma non toccavano i privilegi dell'utente finale.

Per capire quanto è esteso ho allineato l'utenza di test ai sette ruoli esatti
di Mantese: **l'errore si ripresenta identico**, e in Configurazione sicurezza
nessuno di quei ruoli concede quel diritto.

Serve quindi che RINA intervenga sui privilegi. Per non farli intervenire tre
volte ho censito tutte le entità usate dai sei flussi leggendone le
definizioni: sono venti, diciotto in lettura e due anche in scrittura (quelle
della bozza di RdA). Elenco completo in coda al resoconto allegato, pronto da
girare a Emanuela.

**2. L'agente a volte invoca lo stesso flusso in ciclo e non risponde mai.**
Questo è il punto che mi preoccupa di più, perché **non dipende dai privilegi**.
L'ho visto oggi con la mia utenza amministrativa, che legge tutto: alla domanda
sui conti contabili di una categoria, l'agente ha invocato il flusso **trenta
volte in tre minuti**, tutte e trenta riuscite, ognuna in meno di un secondo — e
la chat è rimasta su "Operazione in corso…" senza mai produrre una risposta. Si
è fermato solo quando ho chiuso il pannello.

Non è una novità assoluta: lo stesso comportamento l'avevo documentato il 29
novembre, in forma più lieve (quattro invocazioni in un minuto). Quel giorno,
nell'arco di due ore e con la configurazione verificata identica, l'agente era
passato da rispondere correttamente a cinque domande su cinque a sbagliarne o
non chiuderne quattro su sette.

Ho confrontato la configurazione attuale con quella del 29 novembre, tool per
tool e flusso per flusso: **è identica**. Le uniche modifiche fatte nel
frattempo sono mie, circoscritte e documentate, e quella sul flusso coinvolto è
stata annullata lo stesso giorno in cui l'avevo fatta. **Non ho una causa.**
Quello che posso dire è che non sta in un'impostazione che abbiamo cambiato noi,
e che un agente che gira a vuoto su un'utenza con tutti i privilegi e un flusso
che risponde in un secondo è un difetto da aprire con Microsoft, non da
sistemare in configurazione.

I due problemi sono indipendenti: anche dando tutti i privilegi, il secondo
resta.

**Una nota pratica che ci riguarda tutti.** Ogni volta che si ripubblica un
flusso, le connessioni degli utenti tornano "scadute" e vanno riconfermate una
volta a testa. E basta **una sola** connessione scaduta, anche su uno strumento
che con la domanda non c'entra niente, perché l'agente risponda "prima devi
connetterti" invece di lavorare. Conviene controllare lo stato delle connessioni
prima di ogni sessione di prova, altrimenti si scambia questo per un guasto.

Chiara, due note per te: ho usato la tua utenza, ho autorizzato le connessioni
dei flussi e ho allineato i tuoi ruoli a quelli di Mantese. È tutto reversibile
e lo stato di prima è salvato — dimmi se la rimetto com'era. Io lascerei così,
perché è l'unica configurazione in cui ci accorgiamo di questi problemi prima
degli utenti.

Ho anche sistemato una cosa a parte: alla domanda sul fornitore l'agente
rispondeva "non è stato possibile verificare" senza aver controllato niente.
Era la descrizione dello strumento, che cerca per codice conto e non per nome.
Ora chiede il codice, e oggi ha funzionato. Resta da decidere se vogliamo anche
la ricerca per nome, che è sviluppo sul flusso.

Mi dite se mando io la richiesta a Emanuela o preferite passarla voi? Sul
secondo punto invece sentiamoci, perché va deciso insieme come portarlo avanti.

Raffaele
