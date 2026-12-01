# Il flusso può ricavare la società da solo? — verifica del 29/11/2026

Domanda: invece di ricevere `CompanyId` come parametro, il flusso può risalire da solo alla
società su cui l'utente sta lavorando, partendo dalla sola identità?

## Risposta: **no**

E non per un dettaglio implementativo: l'informazione **non esiste** dal lato in cui il flusso
si trova.

## Le prove, in ordine di forza

**1. La prova diretta, sul campo.** Mentre la mia sessione F&O era su **RSSE**, ho interrogato
il profilo utente:

```
/data/SystemUsers?$filter=UserID eq 'C_110912'
  -> Company = "RSPA"
```

L'unico campo società del profilo è `Company`, e vale **RSPA** mentre lavoro su **RSSE**. È la
*preferenza di default*, statica, scritta nel profilo. **Non segue la sessione.** Ed è
esattamente il valore su cui il flusso già ricade col fallback: ricavarlo di nuovo non
cambierebbe niente.

**2. Nessuna entità di sessione.** Ho elencato tutte le entità OData dell'ambiente: **5350**.
Cercando `session`, `currentcompany`, `userinfo`, `usercontext`, `preference` restano solo
`AVAUserInfoes`, `WHSMobileWorkSessions` (sessioni di lavoro di magazzino),
`UserManagementDVUserInfoEntity`, `ManagementDVAppUserInfoes`. **Nessuna espone la società di
sessione del client.**

**3. La documentazione lo dice esplicitamente.** Da *Open Data Protocol (OData)*:

> *"By default, OData returns only data that belongs to the user's default company."*

Il canale che il flusso usa è legato al **default company**, per costruzione.

**4. La funzione che servirebbe esiste, ma non è raggiungibile.** `GETCURRENTCOMPANY()`
restituisce *"the code for the legal entity (company) that a user is currently signed in to"* —
ma è una funzione **Electronic Reporting**, interna all'applicazione, non esposta a un flusso
esterno.

**5. Conferma indipendente sul perché la variabile non c'era nel figlio.** Da *Use application
context with Copilot*: `Global.PA_Copilot_ServerForm_UserContext` è una delle *"default
contextual variables"*, descritte come *"base components of the **Copilot in Finance and
Operation** chatbot"*, e *"automatically set for the user's Copilot session"*.

Cioè: quella variabile **appartiene al sidecar**, non all'ambiente Copilot Studio in generale.
La documentazione conferma per altra via quello che il validatore Power Fx mi aveva già detto
rifiutando la formula nell'agente figlio.

## Il motivo di fondo

La società di sessione è **stato del client F&O** — è il `?cmp=` nell'URL del browser
dell'utente. Quando un flusso chiama Dynamics apre una **connessione server separata**, che non
ha alcun legame con quella finestra del browser. Non c'è niente da "ricavare": per quella
connessione l'informazione non è mai esistita.

L'unico ponte fra le due cose è il sidecar, che gira dentro il client e per questo *sa* su che
società sta l'utente. **Chi non passa dal sidecar quell'informazione non ce l'ha, punto.**

**La quarta strada è chiusa.**

## Però: una quinta strada, trovata durante questa verifica

Nel sidecar, scheda **Agents** → `RINA Procurement & MMD Assistant`, ci sono le **Instructions**
che il padre dà al figlio quando gli delega. Dicono testualmente:

> *"You receive:*
> *• **scopedRequest**: the exact request delegated by the parent agent;*
> *• **UserLanguage**: supporting language context.*
> *Treat scopedRequest as authoritative for the current invocation."*

**Esiste già un canale con cui il padre passa contesto al figlio, e lo si sta già usando per la
lingua.** Lo stesso canale può trasportare la società: aggiungere un terzo elemento — per
esempio `UserCompany` — e istruire il figlio a inoltrarlo ai propri tool.

Il vantaggio è il costo: si tocca un campo di testo, non l'architettura.

**Due cose da verificare prima di considerarla praticabile**, e nessuna delle due l'ho provata:

1. **Se nelle Instructions si possano interpolare variabili**, cioè se scrivendoci
   `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` il valore venga risolto o resti testo
   letterale. Se resta letterale, la strada è morta; se il padre compone il prompt da sé
   leggendo la propria variabile, funziona.
2. **Se il figlio sappia poi passare quel valore al tool**: l'input `CompanyId` dovrebbe
   tornare su *Dynamically fill with AI*, modalità che il 28/11 ha dato problemi (il modello
   chiedeva la società all'utente invece di rispondere). Stavolta però il valore sarebbe
   **presente nel prompt**, non da inventare — che è una condizione diversa, e la ragione per
   cui vale la pena riprovare.

Resta il fatto, indipendente da tutto questo, che `UserLanguage` viaggia già su questo canale e
funziona: è la prova che il meccanismo regge.

## Quadro aggiornato delle strade

| # | Strada | Stato |
|---|---|---|
| 1 | Spegnere i tool degli agenti figli | **Fallita** — la catena si rompe, il flusso non viene più invocato |
| 2 | `CompanyId` da contesto nel tool del figlio | **Impossibile** — la variabile non esiste nel figlio, Power Fx la rifiuta |
| 3 | Portare le regole di business nel sidecar | Non provata, **intervento di sostanza** |
| 4 | Far ricavare la società al flusso | **Impossibile** — l'informazione non esiste lato server |
| 5 | Passarla nelle Instructions padre→figlio | **Da provare**, bassa spesa, due incognite |

La 5 va tentata prima della 3: costa un pomeriggio invece di una riscrittura, e se funziona
risolve il difetto su tutti i percorsi che passano dal figlio. Se non funziona, resta la 3,
che a quel punto sarebbe l'unica — e con un argomento in più per sostenerla davanti al cliente.

## Addendum 29/11 pomeriggio: la sesta strada, costruita

Durante la verifica e' emersa una sesta strada, diversa dalle altre perche' non dipende
dal contesto di sistema: **chiedere la societa' all'utente e tenerla in una variabile** dell'agente
custom. L'ho costruita in UAT, **senza pubblicarla**.

### Cosa ho trovato prima di toccare

- Nell'agente custom esisteva gia' un topic **`Agent Inputs`** con trigger `Activity`, contenente
  **solo il nodo Trigger**: uno scheletro mai riempito.
- **Tutti e cinque** i topic custom (`A presto`, `Agent Inputs`, `Grazie`, `Ricomincia`, `Salve`)
  erano **spenti**.
- L'elenco delle **variabili custom era vuoto**: la strada non era mai stata tentata da li'.

### Cosa ho configurato

Topic `Agent Inputs`, ora **acceso**, struttura:

```
Trigger: A message is received
  └─ Condition
       ├─ Global.UserCompany is Blank  ──► Question
       └─ All other conditions         ──► End current topic
```

- **Question**: *"Per rispondere con i dati corretti ho bisogno di sapere su quale societa'
  stai lavorando. Indica il codice societa' (per esempio RSPA, RSSE, PATR): lo trovi in alto
  nella pagina di Finance and Operations."*
- Identify: **User's entire response** (testo libero: le societa' sono troppe per una lista chiusa).
- Risposta salvata in **`Global.UserCompany`** (string), ambito **Global (any topic can access)**.
  Lasciate disattivate: *Allow to carry between sessions*, *External sources can set value*,
  *External sources can receive value*.
- Il ramo alternativo termina con **End current topic**, cosi' la domanda **non si ripete** a ogni
  messaggio: il trigger `Activity` scatta sempre, ma il topic si chiude subito se la variabile
  e' gia' valorizzata.

Topic salvato, **Enabled = On**, colonna **Errors vuota**.

### Cosa manca

1. **Collegare `Global.UserCompany` all'input `CompanyId`** del tool `RINA - Search Items`
   (Custom value). E' il passo che da' senso a tutto il resto: finche' non c'e', la domanda si pone
   ma la risposta non alimenta nulla.
