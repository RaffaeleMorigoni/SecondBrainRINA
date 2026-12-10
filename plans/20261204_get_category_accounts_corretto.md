# `Get Category Accounts` — catena accorciata, da timeout a 29 secondi

04/12/2026, ambiente UAT `rina-uat-clm`. Stesso metodo gia' applicato a
`Search Items` (vedi `20261204_correzione_applicata_52_secondi.md`).

Backup integrale dello scope prima di toccarlo:
`backup/20261204_get_category_accounts_scope_PRIMA.json` (9.621 caratteri,
estratto dal Code view con Ctrl+A / Ctrl+C).

## Cosa c'era

13 azioni, **7 chiamate a F&O**, tutte e sette in **fila indiana**. Tre di
quei legami erano dichiarati ma non portavano nessun dato:

| Azione | Aspettava | Cosa usa davvero nel filtro |
|---|---|---|
| `Lista assegnazione` | `Lista system user` | solo il testo del trigger |
| `Lista categoria nome` | `Lista assegnazione` | solo il testo del trigger |
| `Lista tipi` | `Lista matrice` | niente, non ha nessun `$filter` |

Aspettavano per abitudine, non per necessita'. In un ambiente dove ogni
chiamata costa 26-49 secondi (vedi `20261203_quando_ha_smesso_di_funzionare.md`)
tre attese inutili sono tre volte quel costo.

## Cosa ho cambiato

Solo i `runAfter`, **nessun filtro, nessuna espressione, nessun dato**.

```
Lista assegnazione    Lista system user   ->  Lista utente
Lista categoria nome  Lista assegnazione  ->  Lista utente
Lista tipi            Lista matrice       ->  Lista utente
Compose categoria     + Lista assegnazione
Filtra tipi           + Lista matrice
Lista matrice         + Lista system user
```

Le prime tre volevo staccarle del tutto, ma **il designer non accetta un
run-after vuoto**: *"Each action must have one or more run after
configurations"*. Le ho quindi agganciate a `Lista utente`, che e' comunque il
primo anello e parte subito. Risultato identico: catena **da 7 a 4**.

Prima di toccare il designer ho simulato la modifica con lo script che calcola
la catena seriale piu' lunga e **verifica che ogni riferimento resti
raggiungibile** — la stessa regola che il validatore di Power Automate applica
in pubblicazione, e che su `Search Items` mi aveva bocciato una modifica.
Esito: `CATENA SERIALE MAX: 4`, `nessun riferimento rotto`. La pubblicazione
e' infatti passata al primo colpo.

## Esito misurato

| | prima | dopo |
|---|---|---|
| 3 dic, 14:19 | 00:02:00 **TimedOut** | |
| 3 dic, 10:41 | 00:02:00 **TimedOut** | |
| 4 dic, 10:14 | | 00:00:36 Succeeded |
| 4 dic, 10:19 | | **00:00:29 Succeeded** |

Il parallelismo si vede nelle durate della singola run: `Lista utente` 23 s da
sola, poi i quattro rami **insieme** (0,9 s / 4 s / 7 s / 0,5 s) invece che in
coda uno all'altro.

Quindi oggi il flusso costa poco piu' di una chiamata e mezza, contro sette.

## Un falso allarme, che vale la pena raccontare

La prima prova e' tornata `found: false`. Non e' un danno della modifica: ho
seguito il dato fino in fondo.

- `Compose categoria` restituiva il RecId `5637147705`, quindi la categoria
  `Npform110` era stata trovata;
- `Lista matrice` filtrava `EcoResCategoryId eq 5637147705 and (LegalEntity eq
  'ALL' or LegalEntity eq 'RSPA')` e tornava zero righe;
- interrogando F&O in OData, la matrice per quella categoria **esiste**, ma ha
  `LegalEntity = PATR`.

La prima prova l'avevo lanciata senza societa', quindi con la predefinita
dell'utente, RSPA. **`found: false` era la risposta giusta.** Rilanciato con
`CompanyId = PATR`, il flusso risponde in 29 secondi con i due tipi
contabili e i due conti, nomi e descrizioni comprese.

Lo annoto perche' e' il tipo di risultato che si scambia volentieri per un
guasto: il flusso funzionava, mancava il dato in quella societa'.

## Cosa resta aperto, e non dipende da questa correzione

Il costo della singola chiamata. `Lista utente` da sola prende 23 secondi per
una query che dal browser ne prende meno di uno. Accorciare la catena rende il
flusso utilizzabile oggi; **non spiega ne' risolve** quel costo, che resta
materia del ticket Microsoft e della richiesta a RINA.
