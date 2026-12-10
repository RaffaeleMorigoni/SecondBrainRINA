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

## Cosa NON è stato toccato

Precisazione, perché nella verifica compaiono due caselle per flusso e si
prestano a essere confuse:

- **`Enabled`** è il toggle di accensione del flusso. È rimasto **attivo su tutti
  e cinque** — controllato anche dalla lista *My flows*, dove i cinque toggle
  sono tutti accesi. Non è mai stato toccato.
- **`Use flow author's connection for new actions`** è la casella portata a
  deselezionata. È l'unica delle due su cui sono intervenuto.

Restano invariati anche: la definizione dei flussi, i trigger, le azioni e i
loro input (`Keywords`, `UserEmail`, `CompanyId` compresi), i proprietari e i
run-only user. **L'unica cosa che cambia è con quale utenza le letture arrivano
a F&O.**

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

## Seconda passata — "Use flow author's connection for new actions"

Spunta **tolta su tutti e cinque** i flussi, nello stesso pannello, sezione
**New Connections**. Serve a impedire che un'azione aggiunta in futuro torni in
silenzio sulla connessione dell'autore.

Verifica su ciascun flusso, dopo ricarica completa della pagina e riapertura del
pannello, leggendo lo stato reale della casella:

| # | Flusso | `Use flow author's connection` | Connessione |
|---|---|---|---|
| 1 | RINA - Search Items | deselezionata | Provided by run-only user |
| 2 | RINA - Get Item Accounting Types | deselezionata | Provided by run-only user |
| 3 | RINA - Item Purchase History | deselezionata | Provided by run-only user |
| 4 | RINA - Get Category Accounts | deselezionata | Provided by run-only user |
| 5 | RINA - Check Vendor | deselezionata | Provided by run-only user |

Il pannello di ciascun flusso ora riporta *"Run-only users will be asked to
provide their own connection"*.

## Rimasto da decidere

**Ripubblicazione dell'agente**: la modifica è fuori dall'agente e l'avviso sulle
credenziali dell'autore è già rientrato senza pubblicare. Non ho pubblicato.

## Da provare sul campo

Un test con un'utenza diversa dalla mia, su una società diversa da RSPA, per
vedere la login card e verificare che la società risultante sia la sua.

## Backup

`SecondBrainRINA/backup/20261127_pre_companyid/dynamics365foprocurementexpert_1_0_0_4.zip`
(Unmanaged, stato precedente).
