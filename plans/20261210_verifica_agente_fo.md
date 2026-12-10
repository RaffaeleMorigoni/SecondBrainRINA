# Verifica: quale agente risponde in F&O — 10/12/2026

**Dove:** Copilot Studio, `rina-uat-clm`, utenza `C_110912@rina.org`. Sola
lettura: aperta la scheda, nessun Save, nessun Publish. Non ho premuto
*Confirm* sulla *Consent confirmation* del pannello Test.

## Risposta breve

**Il figlio collegato all'orchestratore e' `b4a1f29d`, e non ha Item Purchase
History fra i suoi strumenti.** La tabella di `memoria/rina-tre-agenti.md` e'
confermata in ambiente. La mia controrettifica di stamattina era sbagliata, e
questa e' la prova diretta, non piu' un'inferenza.

## Quello che ho letto

Percorso: `Copilot for finance and operations apps` (`679d8694-1250-4780-946e-6db1c2109ae1`)
> **Agents**. Due figli, entrambi *Relationship: Child*, *Trigger: By agent*:

| agente | stato |
|---|---|
| RDA Creation Assistant | **Off** |
| RINA Procurement & MMD Assistant | **On** |

Aprendo il secondo, l'URL dichiara l'id:
`.../bots/679d8694.../agents/**b4a1f29d-c9f8-4c8d-889c-f1906ea65b5f**/details`.

**I suoi strumenti sono quattro:**

- MCP Dynamics 365 ERP Procurement & MMD
- RINA - Category Ledger Accounts
- RINA - Get Item Accounting Types
- RINA - Search Items

Non ci sono `Item Purchase History`, `Check Vendor`, `Create RDA Draft`. E'
esattamente l'elenco dell'Addendum 4 del 29/11.

Web Search: Disabled. Orchestratore pubblicato il 02/12.

## Cosa se ne ricava

1. **Quando in F&O una domanda fa partire Item Purchase History, la chiamata
   non puo' venire da questo figlio.** Viene dalla registrazione fatta il 28/11
   **direttamente sull'orchestratore**
   (`plans/20261128_altri_quattro_tool_sul_sidecar.md`). La domanda aperta e'
   chiusa.
2. **Il server MCP e' ancora registrato su questo figlio.** Conferma il punto
   1.6 della guida di rilascio: va spento o connesso consapevolmente prima del
   go-live.
3. **Le istruzioni di questo figlio contengono gia' la regola generica sulla
   lingua** scritta a dicembre ("There is no list of allowed languages and no
   default one", con gli esempi cinese e portoghese) e il blocco
   `scopedRequest`. Quindi le modifiche di dicembre alle istruzioni **sono su
   `b4a1f29d`**, non solo sullo standalone: la separazione fra i due non e'
   netta come l'avevo raccontata.

## Un dato nuovo, da approfondire

Nella sezione **Inputs** del figlio, il primo input (`CurrentUs...`) e'
impostato su **Custom value = `Activity.Text`**, non su *Dynamically fill with
AI*. Se e' `CurrentUserRequest`, e' il parametro che
`memoria/rina-currentuserrequest-non-aggiornato.md` descrive come "AI-filled e
non si aggiorna al secondo turno", concausa del 2418. La configurazione oggi e'
diversa da come la nota la descrive: **va riprovato il caso del secondo turno**
prima di continuare a citare quella causa. Il secondo input (`UserLang...`) e'
invece *Dynamically fill with AI*.

## Cosa resta aperto

Quale **registrazione** sceglie l'orchestratore quando ci sono piu' strumenti
che potrebbero rispondere: qui non si legge, serve una traccia di run con gli
id. Ma non serve piu' per la domanda di partenza.
