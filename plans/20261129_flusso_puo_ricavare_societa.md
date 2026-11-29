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
