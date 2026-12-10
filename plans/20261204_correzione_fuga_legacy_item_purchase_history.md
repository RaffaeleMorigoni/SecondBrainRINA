# Correzione della fuga legacy in `Item Purchase History`

Fatta e pubblicata il **04/12/2026 alle 18:52**, ambiente UAT `rina-uat-clm`.
Flow id `25dfc123-bac1-f111-aaaf-7ced8d12eeda`.
Backup dello stato precedente in
`backup/20261204_item_purchase_history_PRIMA.md`.

## Il difetto

`Lista righe ordine` interrogava `PurchaseOrderLinesV2` filtrando per
`dataAreaId` e `ItemNumber`, e basta. Nessun vincolo sulla natura d'acquisto:
qualunque codice presente negli ordini restituiva righe, **anche un codice
legacy** che il catalogo MMD non deve mostrare. `Search Items`, sullo stesso
ambiente, filtra invece per `AVY0587_PurchaseNature eq ...'Hybrid'` e vede 606
articoli su 1302.

Da qui la fuga vista in tutte e quattro le tornate di prove: alla domanda sullo
storico di un codice legacy l'agente rispondeva citando la categoria
`Npinfo310` e "Ricambi IT".

## Cosa ho cambiato

**Un'azione nuova e un'espressione.** Niente ristrutturazione del grafo.

1. **`Verifica natura`**, nuova lettura OData su `ProductsV2`:

   ```
   $filter: concat('AVY0587_PurchaseNature eq Microsoft.Dynamics.DataEntities.AVYCR11352_ItemPurchaseNature''Hybrid'' and ProductNumber eq ', decodeUriComponent('%27'), trim(triggerBody()?['text']), decodeUriComponent('%27'))
   $top: 1
   $select: ProductNumber
   ```

   E' un **ramo parallelo**, messo allo stesso livello di `Lista utente`, che
   e' la prima azione dello scope e non ha `runAfter`.

2. **`Lista righe ordine`**, filtro riscritto con il segnaposto gia' in uso in
   `Search Items`:

   ```
   ... ' and ItemNumber eq ', decodeUriComponent('%27'),
   if(empty(coalesce(outputs('Verifica_natura')?['body/value'], json('[]'))),
      'ZZNONEZZ',
      trim(triggerBody()?['text'])),
   decodeUriComponent('%27')
   ```

   e `runAfter` esteso a `Verifica_natura` oltre a `Lista_societa`.

Se l'articolo non e' `Hybrid`, la query sulle righe d'ordine cerca
`ZZNONEZZ` e torna vuota. **Tutte le nove azioni a valle discendono da quella
query**, e reggono gia' l'assenza di righe (`coalesce(..., json('[]'))`), quindi
non c'e' altro da toccare: la risposta diventa un normale "nessuno storico".

## Perche' il ramo parallelo, e non un passo in piu' in fila

Una lettura OData in piu' in sequenza, su questo ambiente, puo' costare 20-40
secondi — e il flusso ha gia' fallito in timeout due volte oggi. In parallelo
non costa niente, e le due prove lo confermano:

| Prova | `Lista utente` | `Verifica natura` | Totale flusso |
|---|---|---|---|
| 18:55 | 29 s | 30 s | **31 s** |
| 19:02 | 31 s | 31 s | 54 s (di cui 21 s su `Lista societa`) |

Le due letture partono insieme e finiscono insieme. Il costo aggiunto e' zero.

## Le due prove

**Codice legacy — `Npinfo311`, 18:55, 31 s, Succeeded.**
Filtro effettivamente inviato a F&O:

```
dataAreaId eq 'rspa' and ItemNumber eq 'ZZNONEZZ'
```

Risposta 200 con zero righe. **La fuga e' chiusa alla fonte.**

**Codice corrente — `MA101036.0001`, 19:02, 54 s, Succeeded.**
Filtro effettivamente inviato:

```
dataAreaId eq 'rspa' and ItemNumber eq 'MA101036.0001'
```

Il codice vero passa, non viene sostituito dal segnaposto. Zero righe perche'
in RSPA quell'articolo non ha davvero acquisti — e' il risultato atteso dalla
riga 9 della batteria.

## Una cosa che ho trovato e che va detta

Ho contato, via OData, **tutte le righe d'ordine d'acquisto dell'ambiente**:
19.247 righe, su tutte le societa'. Incrociate con i 606 articoli `Hybrid`:

> **Nessuna riga d'ordine in UAT appartiene a un articolo `Hybrid`. Zero su
> 19.247.**

Due conseguenze.

1. **La fuga era l'unica cosa che questo flusso facesse in UAT.** Ogni riga che
   poteva restituire era di un articolo fuori perimetro. Dopo la correzione, in
   UAT `Item Purchase History` rispondera' sempre "nessuno storico", qualunque
   codice gli si dia.
2. **Il caso positivo non e' dimostrabile qui.** Ho provato che il codice vero
   passa il filtro, ma non che le righe tornino, perche' non esiste un articolo
   di catalogo con storico su cui provarlo. Serve un dato, non una modifica:
   o un ordine d'acquisto su un articolo `Hybrid` creato in UAT, oppure la
   prova si sposta in un ambiente con dati veri.

Finche' quel dato non c'e', la correzione e' **verificata sul ramo che
contava** — quello che perdeva informazioni — e **non verificata sul ramo
positivo**.

## Per tornare indietro

Istruzioni in `backup/20261204_item_purchase_history_PRIMA.md`: cancellare
`Verifica natura`, rimettere il filtro originale in `Lista righe ordine`,
riportare il suo `runAfter` al solo `Lista_societa`, pubblicare.

## Prova end-to-end attraverso l'agente — 04/12/2026 20:23

Le due prove precedenti erano esecuzioni manuali del flusso. Questa e' la
prima che arriva dall'agente, dal pannello Copilot di F&O, dopo la
pubblicazione delle istruzioni DOPO4 alle 20:21.

Domanda posta: lo storico acquisti di `Npinfo311` (codice legacy).

Run `08584051946459298795588322051CU19`, 04/12 20:23, 28 secondi, Succeeded.
Nel Code view dell'azione `Lista righe ordine`:

```
table:   PurchaseOrderLinesV2
$filter: dataAreaId eq 'rspa' and ItemNumber eq 'ZZN...'   (troncato a video)
```

Il segnaposto `ZZNONEZZ` e' al posto del codice: la guardia ha funzionato
lungo tutta la catena, agente compreso. Nel grafo della run si vedono
`Lista utente` (21s) e `Verifica natura` (27s) **affiancate**, come previsto:
il ramo aggiunto non allunga l'esecuzione.

La risposta dell'agente, coerente, e' stata: *"MMD | Per l'articolo Npinfo311
non risultano acquisti precedenti nella societa' corrente."* Nessun codice
corrente, nessuna categoria in vecchia nomenclatura: la fuga e' chiusa.

Restano due difetti di formulazione, che sono dell'agente e non del flusso:
la risposta rimanda il codice legacy digitato dall'utente, e dice "societa'
corrente" invece di nominare RSPA.
