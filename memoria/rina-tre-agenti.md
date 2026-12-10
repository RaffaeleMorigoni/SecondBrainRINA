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
