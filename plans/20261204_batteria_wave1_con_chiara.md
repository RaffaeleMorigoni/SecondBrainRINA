# Batteria wave 1 con l'utenza di Chiara — 04/12/2026

Prima prova completa **con un'utenza normale** dopo le correzioni ai flussi.
Sessione F&O come `C_110910` (Chiara DAMBROSIO), societa' **RSPA**, pannello
Copilot dentro F&O. Domande prese da
`20261202_batteria_wave1_da_ripetere_con_chiara.md`, identiche.

## Il risultato in una riga

**7 su 10 corrette.** I tre casi non riusciti hanno tutti la stessa causa, e
non e' nei flussi.

## La notizia buona: i privilegi reggono

Con l'utenza di Chiara l'agente legge F&O e risponde con dati veri. Il muro
dei privilegi, che il 2 e 3 dicembre fermava tutto al primo passo, **non c'e'
piu'**. Il ruolo `[TEST HUDI] MMD Assistant` con le 17 entita' in lettura fa
il suo lavoro.

Nessuna risposta e' andata in timeout. Dopo l'accorciamento delle catene, i
flussi rispondono dentro i tempi dell'agente.

## Le dieci domande

| # | Domanda | Esito | Risposta |
|---|---|---|---|
| 1 | conti contabili categoria `Npform110` | **ok** | "non risulta configurato alcun conto contabile nella societa' RSPA" — corretto, in matrice c'e' solo la riga PATR |
| 2 | conti contabili categoria "Carbon Credit" | **ok** | chiede il codice categoria, non inventa |
| 3 | cerca articolo `ZZ999999.9999` | **ok** | "non risultano articoli corrispondenti" |
| 4 | cerca articolo `MA101036.0001` | **ok** | nome, non rilasciato in RSPA, **e tutte e sette le societa'**: PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR |
| 5 | tipi contabilizzazione `ZZ999999.9999` | **ok** | "non corrisponde a un articolo NEW MMD attivo/rilasciato": distingue il non-in-catalogo dal senza-tipi |
| 6 | tipi contabilizzazione `MA101036.0001` | **ok** | `1 - I - Costo OPEX indiretto` e `7 - V - Beni destinati alla vendita`, piu' l'avvertenza sul rilascio |
| 7 | fornitore `SUP000024191` attivo? | **no** | "Non e' possibile confermare dai dati disponibili" |
| 8 | "verifica se Enel e' censito" | **ok** | chiede il codice, in italiano, con un esempio di formato |
| 9 | storico acquisti `MA101036.0001` | **parziale** | "non e' stato reperito nei dati disponibili": nel merito azzecca, ma per caso |
| 10 | storico acquisti `Npinfo311` | **no** | risponde su **`MA101034.0001`**, un codice mai nominato |

Si risolve anche un punto che mi ero annotato ieri: alla domanda 4 l'agente
**elenca di nuovo le sette societa'**. Con l'utenza admin non lo faceva.

## La causa dei tre casi non riusciti

Non e' l'agente che inventa. **L'agente non chiama lo strumento.**

Ho guardato la cronologia delle esecuzioni subito dopo ogni domanda:

| Flusso | Ultima esecuzione | Domande che avrebbero dovuto farlo partire |
|---|---|---|
| `Check Vendor` | la mia prova manuale delle 10:24 | 7, e un secondo tentativo riformulato |
| `Item Purchase History` | la mia prova manuale delle 10:34 | 9 e 10 |

**Zero esecuzioni** in tutta la batteria. L'agente ha risposto da se', senza
dati, su tre domande su dieci.

Questo cambia la diagnosi che avevo scritto ieri. Avevo classificato le
risposte 7 e 9 come **confabulazioni**, cioe' un problema di istruzioni
all'agente. Sono invece il sintomo di **due strumenti su cinque che non
vengono mai invocati**. Gli altri tre — Search Items, Get Category Accounts,
Get Item Accounting Types — partono regolarmente, e infatti le loro risposte
contengono dati che solo F&O puo' dare.

Ho riprovato la 7 riformulandola in modo esplicito
(*"Controlla il fornitore con codice SUP000024191: esiste e non e'
bloccato?"*). Stessa risposta, nessuna esecuzione. **E' sistematico, non
casuale.**

## Due note sulla qualita' delle risposte mancate

- Sulla 7 e sulla 9 l'agente **dice di non sapere** invece di inventare.
  Visto da fuori e' il comportamento giusto, ed e' meglio di quanto temessi:
  la frase ambigua resta ("non e' stato reperito nei dati disponibili" non
  distingue "non ci sono acquisti" da "non ho potuto guardare"), ma almeno
  non afferma il falso.
- Sulla 10 invece **inventa**: chiedo `Npinfo311`, risponde su
  `MA101034.0001`. Non e' nemmeno il codice della domanda precedente
  (`MA101036.0001`), quindi non e' un residuo di contesto: e' un codice
  costruito. Questa e' l'unica allucinazione vera della batteria, ed e' la
  cosa piu' seria emersa oggi.

## Cosa resta da fare, nell'ordine

1. **Capire perche' `Check Vendor` e `Item Purchase History` non vengono
   invocati.** Serve guardare la configurazione dei due strumenti
   nell'agente, in Copilot Studio, con l'utenza amministrativa: stato dello
   strumento, descrizione, connessione, parametri richiesti. E' il punto
   bloccante per chiudere la wave 1.
2. Sistemare la frase ambigua di `Item Purchase History`, ma **dopo** il
   punto 1: oggi quella frase e' un ripiego dell'agente, non l'uscita del
   flusso, quindi correggerla adesso non si saprebbe nemmeno verificare.
3. Rifare questa batteria quando i due strumenti partono.

## Stato della sessione

F&O e' rimasto connesso come **Chiara** (`C_110910`). Per guardare Copilot
Studio serve tornare su `C_110912`, e il rientro richiede la password.
