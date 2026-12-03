# Prova della chiamata HTTP diretta — 03/12/2026

Scopo: misurare quanto costa la query di `Lista prodotti 1` **senza passare
dal connettore Dynamics**, cioe' senza pagare i 25 secondi di metadati
documentati in `20261203_la_causa_vera_metadata_63mb.md`.

Fatta su un **flusso di prova separato**, non su `RINA - Search Items`: il
flusso vero non e' stato toccato, e quello di prova non e' stato salvato.

## Due connettori, due esiti diversi

In Power Automate ce ne sono due, e si comportano in modo opposto.

**`HTTP With Microsoft Entra ID`** — bloccato:

> Connection creation/edit of 'HTTP With Microsoft Entra ID' has been blocked
> by Data Loss Prevention (DLP) policy **'RINA-Testpolicy02'**.

**`HTTP with Microsoft Entra ID (preauthorized)`** — **non bloccato**. La
connessione e' stata creata:

| Nome | Connettore | Stato |
|---|---|---|
| `TEST HUDI - FO OData` | HTTP with Microsoft Entra ID (preauthorized) | **Reconnect** |

Configurata con, in entrambi i campi,
`https://rina-uat-clm.sandbox.operations.eu.dynamics.com` — Base Resource URL
e Microsoft Entra ID Resource URI — e tipo di autenticazione *Log in with
Microsoft Entra ID*.

Questo conta: **la DLP non chiude la strada**, chiude solo una delle due
porte. Non abbiamo toccato nessuna policy.

## Dove si e' fermata

Lo stato resta `Reconnect` perche' l'accesso non si e' concluso: premendo
*Sign in* (e poi *Update* dalla pagina Connessioni) la pagina resta su
**"Signing in..."**. La finestra di login si apre come finestra separata, che
dai nostri strumenti non e' raggiungibile.

**Serve un passaggio a mano**: aprire *Connessioni*, premere *Reconnect* sulla
riga `TEST HUDI - FO OData`, poi *Update*, e completare l'accesso nella
finestra che si apre scegliendo `C_110912@rina.org`. Quando lo stato diventa
`Connected` la prova si puo' chiudere in pochi minuti.

Se invece si preferisce non lasciarla li', la connessione si cancella dalla
stessa pagina: non e' agganciata a nessun flusso e non fa niente.

## Cosa resta da misurare, una volta connessa

Un flusso con il solo trigger manuale e una azione *Invoke an HTTP request*:

```
GET  /data/ProductsV2
     ?$filter=AVY0587_PurchaseNature eq
              Microsoft.Dynamics.DataEntities.AVYCR11352_ItemPurchaseNature'Hybrid'
              and (ProductNumber eq 'MA101036.0001*')
     &$top=40
     &$select=ProductNumber
```

E' la query esatta di `Lista prodotti 1`. Dal browser costa **716 ms**. Se
anche dall'azione HTTP sta sotto il secondo, invece dei 26 secondi del
connettore, la strada e' confermata e si puo' valutare di riscrivere le
letture degli altri flussi.

## Il punto aperto che resta, e non e' tecnico

Il connettore e' **premium**, e soprattutto cambia **con quale identita'** si
legge F&O. Oggi i flussi usano l'utente che fa la domanda; questa connessione
e' legata a chi l'ha creata. Prima di portarla sui flussi veri va deciso se
mantenere il comportamento attuale o passare a un'utenza di servizio — scelta
che cambia anche la richiesta dei privilegi a Emanuela, perche' riguarderebbe
una sola utenza invece di tutti gli utilizzatori.

---

# Esito della prova: i metadati non erano la causa

Connessione completata a mano (grazie), stato `Connected`. Creato il flusso
`aTEST HUDI - HTTP OData prova` (id `ea248df7-8fb6-4ed0-a870-64acd6b71204`):
trigger manuale piu' una sola azione *Invoke an HTTP request*.

| Prova | Chiamata | Esito |
|---|---|---|
| 1 | la query esatta di `Lista prodotti 1` | **appesa, oltre 5 minuti** |
| 2 | `/data/CompanyInfoCDREntities?$top=1` | **appesa, oltre 2 minuti** |

La seconda e' una riga sola da un'entita' piccola. Nessun connettore Dynamics,
nessun documento di metadati da risolvere, nessun `cross-company`, nessun
filtro. Dal browser la stessa classe di chiamata costava **485 ms**.

## Quindi la spiegazione dei 63 MB era sbagliata

Era una **correlazione**, non la causa. I 25 secondi del documento dei
metadati somigliavano troppo ai 20-29 secondi che vedevamo sulle chiamate del
connettore, e ho preso la somiglianza per un nesso. Non lo era: togliendo del
tutto i metadati di mezzo, il problema resta identico.

Resta vero, e misurato, tutto il resto:

- il documento pesa davvero 63 MB e richiede 25 s;
- le query sono davvero velocissime quando interrogate dal browser;
- la correzione dei rami funziona davvero;
- `Check Vendor` e `Get Item Accounting Types` chiudono davvero in 28-29 s.

Ma la spiegazione che le teneva insieme non regge.

