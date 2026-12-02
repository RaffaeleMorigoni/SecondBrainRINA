# Messaggio Teams per Giorgio e Chiara — 02/12/2026

Colleghi, non cliente: tono diretto, prima persona. Allegare il resoconto
`20261202_resoconto_test_utenza_non_admin.md` e, per la prova della sera,
`20261202_batteria_wave1_chiara.md`.

Quarta versione. Rispetto alla terza: il punto 1 e' ora sostenuto dalla prova
della sera con l'utenza di Chiara (dieci domande, errore letto sulla run), ed e'
stato aggiunto il punto 3 sulla risposta senza fonte, che **non** si chiude con
l'intervento sui privilegi. Le versioni precedenti sono nella storia git.

---

Ciao Giorgio, ciao Chiara,

ho fatto la prova dell'agente con un'utenza senza il ruolo Amministratore di
sistema, quella di cui vi avevo parlato. Sono venuti fuori **tre problemi
distinti**. Uno l'ho già sistemato nel pomeriggio, uno serve RINA per chiuderlo,
e il terzo è emerso stasera: è il più sottile dei tre e non si risolve con i
privilegi.

**1. Mancano i privilegi di lettura agli utenti non amministratori.**
Stasera ho rifatto la prova per bene: **dieci domande, otto non arrivano a
rispondere**. Non cadono a caso — cadono tutte nello stesso punto, e sono tutte e
sole quelle in cui un flusso viene effettivamente chiamato. Le uniche due che
passano sono le due in cui l'agente si ferma prima e chiede il codice.

L'errore non l'ho dedotto, l'ho letto sulla cronologia del flusso:

> Action 'Lista_utente' failed: User is not authorized to read view
> DirPersonUserEntity. Request denied.

Stessa azione e stessa entità dell'errore di ieri. In chat l'utente vede solo
*"Sorry, the bot can't talk for a while"*, che non aiuta nessuno a capire cosa
sia successo.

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

La buona notizia della prova di stasera è proprio qui: **le due correzioni
reggono anche sull'utenza senza privilegi**, e reggono per il motivo giusto —
stanno nelle descrizioni, quindi agiscono prima che il flusso parta. Sono le due
domande su dieci che hanno funzionato. Sulla ricerca articoli ho anche la
conferma sul campo che l'agente ora verifica prima l'esistenza del codice, perché
la run di quel controllo si vede nella cronologia.

Due avvertenze oneste su questo punto. La prima: le descrizioni **orientano**
l'agente, non lo vincolano — regge sulle prove che ho fatto, va riverificato nel
tempo. La seconda: un episodio simile e più lieve l'avevo documentato il 29
novembre su un altro strumento, e oggi quello stesso strumento non lo riproduce;
quindi non escludo che il comportamento torni in altra forma. Ho messo tutto per
iscritto così, se succede, si riparte da qui invece che da zero.

**3. Una risposta data senza aver letto niente. Questo è il problema serio, ed è
indipendente dai privilegi.**
Alla domanda sullo storico acquisti di un articolo, stasera l'agente ha
risposto — mentre tutte le domande vicine fallivano — dicendo che *"non
risultano disponibili dati verificati"* e citando però la **descrizione esatta**
dell'articolo.

Il punto è che quella descrizione nessuno gliel'aveva data: il flusso dello
storico acquisti **non è mai stato invocato** in quella conversazione, la sua
ultima esecuzione è di tre ore prima con la mia utenza. Gli ho chiesto da dove
l'avesse presa e si è rifiutato di dirlo ("dai dati aziendali disponibili").

Non so ancora quale delle due spiegazioni sia quella giusta: può aver letto per
un'altra via — il pannello è quello nativo di F&O, gira dentro l'applicazione e
vede i dati dell'app con la sessione dell'utente, quindi non passa dai nostri
strumenti — oppure ha ricostruito la descrizione azzeccandola. La prima è più
probabile, visto che il dato è corretto.

In entrambi i casi però il problema pratico è lo stesso, e per me è peggiore
degli otto fallimenti del punto 1: **lì l'errore si vede, qui no**. La frase
suona prudente, il dato accanto è giusto, e un utente la prende per buona senza
avere modo di sapere che sotto non c'è stata nessuna lettura dei nostri dati.
Mescolare le due fonti senza distinguerle, in uno strumento che deve dire se un
articolo si può comprare, non va bene.

Questo va chiarito prima di mettere l'agente in mano agli utenti, e **non si
chiude con l'intervento sui privilegi**: vale la pena saperlo subito, così non
pensiamo di aver finito quando Emanuela avrà sistemato i diritti.

**Una nota pratica che ci riguarda tutti.** Ogni volta che si ripubblica un
flusso, le connessioni degli utenti tornano "scadute" e vanno riconfermate una
volta a testa. E basta **una sola** connessione scaduta, anche su uno strumento
che con la domanda non c'entra niente, perché l'agente risponda "prima devi
connetterti" invece di lavorare. L'ho visto di nuovo stasera: su otto connessioni
ne bastava una in quello stato per bloccare tutto. Conviene controllarle prima di
ogni sessione di prova, altrimenti si scambia questo per un guasto. (Le
correzioni di oggi non toccano i flussi, solo le descrizioni, quindi non hanno
invalidato niente.)

Chiara, due note per te: ho usato la tua utenza — oggi due volte, pomeriggio e
sera — ho autorizzato le connessioni dei flussi e ho allineato i tuoi ruoli a
quelli di Mantese. È tutto reversibile e lo stato di prima è salvato — dimmi se
la rimetto com'era. Io lascerei così, perché è l'unica configurazione in cui ci
accorgiamo di questi problemi prima degli utenti.

Ho anche sistemato una cosa a parte: alla domanda sul fornitore l'agente
rispondeva "non è stato possibile verificare" senza aver controllato niente.
Era la descrizione dello strumento, che cerca per codice conto e non per nome.
Ora chiede il codice, e oggi ha funzionato. Resta da decidere se vogliamo anche
la ricerca per nome, che è sviluppo sul flusso.

Resta infine un dettaglio che vedrete subito se provate: **la lingua è
incostante**. Stasera, a due domande poste entrambe in italiano, ha risposto una
volta in italiano e una in inglese. È una regola da mettere nelle istruzioni
dell'agente, non nelle descrizioni degli strumenti, e la sistemo io.

Quindi: sui privilegi la palla è a RINA, e vi chiedo se mando io la richiesta a
Emanuela o preferite passarla voi. Il punto 3 me lo guardo io.

Raffaele
