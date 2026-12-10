# Test in F&O dei cinque tool sul sidecar — 29/11/2026

Sessione F&O: `rina-uat-clm.sandbox.operations.eu.dynamics.com`, societa **RSSE**, utenza `C_110912@rina.org`, pannello Copilot nativo (non Teams).

La sessione precedente era scaduta: riaperta con "Inizia nuova sessione". **Nessuna scheda di consenso ricomparsa** — la connessione autorizzata il 28/11 regge alla riapertura della sessione F&O.

## Esiti

| # | Tool | Domanda | Esito |
|---|---|---|---|
| 1 | Search Items | "Cerca articoli per manutenzione attrezzature" | Dati reali, sei articoli |
| 2 | Check Vendor | "Verifica il fornitore SUP000024191" | Dati reali, fornitore bloccato |
| 3 | Item Purchase History | "Mostrami lo storico acquisti dell'articolo SE153002.0001" | Risponde: nessun acquisto precedente |
| 4 | Get Item Accounting Types | "Quali tipi contabili sono previsti per l'articolo SE153002.0001?" | Due tipi, chiede quale usare |
| 5 | Get Category Accounts | "Quali conti contabili sono associati alla categoria di acquisto…" | Due conti, con il raccordo al tipo scelto |

Tutte le risposte **in italiano**, tutte con prefisso `MMD |`, nessuna richiesta di connessione, nessuna richiesta della societa.

## Risposte, per esteso

**1 — Search Items.** `SE152002.0001` Manutenzione attrezzature tecnologiche; `SE153002.0001` Manutenzione impianti di laboratorio; `SE153003.0001` Manutenzione microscopi elettronici; `SE153005.0001` Manutenzione altre apparecchiature specialistiche di laboratorio; `SE105001.0001` Manutenzione apparecchiature elettriche; `MA101036.0001` Fornitura ricambi per attrezzature. Poi: *"Inoltre, SE152001.0001 - Manutenzione attrezzature di produzione non e rilasciato nella societa RSSE"*.

**2 — Check Vendor.** *"Il fornitore SUP000024191 risulta registrato come ANALYSIS MEDLAV S.A.S. di R.GAVAZZOLI, ma e attualmente bloccato per tutte le operazioni e quindi non e utilizzabile per un acquisto."*

**3 — Item Purchase History.** *"Per l'articolo SE153002.0001 Manutenzione impianti di laboratorio non risultano acquisti precedenti nella societa corrente."*

**4 — Get Item Accounting Types.** `1` Costo OPEX indiretto; `J` Investimento CAPEX. Poi chiede quale usare — comportamento atteso.

**5 — Get Category Accounts.** Tipo `1` → conto `411512` Manutenzione di attrezzature e macchine d'ufficio (Expense); tipo `J` → conto `111600` Transitorio immobilizzazioni materiali in corso (Asset). Chiude raccordando alla scelta precedente: *"Per il tipo 1 che hai selezionato, il conto e quindi 411512."*

## Cosa dicono questi test

**La societa arriva.** Due risposte la nominano correttamente: la 1 dice *"non e rilasciato nella societa RSSE"* e la 3 dice *"nella societa corrente"*. La sessione F&O e su RSSE. Nessuna risposta chiede all'utente quale societa usare.

### `CompanyId` arriva — verificato sulla run

Aperta la run di `RINA - Search Items` delle 10:15 (`08584056631823558522158306356CU26`,
Succeeded, 1m 14s, **nessun errore sul trigger**). Negli output grezzi del trigger
*When an agent calls the flow*:

```json
"body": {
  "text": "manutenzione, attrezzature",
  "text_1": "C_110912@rina.org",
  "text_2": "RSSE"
}
```

Tre campi, non due: `Keywords`, `UserEmail` e **`CompanyId` = `RSSE`**, la societa della
sessione F&O. La formula `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` **si
risolve**, e il valore arriva al flusso.

