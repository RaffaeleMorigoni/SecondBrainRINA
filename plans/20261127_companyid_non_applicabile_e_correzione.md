# CompanyId — la modifica non è applicabile, e una correzione importante

Esito del tentativo del 27/11 di agganciare `CompanyId` alla legal entity di F&O.

**Backup fatto**: soluzione `Dynamics 365 F&O Procurement Expert` esportata **Unmanaged**
come `dynamics365foprocurementexpert_1_0_0_4.zip` (1,4 MB), copia in
`SecondBrainRINA/backup/20261127_pre_companyid/`. L'export ha portato la versione della
soluzione da 1.0.0.3 a 1.0.0.4; il contenuto è lo stato **precedente** a qualunque
modifica.

**Modifica NON applicata. Configurazione invariata**: ho impostato `CompanyId` su *Custom
value*, ho cercato la variabile, non l'ho trovata, ho rimesso *Dynamically fill with AI* e
sono uscito **senza salvare**.

## Perché non si può fare

La variabile `Global.PA_Copilot_ServerForm_UserContext` **non esiste** nel selettore
dell'agente: assente sia fra le Custom sia fra le System (cercata come `PA_Copilot` e come
`Copilot`). Coerente con le variabili globali dell'agente, che sono zero.

Il motivo è nei canali. La scheda **Channels** mostra:

> You're using **Microsoft authentication**, so only Teams and Microsoft 365 and SharePoint
> channels are available.

Canali attivi: **Microsoft 365 e Microsoft Teams**. SharePoint è grigio. **Non esiste un
canale Dynamics 365 Finance and Operations.**

Quella variabile la popola il **Copilot di F&O** per le proprie estensioni. Il nostro
agente non è un'estensione del Copilot di F&O: è un agente Teams/M365. Quindi non c'è
sessione F&O da cui leggere il `dataAreaId`, e non ci sarà finché l'agente vive lì.

Non è una riga di configurazione: è il modo in cui l'agente è pubblicato.

## Correzione a quanto avevo detto il 27/11

Avevo affermato che l'identità dell'utente finale era già l'impianto in esercizio, sulla
base del campo *Credentials to use = End user credentials* e del *Plan: «The user who runs
the flow»*. **Non è corretto per l'accesso ai dati.**

Nella scheda Channels, l'avviso *«Your agent runs tools that use the author's
credentials»* apre un elenco intitolato **«Tools using author's authentication»** che
contiene **tutti e cinque i flussi**:

- RINA - Search Items
- RINA - Check Vendor
- RINA - Get Item Accounting Types
- RINA - Item Purchase History
- RINA - Get Category Accounts

> These tools allow anyone with access to this agent to use **the original author's
> credentials** to access information or complete a task.

Combacia con Power Automate, dove la connection reference è una sola, `C_110912@rina.org`.
Gli agent flow usano la connessione del proprietario del flusso, indipendentemente da
quanto dice il campo *Credentials to use* nello strumento.

**Quindi oggi le letture su Dynamics avvengono già con la mia utenza nominale.** Il che
spiega due cose che fino a ieri stavano in piedi male:

- perché il flusso non fallisce **mai**: usa una connessione che funziona, la mia;
- perché le letture finiscono su **RSPA**: è la società predefinita **della mia** utenza,
  non di quella dell'utente.

## Conseguenza sul merito

RINA nega l'utenza tecnica e chiede di usare l'utenza di chi pone la domanda, per coni di
visibilità. Allo stato, l'agente fa **l'opposto**: gira con una sola utenza nominale, la
mia, e tutti vedono attraverso quella, con la mia società predefinita.

La sostanza di quello che Sicurezza voleva evitare c'è già, solo con la mia utenza al posto
di una tecnica. Va detto, con una data.

## Le strade, per quanto ne so adesso

1. **Pubblicare l'agente come estensione del Copilot di F&O.** È l'unica via che dà
   davvero il `dataAreaId` di sessione e soddisfa il requisito come è stato posto. Da
   verificare se è praticabile nell'ambiente e che impatto ha sul resto.
2. **Passare la società come dato esplicito**: l'utente la dichiara, oppure la si ricava
   dall'utente in Dynamics (una sola società di default per utente). Soddisfa in parte il
   requisito e non dipende dal canale.
3. Lasciare com'è, sapendo e mettendo agli atti che la visibilità è quella della mia
   utenza.

Nessuna delle tre è una modifica di configurazione da fare in autonomia: la prima e la
seconda cambiano il disegno, la terza è una decisione del cliente.
