---
name: rina-flussi-scollegati-dall-agente
description: I quattro flussi storici non erano piu collegati all'agente in UAT - da chiedere spiegazioni a Chiara
metadata:
  type: project
---

**Scoperto il 07/10/2026.** L'agente `RINA Procurement & MMD Assistant` in UAT aveva **due soli
strumenti**: `MCP Dynamics 365 ERP` (di Chiara DAMBROSIO, un mese fa) e `RINA - Item Purchase
History` (agganciato da noi il 06/10 notte).

**I quattro flussi storici NON erano collegati**, pur esistendo e funzionando in Power Automate:
`RINA - Search Items` (modificato 1 giorno fa), `RINA - Get Category Accounts` (1 settimana),
`RINA - Check Vendor` (2 settimane), `RINA - Get Item Accounting Types` (3 settimane).

**Come si e visto:** suite di regressione del 07/10 alle 09:46, 72% Answer quality, 21/29.
I casi falliti includono *"il codice MA101008.0002 che tipo di contabilizzazione ha e quali conti
movimenta"*, dove l'agente risponde che ha trovato **solo le associazioni codice-descrizione della
knowledge** e non la configurazione contabile: cioe leggeva la knowledge perche la matrice non
era raggiungibile. Falliscono anche le ricerche per parola chiave (`laboratorio`,
`prove di laboratorio`, `prestazione professionale 9001`), che sono il mestiere di `Search Items`.
L'agente se la cavava sugli altri casi passando dall'MCP, che da un accesso generico a F&O.

**Conseguenza sul BRD:** i verdetti "Fase 5, 6 e 7 implementate il 6 ottobre, verifica in corso"
non reggevano: su quell'agente non potevano funzionare.

**DA CHIEDERE A CHIARA** (insieme alla domanda sulle indicazioni AFC): i flussi sono stati
**scollegati di proposito** quando ha introdotto l'MCP - cioe l'MCP doveva sostituirli - oppure si
sono persi in un aggiornamento? La risposta cambia l'architettura: se la scelta era deliberata,
riagganciarli rimette mano a una sua decisione.

**Cronologia accertata:** `Search Items` invocato fino alle **20:43 del 06/10**; quando ho aperto
la scheda Tools verso le **23:00** c'era gia il solo MCP. Sono spariti in quelle due ore e mezza.
Le mie pubblicazioni dell'agente sono **successive**, quindi non possono essere la causa: avevo
gia visto la lista ridotta prima di pubblicare. **Causa ignota**, Copilot Studio non espone uno
storico delle modifiche alla configurazione.

**Ricollegati tutti e cinque il 07/10 (10:30) e agente pubblicato.** Per ognuno:
- descrizione **riscritta a mano** (Copilot Studio mette solo il nome del flusso)
- `UserEmail` = `User.Email` dove l'input esiste: `Search Items`, `Get Category Accounts`,
  `Check Vendor`. `Get Item Accounting Types` prende solo `ItemNumber`, riempito dall'AI
- nelle descrizioni sono state incorporate le regole che faticavano a reggere nelle istruzioni
  dell'agente: `Search Items` unica fonte ammessa di codici e mai un codice non uscito da li nello
  stesso turno; `Get Item Accounting Types` risultato vuoto da dichiarare senza reinvocare (regola
  nata dall'InfiniteLoopDetected); `Get Category Accounts` una categoria non e un attributo
  contabile.

**`RINA - Create RDA Draft` resta scollegato**: e la wave 2, disattivata per scelta di perimetro
(il BRD lo dice gia al capitolo 3).

Collegato a [[rina-flusso-storico-acquisti]].

**Why:** senza questi strumenti meta della suite misura un agente monco, e i verdetti del BRD
sono falsati.
**How to apply:** prima di fidarsi di un punteggio della suite, controllare che la scheda Tools
dell'agente contenga tutti e cinque i flussi. Copilot Studio **non eredita la descrizione del
flusso**: ogni riaggancio richiede di riscriverla a mano, altrimenti l'orchestratore non sa quando
usare lo strumento.

## RETTIFICA del 10/12/2026 (audit del repo)

- **`UserEmail` = `User.Email` era sbagliato**: va `User.PrincipalName`, vedi
  [[rina-upn-non-email]] (scoperto lo stesso 07/10).
- **L'MCP non e' di Chiara**: l'abbiamo configurato noi (HUDi), il suo nome stava solo in
  *Last modified*. Vedi [[rina-mcp-dynamics-solo-nel-test]]. La domanda "li ha scollegati
  Chiara introducendo l'MCP?" parte quindi da una premessa sbagliata.
- **Quale agente**: il riaggancio del 07/10 e' stato fatto sull'agente `RINA Procurement & MMD
  Assistant` con bot id `dfd051a3` ([[rina-flusso-storico-acquisti]]), cioe' lo **standalone**,
  non l'agente connesso `b4a1f29d` usato in F&O. Vedi [[rina-tre-agenti]].
- **Stato all'11/11** (`plans/20261111_inventario_solution.md`): sul figlio connesso risultano
  solo Search Items (Off), Get Item Accounting Types, Category Ledger Accounts e l'MCP.
  Check Vendor e' registrato solo verso RDA Creation Assistant (spento), **Item Purchase History
  su nessun agente**.

## La sequenza completa, al 10/12/2026

Ne' lo snapshot dell'11/11 dell'audit ne' la mia prima controrettifica raccontano la storia.
Le registrazioni sono state cambiate **quattro volte**:

| data | cosa e' stato fatto | fonte |
|---|---|---|
| 11/11 | Search Items registrato 4 volte con stati incoerenti; Item Purchase History su nessun agente | `plans/20261111_inventario_solution.md` |
| 17/11 | invertiti gli interruttori: accesa quella verso il figlio, spente le due sul padre | [[rina-search-items-padre]] |
| 28/11 | **riattivata una registrazione sul padre** e aggiunti quattro strumenti all'orchestratore (Check Vendor, Item Purchase History, Get Category Accounts, Search Items) con *End user credentials* | `plans/20261128_altri_quattro_tool_sul_sidecar.md` |
| 29-30/11 | distinta la copia incorporata `b4a1f29d` dallo standalone `dfd051a3`; le chiamate risultano attribuite sia al padre sia al figlio | `plans/20261129_flusso_puo_ricavare_societa.md` |

**Quindi il 17/11 non e' lo stato finale** e nessuna delle due note puo' essere usata per
decidere dove intervenire: va guardata la lista Tools dell'orchestratore oggi, con le date.

**Regola che resta valida:** prima di fidarsi di una tabella di registrazioni, guardarne la data.