**Questo smentisce la sezione 2 del documento del 28/11**, dove avevo scritto che
`CompanyId` non arrivava. Il body a due campi che avevo letto apparteneva a una
invocazione partita dall'**agente custom**, dove quell'input era su *Dynamically fill with
AI* e il modello non lo riempiva — poi l'ho rimosso del tutto. Dal **sidecar** il
parametro passa, e passa da sempre: era la configurazione messa il 28/11 pomeriggio, la
cui correttezza avevo poi messo in dubbio a torto. Documento del 28/11 annotato.

**Ricaduta utile: dice anche quale percorso ha risposto oggi.** La presenza di `text_2`
identifica il sidecar. I cinque test di oggi sono passati per i tool del sidecar, non per
quelli dell'agente custom.

**La continuita fra tool regge.** La risposta 5 si ricorda la scelta fatta nella 4 e la usa. Il raccordo fra i tool non e una somma di risposte isolate.

**`SE105001.0001` ricompare**, nella risposta 1, insieme agli altri. E lo stesso difetto noto gia segnalato: resta aperto.

**Lingua: in F&O risponde in italiano.** Nel canale di valutazione risponde in inglese. La differenza e del canale, non dell'agente; conferma che il fallimento Meaning match della suite e un artefatto dell'ambiente di test.

## Non verificato oggi

- Il comportamento con una seconda utenza su una societa diversa — testo della richiesta pronto in `20261128_richiesta_prova_seconda_utenza.md`.
- La coesistenza con i tool dell'agente custom, ancora attivi: il sidecar ha comunque due strade per la stessa domanda, e oggi ne ho verificata una sola.
- Le altre tre run di oggi (10:18, 10:19, 10:21): non aperte, ho letto solo la prima.

---

# Seconda parte — cambio societa': RSSE → RSPA

Cambiata la societa' della sessione F&O a **RSPA** (`?cmp=RSPA`), stessa utenza, **stessa identica domanda**: *"Cerca articoli per manutenzione attrezzature"*.

## Il risultato cambia, e cambia molto

| | RSSE | RSPA |
|---|---|---|
| Articoli **disponibili** | sei, elencati come utilizzabili | **nessuno** |
| Articoli **da richiedere** | uno (`SE152001.0001`) | **sette**, l'intero elenco |
| `SE105001.0001` | fra i disponibili | fra quelli da richiedere |
| `MA101036.0001` | presente | assente |

Su RSPA la risposta si apre con *"Nessun articolo pertinente alla manutenzione attrezzature risulta rilasciato nella tua societa'"* e prosegue con la sezione **"Articoli presenti in Dynamics ma da richiedere"**: `SE152001.0001`, `SE152002.0001`, `SE153001.0001`, `SE153002.0001`, `SE153003.0001`, `SE153005.0001`, `SE153006.0001`. Chiude con una nota di merito — *"I codici SE identificano servizi per il funzionamento interno dell'azienda e quindi costi indiretti"* — e con l'offerta dell'elenco completo.

La risposta e' **corretta e utile**: distingue cio' che si puo' usare da cio' che va richiesto, invece di dire solo "non trovato". Il comportamento differenziato per societa' c'e'.

## Ma il percorso e' un altro, e questo e' il risultato importante

Aperte le run. **Su RSPA la domanda non e' passata dal sidecar.** Body del trigger, run `08584056605575738757535692727CU10` (10:58):

```json
"body": {
  "text": "manutenzione,attrezzatura,riparazione,macchina",
  "text_1": "C_110912@rina.org"
}
```

Due campi, **niente `text_2`**: e' l'agente custom. Ripetuta la stessa domanda una seconda volta, run `08584056603701702200083025623CU16`, di nuovo due campi e keyword ancora diverse (`manutenzione,attrezzatura,impianto,macchina`). **Due prove su due sul percorso custom.**

