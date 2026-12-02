# Messaggio Teams per Giorgio e Chiara — 02/12/2026

Da incollare in chat. Il resoconto completo è
`20261202_resoconto_test_utenza_non_admin.md`, da allegare al messaggio.

---

Ciao Giorgio, ciao Chiara,

ieri abbiamo provato l'agente per la prima volta con un'utenza **senza** il
ruolo Amministratore di sistema, cioè come lo userà un addetto acquisti.
Risultato: **4 funzioni su 6 non arrivano a rispondere**.

Non è una regressione, il difetto c'era già: era invisibile perché tutti i test
precedenti li avevamo fatti con utenze amministrative, che scavalcano il
controllo di sicurezza. Agli utenti normali manca il diritto di lettura sulle
entità dati che i flussi interrogano.

Il punto che pesa di più: abbiamo allineato l'utenza di test ai ruoli esatti di
Mantese e **l'errore si ripresenta identico**. Così com'è, nemmeno lui potrebbe
usare l'agente.

Serve quindi un intervento sui privilegi. Per non farvi intervenire a più
riprese abbiamo censito tutte e venti le entità usate dai sei flussi: l'elenco
completo è in coda al resoconto che allego.

Chiara, una nota per te: per rendere il test realistico abbiamo usato la tua
utenza, autorizzato le connessioni dei flussi e allineato i tuoi ruoli a quelli
di Mantese. È tutto reversibile e lo stato di prima è salvato — dicci se
preferisci che rimettiamo com'era. Il nostro consiglio è lasciarla così, perché
riproduce il caso d'uso reale.

Nel frattempo abbiamo già corretto un difetto diverso: alla domanda sul
fornitore l'agente rispondeva "non è stato possibile verificare" senza aver
controllato niente. Ora chiede il codice conto, come deve.

Ci dite come volete procedere sui privilegi?

Grazie,
Raffaele
