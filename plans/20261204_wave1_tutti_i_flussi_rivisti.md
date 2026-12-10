# Wave 1 — tutti e cinque i flussi rivisti, 04/12/2026

Stesso metodo su tutti: backup integrale dello scope, analisi della catena
seriale di chiamate a F&O, simulazione della correzione con validazione dei
riferimenti, modifica dei soli `runAfter`, pubblicazione, prova cronometrata
con verifica del contenuto della risposta.

**Nessun filtro, nessuna espressione, nessun dato e' stato toccato in nessun
flusso.** Solo l'ordine in cui le azioni si aspettano.

## Il quadro

| Flusso | Chiamate | Catena prima | Catena dopo | Prima | Dopo |
|---|---|---|---|---|---|
| Search Items | 13 | 6 | 3 | 14-18 min, falliva | **52 s** |
| Get Category Accounts | 7 | 7 | 4 | 2 min, TimedOut | **29 s** |
| Get Item Accounting Types | 3 | 3 | 2 | 28 s | **21 s** |
| Check Vendor | 3 | 3 | 3 (irriducibile) | 26 s | 30 s |
| Item Purchase History | 5 | 5 | 5 (irriducibile) | 30 s | 68 s |

Due flussi su cinque non avevano niente da accorciare: ogni anello usa
davvero l'output del precedente.

- **Check Vendor**: email -> UserId -> societa' -> fornitore.
- **Item Purchase History**: email -> societa' -> righe d'ordine -> testate ->
  fornitori. Il fornitore si sa solo dalla testata, la testata solo dalla riga.

Averlo verificato conta quanto averli corretti: so che non e' rimasto niente
sul tavolo.

## Get Item Accounting Types

`Lista tipi` legge `AccountingTypeConfigs` **senza nessun `$filter`**: non
dipende da niente, eppure aspettava `Lista matrice`. Agganciata a `Lista
categoria` (il designer non accetta un run-after vuoto) e `Filtra tipi` fatta
aspettare entrambe. Catena da 3 a 2.

Nella run si vede: `Lista categoria` 20 s, poi `Lista matrice` 0,7 s e `Lista
tipi` 0,2 s **insieme**. Risposta verificata: 2 tipi contabili per
`MA101036.0001`.

Backup: `backup/20261204_get_item_accounting_types_scope_PRIMA.json`.

## Una correzione a quello che avevo scritto nel ticket

Nel ticket Microsoft ho scritto che **ogni** chiamata costa 26-49 secondi. Le
misure di oggi dicono una cosa piu' precisa, e vale la pena correggerla prima
di mandarlo:

| Flusso | 1a chiamata | chiamate successive |
|---|---|---|
| Get Category Accounts | 23 s | 0,9 / 4 / 7 / 0,5 / 0,8 / 3 s |
| Check Vendor | 24 s | 0,4 / 5 s |
| Get Item Accounting Types | 20 s | 0,7 / 0,2 s |
| Item Purchase History | 26 s | 0,2 / 6 / 6 / **29 s** |

**La prima chiamata di ogni run costa 20-26 secondi, qualunque entita' sia** —
in `Get Item Accounting Types` la prima non e' nemmeno `PersonUsers`, e costa
lo stesso. Le successive sono rapide. Sembra un costo di primo contatto della
connessione, non un costo per chiamata.

L'unica eccezione misurata e' `Lista fornitori` in Item Purchase History: 29
secondi, ma e' una query diversa dalle altre, con `$top=100` e una lunga
catena di `or` su `VendorsV2`.

Questo non cambia la sostanza del problema — mezzo secondo dal browser contro
venti dal connettore resta inspiegato — ma cambia la **domanda da fare a
Microsoft**, che non e' piu' "perche' ogni chiamata e' lenta" ma "perche' la
prima chiamata di ogni esecuzione paga venti secondi". Il ticket va corretto
prima di mandarlo.

## Stato

| Flusso | Stato |
|---|---|
| Search Items | corretto, pubblicato, provato end-to-end nel Copilot |
| Get Category Accounts | corretto, pubblicato, provato con due input |
| Get Item Accounting Types | corretto, pubblicato, provato |
| Check Vendor | invariato, provato, risposta corretta |
| Item Purchase History | invariato, provato, risposta corretta |

`Create RDA Draft` (wave 2) non e' stato toccato.

Express mode: disattivato su `Search Items` e `Get Item Accounting Types`,
assente su `Item Purchase History`, attivo su `Get Category Accounts` e `Check
Vendor` — che oggi chiudono in 29 e 30 secondi, quindi dentro il limite con
margine. Resta da decidere se lasciarlo cosi'.

I backup degli scope originali sono tutti in `backup/`, con la data di oggi.
