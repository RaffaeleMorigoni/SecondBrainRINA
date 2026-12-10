---
name: rina-company-sessione-dataareaid
description: La company della sessione F&O arriva all'agente in Global.PA_Copilot_ServerForm_UserContext.dataAreaId, non va dedotta dalle opzioni utente
metadata:
  type: reference
---

Copilot in F&O passa al chatbot **"Copilot in Finance and Operation"** tre variabili
globali di contesto, popolate in automatico per la sessione dell'utente
([doc Microsoft](https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/copilot/copilot-application-context)):

- `Global.PA_Copilot_ServerForm_UserContext` (Record)
  - **`dataAreaId`** — "the legal entity that the user is **currently signed in to**":
    la company della sessione a video, non quella predefinita nelle opzioni utente;
  - `userLanguageId` — la lingua scelta nelle User options (utile per il task 2325:
    \u00e8 generica e pi\u00f9 affidabile dell'euristica sul testo della domanda).
- `Global.PA_Copilot_ServerForm_PageContext` (Record) — pagina aperta e record a video:
  `caption`, `metadataName`, `rootTableName`, `rootTableRecId`, `titleFieldNValue`.
- `Global.PA_Copilot_ServerForm_NavigationContext` (Table) — voci di menu visibili
  all'utente, max 500, filtrate dai suoi permessi.

**Perch\u00e9 conta per RINA:** oggi la ricerca articoli \u00e8 legata alla societ\u00e0 predefinita
dell'utente. Gli utenti con deleghe interne creano RDA in altre company, e per loro il
risultato \u00e8 sbagliato. Con `dataAreaId` la ricerca segue la company che l'utente ha
davvero davanti.

**Tre vincoli da ricordare:**
1. Le variabili sono popolate **solo quando l'agente gira dentro F&O**. Nel pannello di
   test di Copilot Studio sono vuote: serve un fallback alla company predefinita, altrimenti
   i test si rompono. Stessa famiglia di problemi di [[rina-formato-fo-non-governabile]].
2. Sono globali **del padre**: vanno passate esplicitamente come input allo strumento o
   all'agente figlio, non si ereditano da sole. Vedi [[rina-descrizioni-strumenti-limiti]].
3. Se la sessione \u00e8 su RSPA la ricerca torner\u00e0 quasi vuota, ma correttamente: vedi
   [[rina-rspa-anagrafica-mmd-vuota]].

**Come passarlo, deciso il 12/10:** in Copilot Studio si usano parametri espliciti dello
strumento, non variabili globali ereditate. `dataAreaId` va dichiarato come input dello
strumento e valorizzato dal padre, con fallback alla società predefinita quando è vuoto.

## Provato il 12/10: `Activity.ChannelData` NON funziona

Tentativo: nello strumento del figlio, `CompanyId` = formula
`Text(System.Activity.ChannelData.dataAreaId)`. **Compila** (ChannelData e' di tipo any,
quindi l'accesso ai campi passa la validazione) ma **a runtime torna vuoto**.

Prova in F&O con sessione su **RSSE**: la run del flusso mostra
`$filter: dataAreaId eq 'rspa'`, cioe' il fallback alla societa' predefinita. Non ritentare.

**Perche' la catena non si chiude:** gli input che l'orchestratore dichiara sull'agente figlio
(CurrentUserRequest, UserLanguage, CompanyId) **non diventano variabili globali del figlio** -
nel figlio il pannello Variables dice Global (0) e la tab Custom del selettore e' vuota. Uno
strumento del figlio non puo' leggerli.

**Strada che resta:** spostare lo strumento di ricerca **sull'orchestratore**, dove
`Global.PA_Copilot_ServerForm_UserContext.dataAreaId` e' selezionabile direttamente (verificato
nel selettore). Da concordare con RINA perche' l'orchestratore e' in managed solution.

## RISOLTO il 12/10: lo strumento di ricerca spostato sull'orchestratore

Gli strumenti si creano **sull'orchestratore** e si assegnano con **"Available to"**: la lista
Tools del padre mostra tutti quelli dei figli. Aggiungendo il flusso `RINA - Search Items` come
strumento del padre, "Available to" diventa *Copilot for finance and operations apps* e la
variabile di contesto e' selezionabile.

Configurazione dello strumento sul padre:
- `Keywords` -> Dynamically fill with AI
- `UserEmail` -> Custom value -> `User.PrincipalName` (vedi [[rina-upn-non-email]])
- `CompanyId` -> Custom value -> `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`
- Descrizione copiata da quella del figlio (708/1024), con "legal entity of the F&O session the
  user is currently signed in to" al posto di "of the user who is chatting".

**Prova del 12/10, sessione F&O su RSSE con utente la cui societa' predefinita e' RSPA:**
- prima: `$filter: dataAreaId eq 'rspa'` (sbagliato)
- dopo: `$filter: dataAreaId eq 'rsse'` (corretto), e la risposta nomina RSSE.
Screenshot in `plans/prove_uat/20261012_company_*`.

**Il costo, da tenere d'occhio:** la ricerca ora la esegue il padre, quindi la risposta la
formatta lui. Nel test il template a due sezioni del figlio non e' stato applicato: e' uscito
l'elenco grezzo `codice | descrizione | tipo`. La label `MMD |` e la distinzione
disponibili/da richiedere restano. Lo strumento esiste ora sia sul padre sia sul figlio: da
decidere se disattivare quello del figlio. Vedi [[rina-template-risposta-ricerca]].

## 15/10: TRADE-OFF accertato fra societa' e lingua

Chi esegue la ricerca determina quale dei due funziona:

| Ricerca eseguita da | Societa' della sessione | Lingua dell'utente |
|---|---|---|
| **Orchestratore** (strumento con `CompanyId` = dataAreaId) | **OK** (RSSE) | **KO** (risponde italiano) |
| **Agente figlio** | KO (ricade su RSPA) | **OK** (risponde portoghese) |

Verificato alternando lo stato dei due strumenti e provando la stessa domanda in portoghese.
Il Response formatting in inglese aiuta il **figlio**, non il padre: con la ricerca sul padre la
lingua torna italiana comunque.

**Tentativo fatto e fallito:** aggiungere `CompanyId` allo strumento del figlio con "Dynamically
fill with AI", sperando che l'agente lo valorizzasse col valore ricevuto dal padre. Il flusso ha
ricevuto vuoto e ha usato il fallback (rspa).

**Attenzione operativa:** i due strumenti compaiono **entrambi** nella lista Tools
dell'orchestratore (uno per "Available to"). Se restano accesi tutti e due, l'orchestratore
sceglie quello del figlio e si perde la societa'. Verificare sempre la lista del padre, non
quella del figlio: spegnere dal figlio non basta, torna On dopo la pubblicazione.

**Stato lasciato il 15/10:** ricerca sull'**orchestratore** (societa' corretta, lingua italiana).


