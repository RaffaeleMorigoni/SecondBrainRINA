# Messaggio Teams per Giorgio e Chiara — aggiornato al 03/12/2026

Colleghi, non cliente: tono diretto, prima persona. Allegare
`20261202_resoconto_test_utenza_non_admin.md`, `20261202_batteria_wave1_chiara.md`,
`20261203_prova_privilegio_test_hudi.md` e
`20261203_privilegi_completati_e_secondo_muro.md`.

Quinta versione. Rispetto alla quarta: il punto 1 non e' piu' una diagnosi ma
una **verifica fatta**, perche' in UAT abbiamo creato noi i privilegi e provato
che sbloccano; ed e' entrato il **punto 2**, il limite dei due minuti, che e'
emerso proprio perche' il primo problema e' stato tolto di mezzo. Gli altri due
punti sono rinumerati. Le versioni precedenti sono nella storia git.

---

Ciao Giorgio, ciao Chiara,

aggiorno quello che vi avevo scritto ieri sulla prova dell'agente con un'utenza
senza il ruolo Amministratore di sistema. Oggi ho fatto un passo avanti serio:
**il problema dei privilegi non e' piu' un'ipotesi, l'ho verificato sul
campo** — e proprio per questo e' venuto fuori un secondo problema che prima
era nascosto dietro al primo.

I punti ora sono quattro.

**1. Mancano i privilegi di lettura agli utenti non amministratori. Verificato,
e ora sappiamo esattamente cosa chiedere.**
Ieri sera: dieci domande con l'utenza di Chiara, otto non arrivavano a
rispondere, e tutte cadevano nello stesso punto con lo stesso errore, letto
sulla cronologia del flusso:

> Action 'Lista_utente' failed: User is not authorized to read view
> DirPersonUserEntity. Request denied.

Oggi, invece di limitarmi a segnalarlo, **l'ho provato**. Ho creato in UAT un
privilegio di prova con dentro due sole entita' in sola lettura, l'ho messo in
un ruolo dedicato e l'ho assegnato all'utenza di test. Risultato: il passo che
falliva **e' diventato verde**. Il flusso non si ferma piu' li', va avanti, e
si ferma piu' avanti dicendomi il nome esatto dell'entita' successiva che gli
manca. Ho quindi aggiunto le altre, diciassette in tutto, e a quel punto
**nessun errore di autorizzazione**: le letture tornano con i dati.

Questo cambia la richiesta a Emanuela, che diventa molto piu' facile da
accogliere. Possiamo dirle tre cose precise:

- il diritto che manca e' sulla **vista entita' dati**, non sulla tabella. La
  tabella gli utenti la leggono gia', perche' gliela concede il ruolo standard
  "Utente di sistema". Non stiamo chiedendo di aprire dati nuovi: stiamo
  chiedendo di aprire la porta da cui passa l'integrazione, sugli stessi dati;
- che funziona, perche' l'abbiamo verificato in UAT;
- l'elenco preciso delle entita', con i nomi tecnici esatti — non stimati, ma
  usciti uno per uno dagli errori reali.

Preciso una cosa, perche' me la sono chiesta anch'io: **in UAT potremmo farlo
da soli, e infatti l'abbiamo fatto.** Quello che non tocca a noi e' il resto.
Primo, decidere: concedere la lettura su diciassette entita' a una popolazione
di utenti e' una scelta di sicurezza, e il modello di sicurezza e' di RINA —
noi l'abbiamo fatto su **una sola utenza di test**, con un ruolo marcato
`[TEST HUDI]`, per capire se funzionava. Secondo, decidere la forma: un ruolo
dedicato all'agente, oppure l'estensione dei ruoli Procurement esistenti? Non
sappiamo come sono organizzati i ruoli in RINA ne' chi li mantiene, e la scelta
sbagliata diventa debito di qualcun altro. Terzo, la produzione: un oggetto di
sicurezza creato a mano da interfaccia in UAT non si sposta da solo, va rifatto
o creato come oggetto nel modello, e li' il proprietario e' RINA.

Quindi non stiamo chiedendo una cosa che non sappiamo fare: **portiamo la
soluzione gia' verificata, e chiediamo a chi di dovere di adottarla.**

Mi anticipo l'obiezione, perche' me la sono fatta anch'io: *i test con Mantese
andavano bene*. Andavano bene perche' fino al 27 novembre i flussi leggevano
F&O con la connessione amministrativa, uguale per tutti — il controllo di
sicurezza non si applicava mai. Il 27 ho spostato le letture sull'identita' di
chi fa la domanda (serviva, altrimenti l'agente non vede la societa' giusta), e
da li' il problema e' venuto a galla. I test di prima erano validi su quello
che verificavano, ma non toccavano i privilegi dell'utente finale.

