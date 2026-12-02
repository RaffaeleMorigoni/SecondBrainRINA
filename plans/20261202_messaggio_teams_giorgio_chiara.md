# Messaggio Teams per Giorgio e Chiara — 02/12/2026

Colleghi, non cliente: tono diretto, prima persona. Allegare il resoconto
`20261202_resoconto_test_utenza_non_admin.md`.

---

Ciao Giorgio, ciao Chiara,

ho fatto la prova dell'agente con un'utenza senza il ruolo Amministratore di
sistema, quella di cui vi avevo parlato. Esito: **4 funzioni su 6 non arrivano
a rispondere**. Si fermano tutte sullo stesso punto — manca agli utenti non
amministratori il diritto di lettura sulle entità dati che i flussi
interrogano.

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

Chiara, due note per te: ho usato la tua utenza, ho autorizzato le connessioni
dei flussi e ho allineato i tuoi ruoli a quelli di Mantese. È tutto reversibile
e lo stato di prima è salvato — dimmi se la rimetto com'era. Io lascerei così,
perché è l'unica configurazione in cui ci accorgiamo di questi problemi prima
degli utenti.

Ho anche sistemato una cosa a parte: alla domanda sul fornitore l'agente
rispondeva "non è stato possibile verificare" senza aver controllato niente.
Era la descrizione dello strumento, che cerca per codice conto e non per nome.
Ora chiede il codice. Resta da decidere se vogliamo anche la ricerca per nome,
che è sviluppo sul flusso.

Mi dite se mando io la richiesta a Emanuela o preferite passarla voi?

Raffaele
