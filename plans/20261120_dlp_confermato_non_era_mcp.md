# L'errore DLP e' tornato — non era l'MCP. 20/11/2026

## Il fatto

Emanuela, oggi **20/11 alle 8:53:19 UTC** (9:53 italiane), stessa domanda di mercoledi'
(servizio online di autovalutazione SA8000), stesso errore:

> Sorry, something unexpected happened. Error code: **DataLossPreventionViolation**.
> Conversation ID: `5WZ6quc2RT4J7bWO6ituYI-eu`. Time (UTC): 11/20/2026 8:53:19 AM.

Conversation ID diverso da quello del 18/11 (`Hwe8tBDVaQCJ6tR4FeKVFW-eu`): e' una
conversazione nuova, non la stessa riaperta.

**Il 18/11 avevo spento il server MCP e ripubblicato con *Force newest version*, e avevo
concluso che fosse risolto.** Non lo era.

## Perche' mi ero sbagliato

La prova del 18/11 l'ho fatta **nel pannello di test, con il mio account**. Io una
connessione verso Dynamics ce l'ho gia', perche' i flussi li ho creati io. Quella prova
dimostrava solo che l'agente funziona **per me**.

Ieri 19/11 avevo scritto l'avvertenza in
`20261119_verifica_credenziali_strumenti.md` — *"non dimostra che per Emanuela funzioni"* —
e indicato cosa avrebbe significato un nuovo errore. **E' successo esattamente quello.**

## La causa, ora con una prova

Verificato il 19/11 in Copilot Studio: **tutti e cinque i flussi sono su
*End user credentials***.

Significa che **ogni utente deve avere una propria connessione verso Dynamics**, e al primo
uso gli viene chiesta. La policy DLP dell'ambiente non la consente, quindi l'utente viene
fermato **prima ancora che parta la ricerca** — che e' precisamente come l'ha descritta chi
ha girato la segnalazione: *"un blocco dovuto alle policy di sicurezza"*, prima della
ricerca.

Spegnere l'MCP ha eliminato **una** richiesta di connessione. Ne restava un'altra, quella dei
flussi, e quella e' rimasta.

**Conseguenza da dire chiaramente: oggi l'agente in Teams non funziona per nessun utente
finale.** Non e' un difetto dell'agente e non si corregge lavorando sull'agente.

## Le due strade, e perche' una sola e' percorribile

**A — si adegua la policy DLP** perche' gli utenti possano creare la connessione verso
Fin & Ops. E' la strada corretta: le letture restano a nome di chi fa la domanda, in sola
lettura, e non serve nessuna identita' privilegiata. **Non dipende da noi: e' di chi governa
l'ambiente.**

**B — si passa a *Maker-provided credentials***, cioe' i flussi usano la mia connessione, che
esiste e funziona. Sbloccherebbe subito, **ma non si puo' fare adesso**, per due ragioni:

1. le letture avverrebbero tutte a mio nome — esattamente l'identita' privilegiata che
   Sicurezza ha gia' bocciato due volte;
2. **soprattutto**: finche' la societa' della sessione non arriva al flusso, il ripiego
   userebbe la **mia** societa' predefinita. Tutti gli utenti, di qualunque legal entity,
   otterrebbero i risultati di una societa' sola. Smetterebbe di dare errore e comincerebbe a
   dare **risposte sbagliate a tutti**, che e' peggio.

Quindi **A**, e nel frattempo l'agente in Teams resta non utilizzabile.

## Cosa resta da verificare

- Che la policy blocchi la **creazione della connessione utente** e non il connettore in
  generale: il connettore funziona, perche' i miei flussi girano. Serve chi amministra la
  policy per dirlo con certezza.
- Se Mantese veda lo stesso errore o un altro: se e' lo stesso, e' la conferma che riguarda
  tutti gli utenti e non un profilo singolo.

## Cosa dire, e cosa non dire

**Non dire** che l'avevamo risolto e si e' rotto di nuovo: non era mai stato risolto per gli
utenti, ed e' meglio dirlo cosi'.

**Dire** che la causa e' identificata, che non e' nell'agente, e che il passo successivo
appartiene a chi governa l'ambiente. E chiedere che diventi il primo punto dell'incontro,
prima della proprieta' dell'agente: **finche' c'e' questo, in Teams non funziona per nessuno.**