2. **Pubblicare l'agente**: senza pubblicazione la modifica non arriva in F&O. Non l'ho fatto.
3. **Provarla**: il pannello Test di Copilot Studio non riceve input nella finestra attuale del
   browser (il campo accetta il testo, l'invio non produce nulla). Il test va fatto in F&O,
   dopo la pubblicazione.

### Il limite di merito, che resta

La societa' dichiarata dall'utente **puo' non corrispondere a quella di sessione**. Oggi il difetto
e' "l'agente usa RSPA senza dirlo"; cosi' diventerebbe "l'agente usa quello che l'utente ha
digitato". Il flusso **non puo' validare** la dichiarazione contro la sessione, per lo stesso
motivo per cui non puo' ricavarla. Per questo la 6 ha senso **insieme alla 5**, non al suo posto:
la societa' viaggia nelle Instructions padre→figlio, e la domanda resta solo come ripiego quando
il valore non arriva. In quella configurazione sparisce il caso peggiore — rispondere con la
societa' sbagliata **senza segnalarlo**.

### Punto di ripristino

Stato iniziale: topic `Agent Inputs` **spento**, contenente il **solo nodo Trigger**, nessuna
variabile custom nell'agente. Per tornarci: rimuovere Condition, Question ed End current topic,
rimettere il toggle su Off, salvare.

---

## Addendum 2 — 29/11 tardo pomeriggio: trovata la causa vera, e corretta

**Quanto scritto nell'Addendum 1 partiva da un presupposto sbagliato.** Non serviva chiedere la
societa' all'utente: **il padre la manda gia' al figlio.**

### La prova

Sidecar → scheda **Agents** → `RINA Procurement & MMD Assistant` → sezione **Inputs**
(non la vedevo prima: la finestra del browser era troppo stretta e la voce di menu era nascosta):

| Input | Fill using | Value |
|---|---|---|
| CurrentUserRequest | Custom value | `Activity.Text` |
| UserLanguage | Dynamically fill with AI | |
| **CompanyId** | **Custom value** | **`Global.PA_Copilot_ServerForm_UserContext.dataAreaId`** |

La descrizione di quell'input, testuale:

> *"The legal entity (dataAreaId) of the Dynamics 365 F&O session the user is currently signed
> in to, for example RSSE. Pass it to the item search tool so that results match the company the
> user is actually working in. **Never ask the user for it.**"*

### Dove si rompeva la catena

Aprendo la **code view** del tool `RINA - Search Items` del figlio si vede la definizione:

```yaml
kind: TaskDialog
inputs:
  - kind: ManualTaskInput
    propertyName: text_1
    value: =System.User.PrincipalName
```

**Un solo input: l'email.** La societa' non era dichiarata — non "vuota e quindi in fallback":
**assente**. Ecco perche' il percorso custom manda due campi al flusso invece di tre.

E nel figlio le **variabili globali erano zero**: il `CompanyId` che il padre spediva non aveva
nulla che lo raccogliesse. **Arrivava e cadeva nel vuoto.**

### La correzione applicata

1. Nel figlio, variabile **`Global.CompanyId`** (string), ambito Global, **"External sources can
   set value" attivo** — il nome deve coincidere con quello dell'input del padre.
2. Nel tool `RINA - Search Items`, via code view:

```yaml
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.CompanyId
```

3. Agente figlio **pubblicato** alle 16:29 del 29/11.

Il topic `Agent Inputs` resta acceso con la domanda, ma ora e' solo **ripiego**: la condizione
`IsBlank(Global.CompanyId)` fa terminare subito il topic quando il valore arriva dal padre.

### Tentativo fallito, per memoria

Mettere direttamente nel tool del figlio
`value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId` **non funziona nemmeno dalla code
view**: *"This tool has (2) errors"*. Terza conferma che quella variabile vive solo nel sidecar.
Non serve piu' tentarla: il valore passa dall'input della relazione, non dalla variabile.

### Da verificare

- **Test in F&O** cambiando societa': la prova decisiva e' che su RSSE le risposte cambino
  rispetto a RSPA. Non ancora fatto.
- Gli **altri quattro tool** del figlio (Check Vendor, Get Category Accounts, Get Item Accounting
  Types, Item Purchase History) hanno quasi certamente lo stesso difetto: input societa' non
  dichiarato. Da controllare uno per uno in code view.
- Il percorso **RDA Creation Assistant** resta scoperto: e' un altro agente, con i suoi input.

## Addendum 3 — 29/11 sera: il test in F&O. La correzione non e' confermata

Test con utenza `C_110912@rina.org`, pannello Copilot nativo, cinque invocazioni di
`RINA - Search Items` fra le 18:28 e le 18:40, alternando RSSE e RSPA.

| # | Ora | Societa' | Campi nel body del trigger | Nota |
|---|---|---|---|---|
| 1 | 18:28 | RSSE | `text`, `text_1`, **`text_2: "RSSE"`** | prima invocazione dopo il login |
| 2 | 18:32 | RSPA | `text`, `text_1` | |
| 3 | 18:32 | RSPA | `text`, `text_1` | |
| 4 | 18:35 | RSPA | `text`, `text_1` | |
| 5 | 18:38 | RSSE | `text`, `text_1` | |
| 6 | 18:40 | RSSE | `text`, `text_1` | dopo "Inizia di nuovo" (conversazione pulita) |

**Una sola invocazione su sei porta la societa', ed e' la prima — quella che passa dal
sidecar.** Tutte le altre arrivano con due campi, cioe' il tool del figlio con
`Global.CompanyId` **vuota**: quando il valore e' vuoto l'input non viene nemmeno incluso
nella chiamata.

Quindi: **la modifica al tool del figlio e' corretta ma inerte.** Il collegamento
`text_2 = Global.CompanyId` funziona; e' `Global.CompanyId` a non ricevere mai niente.

### Un marcatore nuovo, e perche' non basta

Negli header del trigger c'e' `x-ms-client-keywords`, che porta
`CdsBotId:679d8694-1250-4780-946e-6db1c2109ae1` — **identico in tutte le invocazioni**,
comprese quelle a due campi. Identifica il bot di canale (il sidecar, unico a parlare
directline con F&O), non l'agente che esegue il tool. Non discrimina il percorso: per
quello resta valido solo il conteggio dei campi.

### La deduzione che ne segue

Il topic `Agent Inputs` del figlio ha una condizione `IsBlank(Global.CompanyId)` che, se il
valore mancasse, farebbe **la domanda all'utente**. La domanda non e' mai comparsa. Due
spiegazioni possibili, e solo una regge:

- `Global.CompanyId` e' popolata → falso, altrimenti `text_2` ci sarebbe;
- **il topic non si attiva affatto.** Il suo trigger e' *A message is received*, e un agente
  figlio invocato come tool non riceve un messaggio: riceve una chiamata.

Ne segue che l'input `CompanyId` dichiarato nella relazione padre→figlio **atterra da
qualche altra parte**, non su una variabile globale omonima del figlio. Dove, e' la domanda
da sciogliere: e' li' che si chiude o non si chiude il difetto.

### Quello che il test ha comunque stabilito

- Il percorso **sidecar** passa la societa' correttamente: su RSSE ha risposto con articoli
  (`PS201016.0001`, `PS201018.0001`, `PS201025.0001`, `PS201035.0001`) che OData conferma
  **rilasciati in rsse**. Nessuna informazione falsa in quella risposta.
- Su RSPA le risposte restano corrette **per coincidenza**: il fallback e' la societa' di
  default dell'utente, che e' proprio RSPA.
- Il difetto quindi non e' chiuso, ma e' circoscritto meglio di stamattina: non e'
  l'instradamento a essere imprevedibile, e' il figlio che non riceve il contesto.

## Addendum 4 — 29/11 sera: trovata la copia che gira davvero

Cercando dove il figlio dichiari i suoi input e' emerso che **l'agente che risponde in F&O non
e' l'agente standalone su cui ho lavorato oggi**.

### Il sidecar contiene una copia propria del figlio

In `.../bots/679d8694.../agents/b4a1f29d-.../details` non c'e' un rimando all'agente
`dfd051a3`: c'e' una **copia incorporata** con Details, Instructions, Knowledge, **Tools**,
Inputs e Outputs tutti suoi. Due prove che e' una copia e non un riferimento:

- le **istruzioni sono diverse**. Lo standalone dice *"You receive: Task, GlobalLegalEntity,
  UserLanguage"*; la copia dentro il sidecar parla di *"scopedRequest: the exact request
  delegated by the parent agent"*;
- i **tool sono diversi**. Lo standalone ne ha sei (fra cui `RINA - Check Vendor`,
  `RINA - Get Category Accounts`, `RINA - Item Purchase History`); la copia ne ha quattro:
  `MCP Dynamics 365 ERP Procurement & MMD`, `RINA - Category Ledger Accounts`,
  `RINA - Get Item Accounting Types`, `RINA - Search Items`.

### Il difetto, finalmente senza ambiguita'

Il `RINA - Search Items` della copia (`actions/d635bcb0-2ff7-41d5-a412-89fc724683ab`)
dichiara **due soli input**:

| Input | Fill using | Value |
|---|---|---|
| Keywords * | Dynamically fill with AI | |
| UserEmail * | Custom value | `User.PrincipalName` |

**Nessun CompanyId.** Sono esattamente i due campi `text` e `text_1` che compaiono in tutti i
body a due campi. Non e' un valore che si perde per strada: e' un parametro che **il tool non
espone**.

E lo espone cosi' mentre, nella stessa pagina, le istruzioni dell'agente ordinano:
*"Always pass GlobalLegalEntity as the CompanyId input when calling the item search tool"*, e
il padre gli passa diligentemente `CompanyId = Global.PA_Copilot_ServerForm_UserContext.dataAreaId`.
**Al modello viene comandato di passare un input che non esiste.** Nessuna istruzione puo'
rimediare a una firma che non ha quel campo.

### Quattro copie dello stesso tool, piu' una fuori

La scheda Tools del sidecar elenca 15 tool, con una colonna **"Available to"** che dice a
quale agente ciascuno appartiene. `RINA - Search Items` compare **quattro volte**:

| # | Available to | Stato |
|---|---|---|
| 1 | Copilot for finance and operations apps | On |
| 2 | RDA Creation Assistant | On |
| 3 | Copilot for finance and operations apps | **Off** |
| 4 | RINA Procurement & MMD Assistant (`d635bcb0`) | On |

Piu' la quinta: quella dell'agente standalone `dfd051a3` (`0551a81a`), **l'unica che ho
corretto**. Da qui il risultato del test: la mia modifica e' in un tool che il runtime non
usa.

Il marcatore dei campi si legge ora senza congetture:
- **3 campi** = copia #1, il tool del sidecar, che dichiara anche `CompanyId`;
- **2 campi** = copia #4, quella del figlio dentro il sidecar, che non lo dichiara;
- **1 campo** = la copia di RDA Creation Assistant.

L'invocazione delle 18:28 era la #1. Tutte le altre, la #4.

### Dove si corregge, e l'ostacolo

La correzione e' chiara: aggiungere l'input `CompanyId` al tool `d635bcb0` e valorizzarlo con
l'input che il padre gia' passa. Due avvertenze prima di farlo:

- il sidecar e' **parte di una soluzione managed**. L'avviso in cima alla scheda Tools dice:
  *"You can add new tools, but you can't modify existing tools (unless it's allowed by the
  publisher)"*. Se l'aggiunta di un input conti come modifica vietata si vede solo provando;
- il pulsante **Publish del sidecar risulta disabilitato**. Anche riuscendo a salvare,
  resta da capire come la modifica diventi effettiva.

Gli stessi due punti valgono per gli altri tre tool della copia, che hanno quasi certamente la
stessa firma incompleta.

**Nessuna modifica al sidecar e' stata fatta: la decisione se toccare un componente managed
del cliente spetta a chi governa l'ambiente.**

## Addendum 5 — 30/11 mattina: l'input aggiunto al tool del sidecar

### La modifica e' passata

Al tool `RINA - Search Items` della copia dentro il sidecar
(`agents/b4a1f29d-.../actions/d635bcb0-2ff7-41d5-a412-89fc724683ab`) ho aggiunto, da code
view, un terzo input:

```yaml
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
```

**Esito: "The tool was saved."** Due cose che il salvataggio dimostra:

- la **soluzione managed non blocca l'aggiunta di un input** a un tool esistente. L'avviso
  *"you can't modify existing tools"* non si e' tradotto in un rifiuto;
- **`Global.PA_Copilot_ServerForm_UserContext.dataAreaId` si risolve nel sidecar.** Nessun
  errore di validazione, al contrario di quanto succedeva nell'agente standalone. La
  diagnosi dell'Addendum 2 e' confermata dal lato opposto.

Definizione originale, per il ripristino (il tool aveva **quattro** output, non cinque come
lo standalone: manca `otherlegalentities`):

```yaml
kind: TaskDialog
inputs:
  - kind: AutomaticTaskInput
    propertyName: text
    description: "Item code (e.g. ME301002.0001) or 2 to 6 short keywords..."

  - kind: ManualTaskInput
    propertyName: text_1
    value: =System.User.PrincipalName

modelDescription: "Searches RINA released items (materials and services)..."
outputs:
  - propertyName: itemcount
  - propertyName: items
  - propertyName: company
  - propertyName: categories
action:
  kind: InvokeFlowTaskAction
  flowId: f9875f51-7db3-f111-aaac-70a8a537aa21
  ...
```

### Il test non e' concludente

Tre invocazioni dopo la modifica, **senza pubblicare il sidecar**:

| Ora | Societa' | Campi | Risposta |
|---|---|---|---|
| 10:00 | RSSE | **3, `text_2: "RSSE"`** | *"i risultati disponibili in RSSE"*, cinque articoli PS2010xx, tutti confermati rilasciati in rsse da OData |
| 10:05 | RSPA | 2 | conversazione appesa |
| 10:08 | RSSE | 2 | risposta corretta ma senza contesto societa' |

**Sulla stessa societa', a otto minuti di distanza, due comportamenti diversi.** Il run a tre
campi puo' ancora essere la copia #1 — il tool del sidecar, che `text_2` lo dichiarava gia'
da prima — e non quello che ho modificato. Il conteggio dei campi, unico marcatore
disponibile, non distingue i due casi quando entrambi ne hanno tre.

### Perche' con ogni probabilita' non basta salvare

Il sidecar ha un pulsante **Publish attivo**, e l'ultima pubblicazione risale al 29/11. Una
modifica salvata e' una bozza: **il runtime continua a servire la versione pubblicata.** E'
la stessa ragione per cui ieri ho dovuto pubblicare l'agente standalone perche' le sue
modifiche contassero.

Finche' il sidecar non viene pubblicato, il test non puo' dire nulla: misura la versione
vecchia. **La pubblicazione di un componente managed del cliente non la faccio di mia
iniziativa.**

## Addendum 6 — 30/11: cosa entrerebbe in una pubblicazione del sidecar

Censimento dei componenti del sidecar con la data di ultima modifica, per sapere cosa
verrebbe pubblicato oltre alla mia aggiunta. Ultima pubblicazione dichiarata: **11/29/2026**
(l'ora non e' esposta).

### Tool con modifiche recenti — tutti attribuiti a `C_110912`

| Tool | Available to | Ultima modifica |
|---|---|---|
| **RINA - Search Items** | RINA Procurement & MMD Assistant | **14 ore fa — l'aggiunta di `CompanyId`** |
| RINA - Category Ledger Accounts | RINA Procurement & MMD Assistant | 22 ore fa |
| RINA - Get Item Accounting Types | RINA Procurement & MMD Assistant | 22 ore fa |
| RINA - Check Vendor | Copilot for finance and operations apps | 1 giorno fa |
| RINA - Get Category Accounts | Copilot for finance and operations apps | 1 giorno fa |
| RINA - Get Item Accounting Types | Copilot for finance and operations apps | 1 giorno fa |
| RINA - Item Purchase History | Copilot for finance and operations apps | 1 giorno fa |
| RINA - Search Items | Copilot for finance and operations apps | 1 giorno fa |

