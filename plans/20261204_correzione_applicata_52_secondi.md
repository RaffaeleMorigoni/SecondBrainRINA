# Correzione applicata: da 18 minuti falliti a 52 secondi corretti — 04/12/2026

Seguito di `20261204_mvp_piano_catena_search_items.md`. Flusso
`RINA - Search Items`, ambiente UAT `rina-uat-clm`.

Backup prima: `backup/20261204_search_items_scope_COMPLETO_PRIMA.json`.

## Cosa ho cambiato

Tre modifiche, **tutte e tre sole dipendenze fra azioni**: nessuna query
toccata, nessuna espressione riscritta, nessuna azione aggiunta o tolta.

| # | Azione | Prima aspettava | Adesso aspetta | Perche' |
|---|---|---|---|---|
| 1 | `Componi clausole cat` | `Componi clausole` | **`Filtra parole`** | usa solo `@body('Filtra_parole')`: aspettava un dato che non usa |
| 2 | `Lista altre LE` | `Codici disponibili` | **`Componi clausole`** | il suo filtro e' costruito da `Componi clausole`; di `Codici disponibili` non usa niente |
| 3 | `Filtra non disponibili` | `Lista altre LE` | **`Lista altre LE` + `Codici disponibili`** | **usa** `Codici disponibili`: senza questa aggiunta la correzione 2 lo avrebbe fatto girare troppo presto |

La terza non e' un'ottimizzazione: e' la toppa che rende lecita la seconda.
L'ho trovata controllando, prima di salvare, quali azioni leggono davvero
l'output di quali — non guardando il disegno.

### Una quarta, imposta dal validatore

Al primo tentativo di pubblicazione:

> The inputs of template action `Lista_articoli` cannot reference action
> `Componi_clausole`. Action `Componi_clausole` must be either in 'runAfter'
> path or within a scope action on the 'runAfter' path.

`Lista articoli` usa `Componi clausole` nel filtro, e **ci arrivava passando
per il legame che avevo tolto con la correzione 1**. Ho aggiunto
`Componi clausole` fra le sue dipendenze diirette: non allunga niente, perche'
`Componi clausole` chiude molto prima che `Lista articoli` parta.

Il validatore ha fatto il suo lavoro e ha intercettato l'errore prima che
andasse in produzione.

### Una quinta che avevo previsto e che NON ho applicato

Sganciare `Filtra categorie it` da `Seleziona articoli`. Formalmente e'
un'attesa inutile, ma `Rispondi all'agente` usa `body('Seleziona_articoli')`:
quel legame e' l'unica cosa che impedisce alla risposta di partire prima che
gli articoli siano pronti. L'avrei applicata se mi fossi fidato del conteggio
invece di leggere le espressioni.

## Il risultato, misurato

Run delle 09:34 del 04/12, ricerca `MA101036.0001`, societa' RSPA.

| | |
|---|---|
| Esito | **Succeeded** |
| Durata | **00:00:52** |

Confronto con le run di ieri sullo stesso flusso: `00:18:53`, `00:36:59`,
`00:14:20`, `00:57:42` — **tutte fallite**.

### Le durate dentro la run

| Azione | Durata |
|---|---|
| `Serve la societa` | 0,1 s |
| `Filtra parole` | 0 s |
| `Componi clausole cat` | 0 s |
| **`Lista categorie`** | **26 s** |
| `Seleziona nomi categoria` | 0 s |
| `Componi clausole assegn` | 0 s |
| `Lista assegnazioni` | 4 s |
| **`Lista prodotti 1`** | **32 s** |
| `Condition`, `Condition 2`, `Condition 3` | 0 s ciascuna |

**26 + 32 = 58, ma la run intera e' durata 52 secondi.** E' la prova diretta
che le due letture hanno girato **insieme** e non in fila: e' esattamente
quello che la correzione 1 doveva ottenere.

## La risposta e' anche giusta

Dal corpo di `Rispondi all'agente`:

| Campo | Valore |
|---|---|
| `itemcount` | 0 |
| `items` | vuoto |
| `company` | RSPA |
| `categories` | vuoto |
| `otherlegalentities` | MA101036.0001 — non rilasciato in RSPA — rilasciato in **PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR** |

**Sono le stesse sette societa'** verificate contro OData nella batteria del
02/12 (test 4: foee, fofi, fouk, fous, patr, rsse, rtur). Non e' solo piu'
veloce: risponde il vero, identico al riscontro gia' validato.

## Cosa resta vero del problema di fondo

Una singola lettura costa ancora **26-32 secondi** contro i 274 ms - 4,6 s che
la stessa query impiega dal browser. **Il guasto dell'ambiente c'e' tutto.**
Quello che e' cambiato e' che il flusso non ne ha piu' bisogno sei volte di
fila.

Il margine non e' comodo: 52 secondi su un limite di 120. Se l'ambiente
peggiora ancora di un fattore due, si torna a sfondare. Per questo la
richiesta a RINA e il ticket Microsoft **restano da mandare**.

## Da fare ancora

1. Prova end-to-end dal pannello Copilot di F&O, che e' il modo in cui
   l'utente la usa davvero.
2. Gli altri quattro flussi di wave 1 non li ho ancora guardati con lo stesso
   metodo: `Get Category Accounts`, `Check Vendor`,
   `Get Item Accounting Types`, `Item Purchase History`.
3. La ricerca per codice fa ancora girare a vuoto la catena delle categorie
   (`Lista categorie` 26 s per zero righe utili). Con le chiamate in parallelo
   non e' piu' bloccante, ma resta spreco: e' il difetto 3 del piano, non
   ancora applicato.

## Prova end-to-end dal pannello Copilot — riuscita

Fatta subito dopo, utenza `C_110912`, societa' RSPA, pannello Copilot nativo
di F&O. Domanda: *"Cerca l'articolo MA101036.0001"*.

Risposta dell'agente, entro il minuto:

> **MMD | L'articolo MA101036.0001 – Fornitura ricambi per attrezzature non e'
> rilasciato nella societa' RSPA e deve essere richiesto o esteso prima di
> poter essere utilizzato.**

In italiano, con il prefisso `MMD`, corretta nel merito. **Nessun
`FlowActionTimedOut`**: e' la prima volta da ieri mattina.

Una differenza da annotare, non un difetto: il 02/12 la stessa domanda
otteneva anche **l'elenco delle sette societa'** in cui l'articolo e'
rilasciato; qui l'agente si ferma a dire che non e' rilasciato in RSPA. Il
flusso le ha restituite tutte e sette — e' nel corpo della risposta verificato
sopra — quindi e' l'orchestratore che ha scelto una formulazione piu' corta,
non un dato perduto. Da riguardare quando si sistemano le istruzioni
dell'agente, insieme agli altri punti aperti sulla formulazione.