Su RSSE, un'ora prima, la stessa domanda era andata sul sidecar con `text_2: "RSSE"`.

### Cosa significa

**La stessa domanda viene instradata su percorsi diversi in momenti diversi.** I tool dell'agente custom e quelli del sidecar coesistono nella lista dell'orchestratore, e la scelta fra i due non e' governata da noi. Non ho elementi per dire che dipenda dalla societa': piu' probabilmente dipende dalla conversazione, ed e' semplicemente non deterministica.

**Il difetto che questo produce e' latente, non visibile.** Sul percorso custom `CompanyId` non arriva e il flusso ricade sul default dell'utente. Per `C_110912@rina.org` quel default e' RSPA — quindi in questa prova la risposta e' uscita giusta **per coincidenza**, non perche' il contesto di sessione sia stato rispettato. Con un utente il cui default non coincide con la societa' su cui sta lavorando, la stessa domanda darebbe la risposta della societa' sbagliata, senza alcun segnale d'errore.

### Conseguenza operativa

Questo e' l'argomento che mancava per **spegnere i tool dell'agente custom**. Finche' restano accesi:
- meta' delle risposte ignora la societa' della sessione;
- l'esito dei test non e' riproducibile, perche' non si sa quale percorso rispondera';
- il difetto resta invisibile su questa utenza e si manifesterebbe sugli utenti reali.

Non l'ho fatto: e' una modifica alla configurazione, fuori dal perimetro di una prova.

## Nota: il test sulla societa' resta da rifare pulito

Il confronto RSSE/RSPA qui sopra mette a confronto **due societa' e due percorsi insieme**. Per attribuire la differenza alla sola societa' serve ripetere la prova su RSPA facendola passare dal sidecar, cioe' dopo aver spento i tool custom.

---

# Terza parte — spegnimento dei tool custom: **fallito e ripristinato**

## Backup

Esportata la soluzione `Dynamics 365 F&O Procurement Expert` **1.0.0.6** Unmanaged, salvata in
`backup/20261129_pre_spegnimento_tool_custom/`. Quella del 28/11 (1.0.0.5) non rifletteva piu'
lo stato, perche' nel frattempo avevo rimosso l'input `CompanyId` dall'agente custom.

## Stato della lista Tools del sidecar, prima della modifica

Quindici tool. La colonna **Available to** dice a quale agente appartiene ciascuno: ce ne sono
tre — il sidecar `Copilot for finance and operations apps`, l'agente custom
`RINA Procurement & MMD Assistant`, e un terzo, `RDA Creation Assistant`, che non e' nostro.

| Tool | Available to | Enabled |
|---|---|---|
| MCP Dynamics 365 ERP RDA | RDA Creation Assistant | On |
| MCP Dynamics 365 ERP Procurement & MMD | RINA Proc & MMD | Off |
| RINA - Check Vendor | RDA Creation Assistant | On |
| RINA - Check Vendor | **sidecar** | On |
| RINA - Create RDA Draft | RDA Creation Assistant | Off |
| RINA - Get Category Accounts | **sidecar** | On |
| **RINA - Category Ledger Accounts** | **RINA Proc & MMD** | **On** |
| RINA - Get Item Accounting Types | **sidecar** | On |
| RINA - Get Item Accounting Types | RDA Creation Assistant | On |
| **RINA - Get Item Accounting Types** | **RINA Proc & MMD** | **On** |
| RINA - Item Purchase History | **sidecar** | On |
| RINA - Search Items | **sidecar** | On |
| RINA - Search Items | RDA Creation Assistant | On |
| RINA - Search Items | **sidecar** | Off |
| **RINA - Search Items** | **RINA Proc & MMD** | **On** |

Tre tool attivi dell'agente custom, in grassetto. Spenti quelli, agente pubblicato (11:34).
Verificato dopo la pubblicazione: i tre spegnimenti **hanno retto** (la memoria
`rina-company-sessione-dataareaid` avvertiva che spegnendo dal figlio tornano On; spegnendo
dalla lista del padre non succede).

