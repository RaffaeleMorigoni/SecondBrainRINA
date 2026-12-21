# Test run in PROD: variabile OK, connettore F&O irraggiungibile

Data: 21/12/2026, 18:44
Flusso: `RINA - Item Purchase History` in PROD `rinafo`
Parametri: ItemNumber `MA101001.0001`, UserEmail `C_110912@rina.org`, CompanyId `RSSE`

## Risultato in due parti

**La parametrizzazione funziona.** Negli input dell'azione `Lista utente` la
run mostra:

- Instance: `rinafo.operations.dynamics.com`
- Entity name: `PersonUsers`
- Filter Query: `UserEmail eq 'C_110912@rina.org'`
- Top Count: 1

La variabile `hd_FnOInstanceURL` si risolve a runtime sull'istanza di
produzione. L'obiettivo del cambio è raggiunto e verificato sul dato reale
della run, non solo in designer.

**Il connettore però non raggiunge l'istanza.** La prima chiamata F&O della
catena fallisce con `BadGateway` in 0 secondi, e continua a ritentare: dopo 9
minuti era al settimo tentativo, tutti con lo stesso esito. Ho annullato la
run (Status `Cancelled`) senza spegnere il flusso.

## Perché non è una regressione della 1.0.0.10

La run history di PROD era **vuota** prima di questa prova: nessun flusso era
mai stato eseguito in produzione, né con la 1.0.0.8 né prima. Questo è il
primo tentativo reale in assoluto. Il problema non è stato introdotto dalla
parametrizzazione: era già lì e fino a oggi nessuno l'aveva incontrato perché
nessuno aveva eseguito nulla.

Va anche detto che con la 1.0.0.8 il problema sarebbe stato invisibile in modo
peggiore: puntando a UAT, i flussi in produzione avrebbero risposto senza
errori, con dati sbagliati.

## Cosa esclude e cosa non esclude l'errore

`BadGateway` immediato su `PersonUsers`, che è un'entità standard, esclude che
si tratti di entità custom mancanti o di permessi su singoli oggetti: la
chiamata non arriva nemmeno a destinazione.

Restano aperte queste ipotesi, da verificare con l'IT RINA:

1. L'URL dell'istanza F&O di produzione non è `rinafo.operations.dynamics.com`.
   In UAT l'host è `rina-uat-clm.sandbox.operations.eu.dynamics.com`, con il
   segmento `.eu.`; è possibile che anche la produzione lo abbia.
2. L'utenza della connection reference, `DYN_365_ADMIN@rinagroup.com`, non
   esiste come utente attivo nell'istanza F&O di produzione, o non ha i ruoli.
3. I servizi OData dell'istanza di produzione non sono raggiungibili dal
   connettore (restrizioni di rete, servizio non esposto).

## Verifica eseguita sugli host (senza autenticazione)

Confronto delle risposte HTTP tra produzione e collaudo, senza credenziali:

| Percorso | `rinafo.operations.dynamics.com` | `rina-uat-clm.sandbox.operations.eu.dynamics.com` |
|---|---|---|
| `/` | 404 | 302 (redirect al login) |
| `/data` | 404 | 401 |
| `/data/PersonUsers?$top=1` | 404 | 401 |
| `/metadata` | 404 | 200 |

Controllo sul DNS: `rinafo.operations.dynamics.com` risolve
(57.153.224.129), mentre nomi inventati sotto lo stesso dominio
(`rinafoprod`, `rinaprod`, `rina`, un nome casuale) danno tutti NXDOMAIN. Il
DNS non è quindi un wildcard: **il nome `rinafo` è registrato davvero**, l'URL
che useremo è quello giusto. Esclusa anche l'ipotesi `.eu.`:
`rinafo.operations.eu.dynamics.com` non esiste.

Il problema è un altro: **a quell'indirizzo non risponde un'applicazione
F&O**. Un'istanza viva risponde 302 sulla radice e 401 su `/data`, come fa
UAT. La produzione risponde 404 ovunque, anche su `/metadata`, che in UAT è
pubblico e restituisce 200. Questo combacia con il `BadGateway` immediato
ricevuto dal connettore.

Cautela doverosa: il test è stato fatto da rete esterna e senza
autenticazione. In teoria un'istanza protetta potrebbe restituire 404 a un
chiamante non autorizzato. Ma il connettore, che chiama da infrastruttura
Microsoft e con le sue credenziali, ha ricevuto `BadGateway`: i due risultati
si rinforzano a vicenda.

## Conclusione

Il problema non è nel pacchetto 1.0.0.10 né nei flussi. L'ambiente F&O di
produzione, all'indirizzo che l'IT ci ha indicato, non serve richieste
applicative. Le domande da porre all'IT RINA sono:

1. L'ambiente F&O di produzione è attivo e deployato, o è ancora in
   preparazione / sospeso?
2. Se è attivo, l'URL applicativo da usare per le integrazioni è davvero
   `rinafo.operations.dynamics.com`?
3. L'utenza `DYN_365_ADMIN@rinagroup.com` è abilitata come utente in quella
   istanza, con gli stessi ruoli che ha in collaudo?

Se la risposta alla 2 fosse un indirizzo diverso, la correzione è immediata e
non richiede un nuovo pacchetto: basta impostare il valore corrente della
variabile `FnO Instance URL` in PROD.

## Nota sul pannello "Run flow"

Il pannello di esecuzione manuale ha restituito `BadGateway` dopo circa un
minuto e mezzo, ma era solo il timeout della finestra: la run era ancora in
corso. L'esito vero si legge solo nella run history.
