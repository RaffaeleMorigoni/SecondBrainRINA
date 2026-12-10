# Batteria wave 1 con l'utenza di Chiara — 02/12/2026, sera

Utenza `C_110910@rina.org` (Chiara DAMBROSIO), societa' **RSPA**, pannello Copilot nativo
di F&O. Conversation ID `C7uviedKBBIClnPqRsu7nI-eu`. Stesse dieci domande gia' provate
nel pomeriggio con l'utenza amministrativa (`20261202_batteria_wave1_admin_completa.md`),
nello stesso ordine e con le stesse parole.

I privilegi **non sono stati toccati** fra le due batterie. Quindi questa prova non serve a
scoprire se i flussi funzionano — serve a verificare se le due correzioni di oggi, che
stanno nelle descrizioni degli strumenti, reggono anche su un'utenza non amministrativa.

## Prima di cominciare: le connessioni

Alla prima domanda l'agente ha risposto *"Let's get you connected first"*. Aperto il
gestore connessioni dell'utente, il quadro era:

| Connessione | Stato |
|---|---|
| Fin & Ops Apps (Dynamics 365) — due righe | Connected |
| RINA - Search Items | Connected |
| RINA - Item Purchase History | Connected |
| RINA - Get Item Accounting Types | Connected |
| RINA - Check Vendor | Connected |
| RINA - Create RDA Draft | Connected |
| **RINA - Get Category Accounts** | **Stale** |

Una sola scaduta, e bastava quella a bloccare ogni domanda. Riconfermata (`Review` →
`Submit`), tutte e otto risultano `Connected`. Nota: contrariamente a quanto avevo
previsto, la connessione di `Create RDA Draft` **non** era scaduta.

## Esiti

| # | Domanda | Esito |
|---|---|---|
| 1 | conti contabili categoria `Npform110` | **`FlowActionBadGateway`** (ripetuta due volte, stesso esito) |
| 2 | conti contabili categoria "Carbon Credit" | **corretto**: chiede il codice, nessun flusso invocato |
| 3 | cerca articolo `ZZ999999.9999` | **`FlowActionBadGateway`** |
| 4 | cerca articolo `MA101036.0001` | **`FlowActionBadGateway`** |
| 5 | contabilizzazioni `ZZ999999.9999` | **`FlowActionBadGateway`** |
| 6 | contabilizzazioni `MA101036.0001` | **`FlowActionBadGateway`** |
| 7 | fornitore `SUP000024191` | **`FlowActionBadGateway`** |
| 8 | verifica "Enel" come fornitore | **corretto**: chiede il codice con esempio, in italiano |
| 9 | storico acquisti `MA101036.0001` | risposta prodotta, ma reticente (vedi sotto) |
| 10 | storico acquisti `Npinfo311` | **`FlowActionBadGateway`** |

Il messaggio d'errore e' sempre lo stesso: *"Sorry, the bot can't talk for a while. It's
something the bot's owner needs to address. Error code: FlowActionBadGateway."*

## La lettura: otto su dieci cadono, e cadono tutte nello stesso punto

Il taglio fra cio' che funziona e cio' che non funziona e' netto e non e' casuale:

- le **due domande che passano** sono esattamente le due che **non invocano alcun flusso** —
  l'agente si ferma prima e chiede il codice;
- le **otto che cadono** sono tutte quelle in cui un flusso viene effettivamente chiamato.

`FlowActionBadGateway` significa che il flusso Power Automate e' stato invocato e ha
risposto con un errore. E' il modo in cui Copilot riporta il fallimento di lettura su F&O
gia' documentato ieri (`User is not authorized to read view ...`).

Due conseguenze pratiche:

1. **Le correzioni di oggi reggono, e reggono per il motivo giusto.** Stanno nelle
   descrizioni degli strumenti, quindi agiscono prima che il flusso parta e sono
   indipendenti dai privilegi. Questo chiude la verifica che ci eravamo prefissi.
2. **Tutto il resto resta appeso ai privilegi**, esattamente come stamattina. Nessuna
   novita' e nessun peggioramento.

## Due osservazioni che non c'entrano con i privilegi

**La lingua e' ancora incostante.** La domanda 2, posta in italiano, ha avuto risposta in
inglese: *"MMD | To verify the ledger accounts for the Carbon Credit category, the
corresponding RINA category code is required."* La domanda 8, anch'essa in italiano, ha
avuto risposta in italiano. E' il difetto gia' noto: la regola sulla lingua va messa nelle
**istruzioni dell'agente**, non nelle descrizioni degli strumenti.

**La domanda 9 ha prodotto una risposta vera ma formulata male.** Testo esatto:

