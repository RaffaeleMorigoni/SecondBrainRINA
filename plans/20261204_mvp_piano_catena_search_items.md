# MVP — la catena di `Search Items`, letta e misurata — 04/12/2026

Obiettivo: far funzionare un MVP corretto. Questo documento dice **cosa
possiamo correggere noi**, con i numeri, dopo aver letto per la prima volta la
definizione **integrale** del flusso.

Backup: `backup/20261204_search_items_scope_COMPLETO_PRIMA.json` — 24.005
caratteri, lo scope `Cerca articoli` per intero. I backup precedenti erano
parziali; questo no.

## Lo stato dell'ambiente stamattina

| Misura | 02/12 mezzogiorno | 03/12 sera | **04/12 mattina** |
|---|---|---|---|
| Flusso di prova, **una chiamata HTTP** | — | 7m (3 tentativi) / 17m fallito | **49 secondi, riuscito** |
| Stessa query dal browser | — | 274 ms | **4.614 ms** |
| `CompanyInfoCDREntities?$top=1` dal browser | — | 1.177 ms | 515 ms |
| Caricamento dell'interfaccia F&O | normale | normale | **oltre 2 minuti di splash** |

Parzialmente rientrato: le chiamate **tornano** invece di restare appese. Ma
una singola chiamata costa ancora **49 secondi**, e ora e' lenta **anche
l'interfaccia** — cosa che ieri non succedeva.

## La struttura: 13 chiamate a F&O, catena seriale di 6

| Livello | Chiamata | Entita' |
|---|---|---|
| 1 | `Lista_prodotti_1` (+ 2,3,4 nelle Condition) | ProductsV2 |
| 1 | `Lista_utente` | PersonUsers |
| 2 | `Lista_categorie` | AVAEcoResCategoryTranslations |
| 2 | `Lista_system_user` | SystemUsers |
| 2 | `Lista_traduzioni_LE` | ProductTranslations |
| 3 | `Lista_assegnazioni` | ProductCategoryAssignments |
| 4 | `Lista_articoli` | ReleasedProductsV2 |
| 5 | `Lista_nature` | ProductsV2 |
| 6 | `Lista_altre_LE` | ReleasedProductsV2 |
| 6 | `Lista_traduzioni` | ProductTranslations |

**La durata di una run e' circa 6 x il costo di una chiamata.** Il modello
torna su tutte le misure:

| Costo per chiamata | 6 livelli | Esito osservato |
|---|---|---|
| 0,7 s (02/12 mezzogiorno) | ~4 s | funzionava |
| 21 s (03/12 mattina) | ~126 s | **fallisce**, limite 120 s |
| 49 s (04/12) | ~294 s | fallisce |

## Tre difetti trovati nel disegno, tutti nostri

### 1. `Componi_clausole_cat` aspetta un dato che non usa

Costruisce le clausole di ricerca categoria da `@body('Filtra_parole')` — **le
sole parole chiave**. Ma e' agganciata dopo `Componi_clausole`, che aspetta
tutte e quattro le `Lista_prodotti`. Quindi la ricerca per categoria non parte
finche' non e' finita quella per prodotto, **senza alcun motivo nei dati**.

Correzione: agganciarla a `Filtra_parole`. Le due ricerche partono insieme.
**Vale un livello intero.**

### 2. `Lista_altre_LE` aspetta un dato che non usa

Il suo `$filter` e' costruito da `body('Componi_clausole')`. Il suo `runAfter`
e' `Codici_disponibili`, che sta in fondo alla catena (livello 5) e **il cui
output non compare da nessuna parte nei suoi input**.

Correzione: agganciarla a `Componi_clausole`. Passa dal livello 6 al 2.

### 3. Il difetto grosso: su una ricerca per codice, cinque chiamate girano a vuoto

E' lo stesso difetto che ho corretto ieri sui rami 2-3-4, ma piu' profondo.
Cercando `MA101036.0001`:

| Chiamata | Cosa chiede davvero | Righe |
|---|---|---|
| `Lista_categorie` | `FriendlyName eq '*MA101036.0001*'` | **0** |
| `Lista_assegnazioni` | `ProductCategoryName eq 'ZZNONEZZ'` | **0** |
| `Lista_articoli` | `ItemNumber eq 'ZZNONEZZ'` | **0** |
| `Lista_nature` | `ProductNumber eq 'ZZNONEZZ'` | **0** |
| `Lista_traduzioni` | sul risultato vuoto | **0** |

**Cinque chiamate in fila, zero righe, nessun contributo alla risposta** — e
sono esattamente i livelli 2, 3, 4, 5, 6: tutta la catena critica. Un codice
articolo non e' mai il nome di una categoria, quindi questo succede **ogni
volta** che si cerca per codice, che e' il caso principale dell'MVP.

Correzione: una Condition che salta la catena quando nessuna categoria ha
corrisposto. E' il pattern gia' applicato e gia' verificato ieri (le Condition
costano **0 secondi**).

## Quanto si guadagna

| Versione | Catena | A 49 s/chiamata | A 21 s/chiamata |
|---|---|---|---|
| Oggi | 6 | 294 s | 126 s |
| Con le correzioni 1 e 2 | 5 | 245 s | 105 s |
| **Con la 3, su ricerca per codice** | **2** | **~100 s** | **~42 s** |

Sotto i due minuti **anche con l'ambiente nello stato di stamattina**. E' la
correzione che vale l'MVP.

## Una cosa che avevo sbagliato, corretta prima di applicarla

Avevo contato come quarta correzione lo sgancio di `Filtra_categorie_it` da
`Seleziona_articoli`. **Sbagliato**: `Rispondi_all_agente` usa
`body('Seleziona_articoli')` nel corpo della risposta, e quel legame — pur
essendo formalmente un'attesa "inutile" — e' l'unica cosa che impedisce alla
risposta di partire prima che gli articoli siano pronti. Toglierlo avrebbe
prodotto risposte vuote a intermittenza. Non si applica.

## Il limite onesto

Niente di tutto questo cura la causa: a 49 secondi per chiamata siamo comunque
dieci volte oltre il normale, e se l'ambiente peggiora ancora non basta. Queste
correzioni rendono l'MVP **possibile** nello stato attuale e **solido** quando
l'ambiente rientra. Vanno fatte **insieme** alla richiesta a RINA e al ticket,
non al loro posto.
