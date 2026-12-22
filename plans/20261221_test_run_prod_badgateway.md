# Test run in PROD: variabile OK, connettore F&O irraggiungibile

Data: 21/12/2026, 18:44
Flusso: `RINA - Item Purchase History` in PROD `rinafo`
Parametri: ItemNumber `MA101001.0001`, UserEmail `C_110912@rina.org`, CompanyId `RSSE`

## Risultato in due parti

**La parametrizzazione funziona.** Negli input dell'azione `Lista utente` la
run mostra:

- Instance: `rinafo.operations.dynamics.com`
- Entity name: `PersonUsers`
- Filter Query: `UserEmail eq 'C_110912@rina.org'`
- Top Count: 1

La variabile `hd_FnOInstanceURL` si risolve a runtime sull'istanza di
produzione. L'obiettivo del cambio è raggiunto e verificato sul dato reale
della run, non solo in designer.

**Il connettore però non raggiunge l'istanza.** La prima chiamata F&O della
catena fallisce con `BadGateway` in 0 secondi, e continua a ritentare: dopo 9
minuti era al settimo tentativo, tutti con lo stesso esito. Ho annullato la
run (Status `Cancelled`) senza spegnere il flusso.

## Perché non è una regressione della 1.0.0.10

La run history di PROD era **vuota** prima di questa prova: nessun flusso era
mai stato eseguito in produzione, né con la 1.0.0.8 né prima. Questo è il
primo tentativo reale in assoluto. Il problema non è stato introdotto dalla
parametrizzazione: era già lì e fino a oggi nessuno l'aveva incontrato perché
nessuno aveva eseguito nulla.

Va anche detto che con la 1.0.0.8 il problema sarebbe stato invisibile in modo
peggiore: puntando a UAT, i flussi in produzione avrebbero risposto senza
errori, con dati sbagliati.

## Cosa esclude e cosa non esclude l'errore

`BadGateway` immediato su `PersonUsers`, che è un'entità standard, esclude che
si tratti di entità custom mancanti o di permessi su singoli oggetti: la
chiamata non arriva nemmeno a destinazione.

Restano aperte queste ipotesi, da verificare con l'IT RINA:

1. L'URL dell'istanza F&O di produzione non è `rinafo.operations.dynamics.com`.
   In UAT l'host è `rina-uat-clm.sandbox.operations.eu.dynamics.com`, con il
   segmento `.eu.`; è possibile che anche la produzione lo abbia.
2. L'utenza della connection reference, `DYN_365_ADMIN@rinagroup.com`, non
   esiste come utente attivo nell'istanza F&O di produzione, o non ha i ruoli.
3. I servizi OData dell'istanza di produzione non sono raggiungibili dal
   connettore (restrizioni di rete, servizio non esposto).

## Verifica eseguita sugli host (senza autenticazione)

Confronto delle risposte HTTP tra produzione e collaudo, senza credenziali:

| Percorso | `rinafo.operations.dynamics.com` | `rina-uat-clm.sandbox.operations.eu.dynamics.com` |
|---|---|---|
| `/` | 404 | 302 (redirect al login) |
| `/data` | 404 | 401 |
| `/data/PersonUsers?$top=1` | 404 | 401 |
| `/metadata` | 404 | 200 |

Controllo sul DNS: `rinafo.operations.dynamics.com` risolve
(57.153.224.129), mentre nomi inventati sotto lo stesso dominio
(`rinafoprod`, `rinaprod`, `rina`, un nome casuale) danno tutti NXDOMAIN. Il
DNS non è quindi un wildcard: **il nome `rinafo` è registrato davvero**, l'URL
che useremo è quello giusto. Esclusa anche l'ipotesi `.eu.`:
`rinafo.operations.eu.dynamics.com` non esiste.

Il problema è un altro: **a quell'indirizzo non risponde un'applicazione
F&O**. Un'istanza viva risponde 302 sulla radice e 401 su `/data`, come fa
UAT. La produzione risponde 404 ovunque, anche su `/metadata`, che in UAT è
pubblico e restituisce 200. Questo combacia con il `BadGateway` immediato
ricevuto dal connettore.

## RETTIFICA (22/12/2026): l'istanza è attiva

La lettura del 404 come "ambiente non deployato" era **sbagliata**. Il 22/12 è
stato mostrato il browser aperto su
`rinafo.operations.dynamics.com/?cmp=RSPA&mi=SysUserInfoPage`: l'applicazione
F&O di produzione risponde e serve le pagine normalmente, società RSPA.

