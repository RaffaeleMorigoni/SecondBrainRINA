# Secondo giro sulle istruzioni: lingua, prefisso, legacy

04/12/2026 pomeriggio. Pubblicate due versioni, alle 13:05 e alle 13:30.

## Backup

| File | Cosa |
|---|---|
| `plans/backup/20261204_istruzioni_agente_PRIMA.txt` | testo di stamattina, prima di tutto |
| `plans/backup/20261204_istruzioni_agente_DOPO.txt` | prima riscrittura, pubblicata in mattinata |
| `plans/backup/20261204_istruzioni_agente_DOPO2.txt` | **testo attualmente pubblicato** |

## Il conteggio dei caratteri: la formula giusta

L'editor di Copilot Studio conta i fine riga come **CRLF**, cioe' **due**
caratteri. La formula e':

```
dimensione = caratteri (senza fine riga) + 2 x numero di righe
```

Stamattina avevo contato un solo carattere per riga e il testo e' stato
troncato in silenzio. **E' successo di nuovo oggi**, con la stessa causa: un
testo da 7.936 per il mio conto valeva 8.066 per l'editor, e la coda si e'
persa dopo le parole "verified co". Con la formula corretta il testo
pubblicato misura **7.988 / 8.000**.

Se il testo sforasse, non c'e' nessun avviso: la coda sparisce e basta.
Vale la pena guardare sempre l'ultima riga dopo aver incollato.

## Cosa ho cambiato

**Lingua.** In `LANGUAGE`: *"This holds for EVERY response without exception:
clarification requests, refusals and answers taken from knowledge, not only
answers built from tool results. The language of a knowledge file or tool
output never decides it."*

**Prefisso.** In `ANSWER CONTENT`: *"EVERY response to a substantive request
starts with the exact prefix, clarification requests and refusals
included."* Poi, dopo il primo fallimento, anche dentro `AMBIGUOUS`, che e'
il punto dove la richiesta di chiarimento viene decisa.

**Legacy.** In `CRITICAL — LEGACY MMD`: *"Answer about the current code as if
the user had asked it directly, stating NO relation to the code typed: not
"the current MMD is", not "corresponds to", in any wording."*

Spazio recuperato togliendo la sezione `ROLE` (ridondante con `SCOPE` e
`SOURCE SELECTION`) e compattando cinque frasi. Uno script verifica che
tutte e 34 le regole preesistenti siano ancora presenti.

## L'esito, e perche' non insisto con un terzo giro

Le due proprieta' si muovono **a caso e in modo indipendente**, sulla stessa
identica classe di risposta — una richiesta di chiarimento:

| Domanda | Stamattina | Dopo il primo giro | Dopo il secondo |
|---|---|---|---|
| 2 — "categoria Carbon Credit" | inglese, **senza** prefisso | italiano, **senza** prefisso | italiano, **senza** prefisso |
| 8 — "Enel e' censito?" | italiano, **con** prefisso | — | **inglese**, **con** prefisso |

La 8 stamattina era perfetta e adesso risponde in inglese. La 2 ha
recuperato l'italiano ma non il prefisso. **Nessuna delle due regole e'
assente dal testo**: ci sono entrambe, ciascuna scritta due volte, nella
propria sezione e nel `FINAL CHECK`. Vengono applicate a intermittenza.

Questo cambia la diagnosi. Non e' un prompt scritto male: e' il modello che
non tiene le regole di forma in modo deterministico. Un terzo giro di
ritocchi alla stessa regola, gia' presente in duplice copia, non ha motivo
di funzionare meglio dei primi due, e lo spazio e' finito (7.988 su 8.000).

**La leva giusta e' il cambio di modello**, che comunque va fatto: l'agente
gira su GPT Chat Latest (Oct 2026), **in ritiro il 23/12/2026**. Rifarei la
prova di lingua e prefisso subito dopo il cambio, prima di toccare ancora il
testo.

## Legacy ed elenco societa': non verificabili oggi

Le altre due correzioni non si possono misurare, perche' l'ambiente nel
frattempo e' peggiorato ancora. Le domande 4 e 10 rispondono cosi':

> Sorry, the bot can't talk for a while. [...] Error code:
> **FlowActionTimedOut**. Conversation ID
> `E1tYwKfqA9dGXeJCLMIUn5-eu`. Time (UTC): 12/4/2026 12:26:06 PM.

E' la prima volta che il pannello mostra l'errore invece di restare su
"Working on it..." a tempo indefinito. Alle 12:46 cadeva solo il flusso piu'
lungo; alle 13:26 cade anche `Search Items`, che stamattina rispondeva in 52
secondi.

Restano da verificare, appena l'ambiente regge:
1. che sulla 10 non compaia piu' alcuna relazione col codice digitato;
2. che la 4 torni a elencare le sette societa'.