## L'esito: la ricerca articoli smette di funzionare

Stessa domanda su RSPA, due volte, la seconda in una conversazione nuova. Risposta:

> *"Articoli disponibili nella tua societa': **Non e' stato possibile verificare** quali
> articoli siano attualmente rilasciati nella tua societa'. (…) La verifica operativa degli
> articoli correnti resta necessaria prima di indicare un codice utilizzabile."*

E nel run history di `RINA - Search Items`: **nessuna run dopo le 11:01.** Due domande, zero
invocazioni. Il flusso non e' stato chiamato affatto.

Il tool `RINA - Search Items` del **sidecar** era acceso e disponibile, eppure non e' stato
usato. La risposta conserva il prefisso `MMD |`, quindi a rispondere e' ancora l'agente custom:
l'orchestratore continua a delegare a lui, ma lui non ha piu' i suoi strumenti, e **non ripiega
su quelli del sidecar**.

## Ripristino

Riaccesi i tre tool, stato verificato identico a quello di partenza, agente ripubblicato
(11:43). Nuova prova su RSPA: la ricerca **funziona di nuovo** — *"Nessun articolo pertinente
e' attualmente rilasciato in RSPA. Articoli presenti in Dynamics ma da richiedere: SE152001.0001
…, SE152002.0001 …"*. L'ambiente e' come lo avevo trovato.

## Cosa ho imparato, e dove sbagliavo

**La mia ipotesi era sbagliata.** Avevo scritto che i due set di tool sono "due strade per la
stessa domanda" e che spegnere il custom avrebbe lasciato in piedi quella del sidecar. Non e'
cosi': **non sono due strade alternative, sono due anelli della stessa catena.** Il sidecar
delega all'agente custom, che e' quello che porta le regole di business (il prefisso `MMD |`, le
categorie, la distinzione rilasciato/da richiedere). I tool del sidecar servono l'orchestratore
quando risponde lui; quando delega al figlio, servono i tool del figlio.

**Ne segue che il problema vero e' un altro.** L'instradamento non deterministico osservato
stamattina non si risolve spegnendo un ramo: **vanno allineati i due rami**, cioe' dare anche al
tool `RINA - Search Items` dell'agente custom l'input `CompanyId` dal contesto di sessione.
Proprio quell'input che il 28/11 avevo **rimosso** da quel tool, perche' era su *Dynamically
fill with AI* e il modello chiedeva la societa' invece di rispondere.

La strada da provare e' quindi: rimetterlo, ma come **Custom value** con la formula
`Global.PA_Copilot_ServerForm_UserContext.dataAreaId`, la stessa che funziona sul sidecar —
non come *Dynamically fill with AI*. Il 28/11 non ci ero riuscito perche' la scheda *Formula*
del picker non era raggiungibile alla larghezza di finestra di allora; con la finestra allargata
dovrebbe essere accessibile.

**Non verificato:** se quella formula si risolva anche nel contesto dell'agente figlio. La
memoria `rina-company-sessione-dataareaid` dice di no — le variabili del padre non diventano
variabili globali del figlio. Se cosi' fosse, la strada giusta non e' l'input ma spostare le
regole di business dentro il sidecar, operazione ben piu' grossa.

---

# Quarta parte — `CompanyId` come Custom value sul tool custom: **non e' possibile**

Tool `RINA - Search Items` dell'agente custom `RINA Procurement & MMD Assistant`
(`actions-adaptive/0551a81a-cf9d-4a95-ba94-99f1b0fe468d`), aperto dalla lista Tools.

Input di partenza: `Keywords` (Dynamically fill with AI) e `UserEmail` (Custom value =
`User.PrincipalName`). `CompanyId` assente, come l'avevo lasciato il 28/11.