Il 404 misurato dall'esterno senza credenziali era quindi filtraggio
perimetrale verso chiamanti non autenticati, non assenza dell'applicazione.
La cautela indicata sopra era fondata; la conclusione che ne avevo tratto no.

Resta valido quanto segue, che non dipendeva da quella lettura:

- l'URL `rinafo.operations.dynamics.com` è corretto (DNS non wildcard,
  verificato con nomi di controllo);
- `rinafo.operations.eu.dynamics.com` non esiste, ipotesi `.eu.` esclusa;
- la variabile si risolve a runtime su quell'host.

## Conclusione aggiornata

Il problema non è nel pacchetto 1.0.0.10, non è nei flussi e non è nell'URL.
Con l'istanza attiva e l'indirizzo giusto, il `BadGateway` del connettore
punta all'identità con cui chiama: l'utenza della connection reference,
`DYN_365_ADMIN@rinagroup.com`, molto probabilmente non è abilitata in F&O
produzione.

Da verificare in produzione, in quest'ordine:

1. **Amministrazione sistema → Utenti**: esiste un utente con posta
   elettronica `DYN_365_ADMIN@rinagroup.com`, ed è abilitato? In collaudo
   esiste; se in produzione manca, è questa la causa.
2. **Amministrazione sistema → Impostazione → App Microsoft Entra ID**: se
   l'integrazione passa da un'applicazione registrata invece che da un utente
   nominale, la registrazione deve esserci anche in produzione.
3. Ruoli assegnati: gli stessi che l'utenza ha in collaudo.

Nessuna di queste richiede un nuovo pacchetto né modifiche ai flussi.

### Esito del punto 1 (22/12): l'utenza c'è, ipotesi caduta

Interrogando OData di produzione dalla sessione del browser:

| Campo | Valore |
|---|---|
| UserID | `Admin` |
| Alias | `DYN_365_ADMIN@rinagroup.onmicrosoft.com` |
| Enabled | true |
| AccountType | ClaimsUser |

Il dominio è `onmicrosoft.com`, non `rinagroup.com`: nella connection
reference il valore appariva troncato (`DYN_365_ADMIN@rinagroup.`) e lo avevo
completato con il dominio sbagliato. L'utenza esiste, è l'Admin di sistema ed
è abilitata. **Anche l'ipotesi dell'utenza mancante è quindi da scartare.**

Nota collaterale: OData di produzione risponde correttamente alle query fatte
dal browser autenticato (5547 utenti, filtri server-side regolari). L'endpoint
funziona; è il connettore che non ci arriva.

### Ipotesi ancora in piedi

1. La **connessione** in Power Platform produzione ha un token non valido. La
   spunta verde sulla pagina del flusso indica che la connection reference è
   mappata, non che il token funzioni. Una riautorizzazione della connessione
   è la prova più rapida.
2. Il connettore **non riconosce l'istanza** `rinafo.operations.dynamics.com`
   fra quelle accessibili alla connessione: in questo caso restituisce 502
   subito, che è esattamente il comportamento osservato (errore a 0 secondi,
   non un timeout). Si verifica aprendo il menu a tendina *Instance* di
   un'azione e guardando quali istanze elenca.
3. Restrizioni di rete sull'istanza di produzione (IP safe list, Private Link)
   che bloccano le chiamate in arrivo dal connettore.

L'ordine di verifica suggerito è 2, poi 1, poi 3: il secondo è il più
diagnostico e si legge senza modificare nulla.

### Esito (22/12): è l'ipotesi 1, la connessione

Test dell'agente dal pannello di Copilot Studio in produzione, con l'utenza
di Raffaele. Alla richiesta di consenso per creare una connessione a
*Fin & Ops Apps (Dynamics 365)* con le sue credenziali è stato dato
l'assenso, e il test è proseguito.

Risultato: **funziona**. L'agente ha risposto con il catalogo MMD reale di
RSPA, cinque articoli pertinenti alle licenze software, distinguendo quelli
rilasciati nella società da quelli da richiedere. L'execution summary del
tool riporta *Completed in 11,19s*.

Lo stesso flusso, sulla stessa istanza, con una connessione valida va a buon
fine in undici secondi; con la connection reference `DYN_365_ADMIN` dà
`BadGateway` a 0 secondi. **Il problema è quindi la connection reference**,
non l'ambiente, non l'URL, non l'utenza F&O.

Conseguenza pratica: il pannello di test usa la connessione di chi testa. Un
utente finale che usa l'agente dentro F&O userà invece la connessione
prevista dalla configurazione del tool. Se i tool girano con la connection
reference della soluzione, per l'utente finale il problema resta finché
quella connessione non viene riautorizzata in produzione.

