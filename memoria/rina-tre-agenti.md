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

## Controrettifica del 10/12/2026 (sessione di dicembre): l'attribuzione dei ruoli non e' dimostrata

La tabella sopra e' ricostruita dall'inventario dell'11/11, che **non contiene affatto** Item
Purchase History fra le 11 registrazioni: non puo' quindi stabilire chi risponde in F&O. Due
fatti la contraddicono:

- Tutto il lavoro di dicembre (quattro correzioni al flusso, batteria delle 33 domande con 26 OK,
  misura dei tempi) e' stato fatto sull'agente `dfd051a3`, e le prove sono state **eseguite dal
  pannello Copilot di F&O**: le domande in F&O hanno fatto partire i flussi agganciati a
  `dfd051a3`. O i ruoli di `dfd051a3` e `b4a1f29d` sono invertiti, o i due nomi uguali sono lo
  stesso agente visto da due pagine diverse.
- La riga "la ricerca oggi la esegue il padre" e' superata dal 17/11
  ([[rina-search-items-padre]]).

**Non usare questa tabella per decidere dove intervenire** finche' non e' verificata in Copilot
Studio, aprendo la lista Tools dell'orchestratore e confrontando i bot id. La regola utile
resta una sola: scrivere sempre su quale id si sta lavorando.

## Nota del 10/12/2026 (ricontrollo sullo stato di dicembre): una prova c'e'

`plans/20261129_flusso_puo_ricavare_societa.md`, **Addendum 4** (29/11 sera), dice in modo
esplicito che l'agente che risponde in F&O e' la **copia incorporata** nel sidecar
(`bots/679d8694…/agents/b4a1f29d…`), con istruzioni e tool propri (quattro: MCP Procurement,
Category Ledger Accounts, Get Item Accounting Types, Search Items) e diversi da quelli dello
standalone `dfd051a3`, che "non e' nel giro". Il lavoro di dicembre (modello Nov 2026,
istruzioni a ~7.9k, Item Purchase History, batteria 33) e' su `dfd051a3` e le prove dicono che
in F&O partono i suoi flussi.

Le due cose sono compatibili solo se fra il 29/11 e il 04/12 il collegamento padre->figlio e'
stato cambiato, e nel repo non c'e' traccia. **Controllo da fare in Copilot Studio**:
orchestratore > Agents > figlio Procurement & MMD, leggere l'id e il numero di caratteri delle
istruzioni (29k = copia incorporata, ~7,9k = standalone). Il risultato decide su quale agente
vanno le prossime modifiche e quale va in solution.
