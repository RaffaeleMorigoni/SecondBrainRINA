# Riprova dei casi segnalati dai tester — 17/11/2026, dopo le correzioni

Eseguita dal pannello di test del padre, con la configurazione pubblicata oggi
(ricerca intestata all'agente Procurement & MMD, server MCP spento).

**Limite dichiarato:** l'utenza di test `C_110912` lavora in **RSPA**, quindi tutte le prove
sono in quella società. I casi segnalati per RCSM e APPO non sono riproducibili da qui: in
quelle società il comportamento va provato con un'utenza loro.

---

## Esito

| caso | risposta all'utente | tempo | giudizio |
|---|---|---|---|
| **Licenza FLUENT** *(punto 2)* | `MMD \| ME302001.0001 - Licenze Perpetue Software - Bene` | 70,7s | **l'avviso "non rilasciato" è andato perso**, vedi sotto |
| **Consulenza tecnica** *(punto 1)* | risposta **in inglese**, nessun codice, nessuna seconda sezione | 35,0s | due difetti in uno |
| **Donazione a ente benefico** *(punto 3)* | *"Nessun NEW MMD attivo pertinente è emerso da questa ricerca"* + richiesta di chiarimento | 55,0s | l'articolo **esiste** in RSPA e non è stato trovato |
| **Indagini geognostiche** *(punto 1)* | `MMD \| PS201007.0001 - Progettaz. e consulenza in geologia, geofisica, geotecnica` | 86,1s | **l'avviso "non rilasciato" è andato perso** |

## 1. Il difetto più serio: il padre tronca la risposta del figlio

Due casi su quattro. L'agente Procurement & MMD produce la risposta giusta, completa
dell'avviso. Per le indagini geognostiche, testualmente:

> `PS201007.0001 - … - Servizio.` **Non è rilasciato nella tua società e deve essere
> richiesto.** Per delle indagini geognostiche, questo è l'articolo più pertinente emerso
> dalla ricerca.

Quello che arriva all'utente è:

> `MMD | PS201007.0001 - Progettaz. e consulenza in geologia, geofisica, geotecnica - Servizio`

**La frase che conta sparisce.** Stessa cosa per FLUENT. L'utente legge un codice e lo crede
utilizzabile: è esattamente la segnalazione dei tester, e sopravvive alle correzioni di oggi
perché nasce a valle, nel padre.

Le istruzioni del padre lo vietano già — *"Your reply for the turn is its resolvedResult,
sent once … never reformat it"* — quindi non è una regola mancante: è una regola non
rispettata, e va resa più stringente. Serve spazio nel campo istruzioni, cioè il blocco
7.989/8.000.

## 2. Mi correggo su un punto di stamattina

Avevo attribuito le risposte in inglese alla regola bilingue che avevo aggiunto. **Non è
così, o non solo:** la risposta alla consulenza tecnica è arrivata in inglese **con le
istruzioni già ripristinate alla baseline**. Il difetto di lingua è preesistente e
indipendente dalla mia modifica, che resta comunque rimossa.

Elemento utile raccolto nel frattempo: nella traccia il campo **`CurrentUserRequest` risulta
vuoto**, mentre le istruzioni del figlio dicono che la lingua va presa proprio da lì,
ignorando `UserLanguage`. Se quell'input non viene popolato, l'agente non ha accesso alle
parole dell'utente e sceglie la lingua da solo. È la prima spiegazione concreta del
"francese intermittente" che ci portiamo dietro da settimane. Da verificare nella
configurazione degli Inputs dell'agente figlio.

## 3. Conferma del problema di lingua nella ricerca

La donazione: in RSPA esiste `Npprom521 Charitable contributions` e la ricerca non lo trova,
perché cerca *donazione* su una descrizione inglese. L'agente non sbaglia a non inventare,
ma dice all'utente che non c'è nulla — e il tester, che quell'articolo lo seleziona a mano in
F&O, segnala giustamente un difetto.

Resta quindi necessaria la regola bilingue, scritta in un punto diverso.

## 4. Caso FLUENT: c'è anche una questione di merito

L'agente propone `ME302001.0001 Licenze Perpetue Software`, il tester si aspettava
`SE301004.0001 Servizi di Canoni Licenze Informatiche – Subscriptions`. Sono due modi
legittimi di comprare un software: perpetua o abbonamento. L'agente ne propone **uno solo**,
senza dire che esiste l'alternativa. Le sue istruzioni gli chiederebbero di elencare le
varianti di acquisto, noleggio e leasing: anche qui la regola c'è e non viene seguita.

## 4-bis. `CurrentUserRequest`: trovato e corretto

Negli Inputs dell'agente figlio, `CurrentUserRequest` era impostato su
**"Dynamically fill with AI"**: non riceveva il messaggio dell'utente, ma una riscrittura
prodotta dal modello, a volte vuota. Le istruzioni del figlio dicono invece che *"the only
source of the language is the text the user actually typed, in CurrentUserRequest"*: la
premessa su cui si regge tutta la regola della lingua non era soddisfatta.

Impostato su **valore fisso `Activity.Text`**, cioè il testo del messaggio dell'utente, e
salvato. `UserLanguage` lasciato com'era, perché le istruzioni dicono di ignorarlo.
`CompanyId` era già un valore fisso.

**Verifica sulla domanda che prima falliva:**

| | consulenza tecnica |
|---|---|
| prima | risposta in **inglese**, nessun codice, nessuna seconda sezione |
| dopo | risposta in **italiano**, con la sezione *da richiedere* e **cinque codici** elencati: `PS201005.0001`, `PS201006.0001`, `PS201007.0001`, `PS201013.0001`, `PS201016.0001`, più l'invito a scegliere in base all'ambito tecnico |

**Il troncamento del padre resta.** Riprovate le indagini geognostiche: il figlio scrive
*"Non è rilasciato nella società RSPA e deve quindi essere richiesto"*, all'utente arriva
ancora il solo `MMD | PS201007.0001 - Progettaz. e consulenza in geologia, geofisica,
geotecnica`. Conferma che quel difetto vive nel padre ed è indipendente da questo input.

La modifica è stata **pubblicata** il 17/11/2026, su richiesta: è la terza pubblicazione
della giornata, dopo la correzione della registrazione di `Search Items` e lo spegnimento del
server MCP.

## 5. Cosa portare in riunione

- Il difetto che i tester hanno visto nella forma *"mi propone un codice che poi non posso
  usare"* ha **due cause distinte**: una corretta oggi (la ricerca girava senza le regole),
  una ancora aperta (il padre tronca l'avviso).
- Due segnalazioni su tre **non sono difetti**: in RCSM, RSPA e APPO il catalogo nuovo non
  c'è.
- I tempi di risposta restano alti, da 35 a 86 secondi, anche dopo aver tolto il server MCP.
  Vanno misurati con continuità: è il primo motivo per cui un utente pensa che l'agente sia
  bloccato.
- Le prove di oggi valgono **solo per RSPA**. Per RCSM e APPO serve un'utenza di quelle
  società.
