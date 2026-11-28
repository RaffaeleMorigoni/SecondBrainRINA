# Cosa dice la documentazione sul passaggio del token utente — 28/11/2026

Ricerca fatta dopo l'errore `InvokerConnectionOverrideFailed` trovato nelle run
(vedi `20261128_prova_in_fo_utenza_utente_finale.md`).

## 1. L'elenco dei canali che supportano l'autenticazione utente per i tool

*Configure user authentication for tools* → sezione **Supported channels**
(https://learn.microsoft.com/microsoft-copilot-studio/configure-enduser-authentication):

| Canale | Supportato |
|---|---|
| Azure Bot Service channels | **No** |
| Custom Website | Sì |
| Demo Website | **No** |
| Facebook | **No** |
| Microsoft Teams | Sì (richiede SSO con Entra ID) |
| Mobile App | **No** |
| Omnichannel for Customer Service (solo live chat) | Sì |
| SharePoint | Sì |

**Il sidecar Copilot di F&O non è in questa tabella.** Non c'è né fra i supportati né fra
i non supportati: non è proprio un canale di pubblicazione di Copilot Studio.

Questa è la risposta diretta alla domanda: **non esiste un modo documentato per far passare
il token dell'utente dal pannello Copilot di F&O a un flusso.** Non è una configurazione che
ci siamo persi — è uno scenario che oggi non è previsto.

## 2. L'errore, quando è documentato

`InvokerConnectionOverrideFailed` compare nella documentazione **solo per Power Apps**
(https://learn.microsoft.com/troubleshoot/power-platform/power-apps/connections/best-practices-when-updating-a-flow):

> **Causa** — "This issue occurs when the Power Automate flow is updated to use a new
> connection, but the app still uses the old flow metadata."
> **Rimedio** — rimuovere il flusso dall'app, riaggiungerlo, salvare e ripubblicare.

Il nostro messaggio non è identico (il loro dice che la connessione non si trova negli header
APIM, il nostro che l'header `X-MS-APIM-Token` **manca del tutto**), ma la famiglia è quella:
**il chiamante non ha mandato i token**. E la causa documentata — metadati del flusso non
allineati nel chiamante — nel nostro caso è plausibile: abbiamo cambiato le impostazioni
run-only ieri e **l'agente non è mai stato ripubblicato** (ultima pubblicazione 18/11).

## 3. La strada per MCP è chiusa

*Use Model Context Protocol for finance and operations apps* → **Known limitations**:

> "Adding the Dynamics 365 ERP MCP server as a tool in the Copilot for finance and operations
> apps agent, enabling it for use with the sidecar chat panel in the client, **isn't yet
> supported**. … Microsoft support doesn't guarantee assistance for resolving errors."

Quindi sostituire i flussi con l'MCP server di F&O non risolve: nel sidecar non è supportato.

## 4. Cosa farei, in quest'ordine

**a. Ripubblicare l'agente e rifare la prova.** Costa cinque minuti, è l'unica cosa rimasta
in sospeso dall'intervento di ieri, ed è esattamente il rimedio della KB al punto 2. Se
l'errore sparisce dalle run, abbiamo risolto. Probabilità non altissima, costo quasi nullo.

**b. Se resta, provare in Teams.** Teams **è** un canale supportato ed **è già attivo**
sull'agente. Se lì il token passa e in F&O no, abbiamo la conferma pulita che il problema è
il canale e non la configurazione — e abbiamo anche una via d'uscita pronta: l'agente usato
da Teams rispetta i coni di visibilità. Richiede l'SSO con Entra ID configurato, da
verificare.

**c. Portare la domanda a Microsoft o al partner**, con in mano l'errore delle run e la
tabella dei canali: *il sidecar di F&O può passare il token dell'utente ai tool dell'agente?*
Se la risposta è no, la decisione torna a RINA: o si accetta che in F&O le letture girino
con un'utenza di servizio, o si sposta l'uso dell'agente su Teams.

## Da dire a RINA, in ogni caso

Finché il punto non è chiuso, **le letture dal pannello Copilot di F&O girano con la mia
utenza**, e il requisito sui coni di visibilità non è soddisfatto lì. In Teams va verificato,
ma la documentazione dice che è supportato.

---

## Esito del punto a — ripubblicazione: **non ha risolto**

Fatto oggi, 28/11, subito dopo la ricerca documentale.

1. Copilot Studio → **Publish** (senza *Force newest version*, per non interrompere le
   conversazioni in corso su Teams). Esito: *Published 11/28/2026*, Agent status **Ready**.
   La pubblicazione precedente era del 18/11.
2. Rifatta la stessa domanda dal pannello Copilot di F&O, società RSPA.
3. L'agente ha **risposto regolarmente**, di nuovo senza chiedere la società e senza
   mostrare la scheda di consenso.
4. Aperta la run corrispondente (`08584057304636779517860020582CU06`, 26 s):
   **`InvokerConnectionOverrideFailed` è ancora lì, identico.**

Quindi l'ipotesi dei metadati non allineati nel chiamante **è da scartare**: l'agente è
stato ripubblicato e il comportamento non cambia di una virgola. Non era quello.

Resta in piedi la spiegazione del canale: il sidecar di F&O non manda l'header
`X-MS-APIM-Token`, e non lo manda perché non è un canale che supporta l'autenticazione
utente per i tool.

**Prossimo passo: il punto b — provare in Teams.** È l'unico modo che ho per separare le
due cose con la mia sola utenza: stesso agente, stessi flussi, stessa persona, canale
diverso. Se in Teams l'errore non compare, la diagnosi è chiusa senza bisogno di nessun
altro.