Le voci a 22 ore e 1 giorno coincidono con lo **spegnimento dei tool custom delle 11:34** e
il **ripristino delle 12:05** del 29/11: accensioni e spegnimenti gia' riportati allo stato
di partenza, il cui contenuto e' quindi noto e neutro.

### Il resto non e' stato toccato

| Area | Componente piu' recente |
|---|---|
| Topics (22 custom + 9 system) | 1 mese fa |
| Agents (RDA Creation Assistant, RINA Procurement & MMD Assistant) | 12 giorni fa |
| Knowledge | nessuna fonte a livello sidecar |

**Nessun componente modificato di recente da altri.** Le voci di Chiara DAMBROSIO risalgono
a 2-3 mesi fa, ben prima dell'ultima pubblicazione.

### L'incertezza che resta

La data di pubblicazione non espone l'ora, quindi **non si puo' stabilire se le modifiche del
29/11 fra le 11:34 e le 12:05 siano gia' pubblicate o ancora in bozza**. Non cambia la
sostanza: in entrambi i casi si tratta di stati On/Off gia' verificati identici all'originale.

In pratica, pubblicare il sidecar significherebbe mandare in produzione **l'aggiunta
dell'input `CompanyId`** e, al piu', **toggle gia' riportati al loro valore iniziale**.
Nessuna modifica di terzi, nessuna modifica a topic, istruzioni o knowledge.

## Addendum 7 — 30/11: pubblicato, e il difetto e' chiuso

Sidecar pubblicato (senza spuntare *Force newest version*, che avrebbe interrotto le
conversazioni attive su canali persistenti). Esito: **Published 11/30/2026**.

### La prova simmetrica

Stessa domanda — *"Cerco articoli per servizi di ispezione"* — nelle due societa':

| Societa' | `text_2` nel body | Risposta |
|---|---|---|
| **RSSE** | **`"RSSE"`** | *"questi articoli attivi"*: `PS101002.0033`, `PS103001.0001`, `PS103003.0001`, `PS103004.0001`, `PS103005.0001`, `PS103006.0001`, `PS103007.0001`… |
| **RSPA** | **`"RSPA"`** | **gli stessi identici articoli**, ciascuno marcato *"non rilasciato nella tua societa'"* |

Riscontro OData: nessuno di quegli articoli e' rilasciato in **rspa**; tutti lo sono in
**rsse**. In piu' `PS101002.0033` esiste **solo in patr, rsse, rtur** — la lista non e'
generica, e' davvero costruita sulla societa' di sessione.

**Due risposte opposte alla stessa domanda, entrambe corrette.** E' esattamente il
comportamento che mancava.

`text_2: "RSPA"` non era **mai** comparso prima della pubblicazione, in nessuna delle quattro
prove su quella societa'. Il confronto prima/dopo e' netto:

| | RSSE | RSPA |
|---|---|---|
| Prima della pubblicazione | 1 volta su 6 | **mai** |
| Dopo | si' | **si'** |

### Cosa ha chiuso il difetto

Tre condizioni insieme, nessuna sufficiente da sola:

1. l'input `CompanyId` **dichiarato** nel tool `d635bcb0` della copia dentro il sidecar — la
   firma che prima non lo prevedeva;
