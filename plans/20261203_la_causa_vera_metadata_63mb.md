# La causa vera: il documento dei metadati pesa 63 MB — 03/12/2026

Ambiente UAT `rina-uat-clm`. Questo documento **supera** la conclusione di
`20261203_perche_le_run_non_partono.md`, che si fermava a "la chiamata resta
appesa e il gateway la chiude" senza dire perche'.

## La misura che chiude la questione

Interrogato F&O direttamente dal browser, con la sessione dell'utente:

```
$metadata completo:   24.697 ms, status 200, 63.307.850 bytes
DataEntities elenco:     485 ms, status 200,      1.527 bytes
```

**Il documento dei metadati OData di questo ambiente pesa 63 MB e richiede 25
secondi.** Il connettore Dynamics lo risolve per poter comporre la chiamata.

Questo e' esattamente il costo fisso che vedevamo su ogni azione del
connettore: 20-29 secondi, sempre, qualunque sia la query. Spiega tutto quello
che finora sembrava incoerente:

| Osservazione | Spiegazione |
|---|---|
| La stessa query: 0,5 s in diretto, 25 s dal connettore | i 25 s non sono la query, sono i metadati |
| Il costo e' identico per l'amministratore e per Chiara | i metadati non dipendono dai privilegi |
| Il costo e' costante qualunque sia il filtro | idem |
| A volte la seconda chiamata costa 0,3 s | il connettore tiene i metadati in cache, finche' dura |
| A volte torna BadGateway dopo 2 minuti | 63 MB su un trasferimento lento, e il gateway chiude |

## Perche' `Search Items` falliva sempre e gli altri no

Prova fatta oggi alle 17:44-17:45, a pochi minuti di distanza, stesso utente,
stesso ambiente:

| Flusso | Esito | Durata |
|---|---|---|
| `Check Vendor` | **Succeeded** | 0:00:29 |
| `Get Item Accounting Types` | **Succeeded** | 0:00:28 |
| `Search Items` | TimedOut | 0:02:00 |

Non e' l'ambiente e non e' l'ora: quei due flussi fanno **una** chiamata a
F&O, e 29 secondi stanno dentro i due minuti. `Search Items` ne fa **quattro
in fila**.

Letta la run delle 17:49, con la correzione dei rami gia' in opera:

| Azione | Esito |
|---|---|
| `Serve la societa'` | verde, 0 s |
| `Filtra parole` | verde, 0 s |
| `Lista prodotti 1` | **verde, 26 s** |
| `Condition`, `Condition 2` | verdi, 0 s |
| `Componi clausole` | verde, 0 s |
| `Componi clausole cat` | verde, 0 s |
| `Lista categorie` | non arriva |
| `Lista assegnazioni`, `Lista articoli` | mai raggiunte |

**La correzione dei rami funziona**: la prima meta' del flusso chiude in 26
secondi invece di sfondare subito. Ma dopo `Componi clausole` comincia una
catena seriale di altre letture F&O — categorie, assegnazioni, articoli, piu'
le traduzioni in parallelo — e ognuna porta con se' i suoi 25 secondi di
metadati. 26 + 25 + 25 + 25 fa 101 secondi di sole attese, prima di qualunque
lavoro: i due minuti dell'Express mode non bastano, e non basteranno mai.

**Non e' un guasto intermittente. E' strutturale.** Le poche volte che
qualcosa passava era la cache dei metadati che reggeva ancora.

## Cosa abbiamo gia' fatto

- **Express mode disattivato** su `RINA - Search Items` e su `RINA - Get Item
  Accounting Types`. Toglie il tetto dei due minuti. Verificato: la run delle
  17:57 di `Search Items` ha superato i 2 minuti e ha continuato a girare,
  cosa che prima era impossibile.
- Il pannello "Run flow" del portale ha comunque un suo limite di due minuti e
  mostra `BadGateway` quando scade: e' il pannello, non il flusso. Lo stato
  vero si legge nella cronologia delle run.

## Cosa resta da decidere

1. **Il limite dell'agente.** Copilot Studio ha un suo tempo di attesa sulle
   azioni. Togliere l'Express mode fa finire il flusso, ma se l'agente non
   aspetta abbastanza l'utente vede lo stesso un errore. Da misurare.
2. **Ridurre le chiamate in serie.** Ogni chiamata in meno vale 25 secondi.
   E' nel nostro perimetro ed e' la leva piu' efficace.
3. **I 63 MB di metadati sono di RINA, non nostri.** Vengono dal numero di
   entita' dati pubblicate nell'ambiente. Si puo' ridurre il peso limitando le
   entita' esposte all'integrazione: e' una scelta che spetta a loro, e va
   segnalata perche' rallenta **qualunque** integrazione con F&O, non solo la
   nostra.

## Ipotesi scartate, con la prova

