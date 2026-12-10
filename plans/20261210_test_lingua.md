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
| Q1 — codice per RDA di intermediazione immobiliare | **FlowActionTimedOut** dopo ~90s | **appesa oltre 5 minuti** (ma ripetuta dopo, risponde 2 volte su 3: vedi in fondo) |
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

## Q1: ripetuta tre volte, ecco com'e' andata

Avevo scritto che Q1 "non risponde affatto". **Sbagliato**: risponde due volte
su tre. Cinque tentativi in tutto oggi, ognuno in una conversazione pulita:

| tentativo | esito | lingua |
|---|---|---|
| 1 (giro lingua) | `FlowActionTimedOut` dopo ~90s | — |
| 2 (giro lingua) | appesa oltre 5 minuti, nessuna risposta | — |
| 3 | risposta entro ~90s | **inglese**, descrizioni tradotte in inglese |
| 4 | risposta entro ~90s | **inglese con le descrizioni in italiano** |
| 5 | risposta entro ~90s | **inglese**, descrizioni tradotte in inglese |

**Tre fatti.**

1. **Il fallimento e' intermittente, non sistematico**: 2 volte su 5. Chi prova
   la stessa domanda due volte puo' vederla fallire e poi funzionare senza che
   sia cambiato niente. Per l'utente e' peggio di un difetto stabile.
2. **Qui la lingua e' invece costante: mai italiano, 3 risposte su 3.** Al
   contrario di Q3, che oscilla. Quindi i due difetti sono diversi: su Q3 la
   lingua e' casuale, su Q1 e' legata alla domanda. Questa e' la domanda su cui
   vale la pena indagare la causa.
3. **Il contenuto di Q1 e' stabile**, al contrario di Q2 e Q3: tutte e tre le
   risposte danno gli stessi due codici (`SE601001.0001`, `SE601002.0001`) con
   gli stessi conti (411316, 411000, 111600). La non determinismo colpisce la
   lingua qui e il contenuto altrove.

Il tentativo 4 e' il piu' istruttivo: cornice in inglese
(*"For real-estate brokerage, two relevant active items are available in your
company"*) e dati in italiano (*"Intermediazione immobili commerciali"*,
*"Costo OPEX indiretto"*). Le istruzioni del figlio prevedono esattamente il
caso - scrivere le descrizioni nella lingua dell'utente prendendo la traduzione
di Dynamics - quindi la regola c'e' e viene applicata a singhiozzo.

Il fallimento non c'entra con Express mode, che su Search Items oggi e'
Disabled (verificato il 10/12).