**2. I privilegi non bastano: il flusso fa quattro chiamate dove ne basta una,
e scade. Questo e' nostro, non di RINA, e so gia' come si corregge.**
E' il problema nuovo di oggi, e l'ho visto solo perche' il primo era stato
tolto di mezzo: prima il flusso moriva al primo passo e non arrivava mai qui.

Tolto il blocco sui privilegi, la ricerca di un articolo parte, ma non chiude
entro i due minuti che Power Automate concede a un flusso in *Express mode*.
Quindi l'utente vede di nuovo un errore — diverso, ma per lui identico a prima.

Sono andato a vedere perche', e la risposta non e' quella che mi aspettavo.
**Non e' F&O a essere lento.** Ho rifatto le stesse identiche query in OData,
dal browser, con l'utenza di Chiara, cioe' senza nessun privilegio
amministrativo: quella che dentro il flusso non torna in due minuti risponde in
**mezzo secondo**. Quindi niente problemi di indici, di volumi o di controlli
di sicurezza: il dato esce subito.

Il problema e' il disegno del flusso. Per cercare un articolo fa **quattro
letture in parallelo**, una per ogni parola che l'utente potrebbe aver
scritto. Ma cercando un codice la parola e' una sola, e i tre rami che avanzano
**fanno lo stesso la chiamata, con un valore segnaposto**. Tre chiamate su
quattro, quindi, non servono a niente. E siccome il passo successivo le aspetta
tutte, e nel connettore ciascuna costa una ventina di secondi, ne basta una che
resti indietro per sfondare il limite. Su due prove consecutive e' successo
entrambe le volte, a una qualsiasi delle quattro.

La correzione e' semplice e tutta dalla nostra parte: **non chiamare F&O quando
il termine di ricerca e' il segnaposto.** Resta una sola chiamata, e il flusso
chiude con ampio margine. Me ne occupo io.

Resta una domanda aperta, ma non bloccante: perche' una chiamata da mezzo
secondo ne costi venti passando dal connettore. La guardo con calma dopo, non
e' quello che ci impedisce di andare avanti.

La cosa importante da ricordare di questo punto: **quando Emanuela avra'
concesso i privilegi, l'agente non funzionera' automaticamente.** Serve anche
questa correzione, che pero' e' nostra e la faccio io.

**3. L'agente invocava lo stesso flusso in ciclo senza mai rispondere.
Risolto.**
Questo l'ho visto ieri mattina con la mia utenza amministrativa, quindi **non
dipendeva dai privilegi**: alla domanda sui conti contabili di una categoria
l'agente ha invocato il flusso **una trentina di volte in tre minuti**, tutte
riuscite e ognuna in meno di un secondo, e la chat e' rimasta su "Operazione in
corso..." senza mai produrre una risposta.

La causa e' piu' banale di quanto temessi: si innescava **sul caso "non
trovato"**. Avevo chiesto i conti della categoria "Carbon Credit", che in UAT
**non esiste** — ho controllato tutte e 893 le categorie della gerarchia RINA e
le 847 traduzioni italiane, non c'e'. Il flusso rispondeva correttamente "non
trovata", l'agente non si accontentava e ritentava con varianti del testo,
all'infinito. C'e' anche un motivo per cui la domanda era mal posta in
partenza: i nomi delle categorie in F&O **sono codici** (`Npform110`,
`Nptelco`), e la ricerca per nome descrittivo non puo' funzionare. La
controprova: stessa domanda con il codice, **una sola invocazione**, 23 secondi.

L'ho sistemato scrivendo nelle descrizioni degli strumenti quello che l'agente
non sapeva: che l'input e' un codice, che se l'utente da' un nome deve chiedere
il codice invece di tentare, e che "non esiste" e "esiste ma non e'
configurato" sono due risposte diverse da dire in modo diverso.

Ho poi verificato gli altri strumenti sullo stesso caso limite: ricerca
articoli e tipi di contabilizzazione **non ciclano**. Su quest'ultimo pero' ho
trovato e corretto un difetto diverso e secondo me piu' insidioso: a un codice
articolo inesistente rispondeva *"non risultano tipi di contabilizzazione
configurati"*, che e' **falso nel merito** — fa pensare a un articolo vero con
la matrice incompleta, e manda qualcuno a configurare una cosa che non esiste.
Ora verifica prima che l'articolo esista e risponde "non presente in catalogo".

