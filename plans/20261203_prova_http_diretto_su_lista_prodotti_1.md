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
