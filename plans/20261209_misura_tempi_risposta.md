# Misura dei tempi di risposta — Procurement & MMD Assistant

Data: 09/12/2026 — ambiente UAT `rina-uat-clm`
Canale: pannello Copilot dentro F&O, utenza Chiara (`C_110910@rina.org`), societa' RSSE
Motivo: domanda di Giorgio Rossetti in vista del SAL del 10/12 ("tra tutti il tema
dei tempi di risposta mi sembra quello piu' spiacevole" / "quando usavi utenza Admin
le performance erano migliori?").

## Risposta breve

Il tempo non e' colpa del flusso. Due terzi del tempo percepito sono orchestrazione
dell'agente, e il terzo restante e' latenza OData che oscilla di un fattore 40 sulla
stessa identica chiamata. Non c'e' niente da ottimizzare nel nostro codice.

Sull'utenza non concludo: nelle cinque ripetizioni non ho visto differenze di tempo, ma
il bug sul `cross-company` dimostra soltanto che il connettore eredita la **societa'
predefinita del proprietario della connessione** - e non dice chi sia quel proprietario.
Dal 28/11 quattro strumenti sono registrati con *End user credentials* e nei file dei tool
compare `mode: Invoker` (`plans/20261128_altri_quattro_tool_sul_sidecar.md`), quindi la
lettura puo' girare con l'utenza di chi chatta. **Rettifica del 10/12: l'affermazione
"l'utenza non incide" era piu' forte delle prove.** Va verificata l'identita' effettiva in
F&O e rifatta una prova con un'utenza non amministrativa, ricordando gli errori di
autorizzazione su `DirPersonUserEntity` e `EcoResProductV2Entity` di inizio dicembre.

## Metodo

Stessa domanda — "Qual e' lo storico acquisti dell'articolo MA101001.0001?" —
inviata cinque volte di fila nella stessa conversazione, cronometrando il tempo
percepito in chat e incrociandolo con la run history del flusso
`RINA - Item Purchase History`.

Granularita' del cronometro: circa 12 secondi (polling della chat).

## Parte 1 — cinque ripetizioni in chat

| # | inviata | risposta | tempo in chat | run del flusso | durata flusso | orchestrazione |
|---|---|---|---|---|---|---|
| 1 | 15:53:35 | entro 15:54:15 | <= 40s | vedi nota | | |
| 2 | 15:54:38 | 15:55:07-15:55:19 | ~35s | 15:54 | 9s | ~26s |
| 3 | 15:55:30 | 15:55:55-15:56:09 | ~32s | **nessuna** | — | ~32s |
| 4 | 15:56:18 | 15:56:43-15:56:57 | ~32s | **nessuna** | — | ~32s |
| 5 | 15:57:04 | 15:57:54-15:58:20 | ~63s | 15:57 | 24s | ~39s |

Nota: le run del flusso in quella finestra sono solo due, alle 15:54 e alle 15:57.
La run delle 15:54 appartiene alla domanda 1 o alla 2, non e' distinguibile al secondo.
In ogni caso **tre domande su cinque non hanno chiamato il flusso per niente**.

### Cosa dicono questi numeri

1. **Il tempo percepito e' stabile intorno ai 32-35 secondi**, con una coda a 63s.
   Non e' "1-2 minuti" come sembrava durante la batteria: li' il tempo includeva
   anche domande che chiamavano due strumenti in sequenza.
2. **Circa 30 secondi sono pura orchestrazione dell'agente.** Le domande 3 e 4 non
   hanno chiamato nessuno strumento e hanno comunque impiegato 32 secondi. Questo e'
   il tempo che l'agente spende a decidere cosa fare e a comporre la risposta, e
   non dipende da noi: e' la piattaforma.
3. **Il flusso e' la parte piccola.** 9 secondi nel primo caso, 24 nel secondo.
   Anche azzerandolo del tutto si resterebbe sopra i 30 secondi.

## Parte 2 — profilo del flusso, tre run a confronto

Stesso flusso, stesso articolo, tre momenti diversi della giornata.

| azione | 11:45 (test, con RSSE) | 13:16 (F&O) | 15:54 (F&O) |
|---|---|---|---|
| Lista utente | 23s | 29s | **0,8s** |
| Verifica natura | 20s | 29s | **0,7s** |
| Lista societa | 0,4s | 0,6s | 0,5s |
| Lista righe ordine | 13s | 1s | 0,8s |
| Componi ordini | 0s | 0s | 0s |
| Lista testate | 5s | 0,7s | 1s |
| Componi fornitori | 0s | 0s | 0s |
| Lista fornitori | 5s | **32s** | — |
| Testo righe / testate / fornitori | 0s | 0s | 0s |
| Rispondi all'agente | 0s | 0s | 0s |
| **totale** | **47s** | **1m 04s** | **9s** |

Run id: `08584047937293751255530610865CU17`, `08584047882893253655392818532CU11`,
`08584047788394467031685738596CU20`.

### Cosa dicono questi numeri

1. **Tutta la logica costa zero.** Ogni azione di composizione e di testo e' a 0s
   in tutte e tre le run. Non esiste codice da ottimizzare.
2. **La stessa identica chiamata oscilla di un fattore 40.** `Verifica natura` legge
   sempre lo stesso articolo: 20s, 29s, 0,7s. `Lista utente`: 23s, 29s, 0,8s.
3. **La durata non dipende dal volume di dati.** `Lista fornitori` che non legge
   niente ha impiegato 32 secondi; la stessa azione che legge un fornitore ne ha
   impiegati 5. E la run che non legge nulla (1m 04s) e' piu' lenta di quella che
   legge davvero lo storico (47s).
4. **Correzione a quanto avevo detto prima.** Avevo stimato che togliere
   `Lista utente` e `Lista societa` avrebbe fatto risparmiare circa 3 secondi.
   Non e' quantificabile: quelle azioni costano 0,8s in una run e 29s in un'altra.
   Vanno tolte per pulizia, non per le performance.

## Parte 3 — scoperta collaterale, piu' grave dei tempi

**L'agente non chiama lo strumento in modo deterministico.** Tre domande su cinque,
identiche parola per parola, nella stessa conversazione, non hanno generato nessuna
run del flusso: l'agente ha risposto senza mai interrogare lo storico acquisti.

Le cinque risposte sono tutte diverse tra loro. Sono tutte sostanzialmente corrette
(nessuna afferma che l'articolo non abbia acquisti, quindi il guardrail che abbiamo
messo stamattina regge), ma:

- due nominano la causa reale, l'entita' legale non trasmessa;
- tre si limitano a dire che lo storico "non e' disponibile nei dati verificabili",
  che e' vago e non aiuta l'utente a capire cosa fare.

Questo e' un problema di affidabilita', non di velocita'. Va portato al SAL insieme
all'inconsistenza gia' vista sulla ricerca articoli (Q13 del report della batteria).

## Da portare al SAL

1. I tempi sono ~32 secondi tipici, non 1-2 minuti, e per due terzi sono
   orchestrazione della piattaforma Copilot Studio, fuori dal nostro controllo.
2. La latenza OData di UAT e' instabile di un fattore 40. Prima di promettere
   qualunque SLA va misurata in produzione, dove l'ambiente non e' condiviso.
3. Sull'utenza non si conclude: nessuna differenza di tempo misurata, ma
   l'identita' effettiva delle letture va verificata. Dal 27/11 i flussi sono su
   *Provided by run-only user* e leggerebbero con l'utenza di chi chatta
   (`20261202_resoconto_test_utenza_non_admin.md`,
   `memoria/rina-flussi-utenza-finale-privilegi.md`). Da verificare in Power
   Automate prima di ripeterlo al SAL.
4. Il problema vero non e' la lentezza ma la non determinismo: stessa domanda,
   risposte diverse e strumenti chiamati o non chiamati.
