# Fix applicato: CompanyId passato allo storico acquisti

Data: 11/12/2026. Modifica eseguita e **pubblicata** in `rina-uat-clm`, utenza Raffaele MORIGONI
(`C_110912@rina.org`). Backup pre-modifica in
[20261211_backup_registrazione_item_purchase_history.md](20261211_backup_registrazione_item_purchase_history.md).

## Cosa e' cambiato

Sullo strumento **RINA - Item Purchase History** dell'orchestratore
*Copilot for finance and operations apps* e' stato aggiunto il terzo input, prima non mappato:

| Input name | Fill using | Value |
|---|---|---|
| `ItemNumber` * | Dynamically fill with AI | *(invariato)* |
| `UserEmail` * | Custom value | `User.PrincipalName` *(invariato)* |
| **`CompanyId`** | **Custom value** | **`Global.PA_Copilot_ServerForm_UserContext.dataAreaId`** *(nuovo)* |

Il valore e' memorizzato come formula (icona `fx`), non come variabile semplice: e' il modo in
cui Copilot Studio salva un riferimento a una proprieta' di un record. Il tooltip del campo
conferma il percorso completo `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`.

Nient'altro e' stato toccato: nome, descrizione, flusso collegato, "Available to", Enabled e
Completion ("Don't respond (default)") restano come prima.

## Esiti

- Salvataggio: **riuscito**, messaggio "The tool was saved."
  Il banner della soluzione gestita ("you can't modify existing tools") **non ha bloccato**
  l'aggiunta di un input. Il rischio che avevo segnalato ieri non si e' materializzato.
- Pubblicazione: **riuscita**. L'intestazione dell'agente e' passata da "Published 12/2/2026"
  a "Published 12/11/2026". L'opzione "Force newest version" e' stata lasciata **deselezionata**,
  per non interrompere eventuali conversazioni Teams in corso.

## Nota di metodo scoperta stasera

La pagina di uno strumento si carica correttamente **solo con il pannello Test chiuso**.
Con il pannello Test aperto si ottiene una mezza pagina: dall'URL diretto i Details sono giusti
ma la sezione Inputs e' vuota; arrivando dall'elenco Tools gli Inputs ci sono ma il campo **Name
e' vuoto** con l'errore "Add a display name". Salvare in quel secondo stato azzererebbe il nome
dello strumento — e il pulsante Save si abilita lo stesso. Chiudere il pannello Test prima di
aprire la pagina di uno strumento.

## Cosa resta da fare

**La verifica sul campo non e' stata eseguita.** Serve una sessione F&O: ho aperto
`rina-uat-clm.sandbox.operations.eu.dynamics.com/?cmp=RSSE`, il selettore account ha chiesto la
password per `C_110910` e mi sono fermato li'.

Quando la sessione c'e', la prova e' la D4 della baseline, in una conversazione pulita
(ricaricare la pagina per intero):

> Qual e' lo storico acquisti dell'articolo MA101001.0001?

