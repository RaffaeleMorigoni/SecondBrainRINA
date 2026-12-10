# Letture Dynamics con l'utenza dell'utente finale — come si fa

Data: 27/11/2026
Contesto: RINA nega l'utenza tecnica e impone che le letture su F&O avvengano
con l'utenza di chi pone la domanda, per rispettare i coni di visibilità.
Stato attuale accertato: tutti e cinque i flussi girano con la mia connessione
nominale (`C_110912@rina.org`) — elenco "Tools using author's authentication".

## È supportato. Manca una sola impostazione, e non è in Copilot Studio

Documentazione Microsoft, *Create an agent flow as a tool* — "Manage which
connections are used by the flow":

> "In a supported authenticated agent, cloud flows can be **configured to use
> user credentials** when they're run as part of a generative orchestration plan
> or called from a topic. **Using the flow in a supported channel doesn't require
> any special configuration in your agent.**"

Quindi: niente da cambiare nell'agente. Il campo *Credentials to use = End user
credentials* che avevo visto è già corretto e non è lui a decidere.

La decisione sta nelle proprietà del flusso in Power Automate, sezione
**Run only users** → gestione delle connessioni. Documentazione *Share a cloud
flow*:

> "As an owner, you can specify whether run-only users need to provide their own
> connections or you can use a connection already defined in the flow."

e, nelle FAQ:

> "When you configure a connection as **Provided by run-only user**, the user
> that runs (or invokes) the flow provides that connection. … the
> **Provided by run-only user** connections allow the flow to **act as the
> run-only user and access the data that the user has access to**."

Oggi i cinque flussi hanno la connessione **embedded** (la mia). Va messa su
**Provided by run-only user**.

## Cosa cambia in esercizio

- Al primo uso l'agente chiede all'utente di accedere a Fin & Ops con la propria
  utenza (login card in Teams). Le letture successive avvengono con la sua.
- I coni di visibilità diventano automaticamente quelli del richiedente: non è
  più un filtro che dobbiamo applicare noi, è il sistema.
- La società: il fallback descritto in `CompanyId` ("the user default company")
  passa dalla **mia** società predefinita a **quella dell'utente**. Non è ancora
  la società della sessione F&O da cui parte la domanda, ma nella maggior parte
  dei casi coincide. Il difetto RSPA sparisce come effetto collaterale.
- Un utente senza privilegi F&O sulla tabella non vede nulla — per disegno. I
  flussi oggi non falliscono mai proprio perché usano la mia utenza; dopo la
  modifica alcuni potranno dare esito vuoto, e sarà l'esito corretto.

## Vincoli da verificare prima

1. **Customer-managed keys.** La stessa pagina Microsoft: "Cloud flows in
   environments using customer-managed keys (CMK) **can't yet be run with
   customer credentials** … Ensure the run-only settings … are set to specific
   connections instead of *Provided by run-only user*." Da verificare se
   `rina-uat-clm` usa CMK. Se sì, questa strada è chiusa e resta solo l'utenza
   tecnica — con il che la palla torna a RINA.
2. **Licenza Power Automate** per i run-only user (la Free non basta per la
   condivisione).
3. **Canale.** Siamo su Teams/M365, che è un canale supportato per
   l'autenticazione utente. Nessun problema su questo fronte.
4. Va fatto **su tutti e cinque i flussi**, non solo su Search Items.

## Backup

Già disponibile: `SecondBrainRINA/backup/20261127_pre_companyid/dynamics365foprocurementexpert_1_0_0_4.zip`
(Unmanaged, stato precedente a qualunque modifica).
