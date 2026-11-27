# Modifica applicata — letture con l'utenza dell'utente finale

Data: 27/11/2026 · Ambiente: `rina-uat-clm` (`a485debc-a3ef-e411-8613-fcec887d964f`)

## Verifica CMK

Non sono amministratore di `rina-uat-clm`: il Power Platform admin center mi
mostra solo il mio ambiente Developer, quindi la proprietà di cifratura non è
leggibile da lì.

Verifica fatta dove conta: nel pannello **Manage run-only permissions** del
flusso, l'opzione **Provided by run-only user** è presente e **non disabilitata**.
Con CMK attivo quella strada sarebbe preclusa. Ulteriore conferma: il salvataggio
è andato a buon fine e persiste dopo ricarica.

## Cosa ho cambiato

Per ciascuno dei cinque flussi, in Power Automate → scheda del flusso →
**Run-only user** → *Edit* → sezione **Connections Used**, la connessione
*Fin & Ops Apps (Dynamics 365)* è passata da

> `Use this connection (C_110912@rina.org)`

a

> `Provided by run-only user`

con l'avviso di sistema *"Note: This will change the settings for all run-only
users."*

| # | Flusso | Flow id | Esito |
|---|---|---|---|
| 1 | RINA - Search Items | `ffcf795e-dd0a-a226-157a-615527d451ab` | verificato dopo ricarica |
| 2 | RINA - Get Item Accounting Types | `d3be1245-df25-8bf4-323b-aefd5f6130ab` | verificato dopo ricarica |
| 3 | RINA - Item Purchase History | `064822cf-6903-443d-7315-7c3f2f3fc4f3` | verificato dopo ricarica |
| 4 | RINA - Get Category Accounts | `f683086f-ebc7-0244-b535-210c469f3f81` | verificato dopo ricarica |
| 5 | RINA - Check Vendor | `f9fc09f4-7a8c-171e-0f4c-f8a9c9360900` | verificato dopo ricarica |

La verifica non è stata fatta a schermo subito dopo il salvataggio, ma
ricaricando la pagina da zero e riaprendo il pannello, per non prendere per
buono uno stato solo lato client.

## Conferma indipendente in Copilot Studio

Prima della modifica la scheda **Channels** dell'agente mostrava l'avviso
*"Your agent runs tools that use the author's credentials"* con l'elenco
**"Tools using author's authentication"** che conteneva tutti e cinque i flussi.

Dopo la modifica quell'avviso **non compare più**. Resta **un solo warning**,
quello preesistente e non correlato:

> "Some channel settings aren't available due to your organization's data loss
> prevention policies."

## Cosa succede adesso in esercizio

- Al primo uso l'agente chiede all'utente di accedere a Fin & Ops con la propria
  utenza. Da lì in poi le letture avvengono con la sua.
- I coni di visibilità sono quelli del richiedente, applicati da F&O e non da noi.
- Il fallback di `CompanyId` ("the user default company") è ora la società
  predefinita **dell'utente**, non più la mia. Il difetto che portava tutto su
  RSPA decade.
- **Alcune risposte potranno risultare vuote** per utenti senza privilegi sulla
  tabella. Non è un guasto: è il comportamento richiesto. Fino a ieri i flussi
  non fallivano mai perché viaggiavano sulla mia utenza.

## Due cose lasciate come stavano, da decidere

1. **"Use flow author's connection for new actions"** è rimasto **spuntato** su
   tutti e cinque. Riguarda le azioni aggiunte in futuro, non quelle attuali.
   Lasciarlo spuntato significa che una nuova azione tornerebbe in silenzio
   sulla connessione dell'autore. Da togliere, ma è una scelta che non ho fatto
   di mia iniziativa.
2. **Ripubblicazione dell'agente**: la modifica è fuori dall'agente e l'avviso è
   già rientrato senza pubblicare. Non ho pubblicato.

## Da provare sul campo

Un test con un'utenza diversa dalla mia, su una società diversa da RSPA, per
vedere la login card e verificare che la società risultante sia la sua.

## Backup

`SecondBrainRINA/backup/20261127_pre_companyid/dynamics365foprocurementexpert_1_0_0_4.zip`
(Unmanaged, stato precedente).
