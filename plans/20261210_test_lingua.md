# Test lingua — 10/12/2026

**Dove:** pannello Copilot di F&O, `rina-uat-clm`, utenza Chiara `C_110910`,
societa' di sessione **RSSE**.
**Domande:** le quattro che nel foglio Wave 1 avevano risposto in inglese,
riprese alla lettera.
**Protocollo:** Q1-Q2-Q3 in una conversazione pulita, poi le stesse tre in una
seconda conversazione pulita (reload completo della pagina fra le due), infine
Q27 isolata. Serviva a distinguere un difetto legato al contenuto della domanda
da una casualita' del modello.

## Risposta breve

**E' casualita', non contenuto.** La stessa domanda, posta due volte dalla
stessa utenza nella stessa societa', ha risposto **in italiano al primo giro e
in inglese al secondo**. Non c'e' una domanda "che fa rispondere in inglese":
c'e' un comportamento non deterministico.

## Esiti

| domanda | giro 1 | giro 2 |
|---|---|---|
| Q1 — codice per RDA di intermediazione immobiliare | **FlowActionTimedOut** dopo ~90s, nessuna risposta | **appesa oltre 5 minuti**, nessuna risposta |
| Q2 — contabilizzazione di `MA101008.0002` | italiano | italiano |
| Q3 — "vorrei acquistare un servizio di consulenza informatica" | italiano | **inglese** |
| Q27 — "vorrei aprire una rda per una consulenza informatica..." (isolata) | **inglese** | non ripetuta |

Conversation ID del timeout di Q1: `6KoDSjPnUAovTnP1ic39A-eu`, 10/12/2026
17:36:20 UTC.

## Cosa se ne ricava

1. **Il difetto lingua non e' riproducibile su una domanda.** Q3 ha cambiato
   lingua fra un giro e l'altro a parita' di tutto. Una correzione mirata su
   singole domande non ha senso; e' lo stesso fenomeno di non determinismo gia'
   visto sui tempi (`plans/20261209_misura_tempi_risposta.md`), dove tre
   ripetizioni identiche su cinque non chiamavano nemmeno lo strumento.
2. **Due delle quattro sono migliorate.** Q2 risponde in italiano entrambe le
   volte: la regola generica sulla lingua, che nelle istruzioni di `b4a1f29d`
   c'e' (verificata oggi), sta facendo effetto, ma **non chiude** il difetto.
3. **Q27 risponde ancora in inglese**, su un solo tentativo. Da ripetere prima
   di dire che e' peggiore delle altre.
4. **Q27 oggi non ha avvelenato la conversazione**: nessuna card di credenziali,
   nessun `IntegratedAuthenticationNotSupportedInChannel`. Ha risposto, in
   inglese e con una frase sola.

## Il problema piu' serio emerso non e' la lingua

Q2 ha dato **due risposte contraddittorie** alla stessa domanda:

- giro 1: *"Il codice indicato non risulta tra gli articoli MMD rilasciati o
  disponibili per la societa' RSSE. Di conseguenza, non posso determinare in
  modo verificato ne' il tipo di contabilizzazione ne' i conti."*
- giro 2: *"Per il codice indicato, nella societa' RSSE e' configurato un solo
  tipo di contabilizzazione: 1 - I - Costo OPEX indiretto. Movimenta il conto
  410000 - Materiale di consumo uso ufficio (Expense), con project category
  Goods."*

Anche Q3 ha restituito due rose di codici diverse: nel giro 1
`PS201036.0001`, nel giro 2 `SE707005.0001` al suo posto. **Un utente che pone
la stessa domanda due volte ottiene due risposte diverse, e in un caso una
delle due e' sbagliata.** Questo pesa piu' della lingua e va portato al
cliente come il difetto numero uno.

## Q1: un difetto a parte

Non e' un problema di lingua: non risponde affatto. Due tentativi, due
fallimenti diversi (timeout a 90s, poi sospensione oltre 5 minuti). E' la
ricerca ampia, lo stesso collo di bottiglia del connettore gia' documentato, e
**non c'entra Express mode**, che su Search Items oggi e' Disabled (verificato
il 10/12). Va ritestata da sola per capire se e' sempre cosi' o anche lei e'
intermittente.
