# Messaggio Teams per Giorgio e Chiara — 02/12/2026

Colleghi, non cliente: tono diretto, prima persona. Allegare il resoconto
`20261202_resoconto_test_utenza_non_admin.md`.

Terza versione, di fine giornata: il secondo problema e' stato diagnosticato e
corretto nel pomeriggio, quindi il messaggio non chiede piu' di aprirlo con
Microsoft. Le versioni precedenti sono nella storia git di questo file.

---

Ciao Giorgio, ciao Chiara,

ho fatto la prova dell'agente con un'utenza senza il ruolo Amministratore di
sistema, quella di cui vi avevo parlato. Sono venuti fuori **due problemi
distinti**. Uno e' aperto e serve RINA per chiuderlo, l'altro l'ho gia'
sistemato nel pomeriggio.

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

**2. L'agente invocava lo stesso flusso in ciclo senza mai rispondere. Risolto.**
Questo l'ho visto stamattina con la mia utenza amministrativa, quindi **non
dipendeva dai privilegi**: alla domanda sui conti contabili di una categoria
l'agente ha invocato il flusso **una trentina di volte in tre minuti**, tutte
riuscite e ognuna in meno di un secondo, e la chat è rimasta su "Operazione in
corso…" senza mai produrre una risposta.

La causa l'ho trovata nel pomeriggio, ed è più banale di quanto temessi: si
innescava **sul caso "non trovato"**. Avevo chiesto i conti della categoria
"Carbon Credit", che in UAT **non esiste** — ho controllato tutte e 893 le
categorie della gerarchia RINA e le 847 traduzioni italiane, non c'è. Il flusso
rispondeva correttamente "non trovata", l'agente non si accontentava di quella
risposta e ritentava con varianti del testo, all'infinito. C'è anche un motivo
per cui la domanda era mal posta in partenza: i nomi delle categorie in F&O
**sono codici** (`Npform110`, `Nptelco`), e la ricerca per nome descrittivo non
può funzionare. La controprova: stessa domanda con il codice, **una sola
invocazione**, 23 secondi.

L'ho sistemato scrivendo nelle descrizioni degli strumenti quello che l'agente
non sapeva: che l'input è un codice, che se l'utente dà un nome deve chiedere il
codice invece di tentare, e che "non esiste" e "esiste ma non è configurato"
sono due risposte diverse da dire in modo diverso. Dopo la correzione, stessa
domanda: **zero invocazioni inutili e risposta in quindici secondi**, con
l'agente che chiede il codice.

Ho poi verificato gli altri strumenti sullo stesso caso limite, per non lasciare
il problema in giro: ricerca articoli e tipi di contabilizzazione **non ciclano**,
una invocazione ciascuno. Su quest'ultimo però ho trovato e corretto un difetto
diverso e secondo me più insidioso: a un codice articolo inesistente rispondeva
*"non risultano tipi di contabilizzazione configurati"*, che è **falso nel
merito** — fa pensare a un articolo vero con la matrice incompleta, e manda
qualcuno a configurare una cosa che non esiste. Ora verifica prima che l'articolo
esista e risponde "non presente in catalogo".

Due avvertenze oneste su questo punto. La prima: le descrizioni **orientano**
l'agente, non lo vincolano — regge sulle prove che ho fatto, va riverificato nel
tempo. La seconda: un episodio simile e più lieve l'avevo documentato il 29
novembre su un altro strumento, e oggi quello stesso strumento non lo riproduce;
quindi non escludo che il comportamento torni in altra forma. Ho messo tutto per
iscritto così, se succede, si riparte da qui invece che da zero.

**Una nota pratica che ci riguarda tutti.** Ogni volta che si ripubblica un
flusso, le connessioni degli utenti tornano "scadute" e vanno riconfermate una
volta a testa. E basta **una sola** connessione scaduta, anche su uno strumento
che con la domanda non c'entra niente, perché l'agente risponda "prima devi
connetterti" invece di lavorare. Conviene controllare lo stato delle connessioni
prima di ogni sessione di prova, altrimenti si scambia questo per un guasto.
(Le correzioni di oggi non toccano i flussi, solo le descrizioni, quindi non
hanno invalidato niente.)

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

Quindi la palla resta su un punto solo: **i privilegi**. Mi dite se mando io la
richiesta a Emanuela o preferite passarla voi?

Raffaele
