# Batteria wave 1 con l'utenza di Chiara, dopo la correzione dei rami — 03/12/2026

Utenza `C_110910@rina.org` (Chiara DAMBROSIO), societa' **RSPA**, pannello Copilot
nativo di F&O. Stesse dieci domande di `20261202_batteria_wave1_da_ripetere_con_chiara.md`,
nello stesso ordine. Privilegi invariati dal 03/12 mattina. Unica cosa cambiata:
la correzione dei rami 2-3-4 di `Search Items`.

Conversation ID `7qhLpQvos02Dw2mbL1m2m-eu`. Le connessioni non hanno dato problemi:
nessun *"Let's get you connected first"*.

## Esiti

| # | Domanda | Esito | Flusso invocato? |
|---|---|---|---|
| 1 | conti contabili `Npform110` | `FlowActionTimedOut` | si', scaduto |
| 2 | conti contabili "Carbon Credit" | **corretto**, chiede il codice | no, per disegno |
| 3 | cerca `ZZ999999.9999` | `FlowActionTimedOut` | si', scaduto |
| 4 | cerca `MA101036.0001` | `FlowActionTimedOut` | si', scaduto |
| 5 | contabilizzazioni `ZZ999999.9999` | vedi sotto | si', **due volte, esiti opposti** |
| 6 | contabilizzazioni `MA101036.0001` | `FlowActionTimedOut` | si', scaduto |
| 7 | fornitore `SUP000024191` | risposta prodotta, reticente | **no** |
| 8 | "Enel" come fornitore | **corretto**, chiede il codice | no, per disegno |
| 9 | storico `MA101036.0001` | risposta prodotta, reticente | **no** |
| 10 | storico `Npinfo311` | `FlowActionTimedOut` | si', scaduto |

Rispetto al 02/12 l'errore non e' piu' `FlowActionBadGateway` ma `FlowActionTimedOut`.

## La correzione funziona. Il problema e' un altro

Letta la run di `Search Items` della domanda 3:

| Azione | Durata |
|---|---|
| `Lista prodotti 1` | **21 s** |
| `Condition`, `Condition 2`, `Condition 3` | **0 s ciascuna** |
| `Componi clausole` | 0 s |
| `Lista traduzioni LE` | 21 s |
| `Lista categorie` | 0,4 s |
| `Lista assegnazioni` | 21 s |
| `Lista articoli` | 4 s |
| **`Lista nature`** | **mai partita** — Status `Not specified` |

**Le tre chiamate inutili sono sparite**, esattamente come previsto: i rami 2-3-4
valutano la condizione in zero secondi e non toccano F&O. Ma il flusso fa **altre
cinque letture** piu' avanti, e ognuna costa una ventina di secondi. Il flusso non
scade piu' sui rami paralleli: scade piu' avanti, su `Lista nature`.

Quindi la correzione era giusta e non basta. Il collo di bottiglia e' **il costo
fisso di ogni chiamata al connettore Dynamics**, quello che avevo messo da parte
come "da capire con calma, non bloccante". E' bloccante: e' *il* problema.

## La prova che non e' questione di query

Domanda 5, due esecuzioni della stessa identica domanda a dieci minuti di distanza:

| Run | Durata | Esito |
|---|---|---|
| 02:28 PM | **00:00:20** | **Succeeded** |
| 02:38 PM | 00:02:00 | TimedOut |

Stesso flusso, stessa domanda, stessa utenza. Una volta risponde in venti secondi,
una volta scade.

E nella run scaduta, aperto lo scope `Leggi contabilizzazioni`: **nessuna delle sette
azioni e' mai partita.** Trigger verde a 0 s, poi due minuti di niente. Non si e'
bloccata una query: non e' partito il flusso.

Questo esclude i privilegi, gli indici, il disegno dei flussi e le query stesse.
Resta un problema di **avvio ed esecuzione delle run**: ambiente UAT, Express mode,
capacita' della connessione invoker dell'utente.

Nota a margine della prima esecuzione della 5: il flusso e' **riuscito in 20 secondi**,
ma l'agente e' rimasto su *"Working on it..."* per **nove minuti** senza mai mostrare
la risposta. Il flusso aveva finito e Copilot non se n'e' accorto.

## Le due risposte "buone" non sono buone

Domande 7 e 9: l'agente ha prodotto un testo invece di un errore. Sembrava un
progresso. Controllata la cronologia run dei due flussi:

- `RINA - Check Vendor`: **ultima run 2 dicembre, 19 ore fa**. Nessuna oggi.
- `RINA - Item Purchase History`: **ultima run 2 dicembre, 23 ore fa**. Nessuna oggi.

**Nessuno dei due flussi e' stato invocato.** L'agente ha risposto da solo:

> MMD | Non e' stato possibile verificare, con le informazioni disponibili, se il
> fornitore SUP000024191 sia attualmente attivo e utilizzabile per gli acquisti.

> MMD | Non risultano disponibili dati di storico acquisti verificabili per
> MA101036.0001 (ordini, date, quantita', prezzo o fornitore). Le informazioni
> disponibili identificano l'articolo come "Fornitura ricambi per attrezzature".

La seconda cita **la descrizione esatta dell'articolo** senza che nessun flusso
gliel'abbia data. E' la questione aperta numero 9, e qui si vede chiaramente:
l'agente ha una fonte che non passa dai nostri strumenti, e la usa per rispondere
al posto loro.

Vanno contate come **fallimenti**, non come successi: all'utente arriva una frase
che sembra una risposta ed e' un'invenzione. Dal punto di vista dell'utente e'
peggio di un errore.

## Il punteggio vero

**Due su dieci.** Le stesse due di ieri: le uniche che non chiamano nessun flusso.
Otto su dieci continuano a non funzionare, ma per un motivo diverso da ieri, e la
differenza conta: ieri era un rifiuto di lettura, oggi e' un flusso che non parte
o non finisce in tempo.

## Cosa fare adesso

1. **Capire perche' una run non parte.** E' il primo nodo: finche' un flusso resta
   due minuti senza eseguire la prima azione, nessuna ottimizzazione del disegno
   serve a niente. Da guardare: Express mode, la capacita' della connessione
   invoker, i limiti dell'ambiente UAT.
2. **Ridurre le letture di `Search Items`.** Anche con le run che partono, cinque
   letture da venti secondi non stanno in due minuti. Qui il disegno si puo'
   accorciare ed e' nel nostro perimetro.
3. **Impedire all'agente di rispondere senza fonte.** Va nelle istruzioni
   dell'agente: se lo strumento non risponde, dillo; non rispondere lo stesso.
4. La richiesta a Emanuela **resta valida**: i privilegi servono e hanno funzionato.
   Non sono il blocco di oggi.
