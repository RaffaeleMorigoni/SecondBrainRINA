# Farlo funzionare **da F&O** — le strade praticabili

Vincolo posto da Raffaele: deve funzionare dal pannello Copilot di F&O. Teams non è una
risposta accettabile. Questo documento parte da lì.

## La diagnosi, in una riga

I nostri cinque flussi sono tool di un **agente custom separato** (`RINA Procurement & MMD
Assistant`), che il sidecar invoca come agente connesso. Quando il sidecar lo invoca,
**non passa l'header `X-MS-APIM-Token`**, quindi l'identità dell'utente non arriva mai al
flusso. La ripubblicazione non cambia nulla: l'ho provata oggi.

Le due cose che non funzionano — il token dell'utente e il contesto società — hanno la
**stessa causa**: il nostro agente vive fuori dal sidecar, e il contesto del sidecar non
lo raggiunge.

## Il fatto nuovo

Nell'ambiente `rina-uat-clm` esiste l'agente **`Copilot for finance and operations apps`**
(Published, owner DYN_365_ADMIN, 17/11/2026). **È l'agente del sidecar**, ed è lì che
Microsoft prevede che si aggiungano le estensioni:

> *"These tools … can be added to Copilot for finance and operations apps to extend the
> in-app chat experience, or they can be added to other custom copilots."*
> — Tutorial: Create AI tools with finance and operations business logic

E le variabili di contesto `Global.PA_Copilot_ServerForm_UserContext` (con `dataAreaId`)
sono documentate come **variabili globali di quell'agente**, non del nostro. È il motivo
per cui nel nostro selettore non compaiono.

## Strada A — portare i tool dentro l'agente del sidecar

Aggiungere i cinque flussi come tool a `Copilot for finance and operations apps`, invece
di tenerli in un agente invocato da fuori.

- **Cosa risolve, se funziona**: l'invocazione nasce dentro il sidecar, quindi è lì che
  l'identità e il contesto hanno una possibilità di passare. E `dataAreaId` diventa
  disponibile come input del tool, il che chiude anche il difetto `CompanyId`.
- **Cosa non so**: se il token dell'utente passi davvero ai tool in quella posizione. La
  tabella dei canali supportati non menziona il sidecar, quindi **non posso prometterlo**.
  Ma è l'unica configurazione che Microsoft documenta per estendere il sidecar, e va
  provata prima di dichiarare la cosa impossibile.
- **Costo e rischio**: si tocca un agente di sistema in UAT. Serve backup della soluzione
  prima, e va fatto sapendo che quell'agente è gestito da Microsoft e può essere
  sovrascritto dagli aggiornamenti.

## Strada B — il contesto società, comunque da prendere

Indipendentemente da A: oggi `CompanyId` è su *Dynamically fill with AI*, cioè il modello
tira a indovinare un dato che non può conoscere. Dentro l'agente del sidecar quell'input
si collega a `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`, che è **la società
della sessione dell'utente**, presa dal client e non inventata.

Questo da solo garantisce che ognuno veda i dati **della propria società** — che è la
parte più grossa del cono di visibilità richiesto da RINA. Non è l'identità piena, ma non
è poco, ed è deterministico.

## Strada C — logica in X++ dentro F&O

*Create AI tools with finance and operations business logic*: si scrive la logica in X++
dentro F&O con i suoi privilegi, la si espone come Custom API Dataverse, e si aggiunge
come tool con l'azione *Perform an unbound action* del connettore Dataverse.

- **Il pregio**: il codice gira **dentro F&O**, dove i permessi dell'utente sono nativi e
  non vanno ricostruiti.
- **Il costo**: è sviluppo X++, serve un developer environment e il ciclo di rilascio. Non
  è una configurazione, è un progetto.

## Quello che resta vero comunque

Nessuna di queste strade è garantita dalla documentazione per la parte "token dell'utente
nel sidecar". Se dopo A la situazione non cambia, la risposta onesta a RINA è che **oggi
il pannello Copilot di F&O non sa far girare un tool con le credenziali di chi chiede**, e
la scelta diventa: C (sviluppo X++), oppure accettare un'utenza di servizio con filtro
applicativo sulla società (B), mettendolo per iscritto.

## Ordine proposto

1. **B subito**: il contesto società è un miglioramento certo e a basso rischio.
2. **A con backup**: provare un solo flusso come tool dell'agente del sidecar e guardare
   la run. Una prova, un flusso, reversibile.
3. **C** solo se A fallisce e RINA non accetta B come compromesso.