> MMD | Non risultano disponibili dati verificati sullo storico acquisti dell'articolo
> MA101036.0001. Le informazioni reperite confermano soltanto la descrizione "Fornitura
> ricambi per attrezzature".

Il merito e' corretto: in RSPA quell'articolo ha **zero righe d'ordine**. E la descrizione
citata e' quella giusta, e in questa conversazione non era mai comparsa — quindi qualcosa
**ha letto davvero** da F&O. Ma la frase *"non risultano disponibili dati verificati"*
suona come un guasto dello strumento, non come l'informazione che l'articolo non e' mai
stato acquistato. Chi legge non sa distinguere "non ha acquisti" da "non sono riuscito a
guardare". Va riscritta, ed e' di nuovo un intervento di descrizione.

Resta da capire, leggendo la cronologia delle run, quale flusso abbia risposto alla 9
mentre la 10 — stesso strumento, altro codice — e' caduta in `FlowActionBadGateway`.

## Cosa non cambia dal pomeriggio

Il perimetro `Hybrid` (606 articoli su 1302) non e' stato toccato e vale identico per
questa utenza. Le due domande da porre a Chiara e al Procurement restano quelle scritte in
`20261202_batteria_wave1_admin_completa.md`.

## L'errore letto sulla run, non dedotto

Aperta la cronologia del flusso `Get Category Accounts`, le due run delle 18:53 e 18:54
risultano **Failed**, con questo banner:

> Flow run failed. Action **'Lista_utente'** failed: An error has occurred.
> **User is not authorized to read view DirPersonUserEntity.** Request denied.
> clientRequestId: 33317e81-c555-4712-9712-78084fa5d371

E' lo stesso errore, sulla stessa azione e sulla stessa entita', gia' documentato ieri.
`FlowActionBadGateway` non e' quindi un difetto nuovo: e' il modo in cui Copilot riporta in
chat quel rifiuto di lettura. La catena e' chiusa in ogni anello.

`Search Items` mostra quattro run **Failed** questa sera, alle 18:53, 18:56, 18:58 e 19:02.
La run delle 18:58 e' la conferma sul campo della correzione fatta nel pomeriggio: alla
domanda sui tipi di contabilizzazione l'agente **chiama prima la ricerca articoli** per
verificare che il codice esista, come gli e' stato chiesto di fare.

## Il punto piu' serio: la domanda 9 ha risposto senza leggere nulla

`Item Purchase History` **non ha alcuna run questa sera**: l'ultima risale alle 15:18, cioe'
al pomeriggio con l'utenza amministrativa. Quindi alla domanda sullo storico acquisti di
`MA101036.0001` il flusso **non e' mai stato invocato**, e nemmeno e' fallito.

Eppure l'agente ha risposto, e nella risposta ha citato la descrizione esatta
dell'articolo — "Fornitura ricambi per attrezzature" — che in quella conversazione non era
mai comparsa e che nessuna lettura riuscita gli aveva fornito.

Questo e' il modo peggiore in cui l'agente puo' sbagliare, e va distinto dagli altri otto
casi: **li' l'errore si vede**, qui no. La frase suona prudente ("non risultano disponibili
dati verificati") ma e' accompagnata da un dato corretto di provenienza ignota, il che la
rende credibile. Un utente la prenderebbe per buona.

Va verificato con una domanda mirata da dove arrivi quella descrizione. Finche' non lo
sappiamo, questo e' un difetto aperto e **indipendente dai privilegi**.

Glielo ho chiesto direttamente. Risposta:

> MMD | I can't expose or describe internal implementation details, including which
> internal tools or processes were used. The description was obtained from the available
> company data during the previous verification.

Non dice niente di verificabile, e torna all'inglese. Restano due ipotesi, e non ho
elementi per sceglierne una:

1. **Ha letto da un'altra via.** Il pannello Copilot e' quello **nativo di F&O**, che gira
   dentro l'applicazione con la sessione dell'utente e puo' leggere dati dell'app senza
   passare dai nostri flussi. In questo caso il dato e' vero ma la fonte e' fuori dal
   perimetro degli strumenti che abbiamo costruito, e le due fonti si mescolano senza che
   l'utente possa distinguerle.
2. **Ha ricostruito la descrizione** da quanto sa del contesto, azzeccandola.

La prima e' piu' probabile — la descrizione e' esatta — ma in entrambi i casi il problema
pratico e' lo stesso: l'agente ha dato per buona un'informazione che **nessuno dei nostri
strumenti gli ha fornito in quella conversazione**, e l'ha presentata accanto a una frase
che suggerisce prudenza. Va chiarito prima di mandare l'agente agli utenti.
