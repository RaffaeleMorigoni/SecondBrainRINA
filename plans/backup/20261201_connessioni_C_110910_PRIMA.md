# Backup — connessioni utente C_110910@rina.org (Chiara DAMBROSIO)

Data: 01/12/2026
Ambiente: rina-uat-clm (a485debc-a3ef-e411-8613-fcec887d964f)
Letto da: Manage your connections del pannello Copilot in F&O
(copilotstudio.microsoft.com -> bots/msdyn_fnocopilot -> user-connections)

## Stato PRIMA di qualsiasi intervento

| Connessione | Used By | Stato |
|---|---|---|
| Fin & Ops Apps (Dynamics 365) | 1 tool | Connected (Manage) |
| Fin & Ops Apps (Dynamics 365) | 1 tool | Connected (Manage) |
| RINA - Search Items | 1 tool | Not Connected |
| RINA - Create RDA Draft | 1 tool | Stale (Review) |
| RINA - Item Purchase History | 1 tool | Not Connected |
| RINA - Get Item Accounting Types | 1 tool | Not Connected |
| RINA - Get Category Accounts | 1 tool | Not Connected |
| RINA - Check Vendor | 1 tool | Not Connected |

## Nota

Not Connected NON e' un effetto della rimozione del ruolo Amministratore di
sistema fatta oggi. Sono connessioni Invoker: ogni utente le autorizza per se'.
Chiara non le aveva mai autorizzate per questi cinque flussi.

## Come tornare indietro

Dallo stesso pannello, voce "Manage" / menu della singola connessione ->
rimozione della connessione utente. Nessuna credenziale viene memorizzata da noi.
