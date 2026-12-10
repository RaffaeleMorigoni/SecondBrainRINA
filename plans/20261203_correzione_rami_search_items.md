# Correzione dei rami di ricerca in `RINA - Search Items` — 03/12/2026

Ambiente UAT `rina-uat-clm`, flusso `f9875f51-7db3-f111-aaac-70a8a537aa21`,
designer classico (`?v3=false`). Stato PRIMA in
`backup/20261203_search_items_rami_PRIMA.md`.

## Cosa c'era

Quattro letture parallele su `ProductsV2`, una per ogni parola che l'utente
potrebbe aver scritto. Quando le parole sono meno di quattro — cercando un
codice articolo e' sempre una sola — i rami che avanzano **chiamavano F&O lo
stesso**, con il segnaposto `ProductNumber eq 'ZZNONEZZ'`. Quattro chiamate da
una ventina di secondi l'una, di cui tre inutili, e ne restava sempre una
appesa: oltre i due minuti dell'Express mode, quindi `FlowActionTimedOut`.

## Cosa abbiamo fatto

Una **Condition** davanti a ciascuno dei rami 2, 3 e 4. Il ramo 1 non si tocca:
una parola c'e' sempre.

| Condition | Test | Dentro `If yes` |
|---|---|---|
| `Condition` | `length(body('Filtra_parole'))` is greater than `1` | `Lista prodotti 2` |
| `Condition 2` | `length(body('Filtra_parole'))` is greater than `2` | `Lista prodotti 3` |
| `Condition 3` | `length(body('Filtra_parole'))` is greater than `3` | `Lista prodotti 4` |

Il ramo `If no` e' vuoto di proposito: se la parola non c'e', non si chiama
nessuno. `Componi clausole` regge gia' l'assenza di un output grazie ai
`coalesce(..., json('[]'))`, che non abbiamo toccato.

Risultato: cercando un codice articolo parte **una sola** chiamata a F&O.

## Il `runAfter` si e' sistemato da solo

Era il punto che temevo. `Componi clausole` pretendeva `Succeeded` da tutte e
quattro le `Lista prodotti`. Eliminando l'azione originale di ogni ramo, Power
Automate ha ripuntato il `runAfter` sulla Condition che ha preso il suo posto,
senza che io dovessi toccare niente. Verificato in *Configure run after* a
correzione finita:

> Lista prodotti 1 — Succeeded
> Condition — Succeeded
> Condition 2 — Succeeded
> Condition 3 — Succeeded

Flow checker: **0 errori, 0 avvisi**. Salvato: *"Your flow is ready to go."*

## Come si fa, in pratica (per la prossima volta)

- **"Add a parallel branch" non viene offerto** sul "+" di un ramo parallelo
  esistente: c'e' solo "Add an action". La strada che funziona e' inserire la
  Condition **in serie** su quel "+": l'azione originale scivola *sotto* la
  Condition, e la Condition prende il suo posto nella riga parallela. Poi si
  incolla la copia dentro `If yes` e si cancella l'originale.
- **L'azione incollata perde il suffisso numerico** ("Lista prodotti 2" si
  incolla come "Lista prodotti"). Va rinominata, e la rinomina si puo' fare
  solo *dopo* aver cancellato l'originale, altrimenti il nome e' occupato.
- **"My clipboard" accumula** le copie precedenti: attenzione a prendere quella
  giusta, e a verificare che la copia sia davvero stata fatta prima di cercarla
  li' dentro.
- **Il pulsante OK dell'editor di espressioni va premuto due volte.** Il primo
  clic alza sempre un alert nativo del browser ("errore nell'espressione") che
  nessuno strumento puo' leggere o chiudere; il secondo clic accetta lo stesso
  identico testo senza fiatare. Aspettare prima di cliccare non serve.
- Il messaggio `This step and associated dynamic content will be deleted from
  this flow` fa paura ma e' innocuo qui: l'espressione `from` di
  `Componi clausole` conserva tutti e quattro i riferimenti
  `outputs('Lista_prodotti_N')`. Verificato con Peek code dopo ogni delete.

## Cosa resta

- **Riprovare la batteria di dieci domande** con l'utenza di Chiara: e' la
  verifica vera che la wave 1 funziona.
- Le tre Condition si chiamano ancora `Condition`, `Condition 2`, `Condition 3`.
  Valeva la pena dargli un nome parlante; non l'ho fatto per non moltiplicare
  le modifiche in un giro solo.
- Resta aperto, e non e' bloccante: **perche' una chiamata da mezzo secondo in
  OData diretto ne costi venti passando dal connettore Dynamics.** Questa
  correzione toglie lo spreco, non spiega la lentezza.