## 29/11/2026 — dal sidecar F&O la societa' arriva, verificato sulla run

Con i cinque tool spostati dentro `Copilot for finance and operations apps` (il sidecar),
l'input `CompanyId` = `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` **si risolve**.
Run `08584056631823558522158306356CU26`, body del trigger:
`{"text": "...", "text_1": "C_110912@rina.org", "text_2": "RSSE"}` — tre campi, con la
societa' della sessione F&O.

**Lezione sul metodo:** il 28/11 avevo letto un body a due campi e concluso che la variabile
si risolvesse vuota. Era una invocazione partita dall'**agente custom**, non dal sidecar.
Prima di dichiarare che un parametro non arriva, accertarsi di quale agente ha invocato
quella run — i due percorsi coesistono e producono body diversi.

**Corollario diagnostico:** la presenza di `text_2` nel body distingue a colpo d'occhio una
invocazione dal sidecar da una dall'agente custom.

## 29/11/2026 — i tool del sidecar NON sostituiscono quelli dell'agente figlio

Provato a spegnere i tre tool attivi dell'agente custom (`RINA - Search Items`,
`Get Item Accounting Types`, `Category Ledger Accounts`) dalla lista Tools del **padre**,
lasciando accesi solo quelli del sidecar. Agente pubblicato.

**Esito: la ricerca articoli smette del tutto di funzionare.** Due domande, **zero run** del
flusso. La risposta conserva il prefisso `MMD |`, quindi l'orchestratore continua a delegare
all'agente figlio — che pero' non ha piu' i suoi strumenti e **non ripiega su quelli del
sidecar**. Riacceso tutto e ripubblicato: funziona di nuovo.

**Lezione:** i due set di tool non sono due strade alternative per la stessa domanda, sono
**due anelli della stessa catena**. I tool del sidecar valgono quando risponde l'orchestratore;
quando delega al figlio servono i tool del figlio. Non si puo' "spegnere il ramo vecchio".

**Nota positiva:** spegnere dalla lista del **padre** regge alla pubblicazione (spegnere dal
figlio no, torna On — vedi sopra).

## 29/11/2026 — la variabile non esiste nel figlio: verificato dal validatore Power Fx

Nel tool `RINA - Search Items` dell'agente custom, `CompanyId` impostato su **Custom value** e
scritta a mano la formula `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` nella scheda
**Formula** del picker (raggiungibile con la finestra allargata: il 28/11 non lo era solo per
la larghezza). Esito:

