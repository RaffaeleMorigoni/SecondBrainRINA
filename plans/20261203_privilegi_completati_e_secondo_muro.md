# I privilegi non bastano: dietro c'e' un secondo muro — 03/12/2026

Seguito di `20261203_prova_privilegio_test_hudi.md`. Ambiente UAT
`rina-uat-clm`, societa' RSPA.

## Cosa abbiamo fatto

Al privilegio `[TEST HUDI] MMD Assistant - lettura entita dati` abbiamo
aggiunto **in sola lettura** le entita' che i flussi interrogano, trovandone i
nomi AOT uno per uno nella Configurazione sicurezza:

| Nome pubblico | Nome AOT |
|---|---|
| PersonUsers | `DirPersonUserEntity` |
| SystemUsers | `SystemUserEntity` |
| ProductsV2 | `EcoResProductV2Entity` |
| ReleasedProductsV2 | `EcoResReleasedProductV2Entity` |
| ProductTranslations | `EcoResProductTranslationEntity` |
| ProductCategoryAssignments | `EcoResProductCategoryAssignmentEntity` |
| ProductCategories | `EcoResProductCategoryEntity` |
| AVAEcoResCategoryTranslations | `AVAEcoResCategoryTranslationEntity` |
| AVACategoryLedgerMatrixEntity | `AVACategoryLedgerMatrixEntity` |
| AccountingTypeConfigs | `AVAAccountingTypeConfigEntity` |
| MainAccounts | `MainAccountEntity` |
| Workers | `HcmWorkerEntity` |
| HcmWorkerBiEntities | `HcmWorkerBiEntity` |
| CompanyInfoCDREntities | `CompanyInfoCDREntity` |
| VendorsV2 | `VendVendorV2Entity` |
| PurchaseOrderHeadersV2 | `PurchPurchaseOrderHeaderV2Entity` |
| PurchaseOrderLinesV2 | `PurchPurchaseOrderLineV2Entity` |

Diciassette su diciotto. **`Projects` non e' stata aggiunta**: non esiste con
quel nome AOT (ne' `ProjProjectsEntity` ne' `ProjProjectEntity`), e preferiamo
che sia un errore a dirci il nome esatto, se mai serve.

Pubblicato sempre con **"Pubblica selezione"**, solo i due oggetti `[TEST
HUDI]`. I tre oggetti `[RINew]` di RINA sono rimasti non pubblicati e intatti:
il contatore e' tornato a 3 dopo ogni pubblicazione.

Due note pratiche sul dialogo "Selezione entita'", che ci sono costate tempo:

- **La selezione vale solo per il filtro corrente.** Spuntare quindici entita'
  cambiando filtro quindici volte e poi premere OK non aggiunge niente: si
  perde tutto tranne l'ultimo filtro. Va fatto un giro per entita'.
- **L'operatore del filtro e' "contiene"**, quindi un nome parziale pesca anche
  le estensioni con prefisso. Cosi' e' entrata per sbaglio
  `DISPurchPurchaseOrderLineV2Entity`, che abbiamo poi rimosso.

## Esito: il primo muro e' caduto, ce n'e' un secondo

Rifatta la domanda `Cerca l'articolo MA101036.0001` con l'utenza di Chiara.
In chat: ancora `FlowActionTimedOut`. Ma la run racconta un'altra storia.