| Ipotesi | Perche' e' caduta |
|---|---|
| Privilegi mancanti | fallisce identico con l'amministratore |
| Query lente | 0,5-0,8 s in OData diretto, in ogni variante |
| Filtro con l'enum custom | misurato: 716 ms; con cross-company 167 ms |
| Disegno dei flussi | il flusso non arriva nemmeno a quel punto |
| Connessione guasta o scaduta | tutte `Connected`; e due flussi su tre riescono |
| Incidente di piattaforma | Service health: nessun problema segnalato |
| Throttling a finestra breve | venti minuti di pausa non cambiano niente |
| Express mode in se' | toglierlo non accorcia le chiamate, alza solo il tetto |

---

# Seconda parte: il collo di bottiglia e' una sola azione

Tolto il tetto dei due minuti, la run delle 15:57 ha mostrato una cosa che
l'Express mode nascondeva: **tutte le letture F&O chiudono a 0 secondi tranne
una**.

| Azione | Esito |
|---|---|
| `Serve la societa'`, `Filtra parole` | verdi, 0 s |
| `Lista prodotti 1` | verde, 26 s |
| `Condition`, `Condition 2` | verdi, 0 s |
| `Componi clausole`, `Componi clausole cat` | verdi, 0 s |
| `Lista categorie` | **verde, 0 s** |
| `Lista assegnazioni` | **verde, 0 s** |
| `Lista articoli` | **verde, 3 s** |
| `Lista nature` | **verde, 0 s** |
| `Clausole traduzioni`, `Lista traduzioni`, `Coppie traduzioni`, `Mappa traduzioni` | verdi, 0 s |
| `Seleziona articoli`, `Filtra categorie it`, `Seleziona categorie` | verdi, 0 s |
| **`Lista altre LE`** | **GatewayTimeout a 2 minuti, due volte** |

Quindi **correggo quello che avevo scritto sopra**: i 25 secondi dei metadati
si pagano **una volta sola per run**, sulla prima chiamata, non a ogni
chiamata. Dopo `Lista prodotti 1` il connettore ha i metadati in cache e tutte
le letture successive costano zero. La catena seriale non e' il problema.

Il problema e' `Lista altre LE`, e solo quella.

## Cosa dice il suo tentativo

> Retry 1 of 1 — Duration: **2 minutes** — Start 2:57:39 PM — End 2:59:39 PM
> — Status: **GatewayTimeout**

Due minuti esatti: e' il gateway che chiude, non F&O che risponde. La run e'
finita **Failed a 7:42**, dopo due tentativi identici.

## Cosa abbiamo provato, e non e' bastato

`$top` da 500 a 50, `$orderby` rimosso. Salvato e rilanciato: **stesso
comportamento**, di nuovo oltre i due minuti con il retry in corso.

Quindi non e' il peso della richiesta. Resta una sola differenza fra questa
azione e tutte quelle che chiudono a zero secondi: **`cross-company: true`**.
Nessun'altra lettura del flusso lo usa.

E' anche l'unica cosa che non si puo' togliere senza cambiare il senso
dell'azione, che serve proprio a dire in quali **altre** societa' l'articolo e'
rilasciato. Se la prova conferma che e' quel parametro, la strada non e'
toglierlo ma aggirarlo: una lettura per societa', oppure un filtro esplicito
sulle societa' che interessano.

---

# Terza parte: non e' un'azione, e' la prima lettura "a freddo"

Le prove sulla query di `Lista altre LE` **non hanno risolto**, e hanno
mostrato una cosa piu' importante.

| Prova | Modifica | Esito |
|---|---|---|
| 1 | `$top` da 500 a 50, `$orderby` rimosso | Failed, 14:20 |
| 2 | anche `cross-company` a No | oltre i 2 minuti, mai chiusa |
| 3 | `cross-company` rimesso a Yes | oltre i 3 minuti, mai chiusa |

E nella prova 2 **il blocco si e' spostato**: non piu' `Lista altre LE`, ma
`Lista prodotti 1`, ferma a 3 minuti, con tutto il resto non ancora partito.

Quindi **correggo di nuovo la seconda parte**: non e' quell'azione, e non e'
quel parametro. E' **la prima lettura che tocca un'entita' non ancora in cache
nel connettore**. Quella deve risolvere i metadati, e quando il documento da
63 MB non arriva entro i due minuti del gateway la chiamata muore con
`GatewayTimeout` o `BadGateway`. Quale azione paghi il conto dipende da cosa e'
caldo in quel momento, e per questo sembrava casuale.

E' la stessa cosa che avevamo gia' visto senza capirla, il 03/12 mattina: *"ne
resta appesa sempre una, ma non sempre la stessa"*.

Si vede anche nel designer: aprendo `Lista altre LE` la scheda resta su
**"Loading..."** per oltre venti secondi, perche' sta scaricando gli stessi
metadati.

## Cosa resta vero, e cosa no

