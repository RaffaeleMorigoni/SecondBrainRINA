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
