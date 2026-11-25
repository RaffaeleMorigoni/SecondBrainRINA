# Si puo' usare la vista Master Data di Dynamics al posto dell'Excel? — 25/11/2026

Verificato in UAT (`rina-uat-clm`) interrogando direttamente Dynamics con l'utenza
`C_110912`, sessione aperta su RSSE.

## Risposta: si'

Il dato che i richiedenti di RDA navigano e' esposto come **entita' dati**, non solo come
schermata, e si legge con il connettore: **`ReleasedProductsV2`** (prodotti rilasciati).

- risponde correttamente (HTTP 200);
- espone **282 campi**, fra cui `ItemNumber`, `ProductSearchName`, `SearchName`,
  `ProductType`, `ProjectCategoryId`, `ItemModelGroupId`;
- e' **per societa'**: ogni riga porta `dataAreaId`.

Contati per legal entity, i numeri coincidono esattamente con quelli che avevamo ricavato a
suo tempo dall'anagrafica — quindi e' la stessa fonte:

| societa' | righe |
|---|---|
| RSSE | **1.101** |
| APPO | 346 |
| RCSM | 344 |
| RSPA | 256 |

**Quindi all'Excel si puo' rinunciare**, e conviene: la visibilita' non va ricostruita da
noi, perche' la lettura avviene con l'identita' di chi fa la domanda e la sicurezza di F&O
si applica da sola. In piu' il dato e' sempre quello corrente, non una copia che invecchia.

## Due limiti emersi dalla verifica, che vanno detti prima di promettere

### 1. Senza indicare la societa', Dynamics risponde con la societa' predefinita dell'utente

La sessione del browser era su **RSSE**. La stessa interrogazione **senza filtro di societa'**
ha restituito **256 righe**, cioe' **RSPA** — la societa' predefinita della mia utenza.

**E' il difetto aperto, riprodotto in una riga.** Vale per qualunque lettura, quindi vale
anche per la vista Master Data: se la societa' non viene passata esplicitamente, l'utente
vede il catalogo di un'altra societa'. Va chiuso prima, non dopo.

### 2. La ricerca testuale non si puo' fare con un filtro semplice

Provando a filtrare per inizio del codice articolo, Dynamics risponde:

> *The type 'System.String' for the query operator is not Queryable!*

Gli operatori di testo (`startswith`, e con ogni probabilita' `contains`) **non sono
supportati** su questa entita'. Si puo' filtrare per uguaglianza, non per somiglianza.
Conseguenza pratica: per cercare "corso di formazione" fra le descrizioni bisogna leggere e
filtrare a valle, il che costa tempo — ed e' un tema su cui siamo gia' sotto pressione.

Un dettaglio che conferma l'utilita' della vista: fra le righe di RSSE compaiono anche i
codici della vecchia codifica (`Npassi234 — Medical check-up`, `Npasso111 — Mandatory
membership`), quelli che oggi l'agente ha istruzione di non mostrare mai. Se il business
vuole che i richiedenti li vedano, con questa fonte e' possibile; e' una decisione loro, non
un vincolo tecnico.

## Il vincolo che non dipende da noi

Resta il blocco gia' noto: **oggi gli utenti finali non riescono a collegarsi a Dynamics**
per via della policy DLP (`DataLossPreventionViolation`, segnalazione di Emanuela). Finche'
non e' risolto, sostituire l'Excel con la lettura live **sposta il problema su questa
funzione**: con l'Excel funzionerebbe, con Dynamics no.

## Cosa resta da confermare con loro

Una cosa sola: **quale vista intendono di preciso.** Ho verificato l'entita' dei prodotti
rilasciati, che e' quella che un richiedente di RDA naviga quando sceglie l'articolo. Se
intendevano una pagina diversa — per esempio una vista personalizzata della famiglia `AVA` —
la verifica va rifatta su quella, ed e' mezz'ora.