**Vero e misurato:**
- Il documento dei metadati pesa 63.307.850 byte e richiede ~25 secondi.
- Nessuna query del flusso supera i 2,4 secondi in diretto.
- `Check Vendor` e `Get Item Accounting Types` chiudono in 28-29 secondi: una
  sola lettura ciascuno, e ce la fanno.
- `Search Items` ne fa una decina su entita' diverse: basta che una sola sia
  fredda e la run muore.
- La correzione dei rami funziona, ed e' da tenere: tre chiamate inutili in
  meno.

**Non vero, e l'ho scritto prima di saperlo:**
- che i 25 secondi si paghino a ogni chiamata (no: per entita', finche' la
  cache regge);
- che il problema fosse la catena seriale (no: quelle azioni fanno 0 secondi
  quando l'entita' e' calda);
- che fosse `Lista altre LE` (no: il blocco si sposta).

## Stato in cui lascio l'ambiente

| Flusso | Express mode | Altro |
|---|---|---|
| `RINA - Search Items` | **Disattivato** | rami corretti; `Lista altre LE` con `$top` 50, `$orderby` vuoto, `cross-company` **Yes** come all'origine |
| `RINA - Get Item Accounting Types` | **Disattivato** | invariato |
| gli altri quattro | invariati | invariati |

Express mode disattivato e' una scelta **reversibile e da rivedere insieme**.
Con Express mode il flusso muore a due minuti con un errore; senza, arriva
molto piu' avanti — nella run delle 15:57 ha completato tutto tranne una
azione — ma se quella azione non torna la run resta appesa anche quindici
minuti invece di fallire subito. Nessuna delle due e' buona: la prima non
lascia tempo, la seconda non lascia un errore pulito.

## Cosa serve adesso, e non dipende da noi

Il peso dei metadati viene dal numero di entita' dati pubblicate
nell'ambiente. Si riduce limitando le entita' esposte all'integrazione, ed e'
una scelta di RINA. Va segnalata con i numeri in mano, perche' **rallenta
qualunque integrazione con F&O**, non solo il nostro assistente: 63 MB e 25
secondi li paga chiunque si colleghi da fuori.

Finche' resta cosi', un flusso che tocca molte entita' diverse in UAT non e'
affidabile, per quanto bene sia scritto.

---

# Correzione: ridurre le entita' non e' la strada

Sopra avevo scritto che la soluzione fosse chiedere a RINA di limitare le
entita' esposte all'integrazione. **Misurato il documento, non regge.**

```
$metadata:  63.307.850 byte, 29,5 s
EntityType: 5.350    EntitySet: 5.350
EnumType:   2.701    Property:  101.984
```

Tre motivi per cui quella richiesta sarebbe inutile:

1. **Non e' un interruttore.** Che un'entita' sia pubblica e' una proprieta'
   dell'oggetto nell'AOT. Per toglierla alle entita' standard servirebbe
   un'estensione di codice, oggetto per oggetto, su migliaia di oggetti.
2. **Il guadagno non basterebbe comunque.** Sono ~11,8 KB di metadati per
   entita'. Tagliandone mille — un lavoro enorme — si passerebbe da 63 a circa
   51 MB, cioe' da 25 a 20 secondi. Il problema e' il limite di due minuti del
   gateway: restare a venti secondi invece che a venticinque non cambia se la
   chiamata va a buon fine o no.
3. **Quelle entita' servono ad altri.** Sono la superficie di integrazione di
   tutto l'ambiente, non solo nostra. Toglierle romperebbe altro.

E 5.350 entita' non sono un'anomalia di RINA: sono l'ordine di grandezza di un
F&O recente con le sue personalizzazioni.

## La leva vera: non passare dal connettore

Il costo dei metadati lo paga **il connettore Dynamics**, che deve risolvere
l'entita' prima di comporre la chiamata. Una chiamata **HTTP diretta**
all'endpoint OData non li scarica: costa quanto la query, cioe' quello che
abbiamo gia' misurato, fra mezzo secondo e due secondi e mezzo.

E' dentro il nostro perimetro e non richiede niente a RINA sull'ambiente. I
punti da decidere prima di imboccarla, che non sono banali:

- **Con quale identita'.** Oggi i flussi girano con l'utente che fa la
  domanda, attraverso la connection reference. Passando a HTTP va deciso se
  mantenere quel comportamento o usare un'utenza di servizio — ed e' una
  scelta che cambia anche la richiesta dei privilegi a Emanuela.
- **Quale azione.** `HTTP` e' premium; `HTTP with Microsoft Entra ID` e' piu'
  semplice da autenticare. Da verificare cosa e' disponibile nell'ambiente e
  nel piano.
- **Quanto lavoro.** Sono una decina di letture da riscrivere in `Search
  Items`, piu' quelle degli altri flussi.

Da valutare insieme prima di toccare qualcosa.
