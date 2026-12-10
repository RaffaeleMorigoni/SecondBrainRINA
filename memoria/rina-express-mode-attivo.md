---
name: rina-express-mode-attivo
description: "Express mode su RINA - Search Items: storia contraddittoria (acceso, spento il 15/10, riacceso il 21/10) e tetto rigido di 2 minuti - stato attuale da verificare"
metadata:
  node_type: memory
  type: project
  originSessionId: 202606c8-1844-495c-8cc0-e9936da067de
  modified: 2026-10-21T10:27:02.678Z
---

Il 19/10 il toggle **Express mode** sul flusso `RINA - Search Items`
(`f9875f51-7db3-f111-aaac-70a8a537aa21`) sembrava salvare ma tornava Disabled: era un messaggio
di licenza (Process license / capacita' dedicata).

**Il 21/10 si e' attivato davvero.** All'apertura dell'editor compare il banner
*"Based on the run history, this flow qualifies for Express mode"*. Toggle sul **trigger card**
→ `Save draft` → `Publish`. Dopo il salvataggio il toggle **resta ON**: e' il modo per capire se
ha preso.

**Guadagno misurato sullo stesso caso** (manutenzione attrezzature, RSSE, italiano):
`00:01:42` Failed (timeout) → `00:01:16` Succeeded. **~23 secondi.**

**Costo.** Alla pubblicazione il sistema avverte: *"Flow runs consume capacity based on the number
of actions used, but test runs won't consume any."* E' una voce di costo per RINA, da portare in
chiaro prima che qualcuno la scopra in bolletta.

**Non e' la soluzione definitiva.** 1m16s resta vicino al limite che si vede scattare intorno a
1m40s. Il collo di bottiglia vero resta il connettore: vedi
[[rina-search-items-query-sequenziali]] e [[rina-timeout-search-items]].

## RETTIFICA del 10/12/2026 (audit del repo): questa nota contraddice altre due

Le memorie raccontano tre storie incompatibili:

| data | fonte | cosa dice |
|---|---|---|
| 06/10 | [[rina-loop-contabilizzazione-servizi]] | il flusso e' **gia'** in Express mode |
| 15/10 | [[rina-search-items-query-sequenziali]] | Express mode impone un tetto di **2 minuti netti**; ricerca ampia TimedOut a 02:00 con Express, 00:51 Succeeded senza. **Disattivato. "Non riattivarlo."** |
| 19/10 | [[rina-timeout-search-items]] | "non attivabile, serve una licenza" |
| 21/10 | questa nota | "si e' attivato davvero", -23s |
| 29/10 | [[rina-ricerca-parole-italiano-iniziaper]] | run in **TimedOut a 00:02:00**, "tetto di Express mode" |

Il guadagno di 23s del 21/10 e' misurato su **una** coppia di run, mentre il 15/10 la misura
diceva il contrario. Il TimedOut a 2:00 esatti del 29/10 e' la firma del tetto di Express mode,
cioe' del rischio gia' documentato il 15/10.

**Da fare prima di toccare altro:** verificare in Power Automate se oggi il toggle e' ON, e
decidere con una misura ripetuta (almeno tre run per lato, stessa domanda, ricerca ampia
compresa) se tenerlo. Finche' non e' deciso, **non riattivarlo in produzione** (la guida di
rilascio del 11/11 lo prevedeva: corretta il 10/12).

**Risposta parziale del 10/12/2026 alla verifica chiesta qui sopra, dai piani di dicembre:**

- su **`RINA - Search Items`** Express mode risultava **attivo l'01/12 e disattivato il 03/12**,
  proprio perche' il tetto di due minuti troncava il flusso
  (`plans/20261203_la_causa_vera_metadata_63mb.md`, che lo definisce "scelta reversibile e da
  rivedere insieme"). Quindi la storia non e' "acceso il 21/10 e chi sa", e il tetto di 2 minuti
  e' documentato tre volte;
- su **`RINA - Item Purchase History`** il 06/12 l'interruttore **non compare affatto** nella
  scheda del trigger (ambiente non abilitato; il flusso riporta `Plan: The user who runs the
  flow`): `plans/20261206_verifica_express_mode.md`. Vale per quel flusso, non per Search Items.

Resta vero il punto dell'audit: **le misure di ottobre non bastano a decidere**, e una
riattivazione va decisa su tre run per lato indicando flusso, modalita' e data.

**Letto in ambiente il 10/12/2026:** su `RINA - Search Items` la scheda Details riporta
**Express mode (Preview): Disabled**, con il banner della piattaforma che ne suggerisce
l'attivazione. Lo stato attuale non e' piu' da verificare: e' spento, coerente con la
disattivazione del 03/12.
