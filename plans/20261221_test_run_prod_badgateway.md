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

## Prossima verifica suggerita

Aprire nel browser, con un'utenza che ha accesso a F&O produzione:

    https://rinafo.operations.dynamics.com/data/PersonUsers?$top=1

Se l'host non risponde, l'ipotesi 1 è confermata e basta correggere il valore
della variabile `FnO Instance URL` in PROD, senza rifare il pacchetto. Se
risponde, il problema è sull'utenza della connessione.

## Nota sul pannello "Run flow"

Il pannello di esecuzione manuale ha restituito `BadGateway` dopo circa un
minuto e mezzo, ma era solo il timeout della finestra: la run era ancora in
corso. L'esito vero si legge solo nella run history.
