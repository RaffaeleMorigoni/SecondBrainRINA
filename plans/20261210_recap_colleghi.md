# Recap per i colleghi — 10/12/2026

Aggiorna quello del 09/12 (`20261209_recap_colleghi.md`), che e' gia' stato
mandato. Contiene anche la rettifica sull'utenza preparata a parte
(`20261210_rettifica_giorgio_utenza.md`): se quella non e' ancora partita, si
manda solo questo.

Prima persona, niente tabelle.

---

Ciao Giorgio, ciao a tutti,

torno su due punti di ieri, uno dei quali l'avevo sbagliato io, e aggiungo gli
esiti dei test di oggi.

**Primo, l'utenza.** Vi avevo scritto che non fa differenza perche' le letture
girano sulla connessione configurata nel flusso. Non e' cosi'. L'ho verificato
in Power Automate: sia su Item Purchase History sia su Search Items il
connettore Dynamics e' impostato su "Provided by run-only user", e la spunta per
usare la connessione dell'autore non c'e'. Leggono quindi con la connessione di
chi invoca. Sui tempi non ho misurato differenze, ma sui permessi l'utenza
incide eccome: a inizio dicembre, con un'utenza senza privilegi
amministrativi, due entita' davano errore di autorizzazione. Prima del go-live
serve un giro di prova con un'utenza come quella che avranno i tester.

**Secondo, le quattro risposte arrivate in inglese.** Le ho riprese una per una,
ponendole due volte in due conversazioni separate, per capire se fosse un
difetto legato a certe domande o casualita'. La risposta e' che sono due
fenomeni diversi, e questo cambia cosa si puo' promettere.

Su una delle quattro, la stessa identica domanda ha risposto in italiano al
primo giro e in inglese al secondo, stessa utenza, stessa societa', stesso
testo. Li' non c'e' niente da correggere sulla domanda: e' il modello che oscilla.

Su un'altra, quella dell'intermediazione immobiliare, l'ho ripetuta tre volte e
ha risposto in inglese tutte e tre, una volta persino mezzo in inglese e mezzo
in italiano nella stessa risposta. Quella e' legata alla domanda, e vale la pena
cercarne la causa.

Due delle quattro invece oggi rispondono in italiano. La regola sulla lingua che
abbiamo scritto sta funzionando, ma non ha chiuso il problema.

**Terzo, e per me e' il punto piu' importante di oggi.** Mentre facevo questi
test e' venuto fuori qualcosa di piu' serio della lingua. Alla domanda sul tipo
di contabilizzazione di un codice, l'agente ha dato due risposte opposte a
distanza di un'ora: la prima volta "il codice non risulta rilasciato per RSSE,
non posso determinare contabilizzazione ne' conti", la seconda "e' configurato
un solo tipo, Costo OPEX indiretto, movimenta il conto 410000". Stessa domanda,
stessa sessione, due risposte di cui una sbagliata. E su un'altra domanda, due
elenchi di codici leggermente diversi.

Questo e' il difetto che porterei al cliente come numero uno. La lentezza si
spiega e si tollera; una risposta che cambia da una volta all'altra toglie
fiducia a tutto il resto, perche' l'utente non ha modo di sapere quale delle due
e' quella buona.

**Ancora sulla ricerca ampia.** La domanda sull'intermediazione immobiliare oggi
e' fallita due volte su cinque: una con FlowActionTimedOut dopo un minuto e
mezzo, una restando appesa oltre cinque minuti. Le altre tre volte ha risposto,
entro un minuto e mezzo, con lo stesso contenuto. Quindi non e' rotta: e'
intermittente, che per chi la usa e' peggio.

Per chiudere, una cosa che ho sistemato nella nostra documentazione. Abbiamo tre
agenti con nomi quasi uguali e stavamo attribuendo male le prove. Ho verificato
in Copilot Studio: in F&O risponde l'agente collegato all'orchestratore, che ha
quattro strumenti, e lo storico acquisti non e' fra quelli - viene invocato da
una registrazione fatta direttamente sull'orchestratore. Sembra un dettaglio ma
decide dove si mettono le mani quando si corregge qualcosa, e dove no.

Ci vediamo al prossimo punto.