2. valorizzato con `=Global.PA_Copilot_ServerForm_UserContext.dataAreaId`, che **nel sidecar
   si risolve** (nell'agente standalone no);
3. la **pubblicazione del sidecar**: salvare non basta, il runtime serve la versione
   pubblicata.

Il punto 3 spiega anche perche' il test di stamattina, prima di pubblicare, dava risultati
altalenanti: misurava la versione vecchia.

### Resta aperto

- Gli **altri tre tool** della copia (`MCP Dynamics 365 ERP Procurement & MMD`,
  `RINA - Category Ledger Accounts`, `RINA - Get Item Accounting Types`) vanno verificati uno
  per uno: hanno quasi certamente la stessa firma incompleta.
- Il percorso **RDA Creation Assistant**, con i suoi tool a un campo solo.
- La correzione fatta ieri all'agente **standalone** `dfd051a3` resta inerte: quell'agente
  non e' nel giro. Va deciso se lasciarla, rimuoverla o allinearla.

## Addendum 8 — 30/11: gli altri tre tool della copia

Verificati uno per uno. **Il difetto non si ripete allo stesso modo: negli altri casi il
collo di bottiglia non e' il tool, e' il flusso.**

### Il quadro

| Tool della copia | Flusso | Campi accettati dal trigger | Societa'? |
|---|---|---|---|
| RINA - Search Items | `f9875f51` RINA - Search Items | `text`, `text_1`, **`text_2`** | **si' — corretto oggi** |
| RINA - Category Ledger Accounts | `7fc8cecc` RINA - Get Category Accounts | `text` (CategoryOrItem), `text_1` (UserEmail) | **no** |
| RINA - Get Item Accounting Types | `d3be1245` | **`text` soltanto** (ItemNumber) | **no** |
| MCP Dynamics 365 ERP Procurement & MMD | server MCP | — | **tool spento (Off)** |

Gli schemi vengono dalla scheda *Code view* del trigger nel dettaglio di un run: mostra la
definizione, non solo cosa e' stato passato, quindi dice davvero cosa il flusso **accetta**.

### Perche' su Search Items e' bastato toccare il tool

Il suo trigger dichiarava gia' il terzo campo, con tanto di descrizione:

> *"Legal entity (dataAreaId) of the F&O session the user is currently signed in to. Filled
> automatically by the agent, never ask the user. **Leave empty to fall back to the user
> default company.**"*

Il flusso aspettava la societa' da sempre. Mancava solo chi gliela passasse — ed era il tool,
che non la dichiarava. Da qui anche il fallback osservato nei test di ieri: non un
ripiego dell'orchestratore, ma un comportamento scritto nel flusso.

### Perche' sugli altri due non basta

I loro trigger **non hanno un campo per la societa'**. Aggiungere l'input al tool non
servirebbe a nulla: non c'e' niente che lo riceva. Serve intervenire **sul flusso** —
aggiungere il parametro al trigger e usarlo nelle query — e poi, solo dopo, dichiararlo nel
tool. E' lavoro di sviluppo sul flusso, non configurazione dell'agente.

Che a questi due la societa' serva davvero e' molto probabile ma **non l'ho verificato
dentro la logica dei flussi**:
- `Get Category Accounts` restituisce un output `company`, quindi una societa' la determina
  gia' per conto suo — verosimilmente dalla default dell'utente ricavata dall'email. I conti
  contabili in F&O sono per legal entity.
- `Get Item Accounting Types` riceve **solo il codice articolo**: niente email, niente
  societa'. Non ha alcun modo di sapere in quale legal entity sta lavorando l'utente.

### Correzione a un marcatore precedente

Il marcatore *"1 campo = RDA Creation Assistant"* annotato il 29/11 **e' sbagliato**: il
flusso `Get Item Accounting Types` accetta un solo campo per costruzione, quindi un body a
un campo puo' venire da li' e non dal percorso RDA. Il conteggio dei campi dice qualcosa
**sul flusso chiamato**, non sull'agente chiamante.

## Addendum 9 — 30/11: dentro Get Category Accounts

Letto azione per azione dalla *Code view* del dettaglio di un run (sola lettura, nessuna
modifica al flusso).

### La catena

| Azione | Tabella | Filtro | Societa'? |
|---|---|---|---|
| Lista utente | `PersonUsers` | `UserEmail eq <text_1>`, top 1 | — |
| **Lista system user** | `SystemUsers` | `UserID eq <UserId>`, top 1 | **qui nasce la societa'** |
| Lista assegnazione | `ProductCategoryAssignments` | gerarchia `RINA` + `ProductNumber eq <text>` | no |
| Lista categoria nome / Compose categoria | — | — | no |
| **Lista matrice** | `AVACategoryLedgerMatrixEntity` | **`EcoResCategoryId eq <cat> and (LegalEntity eq 'ALL' or LegalEntity eq <Company>)`** | **qui viene usata** |
| Lista tipi | `AccountingTypeConfigs` | nessun filtro (tabella di configurazione globale) | no |
| Filtra tipi / Seleziona tipi conti / Seleziona conti | — | — | no |
| Lista conti | `MainAccounts` | solo i conti usciti dalla matrice | no (ereditato) |
| Rispondi all'agente | — | — | — |

### Come ricava la societa', in una riga

Dall'**email** risale all'utente in `PersonUsers`, da li' al record in `SystemUsers`, e ne
prende il campo **`Company`**: la **societa' di default dell'utente**, non quella della
sessione F&O. Per `C_110912` quel campo vale **RSPA**, come gia' misurato via OData il 29/11.

L'espressione esatta, dentro il filtro di `Lista matrice`:

```
toUpper(string(first(outputs('Lista_system_user')?['body/value'])?['Company']))
```

**C'e' un solo punto da cambiare.** La societa' entra una volta sola in tutto il flusso. Le
altre azioni o non la usano o la ereditano dalla matrice.

### La modifica che servirebbe

Due passi, entrambi contenuti:

1. aggiungere `text_2` allo schema del trigger, con la stessa descrizione gia' usata in
   `Search Items` (*"Legal entity (dataAreaId)... Leave empty to fall back to the user
   default company"*), cosi' i due flussi restano coerenti;
2. in `Lista matrice`, sostituire l'espressione sopra con una che preferisca il parametro e
   tenga il default come ripiego, per esempio:

```
toUpper(coalesce(trim(string(triggerBody()?['text_2'])), string(first(outputs('Lista_system_user')?['body/value'])?['Company'])))
```

Poi, come per `Search Items`, dichiarare l'input `CompanyId` nel tool della copia e
ripubblicare il sidecar.

Il fallback resta, quindi chi non passa la societa' continua a funzionare come prima:
la modifica e' **additiva** e non rompe i chiamanti esistenti.

### Nota su Get Item Accounting Types

Quel flusso riceve **solo `text` (ItemNumber)**: non ha nemmeno l'email, quindi non puo'
risalire ad alcuna societa'. Li' l'intervento e' piu' ampio — vanno aggiunti sia il
parametro sia la logica — e prima va stabilito se i tipi di contabilizzazione che
restituisce siano effettivamente per legal entity. **Non verificato.**

## Addendum 10 — 30/11: tentativo di modifica a Get Category Accounts, non riuscito

**Il flusso e' rimasto come prima. Nessuna modifica salvata, nessun danno.** Verificato a
posteriori: il filtro di `Lista matrice` e' quello originale.

### Cosa ha funzionato

Nel trigger ho aggiunto il terzo parametro, e la UI l'ha accettato senza riserve:

| Input | Titolo | Stato |
|---|---|---|
| `text_2` | **CompanyId** | reso **facoltativo** |

Descrizione impostata, identica a quella di `Search Items`. Il passaggio per renderlo
facoltativo (menu `...` → *Make the field optional*) e' necessario: di default un parametro
nuovo finisce fra i `required`, e cosi' avrebbe **rotto i chiamanti** che oggi passano due
campi soli. Dopo la modifica `required` conteneva di nuovo solo `text` e `text_1`.

### Dove si e' fermato

L'**editor di espressioni rifiuta qualunque espressione**. Tre tentativi con la formula
corretta, tutti respinti in silenzio: il pulsante *Update* non applicava nulla e la code
view continuava a mostrare il filtro originale.

Il quarto tentativo ha finalmente mostrato il messaggio: *"This expression has a problem.
You can fix it manually or with Copilot."*

Prima diagnosi: il `coalesce(triggerBody()?['text_2'],'')` — dentro un `concat` che usa
apici raddoppiati come escape, la stringa vuota `''` puo' confondere il parser. Riscritta
senza `coalesce`:

```
concat('EcoResCategoryId eq ', string(outputs('Compose_categoria')), ' and (LegalEntity eq ''ALL'' or LegalEntity eq ''', toUpper(if(empty(trim(string(triggerBody()?['text_2']))), string(first(outputs('Lista_system_user')?['body/value'])?['Company']), trim(string(triggerBody()?['text_2'])))), ''')')
```

L'avviso e' sparito, ma *Add* **ha comunque lasciato il campo vuoto**.

**La prova che chiude la questione**: ho inserito `concat('a','b')` — un'espressione
banalmente corretta — e l'editor ha dato **lo stesso errore**. Quindi non e' la formula: e'
l'editor di espressioni che in questa sessione non accetta input.

Tentato anche il passaggio al designer classico (toggle *New designer*): il toggle non
commuta.

### Stato lasciato

Uscito dall'editor scartando le modifiche non salvate. Il flusso pubblicato e' integro e il
backup dello stato originale resta in `backup/20261130_get_category_accounts_PRIMA.md`.

### Come riprendere

La modifica e' definita in ogni dettaglio e si fa in pochi minuti quando l'editor risponde:

1. trigger → *Add an input* → **Text**, nome `CompanyId`, descrizione come sopra,
   `...` → **Make the field optional**;
2. `Lista matrice` → Filter Query → sostituire l'espressione con quella riportata sopra;
3. **Publish** del flusso;
4. nel tool `RINA - Category Ledger Accounts` della copia dentro il sidecar, aggiungere da
   code view `text_2: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId`;
5. **Publish** del sidecar;
6. verifica: stessa domanda su RSSE e RSPA, confrontando i conti restituiti.

---

## Addendum 11 — 30/11/2026: la correzione e' applicata. Cosa bloccava davvero

L'Addendum 10 concludeva "e' l'editor di espressioni che non accetta input". **Era una
diagnosi incompleta**, e oggi la correzione e' andata in porto.

### Cosa succede davvero nell'editor di espressioni

Tre fatti, misurati uno per uno:

1. **Il validatore produce falsi positivi.** Ho incollato nel campo l'espressione
   **originale** — quella che oggi gira in produzione — e l'editor ha risposto
   *"This expression has a problem"*. Un'espressione dimostrabilmente valida.
   Quindi l'avviso, da solo, non dice nulla.
2. **Modificare un token gia' presente non committa mai.** In modalita' *Update* (chip
   esistente) il popup si chiude ma il valore resta quello di prima — verificato in code
   view dopo ogni tentativo. In modalita' *Add* (campo vuoto) il valore viene scritto.
   Ieri ho lavorato sempre in *Update*: di qui l'impressione che "niente funzioni".
3. **Oltre una certa complessita' l'inserimento fallisce comunque.** `concat('a','b')` e
   `if(empty(trim('a')),'b','c')` passano; l'espressione finale a sei livelli di
   annidamento no — e nemmeno un singolo token dinamico scelto dal picker.

### La via che funziona: scrivere il riferimento come testo nel campo

Il campo accetta testo normale, e un `@{...}` digitato a mano **viene registrato come
riferimento, non escapato**. Aggira per intero l'editor di espressioni.

Verificato con una Compose di prova: digitando `@{triggerBody()?['text_2']}` la code view
mostra `"inputs": "@{triggerBody()?['text_2']}"`. La Compose di prova e' stata poi
eliminata; la catena del flusso e' quella di sempre.

### Cosa e' stato applicato

**Trigger** — nuovo input `text_2`, titolo `CompanyId`, con la descrizione concordata.
Reso facoltativo con `...` → *Make the field optional*: verificato in code view che
`required` resti `["text","text_1"]`, cosi' i chiamanti a due campi non si rompono.

**`Lista matrice`** — Filter Query, scritto come testo invece che come espressione:

```
EcoResCategoryId eq @{outputs('Compose_categoria')} and (LegalEntity eq 'ALL' or LegalEntity eq '@{toUpper(if(empty(triggerBody()?['text_2']), first(outputs('Lista_system_user')?['body/value'])?['Company'], triggerBody()?['text_2']))}')
```

Equivale all'originale quando `text_2` e' vuoto: stesso filtro, stessa societa' di default.
La forma interpolata evita gli apici raddoppiati dell'originale ed e' piu' leggibile.

**Pubblicazioni** — flusso `RINA - Get Category Accounts` pubblicato; nel tool
`RINA - Category Ledger Accounts` della copia dentro il sidecar aggiunto da code view
`text_2: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId`; sidecar ripubblicato.

Nota sull'ordine: pubblicare il flusso da solo era a rischio zero — finche' il tool non
passa `text_2`, il flusso si comporta esattamente come prima.

### Rollback

Il backup integrale resta in `backup/20261130_get_category_accounts_PRIMA.md`. Per tornare
indietro basta rimettere nel Filter Query l'espressione originale riportata li'; il
parametro `text_2`, essendo facoltativo, puo' anche restare senza effetti.

### Verifica — eseguita col Test del flusso

Due run reali su `Npinfo210`, utenza `C_110912@rina.org` (la cui societa' di default e'
**RSPA**), leggendo il `$filter` effettivamente inviato dall'azione `Lista matrice`:

| CompanyId passato | `$filter` eseguito |
|---|---|
| `RSSE` | `EcoResCategoryId eq 5637147684 and (LegalEntity eq 'ALL' or LegalEntity eq 'RSSE')` |
| *(vuoto)* | `EcoResCategoryId eq 5637147684 and (LegalEntity eq 'ALL' or LegalEntity eq 'RSPA')` |

La prima riga e' la correzione che funziona: la societa' passata vince sulla default.
La seconda e' la garanzia di non regressione: senza `CompanyId` il flusso si comporta
esattamente come prima.

### Quel che resta da verificare

Il test **end-to-end dal pannello Copilot in F&O** non e' stato fatto: l'agente risponde
*"Prima devi connetterti... Apri gestione connessione per verificare le tue credenziali"*.
E' il consenso della connessione Invoker, che deve darlo l'utente. Riprovato due volte,
anche dopo reload, con lo stesso esito.

Quando la connessione e' autorizzata, la verifica e' la solita: stessa domanda su RSSE e
su RSPA, confrontando i conti restituiti.

---

## Addendum 12 — 30/11/2026: `Get Item Accounting Types`, il terzo flusso

Analisi sola lettura, nessuna modifica applicata.

### Il flusso

Trigger `When an agent calls the flow`, un solo input:

```json
"text": { "title": "ItemNumber", "description": "F&O released product number of one requisition line, e.g. Npcons111" }
"required": ["text"]
```

Non riceve nemmeno l'email dell'utente, a differenza degli altri due. `flowKind: Stateless`.

Catena (scope *Leggi contabilizzazioni*, 7 azioni):
`Lista categoria` → `Lista matrice` → `Lista tipi` → `Filtra tipi` → `Seleziona tipi` →
`Seleziona id` → `Rispondi all agente`.

Dove la societa' potrebbe contare, azione per azione:

| Azione | Entita' | Societa' |
|---|---|---|
| `Lista categoria` | `ProductCategoryAssignments`, `$top 1` | nessun filtro, e non serve: assegnazione categoria↔prodotto |
| **`Lista matrice`** | `AVACategoryLedgerMatrixEntity`, `$top 1` | **`LegalEntity eq 'ALL'` fisso** |
| `Lista tipi` | `AccountingTypeConfigs`, nessun filtro | tabella di decodifica globale (`AccountingType`, `Description`), verificato via OData |

Quindi **un solo punto**, `Lista matrice`:

```
@concat('EcoResCategoryId eq ', string(coalesce(first(outputs('Lista_categoria')?['body/value'])?['AVA_ProductCategoryRecId'], 0)), ' and LegalEntity eq ''ALL''')
```

### Il difetto e' diverso da quello degli altri due

Negli altri due flussi la societa' c'era ma era quella sbagliata (la default dell'utente).
Qui **le righe di societa' non vengono guardate affatto**: il filtro prende solo le righe
valide per tutte le societa'.

### Quanto morde — misurato su UAT

Interrogata l'entita' per intero via OData (633 righe, 333 categorie):

| | |
|---|---|
| righe `ALL` | 328 |
| righe `PATR` | 304 |
| righe `APPO` | 1 |
| categorie con la sola riga `ALL` | 29 |
| categorie con `ALL` + almeno una riga di societa' | 299 |
| **categorie con la sola riga di societa', senza `ALL`** | **5** (tutte PATR) |

Confrontate le 300 coppie `ALL` ↔ riga di societa' sui 16 campi che contano
(`CategoryItemGroup1..8`, `ProjCategory1..8`): **292 identiche, 8 divergenti**, di cui due
differiscono solo per maiuscole (`Accrfees` / `AccrFees`). Divergenze reali:

- `5637187330` / APPO — la riga di societa' ha tre coppie conto/categoria, la `ALL` una sola
- `5637187514` / PATR — la `ALL` ha una coppia in piu' (`411543 Marketing`) che PATR non ha
- `5637189587` / PATR — stessa coppia in posizione diversa
- `5637189583` / PATR — `IntcoGa` e `IntcoProd` su conti scambiati (`411600` / `411601`)

**Conseguenze oggi in UAT:** per 5 categorie il flusso non trova nulla; per ~6 categorie da'
una risposta diversa da quella della societa' dell'utente. In UAT non esistono righe RSSE,
quindi il caso morde solo per utenti PATR e APPO — ma e' un dato di UAT, non di produzione.

### Perche' la correzione non e' la stessa degli altri due

Due differenze da tenere a mente:

1. **Il flusso non sa chi e' l'utente.** Non ha ne' l'email ne' la societa': vanno aggiunti
   al trigger (basta `CompanyId`, l'email non serve visto che la societa' arriverebbe dal
   sidecar).
2. **`$top: 1` con un `or` non basta.** Con `(LegalEntity eq 'ALL' or LegalEntity eq 'RSSE')`
   e una sola riga chiesta, quale delle due torni non e' garantito. Serve la **precedenza**:
   prima cercare la riga della societa', e solo se manca ripiegare su `ALL`. In pratica
   `$top` piu' alto e scelta esplicita a valle, come fa `Get Category Accounts`.

### Prima di intervenire

Va deciso con il business se i tipi di contabilizzazione debbano davvero seguire la societa'
o se la riga `ALL` sia la risposta voluta. I numeri qui sopra dicono che nella grande
maggioranza dei casi le due coincidono: l'intervento vale per le 5 categorie senza `ALL` e
per la manciata di divergenze — ed e' comunque il presupposto perche' il comportamento resti
corretto quando la matrice verra' popolata per le altre societa'.

---

## Addendum 13 — 30/11/2026: prova end-to-end in F&O. Search Items confermato, Category Accounts no

### Il blocco della connessione: causa trovata

Il messaggio *"Prima devi connetterti"* non riguardava permessi ne' ruoli di sicurezza.
Aperto il gestore connessioni (`Apri gestione connessione` nel messaggio stesso), la lista
mostrava per l'utente:

| Tool | Stato |
|---|---|
| RINA - Search Items | Connected |
| RINA - Item Purchase History | Connected |
| RINA - Get Item Accounting Types | Connected |
| RINA - Check Vendor | Connected |
| **RINA - Get Category Accounts** | **Stale** |
| RINA - Create RDA Draft | Stale (gia' prima) |

**La ripubblicazione del flusso invalida la connessione dell'utente verso quel flusso.**
Risolto con *Review* → la connessione esistente viene riconfermata, nessuna credenziale da
reinserire.

> **Da tenere presente per il rollout:** ogni utente che ha gia' usato l'agente dovra'
> rifare questo passaggio per `Get Category Accounts`, una volta. Finche' non lo fa,
> l'agente risponde "prima devi connetterti" invece di rispondere nel merito.

### Nota sulla prova da utenza non-admin

Fatto il login con l'utenza di Chiara (`C_110910`) nella stessa finestra. Il pannello
Copilot **opera con l'identita' F&O dell'utente**, non con i cookie del browser: la prova
l'ha data il gestore connessioni, che aperto come scheda normale (quindi con i cookie di
`C_110912`) ha risposto *"User did not have access to the conversation"*. La conversazione
era dunque di Chiara.

Conseguenza pratica: per autorizzare la connessione di un altro utente serve che quell'utente
sia autenticato **anche** su `copilotstudio.microsoft.com`, cioe' un profilo browser dedicato.
Con l'utenza di Chiara il blocco si ripresenta identico, perche' **la connessione e' per
utente**.

### Il risultato che conta

Stessa conversazione, utenza `C_110912` (societa' di default **RSPA**), sessione F&O su
**RSSE**, due domande di fila:

| Domanda | Risposta dell'agente | Societa' usata |
|---|---|---|
| ricerca articoli | *"non risultano articoli disponibili nella societa' **RSSE**"* | **corretta** |
| conti della categoria Npinfo210 | *"non risultano conti configurati nella matrice della societa' **RSPA**"* | **sbagliata** |

**`Search Items` passa la societa' di sessione: la correzione di ieri e' confermata
end-to-end.** Era l'ultima verifica che mancava.

`Get Category Accounts` no. Letto il run: il filtro eseguito e'
`EcoResCategoryId eq 5637147684 and (LegalEntity eq 'ALL' or LegalEntity eq 'RSPA')`, cioe'
**`text_2` e' arrivato vuoto** e il flusso e' ricaduto sul fallback — che funziona
correttamente, ma non e' il comportamento voluto.

### Dov'e' il problema

Non nel flusso e non nello YAML del tool, che e' stato riletto e contiene:

```yaml
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
```

Il sintomo e' un altro: nel tool `RINA - Category Ledger Accounts` la scheda **Inputs e'
vuota** — non mostra piu' nemmeno `CategoryOrItem` e `UserEmail`, che pure funzionano a
runtime (l'email arriva, il flusso trova l'utente). **Il tool non riesce piu' a rileggere lo
schema del flusso** dopo che il trigger e' cambiato, e a runtime passa solo i parametri che
conosceva prima.

Perche' `Search Items` funziona e questo no: nel flusso `Search Items` il parametro `text_2`
**esisteva gia' nel trigger** quando il tool e' stato creato, quindi era gia' nello schema.
Qui il parametro e' stato aggiunto dopo.

Tentativi fatti, senza effetto: il pulsante di refresh degli input nel tool; due
ripubblicazioni del sidecar.

### Prossimo passo da concordare

L'ipotesi di lavoro e' che il tool vada **rimosso e ricreato** nella copia dentro il sidecar,
cosi' da rileggere lo schema da zero. E' piu' invasivo dei passi fatti finora, ma la
configurazione completa da ripristinare e' qui sopra e negli addendum precedenti (nome,
descrizione, i cinque output, `mode: Invoker`, `outputMode: All`, i tre input).

Alternative da valutare prima: attendere che la cache dello schema scada; oppure verificare
se la stessa cosa succede al tool corrispondente nell'agente standalone.

---

## Addendum 14 — 30/11/2026: tool ricreato. Lo schema ora e' corretto, il valore continua a non arrivare

### Cosa e' stato fatto

Backup integrale della definizione in `backup/20261130_tool_category_ledger_accounts_PRIMA.md`.

Ordine scelto per non lasciare il runtime in uno stato ambiguo: **prima creato il tool
nuovo, poi eliminato il vecchio, e pubblicato solo alla fine** — i due non sono mai stati
attivi insieme.

1. Nuovo tool creato dal flusso `RINA - Get Category Accounts` (id `7f22864b-d62d-4fec-b6ef-5ee1224f8b32`)
2. Definizione scritta da code view, replicando la struttura di `Search Items`, che
   dichiara anche l'input compilato dall'AI:

```yaml
inputs:
  - kind: AutomaticTaskInput
    propertyName: text
  - kind: ManualTaskInput
    propertyName: text_1
    value: =System.User.PrincipalName
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
```

3. **La scheda Inputs ora mostra tutti e tre i campi**, `CompanyId` incluso con il suo
   valore: lo schema del flusso e' stato letto correttamente. Era il sintomo che volevamo
   togliere, ed e' stato tolto.
4. Vecchio tool `b6826668` eliminato, nome e descrizione originali ripristinati sul nuovo
   (`RINA - Category Ledger Accounts`, 31/64 e 148/1024 come prima), sidecar pubblicato.

### L'esito

**Nessun cambiamento nel comportamento.** Stessa domanda su RSSE, il filtro eseguito resta:

```
EcoResCategoryId eq 5637147684 and (LegalEntity eq 'ALL' or LegalEntity eq 'RSPA')
```

`text_2` continua ad arrivare vuoto. Quindi **la scheda Inputs vuota era un sintomo, non la
causa**: ricrearlo l'ha risolto senza risolvere il problema.

### Verifica incrociata su Search Items

Prima di concludere ho controllato che `Search Items` riceva davvero `text_2`, e non ricavi
la societa' per conto suo — altrimenti la conferma dell'Addendum 13 non varrebbe.

Nel suo run c'e' uno switch `Serve la societa` con due rami: il ramo **True** contiene
`Lista utente` e `Lista system user`, cioe' il fallback sulla societa' di default. Nel run
di oggi **quel ramo risulta saltato**. Il fallback non e' servito: `text_2` era valorizzato.

**La conferma dell'Addendum 13 regge.** Due tool, stessa espressione
`=Global.PA_Copilot_ServerForm_UserContext.dataAreaId`, stesso agente, stessa conversazione:
uno riceve il valore, l'altro no. La differenza non e' ancora spiegata.

### Stato lasciato

Equivalente a prima dell'operazione, senza regressioni: il tool risponde, e quando la
societa' non arriva il flusso ricade sulla default — lo stesso comportamento di sempre.

### Piste ancora aperte

- Confrontare **come i due tool sono assegnati**: nell'elenco del bot alcuni risultano
  *Available to* l'agente figlio e altri il sidecar stesso. Se `Search Items` e
  `Category Ledger Accounts` stanno su due livelli diversi, la variabile globale potrebbe
  risolversi in un caso e non nell'altro.
- Provare a passare la societa' **non** dalla variabile globale ma dall'input `CompanyId`
  gia' presente sull'agente figlio, che e' valorizzato dalla stessa espressione: se il
  figlio lo risolve correttamente, il tool puo' leggerlo da li'.
- Verificare se il valore arrivi quando la domanda parte da una **pagina F&O** invece che
  dalla dashboard: `ServerForm_UserContext` richiama un contesto di form.

---

## Addendum 15 — 30/11/2026: RISOLTO. Lo stesso flusso era esposto da due tool diversi

### La causa, finalmente

Cercando la sintassi per leggere l'input `CompanyId` dell'agente figlio ho letto l'elenco
completo dei tool del sidecar, e li' c'era la risposta:

| Tool | Disponibile a |
|---|---|
| **RINA - Search Items** | **Copilot for finance and operations apps** (il sidecar) |
| RINA - Item Purchase History | Copilot for finance and operations apps |
| **RINA - Get Category Accounts** | **Copilot for finance and operations apps** |
| RINA - Category Ledger Accounts | RINA Procurement & MMD Assistant (l'agente figlio) |

**Lo stesso flusso `7fc8cecc…` era esposto da due tool distinti**: uno sull'agente figlio e
uno sul sidecar. Per due giorni ho lavorato su quello del figlio — e a rispondere era
l'altro, che non aveva `text_2` nella sua definizione.

Questo spiega anche perche' `Search Items` funzionava: e' un tool **del sidecar**, lo stesso
livello dove `Global.PA_Copilot_ServerForm_UserContext` si risolve. La mia ipotesi sui
livelli, annotata nell'Addendum 14 fra le piste, era quella giusta.

Tre tentativi di leggere l'input dell'agente (`=Topic.CompanyId`, `=CompanyId`,
`=Global.CompanyId`) sono stati tutti rifiutati dal validatore. Nessuno e' stato salvato.

### La correzione

Nel tool **`RINA - Get Category Accounts`** del sidecar (`709c47bd-1e82-4f47-b189-85a1af9395cf`),
aggiunto da code view:

```yaml
  - kind: ManualTaskInput
    propertyName: text_2
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
```

Poi, nel flusso, allineato anche l'output `company` dell'azione `Rispondi all agente`, che
restituiva sempre la societa' di default e faceva scrivere all'agente la societa' sbagliata
pur avendo gia' filtrato su quella giusta:

```
@{toUpper(if(empty(triggerBody()?['text_2']), first(outputs('Lista_system_user')?['body/value'])?['Company'], triggerBody()?['text_2']))}
```

### Verifica

| Societa' di sessione | Filtro eseguito | Risposta dell'agente |
|---|---|---|
| **RSSE** | `… LegalEntity eq 'ALL' or LegalEntity eq 'RSSE'` | *"…nella matrice categorie della societa' **RSSE**"* |
| **RSPA** | — | *"…nella matrice della societa' **RSPA**"* |

L'utenza di prova (`C_110912`) ha **RSPA** come societa' di default: su RSSE la risposta
segue la sessione, non la default. **Difetto chiuso su `Get Category Accounts`.**

### Da sistemare, non urgente

Nella copia dell'agente figlio e' rimasto il tool `RINA - Category Ledger Accounts`
(ricreato oggi, id `7f22864b`), che punta allo stesso flusso e non viene invocato. Va
valutato se rimuoverlo: e' un doppione che confonde.

Resta valido quanto detto nell'Addendum 13 sulla **connessione Stale** dopo ogni
ripubblicazione del flusso: ogni utente dovra' riconfermarla una volta.

---

## Addendum 16 — 30/11/2026: il percorso via figlio si attiva sempre. Il tool del figlio resta dov'e'

Verificato su richiesta, prima di toccare il presunto doppione.

### Il tool del figlio non e' inerte: le istruzioni lo chiamano per nome

Nelle istruzioni dell'agente figlio:

> **LEDGER ACCOUNTS OF A CATEGORY** — When the user asks which ledger accounts, cost
> accounts or accounting types apply to a RINA procurement or merchandise category […] or to
> an item, **call "RINA - Category Ledger Accounts"** passing only the code.

Rimuoverlo avrebbe lasciato un'istruzione che punta al vuoto. **Non e' stato rimosso.**

### Il figlio viene invocato: lo dice il prefisso delle risposte

Le stesse istruzioni impongono: *"Write resolvedResult starting with the label MMD followed
by a space, a vertical bar and a space, once at the very beginning, in every case"*.

**Tutte le risposte ottenute oggi iniziano con `MMD | `** — sia quelle sui conti di
categoria sia quella sulla ricerca articoli. Quel prefisso esiste solo nelle istruzioni del
figlio: **il percorso via figlio si attiva, sempre.** Il tracciato delle sessioni attribuisce
la risposta al sidecar, ma e' l'attribuzione del canale, non l'autore del testo.

### Però la definizione di tool che conta a runtime e' quella del sidecar

Il fatto misurato resta: la societa' ha cominciato ad arrivare **solo** dopo aver aggiunto
`text_2` al tool del sidecar (`709c47bd`), mentre le stesse modifiche sul tool del figlio non
avevano prodotto alcun effetto. La sequenza lo isola bene:

| Momento | Tool corretto | Filtro eseguito | Risposta |
|---|---|---|---|
| 17:21 | solo quello del figlio | `… 'RSPA'` | societa' RSPA |
| 17:36 | + quello del sidecar | **`… 'RSSE'`** | societa' RSPA *(output `company` non ancora allineato)* |
| 17:46 | + output `company` del flusso | `… 'RSSE'` | **societa' RSSE** |

Quindi l'agente figlio produce il testo della risposta, ma il tool che esegue la chiamata e'
risolto a livello di bot, con la definizione del sidecar. **Non e' necessario correggere
anche il tool del figlio**, ne' rimuoverlo.

### Conseguenza per gli altri due flussi

La stessa struttura doppia vale per `Search Items` e `Get Item Accounting Types`, presenti
sia sul sidecar sia sul figlio. La regola pratica che se ne ricava, e che vale per i lavori
futuri:

> **Le modifiche agli input dei tool vanno fatte sulla copia del tool che sta sul sidecar
> (*Available to: Copilot for finance and operations apps*), non su quella dell'agente
> figlio.**

Questa e' la lezione che e' costata l'intera giornata di oggi.

---

## Addendum 17 — 30/11/2026: corretto anche `Get Item Accounting Types`

Backup in `backup/20261130_get_item_accounting_types_PRIMA.md`.

### Cosa e' stato fatto

**1. Trigger** — aggiunto `text_1` / `CompanyId`, **facoltativo** (`required` resta `["text"]`).
Il flusso prima riceveva il solo `ItemNumber`.

**2. `Lista matrice`** — il filtro era fisso su `LegalEntity eq 'ALL'`. Ora:

```
EcoResCategoryId eq @{coalesce(first(outputs('Lista_categoria')?['body/value'])?['AVA_ProductCategoryRecId'], 0)} and (LegalEntity eq 'ALL' or LegalEntity eq '@{if(empty(triggerBody()?['text_1']), 'ALL', toUpper(triggerBody()?['text_1']))}')
```

con **`$orderby: LegalEntity desc`** e **`$top: 5`** (era 1).

L'ordinamento e' il punto delicato: `Filtra tipi` usa `first(outputs('Lista_matrice')…)`, cioe'
**una sola riga**, quindi la riga della societa' deve precedere quella `ALL`. `desc` la mette
prima perche' tutti i codici societa' RINA (PATR, APPO, RSSE, RSPA, RTUR…) ordinano dopo
`'ALL'`. **Presupposto da ricordare:** un codice societa' che ordinasse prima di `ALL`
(per esempio `AAA`) romperebbe la precedenza. Nessuno di quelli in uso lo fa.

Quando `CompanyId` e' vuoto il filtro diventa `(LegalEntity eq 'ALL' or LegalEntity eq 'ALL')`
— **identico al comportamento precedente**, nessuna regressione.

**3. Tool sul sidecar** — in `RINA - Get Item Accounting Types`
(`28029605-9759-44f6-a7a5-82442fb90298`, *Available to: Copilot for finance and operations
apps*) aggiunto:

```yaml
inputs:
  - kind: ManualTaskInput
    propertyName: text_1
    value: =Global.PA_Copilot_ServerForm_UserContext.dataAreaId
```

Applicata la regola dell'Addendum 16: **solo la copia sul sidecar**, non quella dell'agente
figlio.

> Nota sugli identificativi: il tool punta a `8a95aca8-56b0-f111-aaac-70a8a537aa21`, mentre
> l'URL del flusso in Power Automate usa `d3be1245-df25-8bf4-323b-aefd5f6130ab`. Sono due
> identificativi **dello stesso flusso**, verificato: nome, descrizione e data di modifica
> coincidono.

### Verifica

Con il Test del flusso, sulla categoria `Npform110` (una delle cinque che hanno **solo** la
riga PATR e nessuna riga generale):

| CompanyId | Filtro eseguito | Righe trovate |
|---|---|---|
| *(vuoto)* | `… (LegalEntity eq 'ALL' or LegalEntity eq 'ALL')` | **nessuna** — come prima |
| `PATR` | `… (LegalEntity eq 'ALL' or LegalEntity eq 'PATR')` | **1 riga PATR**: `411404/Training` e `411400/Training` |

**End-to-end dal pannello Copilot, sessione F&O su PATR:**

> *"MMD | Per la categoria merceologica indicata, nella societa' **PATR** sono ammessi:
> 1 - I - Costo OPEX indiretto — conto 411404, Servizi ai dipendenti (Expense); project
> category Training. 7 - V - Beni destinati alla vendita — conto 411400, Corsi formazione
> del personale (Expense); project category Training."*

Prima della correzione la stessa domanda non trovava nulla. **Difetto chiuso su tutti e tre
i flussi.**

### Due cose da sapere

1. **Il comportamento cambia** per le 5 categorie senza riga generale e per le 4 divergenze
   mappate nell'Addendum 12. La domanda al business
   (`20261130_domanda_business_tipi_contabilizzazione.md`) resta utile per confermare che la
   precedenza alla riga di societa' sia quella voluta, e soprattutto per capire se quelle
   divergenze siano volute o disallineamenti dei dati.
2. **Connessioni Stale**: la ripubblicazione dei due flussi le ha invalidate di nuovo, e le
   ho riconfermate per l'utenza di prova. Ogni altro utente dovra' farlo una volta, per
   `Get Category Accounts` e `Get Item Accounting Types`.

---

## Addendum 18 — Proprieta': chi possiede flussi e connessioni (01/12/2026)

Censimento fatto per rispondere a una domanda semplice: *esiste un'utenza di sistema dietro
l'agente, o tutto passa da persone reali?* Risposta: **tutto passa da persone reali**, e il
filo si stringe su una sola connection reference.

### Correzione all'Addendum precedente

Avevo letto la voce **Plan** della pagina del flusso come se indicasse l'identita' di
esecuzione. **Non e' cosi': e' il piano di licenza.** La prova che i flussi girano con
l'identita' di chi chiede resta valida, ma poggia su altro — i tool hanno `mode: Invoker`, e
le connessioni risultano Stale per singolo utente dopo ogni ripubblicazione.

I flussi non sono nemmeno uniformi su quella voce. **La tabella che avevo scritto qui era
sbagliata**: vedi il paragrafo finale "Plan e Increase flow capacity" per i valori verificati.

### Identificativo corretto della soluzione

La soluzione **Dynamics 365 F&O Procurement Expert** e'
`fe0a1b50-947e-f111-ab0e-70a8a537aa21` (publisher *HUDi Digital Humanism*, versione 1.0.0.6,
creata il 13/07/2026). L'id `f683086f-ebc7-0244-b535-210c469f3f81` che avevo in nota **non
apre nulla** in Power Apps: e' un identificativo di un altro contesto, non quello della
soluzione.

Percorsi utili:
- oggetti: `https://make.powerapps.com/environments/<env>/solutions/fe0a1b50-947e-f111-ab0e-70a8a537aa21/objects`
- dettagli flusso: `https://make.powerautomate.com/environments/<env>/solutions/fe0a1b50-.../flows/<flowid>/details`

### Owner dei 6 flussi della soluzione

| Flusso | Primary owner |
|---|---|
| RINA - Check Vendor | Raffaele MORIGONI |
| RINA - Get Category Accounts | Raffaele MORIGONI |
| RINA - Get Item Accounting Types | Raffaele MORIGONI |
| RINA - Item Purchase History | Raffaele MORIGONI |
| RINA - Search Items | Raffaele MORIGONI |
| RINA - Create RDA Draft | Chiara DAMBROSIO |

Tutti condivisi con altri sei co-owner e tutti con *Run-only user* popolato.

### Le 4 connection reference

| Connection reference | Owner |
|---|---|
| `Fin & Ops Apps (Dynamics 365)` — `new_shareddynamicsax_e0108` | Raffaele MORIGONI |
| `cr824_RINAProcurementMMDAssistant.shared_dynamicsax.shared-dynamicsax-5526499a-d3b5-402c-8594-e8c19d3375e2` | Chiara DAMBROSIO |
| `msdyn_fnocopilot.shared_dynamicsax.02719d14e9fb4622a954c871e1617349` | Chiara DAMBROSIO |
| `msdyn_fnocopilot.shared_dynamicsax.shared-dynamicsax-5526499a-d3b5-402c-8594-e8c19d3375e2` | Chiara DAMBROSIO |

Il quadro: **i cinque flussi passano tutti dalla connection reference intestata a Raffaele**
(`new_shareddynamicsax_e0108`), mentre quelle dell'agente e del sidecar sono intestate a
Chiara, che li ha creati per prima. Su ogni pagina flusso la connessione risulta
`C_110912@rina.org`.

**Il punto di fragilita' e' `new_shareddynamicsax_e0108`**: e' l'unica che i flussi
attraversano. Va considerata se quell'utenza dovesse cambiare o essere disattivata.

### Nessun account di servizio

Tutte le connessioni dell'ambiente sono intestate a `C_110912@rina.org`. L'unica con un nome
che sembra un'utenza, **AgenteAIMMDPrivato**, e' solo una connessione *Excel Online
(Business)* rinominata: owner Raffaele MORIGONI, creata il 28/09/2026, e la sua pagina
dichiara che non e' usata da nessuna app.

### Due cose viste di passaggio, non approfondite

1. La soluzione segnala **2 variabili d'ambiente da aggiornare** (avviso in testa alla
   pagina Overview).
2. `Get Item Accounting Types` ha *Increase flow capacity: Disabled*, impostazione che gli
   altri flussi non espongono.

### Le 2 variabili d'ambiente: non sono nostre

Controllate il 01/12/2026. **Non vanno toccate.**

| Variabile | Nome tecnico | Managed | Creata da | Ultima modifica |
|---|---|---|---|---|
| System Optimization Dashboard API config | `msdyn_SystemOptimizationApiConfig` | Si' | SYSTEM | 3 giorni fa |
| QEA Fabric MCP Server URL | `msdyn_QEAFabricMCPServerUrl` | Si' | SYSTEM | 1 settimana fa |

Tre indizi concordi dicono che sono **componenti gestiti Microsoft**, arrivati con
aggiornamenti di soluzioni dell'ambiente, e non parte del progetto:

1. prefisso `msdyn_`, Managed `Yes`, creatore `SYSTEM`;
2. cercando `Optimization` tra gli oggetti della soluzione Procurement: *No match found*.
   Vivono nella Default Solution, dove sono 43 variabili, tutte `msdyn_` e tutte di SYSTEM;
3. l'avviso *"2 environment variable(s) need to be updated"* compare anche nella **pagina
   elenco soluzioni**, non solo dentro la nostra: e' un avviso d'ambiente.

Entrambe sono **vuote e senza valore di default**: e' esattamente questo che genera
l'avviso. La seconda riguarda i *quality evaluation agents* (nell'ambiente esistono le
tabelle `msdyn_historicalqea`).

La descrizione della prima, riportata da Microsoft nel pannello, dice tra l'altro di **non**
configurare `apiBase`, `audience` o override di endpoint come percorso di routing normale, e
che il plugin fallisce in modo chiuso quando topologia o token non sono disponibili.
Coerente con la conclusione: **lasciarle vuote**. L'avviso resta li' e si puo' ignorare.

### Plan e Increase flow capacity: i due flussi che NON sono agent flow

Verificato il 01/12/2026 campionando il DOM ogni 2,5 secondi per ~20 secondi su ogni flusso,
a sessione autenticata. **Attenzione al metodo**: quando il portale perde il token (compare
*Sign in required*) la pagina mostra un valore di ripiego, *The user who runs the flow*,
anche dove il valore vero e' un altro. Le mie prime letture di oggi erano cosi' falsate ed e'
per questo che la tabella precedente era sbagliata. Le letture buone sono stabili su tutti i
campioni.

| Flusso | Plan | Increase flow capacity |
|---|---|---|
| RINA - Check Vendor | **Copilot Studio** | Disabled |
| RINA - Create RDA Draft | **Copilot Studio** | Disabled |
| RINA - Get Item Accounting Types | **Copilot Studio** | Disabled |
| RINA - Search Items | **Copilot Studio** | Disabled |
| RINA - Get Category Accounts | The user who runs the flow | *voce assente* |
| RINA - Item Purchase History | The user who runs the flow | *voce assente* |

`Get Item Accounting Types` **non e' l'eccezione**, come avevo scritto: l'eccezione sono
`Get Category Accounts` e `Item Purchase History`. E `Increase flow capacity` non e'
un'impostazione a se': compare **solo** sui flussi con Plan = Copilot Studio, ed e' Disabled
su tutti e quattro.

**Cosa significa** (documentazione Microsoft):

- `Plan = Copilot Studio` vuol dire che il flusso e' stato convertito in **agent flow**: la
  fatturazione passa dalle Power Platform request ai **Copilot Credits** dell'ambiente.
  **La conversione e' a senso unico e non si puo' annullare.**
- `Plan = The user who runs the flow` e' il piano standard: il flusso consuma le richieste
  della licenza dell'utente che lo esegue.
- `Increase flow capacity` corrisponde all'assegnazione di una **Process license** al
  singolo flusso (250.000 azioni/24h dedicate, fino a 10 licenze impilabili). Disabled =
  nessuna licenza dedicata assegnata. *Questo accostamento e' la lettura piu' plausibile
  della documentazione, non una conferma diretta.*

**Due conseguenze pratiche:**

1. I quattro agent flow consumano **Copilot Credits**. Se l'ambiente resta senza crediti, le
   nuove esecuzioni vengono bloccate. L'esenzione utile: le run avviate mentre un utente con
   licenza **Microsoft 365 Copilot** interagisce con l'agente, con il trigger *When an agent
   calls the flow* — che e' esattamente il nostro — **non vengono addebitate**. Non vale per
   un agente che gira in autonomia.
2. **Express mode**: avevo scritto "Enabled su tutti e sei", ma era un'estrapolazione non
   verificata. I valori veri sono nel paragrafo seguente.

Non c'e' niente da sistemare in modo urgente, ma l'allineamento dei due flussi rimasti indietro
e' una decisione da prendere con gli occhi aperti: la conversione ad agent flow **non si torna
indietro** e sposta il consumo sui Copilot Credits dell'ambiente.

### Express mode su Get Category Accounts: acceso fuori specifica

Verificato il 01/12/2026, pagina dettagli di ogni flusso piu' trigger card nel designer.

| Flusso | Plan | Express mode (pagina dettagli) | Toggle sulla trigger card |
|---|---|---|---|
| Check Vendor | Copilot Studio | Enabled | — |
| Create RDA Draft | Copilot Studio | Enabled | — |
| Get Item Accounting Types | Copilot Studio | Enabled | — |
| Search Items | Copilot Studio | Enabled | — |
| **Get Category Accounts** | **utente** | **Enabled** | **presente e ON** |
| Item Purchase History | utente | *voce assente* | *toggle assente* |

I due flussi senza piano Copilot Studio **non si comportano allo stesso modo**:
`Item Purchase History` non espone proprio l'impostazione, coerente con i prerequisiti;
`Get Category Accounts` ce l'ha **accesa**, con il toggle visibile e su ON nel designer
(*"Enable faster flow execution"*, accanto il sondaggio *"Enjoying Express mode?"*). Il
portale non segnala alcun conflitto.

**Perche' e' un problema.** La documentazione e' netta su due punti: *"Express mode is
available only for flows under the Copilot Studio plan"*, e *"If you have a flow that doesn't
meet the prerequisites for express mode, run the flow with express mode Off"*. Express mode
non e' un acceleratore gratuito: impone limiti di esecuzione reali.

| Limite di express mode | Valore |
|---|---|
| Risposta di un connettore (message size) | **64 KB** |
| Contenuto di una variabile | 1.024 caratteri |
| Azioni per run (loop inclusi, una per iterazione) | ~100 |
| Durata massima | 2 minuti |

Il limite dei 64 KB e' quello che ci riguarda: `Get Category Accounts` interroga la matrice
categorie via OData, e un `$top` generoso puo' superarlo. Le run finora risultano riuscite,
quindi o i payload restano piccoli o express mode non e' realmente in funzione — **non ho un
modo non invasivo per distinguere i due casi**, e Microsoft non documenta cosa succeda a un
flusso con express mode acceso ma senza i prerequisiti.

**Non ho toccato nulla.** Le due strade, quando si decide:

1. **Spegnere express mode** su `Get Category Accounts`. Reversibile, riporta il flusso nella
   configurazione documentata, e si perde solo l'ottimizzazione (che su un flusso data-heavy
   come questo rende comunque poco: la documentazione dice che express mode conviene ai flussi
   *logic heavy*, non a quelli che muovono dati).
2. **Convertirlo ad agent flow** come gli altri quattro, cosi' il prerequisito e' soddisfatto.
   Attenzione: **la conversione non si annulla** e sposta il consumo sui Copilot Credits.

La prima e' la mossa prudente; la seconda e' una decisione di licensing, non tecnica.

### Express mode spento su Get Category Accounts (01/12/2026)

Fatto su richiesta. Backup dello stato precedente in
`backup/20261201_get_category_accounts_express_mode_PRIMA.md`.

Procedura: designer → trigger card → toggle **Express mode (Preview)** su OFF → *Save draft*
→ *Publish*. Nessun'altra modifica: la definizione del flusso resta quella di ieri.

**Stato finale verificato**: Express mode `Disabled` sia nella pagina dettagli sia nel
pannello *Edit* dei Details. Status `On`, Modified 01/12/2026 12:11.

**Test di regressione**: Test manuale con `CategoryOrItem = Npform110`,
`UserEmail = C_110912@rina.org`, `CompanyId = PATR` → **Test succeeded** in 23 secondi. Il
flusso non si e' rotto.

**Effetto collaterale**: la ripubblicazione rimette le connessioni Invoker su `Stale`. Ogni
utente che ha gia' usato l'agente dovra' riconfermare la connessione per questo flusso.

### La voce "Plan" nella pagina dettagli e' inaffidabile

Scoperto mentre verificavo l'esito, e **invalida in parte la tabella dell'Addendum 18**.

Sulla stessa pagina, senza toccare nulla:

| Momento | Plan mostrato | Increase flow capacity |
|---|---|---|
| Subito dopo la pubblicazione | The user who runs the flow | assente |
| Stessa pagina, qualche minuto dopo (6 campioni stabili) | **Copilot Studio** | Disabled |
| Dopo un semplice ricarica (8 campioni stabili) | The user who runs the flow | assente |

Il valore e' **stabile entro un caricamento e cambia tra un caricamento e l'altro**. Il
metodo che avevo usato — campionare il DOM finche' il valore si stabilizza — **non basta**:
dava un falso senso di certezza.

La fonte attendibile e' il pannello **Edit** dei Details, che mostra le opzioni vere. Per
`Get Category Accounts` sono due: *The user running the flow* e *Shared Process license
(flow group)*. **Copilot Studio non e' tra le opzioni**, il che indica che questo flusso non
e' un agent flow e non puo' diventarlo da li'. Da notare che nessuno dei due radio risultava
selezionato, quindi nemmeno quel pannello dice qual e' il piano in vigore.

**Conseguenza**: la tabella dei Plan dell'Addendum 18 va riverificata flusso per flusso dal
pannello Edit prima di appoggiarci qualunque decisione, e in particolare prima di affermare
che gli altri quattro flussi sono agent flow. Resta invece solido tutto cio' che riguarda
Express mode, letto dal toggle e non da quella voce.

### Ripristino: Express mode riacceso (01/12/2026, 13:01)

Su richiesta, il flusso e' stato riportato **allo stato di partenza**: Express mode
`Enabled`, verificato nella pagina dettagli. Stessa procedura (trigger card → toggle ON →
*Save draft* → *Publish*). Test manuale con gli stessi input (`Npform110`,
`C_110912@rina.org`, `PATR`): **Test succeeded** in 29 secondi.

Due note raccolte durante il ripristino:

1. Il designer mostra un banner che **raccomanda** di accendere Express mode: *"Based on the
   run history, this flow qualifies for Express mode, which allows it to run much faster."*
   Quindi il portale non solo lo consente su questo flusso, lo suggerisce — un argomento in
   piu' per lasciarlo com'era.
2. Confronto durate, stessi input: **23s con Express mode spento, 29s acceso**. Due sole
   misure, niente di statistico, ma non si vede il guadagno promesso. Coerente con la
   documentazione, che dichiara Express mode utile ai flussi *logic heavy* e non a quelli
   che muovono dati da connettori — ed e' il caso di questo flusso.

Netto delle due operazioni: la configurazione del flusso e' **identica a stamattina**, con
due ripubblicazioni in piu' (quindi connessioni Invoker da riconfermare) e due run di test.

### L'utenza "depotenziata" di Chiara era amministratore (01/12/2026)

Verificato in F&O (*Amministrazione sistema → Utenti*, `SysUserInfoPage`):

| Campo | Valore |
|---|---|
| ID utente | C_110910 — Chiara DAMBROSIO |
| Societa' | RSPA |
| Ruoli **prima** | **Amministratore di sistema** + Utente di sistema |

**Questo invalida come "prova con utenza non privilegiata" il test di ieri.** Quelle prove
restano valide per cio' che dovevano dimostrare — la societa' corretta nelle risposte — ma
non dicono nulla su cosa veda un utente senza privilegi.

Su decisione dell'utente il ruolo **Amministratore di sistema e' stato rimosso**; resta solo
*Utente di sistema*. Stato verificato dopo ricarica della pagina. Backup in
`backup/20261201_ruoli_C_110910_PRIMA.md`, che contiene anche come riassegnarlo.

**Da tenere presente**: con il solo *Utente di sistema* Chiara potrebbe non riuscire piu' ad
aprire diverse aree di F&O, e quel profilo non coincide con quello di un utente acquisti
reale. Se il test deve rispecchiare un utente vero, serve assegnarle un ruolo applicativo
scelto dal business. Va anche detto che con i permessi di amministratore ha creato flussi e
connection reference: se qualcosa smette di funzionarle, questa modifica e' il primo posto
dove guardare.

---

## Test con l'utenza di Chiara senza ruolo admin (01/12/2026, pomeriggio)

Accesso a F&O come `C_110910@rina.org`, societa' **RSPA**, subito dopo la
rimozione del ruolo *Amministratore di sistema*. Dashboard e pannello Copilot
si aprono senza errori.

### 1. Le connessioni dei flussi non erano mai state autorizzate da lei

Al primo tool l'agente si e' fermato con:

> Let's get you connected first, and then I can find that info for you.
> Open connection manager to verify your credentials.

Il gestore connessioni (`copilotstudio.microsoft.com` ->
`bots/msdyn_fnocopilot` -> `user-connections`) mostrava, per la sua utenza:

| Connessione | Stato PRIMA |
|---|---|
| Fin & Ops Apps (Dynamics 365) x2 | Connected |
| RINA - Search Items | Not Connected |
| RINA - Create RDA Draft | Stale |
| RINA - Item Purchase History | Not Connected |
| RINA - Get Item Accounting Types | Not Connected |
| RINA - Get Category Accounts | Not Connected |
| RINA - Check Vendor | Not Connected |

**Non e' un effetto della rimozione del ruolo admin.** Sono connessioni
Invoker: ogni utente le autorizza per se', e lei non lo aveva mai fatto per
cinque di questi flussi. Backup dello stato in
`plans/backup/20261201_connessioni_C_110910_PRIMA.md`.

Autorizzate tutte e sei su sua richiesta. Nessuna credenziale inserita: la
finestra *Create or pick connections* proponeva gia' la connessione
`C_110910@rina.org`, bastava Submit. Stato finale: tutte Connected.

### 2. Con le connessioni a posto, il flusso fallisce lo stesso

Domanda posta in italiano, in una conversazione nuova. Risposta dell'agente:

> Sorry, the bot can't talk for a while. It's something the bot's owner needs
> to address. Error code: **FlowActionBadGateway**.

Riproducibile: due conversazioni distinte (`97Uqi4CQY8m7tiTXqvF0m9-eu` alle
14:08:43 UTC, `CKLWEPWD5OG4jaNiQF3gt9-eu` alle 14:10:39 UTC), stesso esito.

### 3. La causa vera, dalla cronologia esecuzioni

Run di `RINA - Get Category Accounts` del 01/12/2026 15:08, **Failed**, 24s:

> Flow run failed. Action 'Lista_utente' failed: An error has occurred.
> **User is not authorized to read view DirPersonUserEntity. Request denied.**
> clientRequestId: 2f35fa97-bcad-491e-869a-a6208cc8b05f

Sequenza: `When an agent calls the flow` (0s, ok) -> `Conti categoria` (24s,
ActionFailed) -> `Lista utente` (24s, **Forbidden**). I passi successivi
(`Lista system user`, `Lista assegnazione`, `Lista categoria nome`) non sono
nemmeno partiti.

### 4. Perche' questo conta

Il meccanismo con cui il flusso ricava la societa' dell'utente passa dalla
lettura di `DirPersonUserEntity`. Quella lettura **richiede un privilegio che
il solo ruolo *Utente di sistema* non da'**. Finora i test erano passati
perche' chi li faceva era amministratore.

Conseguenza di progetto, non incidente di oggi: **un addetto acquisti reale,
che amministratore non sara', vedrebbe lo stesso `FlowActionBadGateway`.**
La rimozione del ruolo a Chiara non ha rotto niente, ha solo reso visibile
un difetto che c'era gia'.

Due strade, in ordine di preferenza:
1. Dare al ruolo degli utenti dell'agente il privilegio di lettura su
   `DirPersonUserEntity` (o il duty che lo contiene). E' la soluzione vera.
2. Rimettere ad Chiara *Amministratore di sistema*. Fa ripartire i test ma
   nasconde di nuovo il problema, e il test tornerebbe a non dire nulla sul
   comportamento con un utente reale.

### 5. Altro osservato

- `RINA - Search Items` risulta girare in **Express mode**: banner
  *"Your flow ran successfully, using less than 1% of the data limit for
  Express mode"*, con il passo `Cerca articoli` a 29s. Express mode quindi non
  e' acceso solo su `Get Category Accounts`.
- L'agente **risponde in inglese a una domanda posta in italiano**
  (*"MMD | Which procurement category would you like me to check?"*): il
  difetto della lingua si presenta anche sulla sua utenza.

---

## Ruoli di Chiara allineati a quelli di Mantese (01/12/2026)

Profilo di riferimento scelto: **RM018 — Roberto Giusto MANTESE**
(`RM018@RINA.ORG`, societa' RSPA), addetto acquisti reale.

### Prima

`C_110910` aveva il solo ruolo *Utente di sistema*, residuo della rimozione
di *Amministratore di sistema* fatta in mattinata.

Conferma indipendente della perdita di privilegi: con la sua utenza la pagina
Utenti rispondeva *"Access Denied: You do not have sufficient permissions to
open the menu item sysuserinfopage"*.

### Dopo

Sette ruoli, identici a RM018:

| Ruolo |
|---|
| [RINew] IT Project Controller |
| [RInew] Gestione Pagamento Anticipato |
| [RINEW] Procurement |
| [RINew] Approvatore RdA |
| [RINew] Requestor e receiver base FO |
| [RINew] Requestor e receiver base WEB |
| Utente di sistema |

### Come

Pagina Utenti > C_110910 > *Assegna ruoli* > riquadro **"Copiare le
impostazioni da un utente o un gruppo"**, ID = `RM018`, *Includi
organizzazioni* = Si.

Attenzione per chi ripete l'operazione: il primo OK assegna **solo la riga
selezionata**, non tutta la lista. Serve spuntare la casella in testata per
prendere tutti i ruoli proposti. Qui e' servito ripetere il passaggio due
volte (prima `IT Project Controller` da solo, poi i cinque restanti).

Riferimento dei ruoli di origine in
`plans/backup/20261201_ruoli_RM018_riferimento.md`; stato precedente di
Chiara in `plans/backup/20261201_ruoli_C_110910_PRIMA.md`.

### Cosa resta da verificare

Se la domanda sulle categorie dal pannello Copilot di Chiara ora passa, il
privilegio su `DirPersonUserEntity` e' contenuto in uno di questi sei ruoli.
**Quale**, non lo sappiamo ancora: la copia in blocco fa funzionare il test ma
non isola il privilegio. Per saperlo servirebbe togliere i ruoli uno alla
volta, oppure leggere i privilegi dei singoli ruoli da *Configurazione
sicurezza*.

---

## Quale ruolo contiene il privilegio su DirPersonUserEntity (01/12/2026)

Strumento: **Amministrazione sistema > Sicurezza > Configurazione sicurezza**.
Il menu item e' `SysSecConfiguration` (NON `SysSecRoleManager`, che non
esiste: da' "L'oggetto menu item con nome syssecrolemanager non esiste").

Metodo: per ciascun ruolo, pulsante **Visualizza autorizzazioni** (permessi
effettivi, non solo i riferimenti diretti del ruolo), poi filtro sulla colonna
*Contesto\Risorsa* con `DIRPERSON`.

### Esito: nessuno dei sei ruoli

| Ruolo di Mantese | Autorizzazioni su DIRPERSON* |
|---|---|
| [RINEW] Procurement | nessuna |
| [RINew] Requestor e receiver base FO | nessuna |
| [RINew] Requestor e receiver base WEB | nessuna |
| [RINew] IT Project Controller | nessuna |
| [RINew] Approvatore RdA | nessuna |
| [RInew] Gestione Pagamento Anticipato | nessuna |

Controlli fatti per non prendere un falso negativo:
- il filtro funziona: con `*BANKACCOUNT*` su Procurement escono molte righe;
- la griglia conteneva davvero il ruolo giusto: tolto il filtro su
  *Approvatore RdA* compaiono le sue righe (PURCHREQ*, ECORESCATEGORY*).

### Limite del metodo, dichiarato

*Visualizza autorizzazioni* elenca risorse di tipo Tabella, Campo tabella,
Voce di menu, Controllo modulo. **Non ho osservato alcuna riga di tipo
"Entita' dati"**, quindi non posso escludere del tutto che la vista non copra
le view come `DirPersonUserEntity`. Le view in F&O di norma compaiono fra le
tabelle, il che rende l'assenza significativa, ma non e' una prova chiusa.

Il confronto con *Amministratore di sistema* non aiuta: nome AOT `-SYSADMIN-`,
nessun riferimento esplicito (ne' compiti, ne' privilegi, ne' tabelle), perche'
"dispone dell'accesso a tutti gli elementi del sistema e non puo' essere
modificato". Il suo accesso non passa da privilegi elencabili.

### Conclusione operativa

Due letture possibili, e la prova che le separa e' empirica:

1. **Se il test con Chiara ora passa**: il privilegio arriva da uno dei sei
   ruoli e la vista non lo mostrava. Si isola togliendo i ruoli uno alla volta.
2. **Se il test fallisce ancora** con lo stesso
   `User is not authorized to read view DirPersonUserEntity`: nessun ruolo da
   addetto acquisti concede quella lettura, e va **aggiunto un privilegio
   apposta** al profilo degli utenti dell'agente. E' l'ipotesi piu' probabile
   alla luce di quanto sopra.

In entrambi i casi il punto per chi gestisce la sicurezza resta: il flusso
`Get Category Accounts` ricava la societa' leggendo `DirPersonUserEntity`, e
quella lettura deve essere concessa esplicitamente agli utenti finali.

---

## Test ripetuto con i ruoli di Mantese: FALLISCE ANCORA (01/12/2026, 18:23)

Utenza `C_110910` con i sette ruoli di RM018, societa' RSPA, pannello Copilot
in F&O, conversazione nuova, stessa domanda in italiano.

Risposta dell'agente:

> Sorry, the bot can't talk for a while. It's something the bot's owner needs
> to address. Error code: **FlowActionBadGateway**.
> Conversation ID: 3RRm5eFvO9WGtvGSulaQYp-eu. Time (UTC): 12/1/2026 5:22:47 PM.

Run di `RINA - Get Category Accounts` del 01/12/2026 18:23, **Failed**:

> Flow run failed. Action 'Lista_utente' failed: An error has occurred.
> **User is not authorized to read view DirPersonUserEntity. Request denied.**
> clientRequestId: bf32cb68-45c3-4080-8b00-68bd814f766a

Errore **identico** a quello delle 15:08, quando Chiara aveva il solo
*Utente di sistema*. Passo `Lista utente` di nuovo in Forbidden, a 28s.

### Cosa e' ora dimostrato

1. **L'analisi di Configurazione sicurezza era corretta.** Nessuno dei sei
   ruoli di Mantese concede la lettura di `DirPersonUserEntity`; la vista
   *Visualizza autorizzazioni* non era cieca su quel tipo di risorsa.
2. **Non e' un problema dell'utenza di Chiara.** E' il profilo di un addetto
   acquisti reale a non bastare: con i ruoli esatti di Mantese l'agente non
   funziona.
3. Di conseguenza **Mantese stesso, oggi, non potrebbe usare l'agente** per le
   domande sulle categorie. I test passati funzionavano solo perche' chi li
   eseguiva era amministratore.

### Azione richiesta a chi gestisce la sicurezza F&O

Concedere agli utenti dell'agente il **diritto di lettura su
`DirPersonUserEntity`**, aggiungendo il privilegio corrispondente a uno dei
ruoli del profilo acquisti (o creando un privilegio dedicato da affiancare).
Senza questo, `Get Category Accounts` non parte per nessun utente non
amministratore.

Alternativa tecnica da valutare lato progetto, se il privilegio non fosse
concedibile: cambiare il modo in cui il flusso ricava la societa', evitando
la lettura di `DirPersonUserEntity`.

---

## Batteria completa di test con utenza non-admin (01/12/2026, 18:30-18:40)

Utenza `C_110910` con i sette ruoli di RM018, societa' RSPA, conversazione
nuova per ogni domanda, tutte poste in italiano.

| Domanda | Flusso chiamato | Esito | Causa |
|---|---|---|---|
| Conti contabili della categoria Carbon Credit | Get Category Accounts | **Failed** | `DirPersonUserEntity` non leggibile |
| Tipi di contabilizzazione (generica) | **nessuno** | Risposta di chiarimento, in italiano | l'agente chiede un codice articolo o una categoria |
| Codice articolo `SE707501.0002` | Search Items | **Failed** | `EcoResProductV2Entity` non leggibile |
| Verifica fornitore Enel in anagrafica | **nessuno** | "Non e' stato possibile verificare..." | nessuna run: il tool non e' stato invocato |
| Storico acquisti di `SE707501.0002` | Search Items | **Failed** (1s) | `EcoResProductV2Entity` non leggibile |

### Difetto 1 — i privilegi mancanti sono almeno due, non uno

Oltre a `DirPersonUserEntity`, viene fuori una seconda entita':

> Flow run failed. Action 'Lista_prodotti_1' failed: An error has occurred.
> **User is not authorized to read view EcoResProductV2Entity. Request denied.**
> clientRequestId: 0e27e368-6e4a-4711-8f6e-a72872f310e
> (secondo caso: a680fe98-210a-45d4-b3bd-62c0fcc64708)

`Search Items` era passato tutte le volte fino al 30/11 compreso; le tre run
di oggi, le prime con utenza non amministrativa, sono tutte **Failed**.

Non e' quindi un problema del singolo flusso: **e' l'intero set di entita'
usate dall'agente a non essere accessibile a un utente non amministratore.**
Prima di chiedere i privilegi conviene censire tutte le entita' lette dai sei
flussi, non solo le due emerse qui.

### Difetto 2 — Check Vendor non viene nemmeno invocato

Alla richiesta sul fornitore l'agente ha risposto *"Non e' stato possibile
verificare se il fornitore Enel e' gia' censito nell'anagrafica fornitori"*,
ma la cronologia di `RINA - Check Vendor` **non registra nessuna run oggi**
(ultime run 28-29/11, tutte Succeeded).

E' il caso piu' insidioso dei due: l'agente comunica un esito negativo senza
aver eseguito lo strumento, e senza alcun segnale di errore. Un utente
leggerebbe "il fornitore non risulta verificabile" e andrebbe avanti.
Da capire se dipende dalla descrizione del tool, dal routing dell'agente o da
un fallimento silenzioso a monte.

### Difetto 3 — lingua incostante, confermato

Stessa utenza, stessa sessione, domande in italiano: la prima risposta della
giornata e' arrivata in inglese (*"MMD | Which procurement category would you
like me to check?"*), quelle successive in italiano. Non e' un problema di
lingua dell'utente: e' incostante da una risposta all'altra.

### Nota su Item Purchase History

Mai raggiunto. Per lo storico acquisti l'agente passa prima da `Search Items`
per risolvere l'articolo, e li' si ferma. Il flusso in se' potrebbe funzionare:
non e' stato possibile verificarlo finche' `Search Items` e' bloccato.
