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
