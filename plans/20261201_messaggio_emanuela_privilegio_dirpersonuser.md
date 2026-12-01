# Messaggio per Emanuela — privilegio mancante sull'agente MMD

Da inviare a cura di Raffaele (o di Chiara). Bozza al 01/12/2026.

---

**Oggetto:** Agente Procurement & MMD — serve un privilegio di sicurezza per gli utenti non amministratori

Ciao Emanuela,

abbiamo chiuso i test sull'agente con un'utenza non amministrativa e e' emerso
un punto che va risolto prima di allargare la platea.

**Il fatto.** L'agente non riesce a rispondere alle domande sulle categorie di
acquisto quando chi lo usa non e' amministratore di sistema. Si ferma con un
errore generico ("the bot can't talk for a while"), ma la causa vera, letta
nella cronologia delle esecuzioni, e' questa:

> User is not authorized to read view DirPersonUserEntity. Request denied.

Il flusso che risponde a quelle domande ricava la societa' dell'utente
leggendo la vista `DirPersonUserEntity`. Quella lettura richiede un privilegio
che i profili acquisti non hanno.

**Perche' non ce ne eravamo accorti prima.** I test erano sempre stati fatti
con utenze che avevano il ruolo *Amministratore di sistema*, che bypassa il
controllo. Tolto quel ruolo, il problema si vede subito.

**Quanto e' esteso.** Abbiamo allineato l'utenza di test ai ruoli esatti di
Roberto Mantese (RM018), cioe' il profilo di un addetto acquisti reale:
IT Project Controller, Gestione Pagamento Anticipato, Procurement,
Approvatore RdA, Requestor e receiver base FO e WEB. **L'errore si ripresenta
identico.** Abbiamo anche verificato in Configurazione sicurezza che nessuno
di quei sei ruoli concede la lettura di `DirPersonUserEntity`.

Tradotto: cosi' com'e', **nemmeno Mantese potrebbe usare l'agente** per quelle
domande.

**Cosa serve.** Una delle due:

1. Concedere agli utenti dell'agente il diritto di **lettura** su
   `DirPersonUserEntity`, aggiungendo il privilegio corrispondente a uno dei
   ruoli del profilo acquisti. E' la soluzione piu' rapida. Se ci sono
   riserve sull'esporre quell'anagrafica, ditecelo: e' una valutazione
   vostra, non nostra.
2. In alternativa, modifichiamo noi i flussi perche' ricavino la societa'
   senza passare da quella vista. Richiede sviluppo e un nuovo giro di test,
   ma non tocca la sicurezza.

Fateci sapere quale strada preferite e procediamo di conseguenza.

Ambiente di riferimento: rina-uat-clm, societa' RSPA.
Flusso interessato: RINA - Get Category Accounts (passo "Lista utente").
Lo stesso meccanismo e' usato anche dagli altri flussi che risolvono la
societa', quindi la correzione vale per tutti.

Grazie,
Raffaele