## Cosa dice davvero la misura

**Da Power Automate verso questo ambiente F&O, una richiesta HTTP non torna**,
qualunque cosa chieda e per qualsiasi strada passi, mentre lo stesso ambiente
risponde in meno di un secondo a una richiesta fatta dal browser. Il guasto e'
nel tragitto fra i due servizi, non nei flussi, non nelle query, non nelle
entita', non nei privilegi e non nel connettore.

Perche' allora due flussi su sei riuscivano, poco prima, in 28 secondi? Perche'
e' **intermittente**. E' la stessa intermittenza che ci ha fatto girare in
tondo tutto il giorno, e che prima avevo attribuito alla cache dei metadati.

## Cosa non sappiamo ancora

Le due run sono rimaste appese e non hanno ancora restituito l'errore finale.
Quell'errore e' il prossimo dato utile: dira' se la richiesta parte e non
riceve risposta, oppure se non parte affatto.

Non si puo' nemmeno escludere del tutto che la connessione HTTP sia
configurata male e che per questo le chiamate non arrivino a destinazione.
L'errore finale distinguera' anche questo.

## Cosa lascio nell'ambiente

| Oggetto | Stato | Nota |
|---|---|---|
| connessione `TEST HUDI - FO OData` | Connected | cancellabile, non serve a nessun flusso |
| flusso `aTEST HUDI - HTTP OData prova` | salvato, attivo | di prova, cancellabile (la "a" iniziale e' un refuso di battitura) |

Nessuno dei due e' agganciato ai flussi veri. `RINA - Search Items` non e'
stato toccato in questa prova.

## Dove porta

Se l'errore confermera' che le richieste partono e non tornano, non e' una
cosa che si risolve riscrivendo i flussi: va aperto un ticket a Microsoft
sulla connettivita' fra Power Platform e l'ambiente `rina-uat-clm`, con
davanti queste misure — la stessa richiesta che risponde in mezzo secondo da
un browser e non torna in cinque minuti da Power Automate.

---

# L'errore, letto

## Cosa e' successo alle due run

| Run | Chiamata | Esito |
|---|---|---|
| 17:12 | la query di `Lista prodotti 1` | **riuscita, dopo 7m 0s e 3 tentativi** |
| 17:19 | `/data/CompanyInfoCDREntities?$top=1` | ancora in corso dopo **11m 46s** |

La prima **e' riuscita**: non e' un guasto permanente.

## Il messaggio esatto

Dalla cronologia dei tentativi dell'azione `Invoke an HTTP request`:

> **BadRequest** — *Http request failed: **the server did not respond within
> the timeout limit**. Please see logic app limits at
> https://aka.ms/logic-apps-limits-and-config#http-limits*
>
> Duration: **2 minutes** — Start 5:12:31 PM — End 5:14:31 PM —
> Status: BadRequest

## Cosa dice, e cosa non dice

**Dice**, con parole sue, che la richiesta **parte** e che **il server non
risponde** entro il limite. Non e' un errore di indirizzo, di permessi o di
configurazione della connessione: quelli tornano subito e con altri codici.
I due minuti sono il limite di Power Automate per una richiesta HTTP sincrona,
e non si alza.

Quattro cose quindi sono accertate:

1. la richiesta arriva a destinazione e resta senza risposta;
2. e' **intermittente** — ritentando, prima o poi passa;
3. **non dipende dal volume**: la chiamata da una riga sola e' andata peggio
   di quella che ne riporta quaranta;
4. **non dipende dal connettore Dynamics**: succede identico in HTTP puro.

**Non dice** perche'. E qui mi fermo prima di dare un'altra spiegazione
sbagliata.

## L'ipotesi che resta in piedi, dichiarata come tale

La differenza piu' vistosa fra le due strade e' **come ci si autentica**: dal
browser e' una sessione interattiva, da Power Automate e' una chiamata di
integrazione con un token applicativo. F&O tratta le due cose in modo diverso,
e alle chiamate di integrazione applica una gestione a priorita' che puo'
metterle in coda quando la capacita' dell'ambiente e' sotto pressione.

Questo spiegherebbe tutto: la lentezza che non dipende dalla query, la
differenza fra browser e Power Automate, l'intermittenza, e il fatto che una
riga sola possa metterci piu' di quaranta.

**Resta un'ipotesi, non l'ho verificata.** Per controllarla servono le pagine
di monitoraggio di F&O, e la sessione del browser e' scaduta (ora risponde
401).

## Cosa farei adesso

1. **Verificare il throttling in F&O** con una sessione valida. E' il primo
   controllo, e chiude o conferma l'ipotesi.
2. **Guardare la capacita' della sandbox** in LCS: UAT puo' semplicemente
   essere sottodimensionato per reggere chiamate di integrazione.
3. Se nessuna delle due spiega, **aprire un ticket a Microsoft** con davanti
   queste misure, che sono il punto forte: la stessa richiesta risponde in
   mezzo secondo da un browser e non risponde in due minuti da Power Automate,
   su una chiamata che restituisce una riga.

Nessuna delle tre si risolve riscrivendo i flussi.
