---
name: rina-dlp-knowledge-bloccata
description: "DLP: sulle knowledge rientrato il 07/10, ma tornato il 18-27/11 sui flussi con credenziali dell'utente finale"
metadata:
  node_type: memory
  type: project
  originSessionId: 202606c8-1844-495c-8cc0-e9936da067de
  modified: 2026-10-07T13:44:09.576Z
---

**Il blocco e' rientrato.** Al 07/10/2026 le due knowledge file dell'agente
(`Old_new_only_RINA (1).xlsx` e `RINA_MD_Material_Codes_v1 (2).xlsx`) sono **Ready**,
con "Refresh successful". Nessun `DataLossPreventionViolation`.

Storico: il 30/09/2026 risultavano **Blocked**, tooltip "Not allowed due to your
organization's data loss prevention policies"; il 29/09 alle 16:08 funzionavano ancora.
Non era un problema di permessi ne' di security group: il DLP classifica i connettori,
non gli utenti, e colpiva anche il maker. **Da verificare in produzione prima di
rilasciare**, perche' nessuno ha spiegato ne' il blocco ne' il rientro.

**Attenzione a non riusare questa come spiegazione.** Il 07/10 ho attribuito a questo
blocco i fallimenti sui codici vecchi (`Npprom141`, `Npinfo521`) nella suite, e mi sono
sbagliato. La traccia di esecuzione mostra la causa vera: l'agente chiama
`RINA - Search Items` passando il codice vecchio come `Keywords`, lo cerca nel catalogo
F&O dove per definizione non esiste, e **non consulta mai la knowledge**. Vedi
[[rina-knowledge-mapping-oldnew]]: il mapping e' knowledge, non somiglianza.

**Come applicarlo:** prima di dire che una domanda fallisce per la knowledge, aprire la
traccia nel pannello di test e guardare quali nodi sono stati eseguiti davvero. Lo stato
delle knowledge si legge in un secondo nella scheda Knowledge. Vedi [[rina-suite-regressione]].

## 18-27/11/2026 - il DLP e' tornato, sui flussi (aggiunto il 10/12)

Non riguarda piu' le knowledge. Il 18/11 e il 20/11 Emanuela riceve
`DataLossPreventionViolation` in Teams. Spegnere l'MCP non basta: la causa e' che i cinque
strumenti sono su **End user credentials**, ogni utente deve creare la propria connessione a
Dynamics e la policy DLP dell'ambiente non la consente. Il flusso, quando parte, non fallisce
mai: il blocco avviene prima, quando Copilot Studio lo invoca per conto dell'utente. Il 27/11
risultano modificate le due policy rilevanti.

Dettaglio: `plans/20261120_dlp_confermato_non_era_mcp.md`,
`plans/20261127_dlp_indagine_connettori.md`. Vedi anche [[rina-flussi-utenza-finale-privilegi]].
