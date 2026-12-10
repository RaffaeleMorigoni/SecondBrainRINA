Ciao Giorgio, ciao a tutti,

aggiornamento su "Procurement & MMD Assistant" prima del SAL di domani.

Ho rifatto tutte e 33 le domande della Wave 1 direttamente dal pannello Copilot
di F&O, in sessione RSSE. Esito: 26 OK, 3 KO, 4 risposte arrivate in inglese.

Il confronto con i vostri test di settembre e ottobre e' netto: allora le domande
marcate OK erano 12 su 33, con 7 KO e 11 parziali. Oggi sono 26 OK e 3 KO. Il
risultato e' quasi raddoppiato.

Tra i miglioramenti, i due piu' sensibili per chi usa l'agente: non chiede piu' in
che lingua rispondere, e ora fornisce la matrice di contabilizzazione con i conti,
che prima in diversi casi mancava.

Un avvertimento sul 12 a 26, cosi' nessuno ci casca: il 12 l'ho contato dalla
colonna "stato" del foglio originale, che e' compilata in modo disomogeneo - due
domande sono senza stato e una e' marcata "fuori tema". Ricontando con criteri un
po' diversi potrebbe uscire 13 o 14, non 20. L'ordine di grandezza regge, la
singola unita' no.

Ho anche chiuso un difetto serio sullo storico acquisti. Prima l'agente rispondeva
con sicurezza "non risultano ordini" mentre interrogava la societa' sbagliata: una
risposta falsa ma credibile. Dietro c'erano quattro cause in fila (societa' di
default invece che di sessione, parametro cross-company mancante sul connettore,
parametro obbligatorio che faceva fallire la chiamata, e un errore sul valore
nullo). Sono tutte corrette e verificate sul dato reale. Ora, se la societa' non
arriva, l'agente lo dichiara invece di inventare.

Sui tempi di risposta, che Giorgio segnalava come il tema piu' spiacevole, ho
fatto una misura vera invece di andare a impressione: stessa domanda ripetuta
cinque volte, cronometrata in chat e incrociata con la durata delle singole run
del flusso.

I tempi sono migliori di come sembravano. Il tipico e' intorno ai 32 secondi, non
uno o due minuti: durante la batteria sembrava peggio perche' quelle domande
concatenavano piu' strumenti. Su cinque ripetizioni ho misurato 35, 32, 32 e 63
secondi, piu' una sotto i 40.

Il punto e' che due terzi di quel tempo non sono nostri. Due delle cinque domande,
quelle che ho potuto attribuire con certezza, non hanno nemmeno interrogato lo
storico - zero esecuzioni del flusso - e hanno comunque impiegato 32 secondi l'una. Quello e' il tempo che Copilot Studio spende
a decidere cosa fare e a comporre la risposta. Il flusso, quando gira, costa 9 o
24 secondi: anche azzerandolo resteremmo sopra i 30.

Sul terzo di tempo che e' nostro, non c'e' niente da ottimizzare. Tutta la logica
del flusso costa zero secondi; e' tutta latenza delle letture OData su UAT, e
quella latenza e' instabile di un fattore 40. La stessa identica lettura sullo
stesso articolo ha impiegato 23 secondi la mattina, 29 nel pomeriggio e 0,8
mezz'ora dopo. Non dipende nemmeno dal volume di dati: la lettura che non trova
niente ha impiegato 32 secondi, la stessa che trova un fornitore ne ha impiegati 5.
Prima di promettere qualunque tempo di risposta va rimisurato in produzione, dove
l'ambiente non e' condiviso.

Rispondo anche alla domanda diretta di Giorgio sull'utenza Admin: sui tempi non
ho visto differenze, ma non posso dire che l'utenza non conti. Con l'utenza Admin
il pulsante Copilot in F&O non compare nemmeno, quindi tutti i test li ho fatti
con l'utenza di Chiara e un confronto vero non esiste. E l'utenza conta altrove:
dal 28/11 quattro strumenti sono registrati con le credenziali dell'utente
finale, e a inizio dicembre abbiamo visto errori di autorizzazione su due entita'
con un'utenza non amministrativa. Quindi la risposta onesta e' che sulla
latenza non incide per quel che ho misurato, sui permessi incide e va provato con
un'utenza rappresentativa.

Restano tre cose da discutere domani, e nessuna riguarda la velocita'.

La prima, e per me la piu' grave, e' che l'agente non e' deterministico. Nella
misura di cui sopra, tre domande su cinque identiche parola per parola, nella
stessa conversazione, non hanno interrogato lo storico: l'agente ha risposto senza
chiamare lo strumento. Le cinque risposte sono tutte diverse tra loro. Nel merito
reggono tutte, nessuna afferma che l'articolo non abbia acquisti, quindi la
protezione che ho messo funziona; ma solo due spiegano la causa reale, le altre
tre dicono genericamente che il dato "non e' disponibile", che all'utente non
serve a niente. Lo stesso problema si vede sulla ricerca articoli: per "reagenti
chimici" l'agente trova il codice MA101021.0001, ma sette domande dopo, nella
stessa conversazione, per "prodotti chimici" dice che non trova nulla - e quel
codice si chiama "Fornitura materiali-prodotti chimici".

La seconda: quando scatta un certo errore tecnico, la conversazione resta
avvelenata e ogni domanda successiva fallisce. L'unico rimedio e' ricaricare la
pagina, e l'utente non ha modo di saperlo. Secondo me va considerato bloccante.

La terza, a livello di piattaforma: F&O non passa all'agente la societa' della
sessione. Non esiste una variabile supportata per farlo, ed e' esattamente il
perimetro del ticket Microsoft. Oggi l'agente non sbaglia piu', ma non riesce
nemmeno a determinare da solo la societa'. O gliela facciamo chiedere all'utente,
o aspettiamo Microsoft.

Il report completo con il confronto domanda per domanda e' in
20261209_report_batteria_33_fo.md, i numeri dettagliati sui tempi in
20261209_misura_tempi_risposta.md.

A domani,
Raffaele
