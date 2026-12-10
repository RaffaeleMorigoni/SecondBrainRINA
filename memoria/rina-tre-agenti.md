---
name: rina-tre-agenti
description: "Tre agenti con nomi simili: orchestratore 679d8694, figlio connesso b4a1f29d (F&O, in solution) e standalone dfd051a3 (suite). Prima di ogni modifica o test, dire su quale"
metadata:
  type: project
---

Ricostruito il 10/12/2026 dall'audit del repo. Nell'ambiente `rina-uat-clm` gli agenti nostri sono:

| agente | id | ruolo | modello |
|---|---|---|---|
| `Copilot for finance and operations apps` | `679d8694…` | orchestratore Microsoft (managed + unmanaged layer nostro): risponde in F&O | GPT Chat Latest |
| `RINA Procurement & MMD Assistant` | `b4a1f29d…` | **agente connesso** del padre: e' quello che lavora in F&O, ed e' nella solution | eredita dal padre |
| `RINA Procurement & MMD Assistant` | `dfd051a3…` | **standalone**, stesso nome: qui gira la suite da 50 casi e qui erano stati agganciati i flussi il 06-07/10 | GPT Chat Latest |
| `RDA Creation Assistant` | - | connesso del padre, **Off** | eredita |

**Perche' conta**
- La suite di regressione (`plans/20261030_suite_50_dopo_cambio_modello.md`) misura lo
  **standalone**, che non e' nella solution e non e' cio' che l'utente usa in F&O. Inoltre nel
  test `CompanyId` arriva vuoto e il flusso ripiega sulla societa' predefinita
  ([[rina-utenze-tester-societa]]). La suite e' un indicatore, non il collaudo del percorso di
  produzione: quello si fa in F&O.
- Le modifiche alle istruzioni del "figlio" del 29-30/10 sono su `b4a1f29d`; quelle del 06-07/10
  (strumenti, `User.Email`, Item Purchase History) su `dfd051a3`. Le due istruzioni possono
  divergere.
- La ricerca oggi la esegue il **padre** (registrazione Search Items verso il figlio Off,
  inventario dell'11/11): vedi [[rina-ricerca-parole-italiano-iniziaper]].

**How to apply:** in ogni nota, piano o rollback indicare l'id dell'agente toccato. Prima del
rilascio decidere che cosa fare dello standalone (allinearlo o ritirarlo) e spostare la suite sul
percorso reale. Collegato a [[rina-rilascio-padre-managed]].

## Ritiro della controrettifica del 10/12/2026

Il 10/12 avevo scritto che l'attribuzione dei ruoli qui sopra era contraddetta dalle prove di
dicembre. **Era sbagliato, e contraddiceva una mia nota del 29/11.** L'Addendum 4 di
`plans/20261129_flusso_puo_ricavare_societa.md` dimostra il contrario: dentro il sidecar,
`bots/679d8694/agents/b4a1f29d/details` contiene una **copia incorporata** del figlio, con
istruzioni e strumenti propri. Le due prove sono documentate: istruzioni diverse (`scopedRequest`
contro `Task, GlobalLegalEntity, UserLanguage`) e **strumenti diversi** - la copia nel sidecar ne
ha quattro (`MCP Procurement & MMD`, `Category Ledger Accounts`, `Get Item Accounting Types`,
`Search Items`), lo standalone sei. `Item Purchase History` **non e' fra i quattro**.

Quindi la tabella sopra regge, e il fatto che in dicembre una domanda in F&O abbia fatto partire
`Item Purchase History` **non prova** che risponda `dfd051a3`: lo spiega la registrazione fatta
il **28/11 direttamente sull'orchestratore** `679d8694`
(`plans/20261128_altri_quattro_tool_sul_sidecar.md`).

**Resta aperto, e va verificato in ambiente:** il rapporto della batteria di dicembre riporta
nome visualizzato e canale, non l'id dell'agente ne' quello della registrazione che ha invocato
il flusso. Fino a quando non c'e' una traccia F&O con i tre id, l'attribuzione delle chiamate di
dicembre e' **DA VERIFICARE IN AMBIENTE**, non decisa in nessuno dei due sensi.

**Il controllo piu' rapido**, in Copilot Studio: orchestratore > Agents > figlio
`Procurement & MMD`, leggere l'id e il numero di caratteri delle istruzioni. **~29.000 caratteri
= copia incorporata `b4a1f29d`; ~7.900 = standalone `dfd051a3`.** Il risultato decide su quale
agente vanno le prossime modifiche e quale va in solution.

## Confermato in ambiente il 10/12/2026

Letto in Copilot Studio con l'utenza `C_110912`: l'orchestratore
`679d8694-1250-4780-946e-6db1c2109ae1` ha due figli, `RDA Creation Assistant` (Off) e
`RINA Procurement & MMD Assistant` (On), quest'ultimo con id
**`b4a1f29d-c9f8-4c8d-889c-f1906ea65b5f`**. I suoi strumenti sono **quattro**: MCP Procurement
& MMD, Category Ledger Accounts, Get Item Accounting Types, Search Items. **Item Purchase
History non c'e'.** La tabella sopra e' quindi verificata, non piu' solo ricostruita.

Una precisazione che cambia la regola pratica: le istruzioni di `b4a1f29d` **contengono gia' la
regola generica sulla lingua scritta a dicembre**. Le modifiche di dicembre non sono andate
tutte sullo standalone: prima di dire "quella modifica e' sull'altro agente", aprire e leggere.
Dettaglio in `plans/20261210_verifica_agente_fo.md`.
