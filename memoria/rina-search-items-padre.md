---
name: rina-search-items-padre
description: "Causa dei feedback tester RINA - l'orchestratore chiamava Search Items da solo, bypassando le regole del figlio"
metadata:
  node_type: memory
  type: project
  originSessionId: 202606c8-1844-495c-8cc0-e9936da067de
  modified: 2026-11-17T10:41:19.330Z
---

Fino al 17/11/2026 l'orchestratore padre `Copilot for finance and operations apps` invocava
`RINA - Search Items` direttamente: la registrazione accesa dello strumento era intestata a
lui, mentre quella verso `RINA Procurement & MMD Assistant` era spenta. Risultato: parole
chiave grezze, `CompanyId` null, e soprattutto nessuna applicazione delle regole del figlio,
che pretendono due sezioni separate (articoli disponibili nella società / articoli esistenti
ma da richiedere). L'agente proponeva così codici presi da `OtherLegalEntities` — non
rilasciati nella società dell'utente — come se fossero utilizzabili.

Corretto il 17/11/2026 invertendo i due interruttori, verificato con il pannello di test e
pubblicato.

**Perché conta:** spiega la maggior parte dei feedback dei tester del 12/11. Prima di
attribuire un difetto al prompt, controllare **a quale agente è intestato lo strumento**: la
scheda Tools del singolo agente mostra una sola riga e inganna, la vista completa è in
Tools dell'orchestratore.

**Come si applica:** una regola scritta nelle istruzioni di un agente figlio non ha alcun
effetto se gli strumenti sono registrati sul padre. Vedi [[rina-rilascio-padre-managed]].

**La posizione della regola nel prompt conta, ed è dimostrata nei due sensi.** Aggiungere
una regola di ricerca **in coda** alle istruzioni del figlio Procurement & MMD gli ha fatto
cambiare la lingua delle risposte (inglese su domande italiane). La stessa regola, riscritta
e inserita **dentro la sezione ITEM SEARCH**, subito dopo il punto che costruisce le parole
chiave, ha funzionato senza alcun effetto sulla lingua: quattro prove su quattro, tre in
italiano e una in inglese. Per modificare un comportamento, scrivere la regola accanto a
quello che governa, non in fondo al prompt.