La buona notizia: **queste correzioni reggono anche sull'utenza senza
privilegi**, e reggono per il motivo giusto — stanno nelle descrizioni, quindi
agiscono prima che il flusso parta. Erano le uniche due domande su dieci che
ieri sera hanno funzionato.

Due avvertenze oneste. La prima: le descrizioni **orientano** l'agente, non lo
vincolano — regge sulle prove che ho fatto, va riverificato nel tempo. La
seconda: un episodio simile e piu' lieve l'avevo documentato il 29 novembre su
un altro strumento, e oggi quello stesso strumento non lo riproduce; quindi non
escludo che il comportamento torni in altra forma. Ho messo tutto per iscritto
cosi', se succede, si riparte da qui invece che da zero.

**4. Una risposta data senza aver letto niente. Il piu' sottile dei quattro, e
non si chiude ne' con i privilegi ne' con le prestazioni.**
Alla domanda sullo storico acquisti di un articolo, ieri sera l'agente ha
risposto — mentre tutte le domande vicine fallivano — dicendo che *"non
risultano disponibili dati verificati"* e citando pero' la **descrizione
esatta** dell'articolo.

Quella descrizione nessuno gliel'aveva data: il flusso dello storico acquisti
**non e' mai stato invocato** in quella conversazione, la sua ultima esecuzione
era di tre ore prima con la mia utenza. Gli ho chiesto da dove l'avesse presa e
si e' rifiutato di dirlo ("dai dati aziendali disponibili").

Non so ancora quale delle due spiegazioni sia giusta: puo' aver letto per
un'altra via — il pannello e' quello nativo di F&O, gira dentro l'applicazione
e vede i dati dell'app con la sessione dell'utente, quindi non passa dai nostri
strumenti — oppure ha ricostruito la descrizione azzeccandola. La prima e' piu'
probabile, visto che il dato e' corretto.

In entrambi i casi il problema pratico e' lo stesso, e per me e' peggiore dei
fallimenti dei punti 1 e 2: **li' l'errore si vede, qui no**. La frase suona
prudente, il dato accanto e' giusto, e un utente la prende per buona senza
avere modo di sapere che sotto non c'e' stata nessuna lettura dei nostri dati.
Mescolare le due fonti senza distinguerle, in uno strumento che deve dire se un
articolo si puo' comprare, non va bene.

**Una nota pratica che ci riguarda tutti.** Ogni volta che si ripubblica un
flusso, le connessioni degli utenti tornano "scadute" e vanno riconfermate una
volta a testa. E basta **una sola** connessione scaduta, anche su uno strumento
che con la domanda non c'entra niente, perche' l'agente risponda "prima devi
connetterti" invece di lavorare. Conviene controllarle prima di ogni sessione
di prova, altrimenti si scambia questo per un guasto. (Le correzioni alle
descrizioni non toccano i flussi, quindi non hanno invalidato niente.)

Chiara, due note per te: ho usato la tua utenza — ieri e oggi — ho autorizzato
le connessioni dei flussi, ho allineato i tuoi ruoli a quelli di Mantese e ti
ho aggiunto un ruolo di prova che ho creato io, chiamato `[TEST HUDI] MMD
Assistant`, che concede **solo letture** e solo in UAT. E' tutto reversibile e
lo stato di prima e' salvato — dimmi se la rimetto com'era. Io lascerei cosi',
perche' e' l'unica configurazione in cui ci accorgiamo di questi problemi prima
degli utenti.

Ho anche sistemato una cosa a parte: alla domanda sul fornitore l'agente
rispondeva "non e' stato possibile verificare" senza aver controllato niente.
Era la descrizione dello strumento, che cerca per codice conto e non per nome.
Ora chiede il codice, e ha funzionato. Resta da decidere se vogliamo anche la
ricerca per nome, che e' sviluppo sul flusso.

Resta infine un dettaglio che vedrete subito se provate: **la lingua e'
incostante**. A due domande poste entrambe in italiano ha risposto una volta in
italiano e una in inglese. E' una regola da mettere nelle istruzioni
dell'agente, non nelle descrizioni degli strumenti, e la sistemo io.

Quindi, per riassumere chi fa cosa. **Sui privilegi non siamo bloccati: la
soluzione ce l'abbiamo e l'abbiamo verificata in UAT.** Quello che serve da
RINA e' decidere come concederla agli utenti veri e portarla in produzione. La
richiesta per Emanuela e' pronta: ditemi se la mando io o preferite passarla
voi. **I punti 2 e 4 me li guardo io**, e il 2 e' quello su cui vale la pena
mettere le mani per primo, perche' e' quello che decide se l'agente risponde o
no una volta sistemati i diritti.

Raffaele
