---
name: rina-metadati-odata-63mb
description: "Il documento $metadata di UAT pesa 63 MB: ipotesi causale della latenza del connettore F&O, non dimostrata come costo fisso per azione"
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

**Rettifica del 10/12/2026.** "Costo fisso di 20-29 s per ogni azione del connettore" e' **piu'
forte delle prove**, e la bozza per Microsoft ritira anche la spiegazione "solo la prima
chiamata" dopo aver visto chiamate intermedie da 33 e 40 s. Le misure del 09/12 sono
incompatibili con un costo fisso: la stessa azione (`Lista utente`) e' costata **0,8 s in una run
e 29 s in un'altra**, nello stesso flusso e con lo stesso filtro
(`plans/20261209_misura_tempi_risposta.md`). Il dato solido e' uno: **la latenza del connettore e'
molto variabile**. I 63 MB di metadati e la cache restano l'ipotesi causale piu' plausibile, non
un meccanismo accertato - ed e' cosi' che va scritta nel ticket e al cliente.
