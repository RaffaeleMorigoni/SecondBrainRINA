# Esito verifica import 1.0.0.10 in PROD

Data: 21/12/2026, verifica eseguita subito dopo l'import fatto dall'IT RINA
Ambiente: PROD `rinafo`

## Esito: import riuscito, un intervento correttivo eseguito

| Verifica | Esito |
|---|---|
| Versione soluzione | 1.0.0.10, Managed, publisher HUDi — creata 21/12 17:57 |
| Variabile `hd_FnOInstanceURL` presente | sì, unica variabile della soluzione |
| Valore risolto in PROD | `rinafo.operations.dynamics.com` (default value; nessun current value che lo sovrascriva) |
| Campo Instance nelle azioni F&O | mostra il chip della variabile, non un URL |
| Connection reference Fin & Ops Apps | collegata, `DYN_365_ADMIN@rinagroup.com`, spunta verde |
| `RINA - Create RDA Draft` | era tornato **On** dopo l'import — **rimesso su Off** |
| Altri cinque flussi | On |

## Intervento eseguito

Come previsto, l'aggiornamento della soluzione managed ha riacceso tutti i
flussi, incluso `RINA - Create RDA Draft`. L'ho rimesso su Off dalla lista
Cloud flows della soluzione. Verificato dopo ricaricamento della pagina:
Status `Off`.

Questo va rifatto a ogni futuro aggiornamento della soluzione in PROD. Se si
vuole eliminare il rischio alla radice, l'alternativa è togliere il flusso
dalla soluzione finché la Wave 2 non entra in scope.

## Nota sulla colonna Status delle connection reference

Nell'elenco degli oggetti tutte e quattro le connection reference mostrano
Status `Off`. Non è un difetto dell'import: era così anche con la 1.0.0.8,
quando i flussi funzionavano. Lo stato reale della connessione si legge sulla
pagina di dettaglio del flusso, dove *Fin & Ops Apps (Dynamics 365)* risulta
collegata con spunta verde.

## Cosa non è ancora stato provato

Non è stata eseguita una run end-to-end in PROD. La catena
variabile → istanza di produzione è dimostrata staticamente (valore della
variabile + campo Instance delle azioni), e in UAT la stessa configurazione è
stata validata con una run riuscita. Manca la conferma sul dato reale di
produzione.
