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
secondi. Con un'utenza normale non torna entro due minuti. La spiegazione piu'
probabile e' il controllo di sicurezza sui dati, che per l'amministratore non
si applica e per gli altri si': non e' un'ipotesi verificata, e va confermata.

## Cosa significa per il progetto

1. **La richiesta a Emanuela resta valida e va mandata**: i privilegi servono,
   e abbiamo la prova che funzionano. Sono condizione necessaria.
2. **Non sono condizione sufficiente.** Anche dopo che RINA avra' concesso i
   diritti, l'agente con un'utenza normale puo' continuare a non rispondere, e
   l'utente vedra' lo stesso messaggio di prima. Meglio saperlo ora che dopo.
3. Questo e' un problema **nostro**, non di RINA: sta nel disegno dei flussi.
   Quattro letture in parallelo che per l'utente finale costano 25-30 secondi
   l'una, dentro un limite di due minuti, non reggono.

Piste da valutare, in ordine di costo crescente: ridurre il numero di letture
parallele; restringere i filtri; verificare se il filtro per natura d'acquisto
e' indicizzato; capire se l'Express mode sia aggirabile.

## Stato dell'ambiente

- Ruolo `[TEST HUDI] MMD Assistant` assegnato a `C_110910`, modalita' Manuale.
- Privilegio con 17 entita' in sola lettura, pubblicato.
- Sessione F&O: **Chiara**. L'utenza `C_110912` e' stata disconnessa da Entra,
  quindi rientrare come amministratore richiede di nuovo la password.
- Il tab di Power Automate ha conservato l'accesso amministrativo anche dopo la
  disconnessione, ma non e' un appiglio su cui contare.
