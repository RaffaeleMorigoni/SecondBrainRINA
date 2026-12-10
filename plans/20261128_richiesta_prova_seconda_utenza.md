# Richiesta di prova con una seconda utenza — bozza da mandare

Serve una persona che **non sia io** e che **non lavori su RSPA**, con accesso a F&O UAT
(`rina-uat-clm`). Prerequisito tecnico: deve essere fra i *run-only user* dei cinque flussi
(oggi ne risultano 7 condivisi, da controllare che ci sia anche lei).

---

## Testo da inviare

Oggetto: **Due minuti di prova sull'assistente acquisti in UAT**

Ciao [NOME],

ti chiedo una mano per una verifica veloce, due minuti.

Abbiamo cambiato il modo in cui l'assistente acquisti legge i dati di Dynamics: prima
leggeva con la mia utenza, adesso deve leggere con quella di chi fa la domanda, così ognuno
vede solo quello che gli compete. Io l'ho provato, ma con la mia utenza non posso dimostrare
che funzioni davvero: serve che lo apra qualcun altro.

Cosa ti chiedo:

1. Entra in **F&O UAT**: https://rina-uat-clm.sandbox.operations.eu.dynamics.com
2. Controlla in alto a destra che la società sia **la tua abituale** (non RSPA).
3. Apri il pannello **Copilot** (l'icona in alto a destra).
4. Scrivi esattamente: `Cerca gli articoli disponibili per Corsi di formazione`
5. Aspetta la risposta — può metterci fino a un minuto.

Poi dimmi tre cose:

- **È comparsa una richiesta di consenso** del tipo *"Userò le tue credenziali per stabilire
  una connessione"*? Se sì, puoi accettare: serve solo a far leggere Dynamics con la tua
  utenza, non dà accesso a nulla che tu non abbia già.
- **Ti ha chiesto il codice della società?** (Non dovrebbe.)
- **Che risposta ti ha dato?** Mi basta uno screenshot del pannello.

Quello che voglio capire è se i codici che vedi sono quelli della tua società o quelli di
RSPA. Se sono di RSPA la modifica non ha funzionato e devo rimetterci mano.

Grazie,
Raffaele

---

## Come leggere la risposta

| Cosa riferisce | Significato |
|---|---|
| Consenso chiesto + articoli della sua società | Funziona: le letture vanno con l'utenza di chi chiede |
| Nessun consenso + articoli della sua società | Funziona, ma il consenso passa dal canale F&O; da capire, non è un problema |
| Articoli di RSPA | **Non funziona**: la connessione in uso è ancora la mia |
| Errore / nessuna risposta | Probabile che non sia fra i *run-only user* dei flussi: va aggiunta e si ripete |