Cosa guardare, in ordine:
1. la risposta **non** deve essere la sentinella `COMPANY_NOT_PROVIDED` / "nessun ordine";
2. nella run history del flusso
   (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`), aprire gli **input della singola run** e verificare
   che `CompanyId` arrivi valorizzato con la societa' di sessione (RSSE se si entra con `?cmp=RSSE`);
3. ripetere entrando con una societa' diversa, per confermare che il valore **segue la sessione**
   e non e' la societa' predefinita dell'utente.

Il punto 2 e' quello che conta davvero: la run risulta "Succeeded" anche quando il parametro
manca, ed e' esattamente il motivo per cui il difetto e' rimasto invisibile per settimane.

Da rieseguire anche le cinque ripetizioni D4 della baseline, visto che la modifica invalida
quella misura per questa domanda.

## Primo tentativo di verifica (11/12, sera): bloccato dalle connessioni utente

Sessione F&O come Chiara (`C_110910`), societa' **RSSE**, conversazione pulita.
Alla domanda D4 l'agente non risponde con la sentinella: risponde con una scheda di sistema

> "Let's get you connected first, and then I can find that info for you. **Open connection
> manager** to verify your credentials. Once the connection is ready, retry your request."
> [Retry] [Cancel]

Premuto *Retry*: stessa scheda. Ricaricata la pagina per intero e ripetuta la domanda in una
conversazione nuova: stessa scheda.

**Non e' un difetto del nostro mapping.** Provata anche la D1
("Che codice devo usare per la manutenzione di attrezzature?"), che usa `Search Items` — uno
strumento che non abbiamo toccato: stessa identica scheda. Quindi il blocco e' a monte, sulla
connessione dell'utente, non sul parametro `CompanyId`.

### Perche' succede
Nella sezione *Additional details* dello strumento, il campo **"Credentials to use"** vale
**"End user credentials"**. Con questa impostazione ogni utente finale deve autorizzare di
persona la connessione usata dagli strumenti. Chiara l'aveva gia' fatto — la baseline del 10/12
ha prodotto 22 run riuscite — e ha smesso di valere oggi.

L'unico evento intermedio noto e' la **ripubblicazione** dell'agente dopo la modifica della
definizione dello strumento. E' coerente: cambiando la definizione di uno strumento che usa le
credenziali dell'utente finale, Copilot Studio richiede un nuovo consenso.

**Questa e' una conseguenza operativa da mettere nella lista pre-go-live**: ogni
ripubblicazione che tocca la definizione di uno strumento puo' costringere *tutti* gli utenti a
riautorizzare la connessione una volta. Chi testa va avvisato, e va messo in conto nel piano di
rilascio.

### Perche' non l'ho risolto io
Il link "Open connection manager" apre
`copilotstudio.microsoft.com/.../user-connections` **con l'identita' della sessione Copilot
Studio del browser**, che qui e' `C_110912` (Raffaele). Risultato:
"User did not have access to the conversation / You don't have permission to manage connections
of the agent". La riautorizzazione la puo' fare solo l'utente stesso, dalla propria sessione, ed
e' un consenso su un suo account: non la faccio al posto suo.

### Da fare alla prossima occasione
1. Chiara apre il pannello Copilot in F&O, clicca "Open connection manager" dalla scheda e
   riautorizza la connessione; poi *Retry*.
2. In alternativa, rifare la prova con l'utenza `C_110912`, la cui connessione
   *Fin & Ops Apps (Dynamics 365)* risulta **Connected** nell'ambiente.
3. Poi i tre controlli gia' elencati sopra, a partire dagli input della singola run.

### Annotazione a margine
Nell'elenco connessioni dell'ambiente due connessioni **Microsoft Copilot Studio** risultano in
stato **"Reconnect"** (ultima modifica 4 giorni fa). Non risultano intestate a `C_110912`. Non
e' dimostrato che c'entrino con quanto sopra, ma sono da sistemare comunque.

### Perche' non si riesce nemmeno ad aggiungere le credenziali

Provato anche da parte di Raffaele: stesso muro. La pagina "Manage your connections" si apre
sempre come `C_110912@rina.org` e risponde

> "User did not have access to the conversation."
> "You don't have permission to manage connections of the agent"

La causa e' un **disallineamento di identita' nel browser**: la sessione web di
`copilotstudio.microsoft.com` e' quella di Raffaele (`C_110912`), mentre la conversazione
Copilot da riautorizzare appartiene alla sessione F&O di Chiara (`C_110910`). La pagina delle
connessioni vuole la stessa identita' della conversazione. Finche' le due non coincidono non
compare nessun pulsante per aggiungere la connessione: non e' un permesso mancante, e' la
conversazione sbagliata.

Vie d'uscita, in ordine di praticita':
1. **Allineare le due identita'**: usare F&O con la stessa utenza con cui il browser e' dentro
   Copilot Studio (`C_110912`), la cui connessione *Fin & Ops Apps* nell'ambiente e' gia'
   **Connected**. E' la via piu' rapida per chiudere la verifica del fix.
2. Far fare la riautorizzazione a Chiara dal **suo** browser, dove la sessione Microsoft e' la
   sua.
3. Cambiare, sullo strumento, *Credentials to use* da **End user credentials** a una connessione
   unica del maker. Toglie il consenso per utente, ma fa agire tutti con le stesse credenziali:
   si perde la segregazione per utente in F&O. **Non e' una scelta tecnica, e' una scelta di
   sicurezza**: da non prendere di corsa per sbloccare un test.

---

## 11/12/2026, sera — verifica chiusa: il fix funziona

### Cosa bloccava davvero

Con le identita' allineate (Raffaele dentro F&O con la **sua** utenza `C_110912`, la stessa del
browser su Copilot Studio) la pagina "Manage your connections" si e' aperta correttamente, e ha
mostrato lo stato **per singolo strumento**:

| Connessione | Stato iniziale |
|---|---|
| Fin & Ops Apps (Dynamics 365) | Connected |
| Fin & Ops Apps (Dynamics 365) | Connected |
| RINA - Check Vendor | Connected |
| RINA - Create RDA Draft | Connected |
| RINA - Search Items | **Stale** |
| RINA - Item Purchase History | **Stale** |
| RINA - Get Item Accounting Types | **Stale** |
| RINA - Get Category Accounts | **Stale** |

Quattro connessioni su otto scadute. **Tre di queste non erano state toccate dalla
ripubblicazione di stasera** (Search Items, Get Item Accounting Types, Get Category Accounts):
erano gia' in quello stato. Quindi lo "Stale" non e' un effetto collaterale del fix, e' una
condizione preesistente che ha mascherato il comportamento dell'agente. Sono esattamente gli
strumenti che reggono le domande su codici e contabilizzazione.

La riautorizzazione (link *Review* su ogni riga) apre un dialogo **"Create or pick connections"**
con gia' selezionata la connessione *Fin & Ops Apps (Dynamics 365)* intestata a
`C_110912@rina.org`, spuntata in verde: non chiede credenziali nuove, chiede conferma. Dopo
*Submit* e *Refresh* la riga passa a **Connected**. Fatto su tutte e quattro, su autorizzazione
esplicita di Raffaele. Ora le otto righe sono tutte **Connected**.

### Controllo 1 — la risposta: PASSATO

Sessione F&O ricreata (era scaduta per inattivita'), societa' **RSSE**, utenza `C_110912`,
conversazione pulita. Domanda D4:

> Qual e' lo storico acquisti dell'articolo MA101001.0001?

Risposta, dopo ~35 secondi di "Operazione in corso...":

> MMD | Per l'articolo MA101001.0001 – Fornitura materiale cancelleria risulta questo storico
> acquisti in RSSE:
> - Ordine RSSEPO24020137, data 07/12/2026
> - Fornitore: ALD AUTOMOTIVE ITALIA SRL (SUP000027050)
> - Quantita': 25
> - Prezzo unitario: 12,50
> - Importo: 312,50
> - Stato: Backorder
> - Categoria: MA101001

Dati reali, nessuna sentinella `COMPANY_NOT_PROVIDED`, nessuna scheda di connessione.

### Controllo 2 — gli input della run: PASSATO

Run history del flusso `25dfc123-bac1-f111-aaaf-7ced8d12eeda`, run **Dec 11, 03:35 PM**,
durata 39s, **Succeeded**. Raw outputs del trigger *When an agent calls the flow*:

```json
"body": {
  "text":   "MA101001.0001",
  "text_1": "C_110912@rina.org",
  "text_2": "RSSE"
```

`text_2` e' `CompanyId`: arriva **valorizzato con la societa' di sessione**. E' la prova diretta
che il mapping su `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` funziona a runtime.

### Controllo 3 — resta aperto

Ripetere entrando con una societa' diversa, per confermare che il valore **segue la sessione** e
non e' la societa' predefinita dell'utente. Serve scegliere una seconda legal entity su cui
l'utenza ha accesso e un articolo con storico in quella societa'.

### Conseguenze operative da portare ai colleghi

1. Il difetto della societa' sbagliata nello storico acquisti e' **chiuso**.
2. Prima del go-live va verificato lo stato connessioni **per ogni tester**, non solo per
   l'amministratore: lo stato *Stale* e' per utente, e si presenta senza preavviso come una
   scheda "Prima devi connetterti" che l'utente non sa interpretare.
3. Ogni ripubblicazione che cambia la definizione di uno strumento puo' richiedere un
   ri-consenso una tantum a tutti gli utenti. Va messo in conto nelle note di rilascio.
4. Chiara deve rifare il giro dalla **sua** sessione: la pagina delle connessioni vuole la stessa
   identita' della conversazione, quindi nessun altro puo' farlo al posto suo.

### Resta valido il difetto "risponde senza cercare"

Al primo tentativo di stasera, prima della riautorizzazione, l'agente aveva prodotto una risposta
plausibile in italiano che citava RSSE — **senza nessuna run del flusso**. E' un caso pulito del
difetto gia' noto: risponde senza interrogare la fonte. Da tenere separato da questo fix e da
indagare a parte.

### Cosa ho toccato
- Riautorizzate quattro connessioni utente (`C_110912`) dalla pagina delle connessioni
  dell'agente, confermando la connessione *Fin & Ops Apps* gia' esistente. Nessuna credenziale
  nuova inserita, nessuna connessione creata.
- Ricreata la sessione F&O scaduta scegliendo l'account gia' autenticato.
- Letture in Power Automate: nessuna modifica ai flussi.

---

## Controllo 3 — la societa' segue la sessione: PASSATO

### Come

Societa' disponibili all'utenza `C_110912` in UAT: **RGET** (RINA CONSULTING – GET S.r.l.),
**RICH** (RINA CHECK S.r.l.), **RPVS** (RINA Prime Value Services S.p.A.), **RSPA**
(RINA S.p.A.), **RSSE** (RINA SERVICES S.p.A.), **SSMS** (SSM S.r.l. test update).

Scelta **RSPA**. Sessione aperta con `?cmp=RSPA`, conversazione pulita, stessa utenza, stessa
domanda D4 (`MA101001.0001`).

### Risposta

> MMD | Per MA101001.0001 — Fornitura materiale cancelleria — non risulta un articolo rilasciato
> nella societa' RSPA. Di conseguenza non risulta uno storico acquisti dell'articolo disponibile
> per RSPA nelle informazioni verificate. Il codice esiste in Dynamics, ma deve essere
> richiesto/rilasciato nella societa' prima di poter essere utilizzato.

Risposta corretta e utile: distingue "il codice non esiste" da "il codice esiste ma non e'
rilasciato in questa societa'".

### La prova

In RSPA il flusso *Item Purchase History* **non viene chiamato** — e all'inizio sembrava il
difetto "risponde senza cercare". Non lo e'. Il flusso chiamato e' **`RINA - Search Items`**
(`ffcf795e-dd0a-a226-157a-615527d451ab`), due run alle 15:43 e alle 15:45, entrambe Succeeded.
L'agente interroga prima la ricerca articoli, scopre che l'articolo non e' rilasciato in RSPA e
si ferma li' senza chiedere lo storico. E' una catena **corretta**: non ha senso chiedere lo
storico di un articolo che nella societa' non esiste.

Input della run delle **15:45:50**:

| Campo | Valore |
|---|---|
| Keywords | `MA101001.0001` |
| UserEmail | `C_110912@rina.org` |
| **CompanyId** | **`RSPA`** |

Confronto con la run di *Item Purchase History* delle 15:35 (stessa utenza, stessa domanda,
sessione RSSE): `CompanyId` = **`RSSE`**.

Stesso utente, stessa domanda, due societa' di sessione diverse, due valori diversi:
**il valore segue la sessione F&O, non la societa' predefinita dell'utente.** Verifica chiusa.

### Due cose emerse per strada

1. Anche `Search Items` ha gia' l'input `CompanyId` e lo riceve valorizzato. Il meccanismo
   non e' isolato allo storico acquisti.
2. Il primo tentativo in RSPA (conversazione non pulita) aveva dato una risposta piu' vaga
   — "non e' disponibile nei dati recuperati" — pur avendo chiamato `Search Items`. Il secondo,
   da pagina ricaricata, ha dato la risposta precisa sopra. Conferma che **lo stato della
   conversazione influisce sulla qualita' della risposta**: i tester devono ricaricare la pagina
   per intero fra un caso e l'altro.

### Cosa ho toccato
- Cambiata la societa' di sessione F&O da RSSE a RSPA aprendo l'URL con `?cmp=RSPA`. Nessuna
  impostazione utente modificata.
- Solo letture in Power Automate.