| Azione | Prima (solo 2 entita') | Adesso |
|---|---|---|
| `Serve la societa'` | verde | verde |
| `Filtra parole` | verde | verde |
| `Lista prodotti 1` | **Forbidden** a 28s | nessun Forbidden, ma non finisce |
| `Lista prodotti 2` | mai partita | non finisce |
| `Lista prodotti 3` | mai partita | **verde, 29 s** |
| `Lista prodotti 4` | mai partita | **verde, 23 s** |

**Non c'e' piu' nessun errore di autorizzazione.** Il privilegio ha fatto
esattamente il suo lavoro: due delle quattro letture in parallelo ora passano e
restituiscono i dati.

Il problema adesso e' il **tempo**. La cronologia dei tentativi di `Lista
prodotti 1` dice:

> Retry — Duration: **2 minutes** — Status: **BadGateway**

cioe' la chiamata a F&O e' rimasta appesa due minuti e il gateway l'ha chiusa.
E in testa alla run Power Automate avverte:

> Your flow timed out. Flows running in **Express mode** must complete within
> 2 minutes.

La query in questione e' su `ProductsV2`:

```
$filter = AVY0587_PurchaseNature eq ...ItemPurchaseNature'Hybrid'
          and (ProductNumber eq 'MA101036.0001*')
$top = 40 ; $select = ProductNumber
```

Con l'utenza amministrativa la stessa ricerca chiudeva in una ventina di
secondi.

> **Correzione, stessa mattina.** Avevo scritto qui che la spiegazione piu'
> probabile fosse il controllo di sicurezza sui dati, che l'amministratore
> salta. **E' sbagliato**, e l'ho verificato: vedi la sezione seguente. Lascio
> la frase corretta invece di cancellarla perche' quell'ipotesi era finita
> anche nel messaggio ai colleghi, e serve sapere da dove veniva.

## La misura che smentisce l'ipotesi

Ho interrogato F&O in OData **direttamente dal browser con la sessione di
Chiara**, cioe' la stessa utenza senza privilegi amministrativi, rifacendo
esattamente le query del flusso:

| Query | Tempo | Esito |
|---|---|---|
| solo `ProductNumber eq 'MA101036.0001'` | 1,16 s | 1 riga |
| solo il filtro per natura d'acquisto | 1,07 s | 40 righe |
| **quella completa, identica al flusso** | **0,57 s** | 1 riga |
| quella con il segnaposto `ZZNONEZZ` | 0,13 s | 0 righe |

**La query che dentro il flusso non torna in due minuti, interrogata
direttamente dalla stessa utenza, risponde in mezzo secondo.** Quindi non e'
questione di privilegi, ne' di indici, ne' di controllo di sicurezza sui dati:
F&O il dato lo tira fuori subito. Il tempo si perde nel tragitto, cioe' nel
connettore Dynamics di Power Automate.

## Il vero problema: tre chiamate su quattro sono inutili

Leggendo gli input di tutte e quattro le letture parallele della stessa run:

| Azione | Cosa cerca |
|---|---|
| `Lista prodotti 1` | `ProductNumber eq 'MA101036.0001*'` — la ricerca vera |
| `Lista prodotti 2` | `ProductNumber eq 'ZZNONEZZ'` |
| `Lista prodotti 3` | `ProductNumber eq 'ZZNONEZZ'` |
| `Lista prodotti 4` | `ProductNumber eq 'ZZNONEZZ'` |

`ZZNONEZZ` e' un segnaposto. Il flusso ha quattro rami fissi, uno per ogni
parola che l'utente potrebbe aver scritto; quando le parole sono meno di
quattro — e cercando un codice articolo e' sempre una sola — **i rami che
avanzano fanno lo stesso la chiamata**, con un valore finto.

Quindi per cercare un articolo partono quattro chiamate, di cui tre non
servono a niente.

## Il comportamento, su due run

| | run 11:38 | run 12:03 |
|---|---|---|
| `Lista prodotti 1` | appesa | verde, 22 s |
| `Lista prodotti 2` | appesa | verde, 19 s |
| `Lista prodotti 3` | verde, 29 s | verde, 19 s |
| `Lista prodotti 4` | verde, 23 s | appesa |

Due cose da notare. La prima: **ogni singola chiamata costa una ventina di
secondi** nel connettore, contro mezzo secondo in OData diretto. La seconda:
**ne resta appesa sempre una, ma non sempre la stessa** — e' la quarta a
girare a vuoto, chiunque essa sia. Non e' quindi una query "cattiva": e'
un limite di quante chiamate la connessione dell'utente riesce a servire
insieme.

E siccome l'azione successiva (`Componi clausole`) aspetta tutte e quattro,
basta quella appesa per portare il flusso oltre i due minuti dell'Express mode.

## La correzione da fare, e dove

E' nel nostro perimetro e non dipende da RINA: **non chiamare F&O quando il
termine di ricerca e' il segnaposto.** Un rametto condizionale su ciascuno dei
quattro, e nella ricerca per codice resta una sola chiamata, da venti secondi,
dentro il limite con ampio margine.

Resta da capire, ma dopo e con calma, perche' una chiamata da mezzo secondo ne
costi venti passando dal connettore. Non e' bloccante per far funzionare la
wave 1, e non va confuso con questa correzione.

## Cosa significa per il progetto

1. **La richiesta a Emanuela resta valida e va mandata**: i privilegi servono,
   e abbiamo la prova che funzionano. Sono condizione necessaria.
2. **Non sono condizione sufficiente.** Anche dopo che RINA avra' concesso i
   diritti, l'agente con un'utenza normale puo' continuare a non rispondere, e
   l'utente vedra' lo stesso messaggio di prima. Meglio saperlo ora che dopo.
3. Questo e' un problema **nostro**, non di RINA: sta nel disegno del flusso,
   che fa quattro chiamate dove ne basta una. La correzione e' alla nostra
   portata e non richiede che nessuno conceda niente.

## Stato dell'ambiente

- Ruolo `[TEST HUDI] MMD Assistant` assegnato a `C_110910`, modalita' Manuale.
- Privilegio con 17 entita' in sola lettura, pubblicato.
- Sessione F&O: **Chiara**. L'utenza `C_110912` e' stata disconnessa da Entra,
  quindi rientrare come amministratore richiede di nuovo la password.
- Il tab di Power Automate ha conservato l'accesso amministrativo anche dopo la
  disconnessione, ma non e' un appiglio su cui contare.
