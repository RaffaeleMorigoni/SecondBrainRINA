---
name: rina-metadati-odata-63mb
description: "Il costo fisso di 20-29s per azione del connettore F&O e' il documento $metadata da 63 MB di UAT, non la query"
metadata:
  type: project
---

**Misurato il 03/12/2026** dal browser con la sessione utente: `$metadata` completo di UAT
= **63.307.850 byte in 24,7 s**; l'elenco DataEntities 485 ms. Il connettore Dynamics risolve
i metadati per comporre ogni chiamata: e' il costo fisso di 20-29 s visto su ogni azione,
indipendente da filtro, volume e privilegi. Quando i metadati sono in cache la stessa chiamata
costa 0,3 s; quando il trasferimento e' lento il gateway chiude a 2 minuti (BadGateway,
TimedOut).

Spiega le osservazioni che sembravano incoerenti in [[rina-search-items-query-sequenziali]] e
[[rina-timeout-search-items]]: "il tempo non e' nelle query, e' nel connettore".

**Stato a dicembre:** ticket Microsoft in bozza/aperto (`plans/20261203_ticket_microsoft.md`),
richiesta a RINA su LCS e throttling (`plans/20261203_richiesta_rina_lcs_e_throttling.md`).
Il 09/12 i tempi tipici misurati sono ~32 s, per due terzi orchestrazione Copilot Studio
(`plans/20261209_misura_tempi_risposta.md`). La latenza OData di UAT varia di un fattore 40:
**rimisurare in produzione** prima di promettere tempi.

**How to apply:** non ottimizzare filtri o `$select` per guadagnare secondi; contare quante
chiamate al connettore fa il flusso, e misurare i metadati prima di concludere sui tempi.
