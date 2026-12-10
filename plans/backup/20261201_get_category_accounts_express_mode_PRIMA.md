# Backup — RINA - Get Category Accounts, stato prima di spegnere Express mode

Data: 01/12/2026
Ambiente: rina-uat-clm (`a485debc-a3ef-e411-8613-fcec887d964f`)
Soluzione: Dynamics 365 F&O Procurement Expert (`fe0a1b50-947e-f111-ab0e-70a8a537aa21`)
Flusso: `7fc8cecc-5cb7-f111-aaac-70a8a537aa21`

## Stato osservato prima della modifica

| Voce | Valore |
|---|---|
| Plan | The user who runs the flow |
| Increase flow capacity | voce assente |
| **Express mode (Preview)** | **Enabled** — toggle presente e **ON** sulla trigger card |
| Status | On |
| Primary owner | Raffaele MORIGONI |
| Modified | 30/11/2026 17:42 |

Trigger: *When an agent calls the flow*, con tre input `CategoryOrItem`, `UserEmail`,
`CompanyId` (`text`, `text_1`, `text_2`).

## Come tornare indietro

Designer del flusso, click sulla trigger card, riaccendere il toggle
**Express mode (Preview) — Enable faster flow execution**, poi *Save draft* e *Publish*.

Nessun'altra modifica e' stata fatta in questa occasione: la definizione del flusso resta
quella del backup `20261130_get_category_accounts_PRIMA.md`.

## Effetto collaterale noto della ripubblicazione

Le connessioni in modalita' Invoker tornano **Stale**: ogni utente che ha gia' usato
l'agente dovra' riconfermare una volta la connessione per questo flusso.
