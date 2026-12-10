# 07/12 — misura di `Verifica natura`, e cosa ne viene fuori

## La query, per esteso

Presa dagli input registrati della run fallita del 06/12:

```
connettore:  Fin & Ops Apps (Dynamics 365), operazione GetItems
dataset:     rina-uat-clm.sandbox.operations.eu.dynamics.com
table:       ProductsV2
$filter:     AVY0587_PurchaseNature eq
             Microsoft.Dynamics.DataEntities.AVYCR11352_ItemPurchaseNature'Hybrid'
             and ProductNumber eq 'MA101021.0001'
$top:        1
$select:     ProductNumber
```

Serve a sapere se un articolo e' di natura `Hybrid`. Legge **una riga, un
campo**. La risposta registrata pesa **559 byte**.

## Quanto costa davvero quella query

L'ho eseguita dalla sessione F&O del browser, identica, sei volte di
seguito:

```
224 ms   183 ms   337 ms   241 ms   520 ms   177 ms      (tutte 200, 1 riga)
```

Mediana **~230 ms**. Per confronto, con il solo filtro su `ProductNumber`
200 ms, con il solo filtro sulla natura 1.191 ms.

**La query non c'entra niente.** Il filtro sul campo custom
`AVY0587_PurchaseNature` non e' costoso: due decimi di secondo.

## Quanto costa dentro il flusso

| Quando | `Verifica natura` |
|---|---|
| 05/12, run sana | 27 s |
| 06/12, run fallita | **7 m 10 s** |
| 07/12, run fallita | **8 m 14 s** |

E dentro i 7m10s del 06/12 c'e' un dettaglio che vale piu' del resto. La
scheda *Retry history* dice:

```
RETRY 1 di 1
Start   12/6/2026, 1:11:21 PM
End     12/6/2026, 1:13:06 PM
Status  BadGateway
```

Primo tentativo: **1 minuto e 45 secondi, poi 502 Bad Gateway**. Secondo
tentativo: altri 5 minuti e 25, e stavolta 200. Non e' una query lenta: e'
una chiamata che **non arriva a destinazione**, viene ritentata, e la
seconda volta arriva dopo cinque minuti.

## E qui casca l'ipotesi che avevo fatto

Avevo scritto che il sospetto era `Verifica natura`. **Non regge.** Nella
run di oggi:

```
Lista utente        15 m 5 s     <- PersonUsers, $top=1
Verifica natura      8 m 14 s
Lista societa        0.9 s
Lista righe ordine  14 s
```

La chiamata piu' lenta di oggi e' `Lista utente`, che e' **la query piu'
banale di tutto l'insieme**: una riga da `PersonUsers`. E `Lista societa`,
che parte subito dopo sulla stessa connessione, torna in nove decimi di
secondo.

`Lista utente` e `Verifica natura` sono le **due teste dei rami paralleli**:
partono insieme, all'avvio del flusso. Pagano tutte e due. Tutto quello che
viene dopo e' veloce.

Non e' l'azione, non e' l'entita', non e' il filtro: **e' la prima chiamata
del flusso**, qualunque essa sia. E' lo stesso schema del 04/12 mattina, che
allora avevo misurato e poi scartato perche' a mezzogiorno non reggeva piu'.
Oggi regge di nuovo, con numeri venti volte peggiori.

## La controprova su `Search Items`

Lo stesso schema, in piccolo, sul flusso che funziona. Prima run della
giornata, 10:24, durata totale 1m08s:

```
Lista prodotti 1    37 s      <- prima chiamata OData
Lista categorie     26 s
Condition 2/3       37 s
```

Le run successive (10:49, 10:51, 10:55) chiudono in **27-36 secondi
complessivi**. Quindi `Search Items` paga la stessa penale di primo
contatto, ma resta sotto il minuto perche' viene chiamato di continuo e la
connessione resta calda.

`Item Purchase History` viene chiamato di rado. Ogni volta parte a freddo.

## Dove siamo

- la query e' innocente, misurata: 230 ms;
- l'entita' e' innocente: `Search Items` legge le stesse tabelle;
- i permessi sono innocenti: la stessa utenza, nella stessa run, fa chiamate
  da nove decimi di secondo;
- quello che costa e' **stabilire il contatto**, e il costo oggi arriva a
  quindici minuti, con un 502 di mezzo.

## Cosa si puo' fare senza aspettare Microsoft

1. **Scaldare la connessione.** Se la penale e' di primo contatto, una
   chiamata banale piazzata come primissima azione del flusso la paga una
   volta sola e in parallelo, mentre il resto prosegue. Non risolve il
   guasto, ma rimette il flusso dentro il budget quando la penale e' di
   decine di secondi. Oggi, con quindici minuti, non basterebbe.
2. **Togliere `Verifica natura` dal percorso critico.** Serve a decidere se
   l'articolo e' `Hybrid`: quel campo si puo' leggere nella stessa chiamata
   che gia' interroga `ProductsV2`, invece che in una chiamata dedicata.
   Una chiamata in meno all'avvio, ed e' proprio una delle due che pagano.
3. **Express mode** su `Item Purchase History` resta precluso finche' la
   cronologia delle esecuzioni e' questa.

Il punto 2 e' lavoro nostro e ha senso a prescindere. Il punto 1 lo valuterei
solo dopo aver visto se la penale torna ai valori del 04/12.