## Accesso all'agente in produzione (22/12)

Verificato in Copilot Studio, pannello Share dell'agente:

- `DYN_365_ADMIN` — Owner, unico utente in elenco;
- *Everyone in organization* — impostato su **"No permissions, unless
  specified"**, non su "End user access".

L'agente quindi **non è condiviso con l'organizzazione**. Questo spiega il
"Non so come aiutarti" che Emanuela Ferrari (utenza `EF005`, abilitata in
F&O) ha ricevuto dal pannello Copilot: non ha accesso all'agente MMD, le
risponde il Copilot di base. Prima di qualunque test con utenti reali va
decisa e impostata la condivisione.

Stato dell'agente: **Published**, 21/12/2026. Risolve la verifica che era
rimasta in sospeso.

## Perché in F&O produzione l'agente non risponde (22/12)

Test dal pannello Copilot di F&O produzione, società RSPA, con l'utenza di
Raffaele: alla domanda "Quale articolo MMD devo usare per acquistare licenze
software?" la risposta è *"I'm sorry, I'm not sure how to help with that. Can
you try rephrasing?"*. In inglese, mentre l'agente MMD risponde in italiano:
è il fallback del Copilot nativo di F&O, non il nostro agente.

### Causa: manca il trigger sull'agente figlio

Confronto della scheda *Agents* dell'agente padre
*Copilot for finance and operations apps* nei due ambienti:

| Agente figlio | Trigger in UAT | Trigger in PROD | Enabled |
|---|---|---|---|
| RINA Procurement & MMD Assistant | **By agent** | *(vuoto, con warning)* | On in entrambi |
| RDA Creation Assistant | **By agent** | *(vuoto, con warning)* | Off in entrambi |

Il valore `By agent` è ciò che autorizza l'orchestratore a invocare il figlio
di propria iniziativa. In produzione non è impostato: il padre riceve la
domanda, non ha un figlio invocabile e ripiega sulla risposta generica. Il
figlio è perfettamente funzionante, come dimostra il test diretto riuscito;
semplicemente nessuno lo chiama.

Questo spiega anche perché Emanuela Ferrari e Raffaele vedono lo stesso
comportamento: l'instradamento è rotto per tutti, non è una questione di
utenze o di permessi.

### Ipotesi scartate lungo il percorso

- **Condivisione dell'agente**: in UAT è identica a PROD, *Everyone in
  organization* su "No permissions, unless specified". Non è la causa.
  Resta comunque da decidere prima di aprire l'agente a utenti reali.
- **Agent status "1 Warning"** in PROD: è solo *"No evaluation has been run on
  this agent"*, categoria Quality. Innocuo.
- **Owner diverso** (Chiara D'Ambrosio in UAT, DYN_365_ADMIN in PROD):
  ininfluente.

### Differenza collaterale sui modelli

L'agente padre usa **GPT Chat Latest (Oct 2026)** in UAT e **Nov 2026** in
produzione. Non è la causa del problema di instradamento, ma è una
divergenza fra i due ambienti da tenere presente: l'orchestratore gira su un
modello diverso da quello su cui è stato messo a punto.

### Come correggere

Impostare il trigger `By agent` sull'agente figlio in produzione. Attenzione:
la scheda *Agents* del padre in PROD mostra l'avviso *"This agent is part of a
managed solution. You can add new agents, but you can't modify existing agents
(unless it's allowed by the publisher)"*. Se la modifica diretta risulta
bloccata, la correzione va fatta in UAT e ridistribuita con un nuovo
pacchetto.

## Scadenza ravvicinata

L'agente usa il modello `GPT Chat Latest (Oct 2026)`, che si ritira **il 23
dicembre 2026**. Oltre quella data Microsoft passa automaticamente a un
modello più recente, con effetti non verificati sul comportamento
dell'agente. In Agent status risulta inoltre **1 Warning**, non ancora
esaminato.

## Agente in produzione

Nello stesso screenshot il pannello Copilot di F&O produzione, alla domanda
"dovrei fare una RDA per delle licenze software, qual è l'articolo che più si
adatta?", risponde "Non so come aiutarti. Puoi provare a riformulare la
domanda?". L'agente quindi è raggiungibile in produzione, ma non porta a casa
la risposta — coerente con gli strumenti che falliscono a monte. Da ricontrollare
una volta sistemata l'utenza del connettore.

## Nota sul pannello "Run flow"

Il pannello di esecuzione manuale ha restituito `BadGateway` dopo circa un
minuto e mezzo, ma era solo il timeout della finestra: la run era ancora in
corso. L'esito vero si legge solo nella run history.