> Type: **Blank** — *"Name isn't valid. 'PA_Copilot_ServerFor…'"* — *"The '.' operator cannot
> be used on Error values."*

Cercando `Copilot` fra le variabili: **nessun risultato in System ne' in Custom**.

**Non e' un errore di runtime, e' il validatore che non riconosce il nome.** La variabile di
contesto del sidecar non esiste nell'agente figlio. La strada dell'input e' chiusa in modo
definitivo: non serve riprovarla con altre sintassi.

**Trappola della UI:** uscire dalla scheda di un tool senza salvare **non scarta** la modifica
— rientrando la si ritrova in bozza. Per annullare davvero bisogna rimuovere la modifica e
**salvare**.

**Controllare la colonna Errors** nella lista Tools dopo ogni intervento: il 28/11 avevo
lasciato `Search Items` con Errors = 2 senza accorgermene (il tool funzionava lo stesso).

## 29/11/2026 pomeriggio — il difetto si manifesta: risposte false su societa' diverse dal default

Verificato con dati OData alla mano (`ReleasedProductsV2`, `VendorsV2`, `SystemUsers`).

**Societa' di default dell'utente `C_110912`: RSPA.** Questo e' il dato che spiega tutto.

Quando l'invocazione **non** passa dal sidecar, `CompanyId` non arriva e il flusso usa il
default. Risultato: su RSSE l'agente dichiara *"non rilasciato nella tua societa'"* per
articoli che OData conferma **rilasciati in rsse** (`SE152002.0001`, `SE153005.0001`).
Risposte **plausibili e false**, senza alcun segnale d'errore.

**Non serve una seconda utenza per dimostrarlo:** basta cambiare societa' di sessione con la
stessa utenza e confrontare con OData.

**L'instradamento cambia da solo.** In una sola giornata, stessa configurazione: alle 10:15
l'invocazione passava dal sidecar (`text_2` presente), dalle 10:58 in poi sempre dagli agenti
figli. Nessuna modifica di configurazione in mezzo.

**Terzo percorso da non dimenticare:** esiste anche `RDA Creation Assistant` con tool omonimi,
i cui input sono ancora piu' poveri (`Get Item Accounting Types` riceve **solo** `text`, niente
`UserEmail`). Quando l'orchestratore sceglie quelli, l'agente **cicla**: quattro invocazioni
riuscite in un minuto e la conversazione resta appesa.

**Metodo:** per giudicare una risposta dell'agente, interrogare F&O via OData dalla console
della tab F&O (`fetch("/data/<Entita>?$filter=...&cross-company=true")`). E' l'unico metro
affidabile.

## 29/11/2026 — il flusso NON puo' ricavare la societa' di sessione da solo

Verificato e chiuso. La societa' di sessione e' **stato del client F&O** (il `?cmp=` nell'URL
del browser). Un flusso apre una connessione server separata, che non ha legame con quella
finestra: l'informazione non esiste da quel lato.

Prove:
- `SystemUsers.Company` = **RSPA** mentre la sessione era su **RSSE**: e' la preferenza
  statica, non la sessione. Ed e' gia' il valore del fallback.
- Delle **5350** entita' OData dell'ambiente, **nessuna** espone la societa' di sessione.
- Doc OData: *"By default, OData returns only data that belongs to the user's default company"*.
- `GETCURRENTCOMPANY()` esiste ma e' funzione **Electronic Reporting**, non raggiungibile da
  un flow.
- Doc *Use application context with Copilot*: `Global.PA_Copilot_ServerForm_UserContext` e'
  un *"base component of the **Copilot in Finance and Operation** chatbot"*, impostato "for the
  user's Copilot session" -> **appartiene al sidecar**. Conferma indipendente del rifiuto di
  Power Fx nell'agente figlio.

**Corollario architetturale:** l'unico ponte fra la sessione F&O e Copilot e' il sidecar. Chi
non passa dal sidecar quella informazione non ce l'ha.

## Strada da provare: le Instructions della relazione padre->figlio

Nel sidecar, scheda **Agents** -> agente figlio -> **Instructions**, c'e' scritto che il figlio
riceve `scopedRequest` e `UserLanguage`. **Il padre passa gia' contesto al figlio per questa
via, e la lingua viaggia cosi'.** Lo stesso canale potrebbe portare la societa'.

Da verificare: (a) se nelle Instructions si possano **interpolare variabili** del padre o se
restino testo letterale; (b) se il figlio sappia poi passare il valore al tool con
*Dynamically fill with AI* — modalita' che il 28/11 falliva, ma allora il valore non era nel
prompt, mentre cosi' ci sarebbe.