## I passaggi

1. **Add input → CompanyId.** Compare con *Dynamically fill with AI*.
2. **Fill using → Custom value.** Il campo Value resta vuoto: *"Missing required property
   'Value'"*.
3. **"…" accanto al campo → "Choose a variable".** Quattro schede: Custom, System,
   Environment, **Formula**. Con la finestra allargata la scheda Formula **e' raggiungibile**
   (il 28/11 non lo era: quello era davvero solo un problema di larghezza).
4. **Cercata la variabile.** Digitato `Copilot` nella ricerca: **nessun risultato ne' in
   System ne' in Custom**.
5. **Scritta la formula a mano** nella scheda Formula:
   `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`.

## L'esito: il validatore la rifiuta

> Type: **Blank**
> ❌ *"Name isn't valid. 'PA_Copilot_ServerFor…'"*
> ❌ *"The '.' operator cannot be used on Error values."*

Non e' un problema che si manifesterebbe a runtime: **Power Fx non riconosce il nome**, perche'
quella variabile **non esiste nel contesto dell'agente figlio**. Conferma diretta di quanto
gia' scritto nella memoria `rina-company-sessione-dataareaid`: le variabili del padre non
diventano variabili globali del figlio.

**La strada dell'input e' chiusa.** Non e' un dettaglio di configurazione da sistemare: il
figlio non ha accesso al contesto di sessione F&O, punto.

## Ripristino, e una cosa sistemata per strada

Annullata la formula, rimosso l'input `CompanyId`, tool riportato a `Keywords` + `UserEmail`.

**Nota operativa che vale la pena ricordare:** uscendo dalla scheda senza salvare, la modifica
**non viene scartata** — rientrando, l'input `CompanyId` con Custom value vuoto era ancora li',
in bozza. Per azzerare davvero lo stato bisogna rimuovere la riga e **salvare**. L'ho fatto: il
contenuto salvato e' identico a quello del 28/11.

**Effetto collaterale positivo:** la colonna Errors del tool segnava **2** con
`Last modified: 15 hours ago`, cioe' dal mio intervento del 28/11 — avevo lasciato il tool in
stato d'errore senza accorgermene. Dopo questo salvataggio la colonna e' **vuota**.

Agente custom ripubblicato. Prova finale su RSPA:

> *"Per manutenzione attrezzature, in **RSPA** non risultano articoli pertinenti attualmente
> rilasciati. In Dynamics risultano invece SE152001.0001 - Manutenzione attrezzature di
> produzione - Servizio e SE152002.0001 - Manutenzione attrezzature tecnologiche - Servizio,
> entrambi non sono rilasciati nella tua societa' e devono essere richiesti/estesi prima di
> poter essere utilizzati."*

Funziona e nomina la societa' giusta. **Ambiente come prima, piu' pulito di prima.**

## Dove siamo, sul problema della societa'

Le due strade tentate sono entrambe chiuse:

| Strada | Esito |
|---|---|
| Spegnere i tool custom e lasciare solo il sidecar | **No** — la catena si rompe, il flusso non viene piu' invocato |
| Dare al tool custom `CompanyId` dal contesto di sessione | **No** — la variabile non esiste nel figlio, Power Fx la rifiuta |

Resta la terza, che e' di sostanza e non di configurazione: **portare le regole di business
dentro il sidecar**, cosi' che l'orchestratore risponda da solo senza delegare al figlio. E'
un lavoro grosso e va deciso, non improvvisato.

Da notare pero' che **il difetto resta latente**: in tutte le prove di oggi, anche quelle
passate dal percorso custom, la societa' nelle risposte era quella giusta. Il fallback "user
default company" coincide con la societa' su cui lavoro. Serve la **prova con una seconda
utenza** per sapere quanto il problema morda davvero sugli utenti reali — ed e' questa, non
altro, la verifica che adesso darebbe l'informazione piu' utile.
