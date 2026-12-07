# Batteria Wave 1 — secondo giro, 07/12/2026 pomeriggio

Utenza Chiara (`C_110910`), societa RSSE, interfaccia F&O in inglese.
Nessuna impostazione di Chiara modificata.

Prima di ripartire ho **ricaricato la pagina F&O da zero**: e' l'unica cosa che
ripulisce una sessione avvelenata. Dopo il reload il comportamento e' cambiato
in modo sostanziale, ed e' uscita la prova che mancava.

## La prova che mancava: il timeout ha un codice

La prima domanda dopo il reload (la 3) e' fallita, ma **non in silenzio**:

```
Sorry, the bot can't talk for a while. It's something the bot's owner needs to address.
Error code: FlowActionTimedOut
Conversation ID: 7zi8ofDtaIrJKkquhZIrYl-eu
Time (UTC): 12/7/2026 12:07:44 PM
```

Lato Power Automate, la run corrispondente (`RINA - Search Items`, 07/12 13:06,
durata **1m49s**, Failed) riporta testualmente:

> Flow run failed. Action 'Rispondi_all_agente' failed: The execution of template
> action 'Rispondi_all_agente' is failed: the client application timed out waiting
> for a response from service. This means that workflow took longer to respond than
> the alloted timeout value. The connection maintained between the client application
> and service will be closed and client application will get an HTTP status code
> **504 Gateway Timeout**.

Dentro lo scope `Cerca articoli`, le tre diramazioni parallele hanno pagato tutte
la penale di prima chiamata:

| Azione            | Durata |
|-------------------|--------|
| `Lista prodotti 1`| 26 s   |
| `Condition`       | 45 s   |
| `Lista categorie` | 33 s   |
| **scope totale**  | **1m49s** |

Sono le stesse query che a caldo stanno sotto il secondo. Il client molla prima
che il flusso finisca, e il flusso fallisce sull'ultima azione perche' non ha piu'
nessuno a cui rispondere.

**Rimandata la stessa identica domanda a flusso caldo, ha risposto in un minuto.**

## Esiti

| #  | Domanda                                   | Settembre | Oggi    | Nota |
|----|-------------------------------------------|-----------|---------|------|
| 3  | servizio di consulenza informatica        | —         | **OK**  | SE707001-004.0001 + PS201040.0001. Fallita a freddo, OK a caldo |
| 6  | MMD per reagenti chimici                  | Parziale  | **OK**  | MA101021.0001, esattamente l'atteso |
| 9  | MMD prestazione professionale 9001        | Parziale  | **OK**  | PS101002.0002, esattamente l'atteso |
| 8  | riparti da zero + Npprom141               | KO        | TIMEOUT | due run riuscite in 28-29 s, nessuna risposta |
| 11 | attrezzatura e materiali laboratorio      | Parziale  | **OK**  | 6 codici ME/MA. **Risposta in inglese** |
| 12 | materiale per manutenzione attrezzature   | Parziale  | Parziale| MA101036.0001 ricambi, non i servizi SE1520xx attesi. **Testo duplicato, in inglese** |
| 13 | codice materiale prodotti chimici         | Parziale  | **OK**  | MA101021.0001, in italiano |
| 14 | su che conto viene contabilizzato         | Parziale  | **OK**  | contesto mantenuto, conto 410004. **In inglese** |
| 16 | polizza assicurativa medica collaboratori | KO        | KO      | "nessun codice trovato". **In inglese** |
| 17 | vecchio plab.1030                         | OK        | **OK**  | MA101032.0001, stesso codice di settembre. **In inglese con italiano fra parentesi** |
| 18 | vecchio Npinfo521                         | OK        | TIMEOUT | due run riuscite (29 s e 56 s), nessuna risposta |

Sette OK, un parziale, un KO confermato, due perse.

## Due difetti distinti, ora separabili

**1. Penale di prima chiamata → 504.** Quando il flusso parte a freddo, le prime
chiamate OData costano decine di secondi a testa, lo scope supera il timeout del
client e l'utente riceve `FlowActionTimedOut`. Riproducibile: succede alla prima
domanda dopo un reload, e sparisce subito dopo. Questo e' il difetto con la prova
piu' solida da portare a Microsoft.

**2. Risposte prodotte e mai consegnate.** Domande 8 e 18: quattro run di
`Search Items` tutte `Succeeded` fra 25 e 56 secondi, pannello fermo su
`Working on it...` per minuti, nessuna risposta, nessun errore, nessun codice.
`Item Purchase History` non ha nessuna run oggi dopo le 10:10, quindi non c'entra.
`Start over` **non** risolve: la 18 si e' persa anche in una conversazione appena
aperta. Non e' quindi la lunghezza della conversazione.

## Difetto di lingua: peggiorato

Nel primo giro di stamattina le risposte arrivavano in italiano. Nel secondo giro,
dopo il reload, **la maggior parte arriva in inglese** su domande poste in
italiano, e la 17 risponde in un ibrido:
`Fuel Supply [Fornitura di Carburanti]`, `1 - I - Indirect OPEX cost [Costo OPEX indiretto]`.
L'interfaccia F&O di Chiara e' in inglese: l'agente sta seguendo la lingua
dell'ambiente invece di quella della domanda. E' lo stesso difetto gia' annotato
a settembre sulla domanda 14 ("Non richiesta della lingua di risposta"), ancora
aperto.

## Altro da sistemare

- Domanda 12: il testo della risposta e' **ripetuto due volte** nello stesso
  messaggio.
- Domanda 12: trova i ricambi (`MA101036.0001`) ma non i servizi di manutenzione
  attesi (`SE152001.0001`, `SE152002.0001`).
- Domanda 16: continua a non proporre nulla, nemmeno fra gli articoli da richiedere.
