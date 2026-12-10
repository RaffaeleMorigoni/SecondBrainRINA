# Censimento delle entita' dati lette e scritte dai sei flussi dell'agente

Data: 01/12/2026
Ambiente: `rina-uat-clm` (UAT) — `a485debc-a3ef-e411-8613-fcec887d964f`
Agente: Procurement & MMD Assistant

## Perche' questo censimento

Con un'utenza non amministrativa (C_110910, ruoli allineati a RM018 Mantese) due
flussi su sei falliscono perche' l'utente non e' autorizzato a leggere l'entita'
che il flusso interroga:

- `Get Category Accounts` -> `User is not authorized to read view DirPersonUserEntity`
- `Search Items` -> `User is not authorized to read view EcoResProductV2Entity`

Le due entita' corrispondono alle tabelle pubbliche OData `PersonUsers` e
`ProductsV2`. Visto che il problema non e' il singolo privilegio ma l'intero
set di entita' che l'agente interroga, ho letto la definizione di tutti e sei i
flussi (Power Automate, pannello azione -> Code view) e raccolto ogni parametro
`"table"` delle azioni del connettore Dynamics 365 Finance & Operations.

## Metodo

Per ogni flusso: designer -> azione radice -> scheda **Code view** -> lettura
integrale del JSON (verificata: nessuna riga saltata) -> estrazione di tutte le
occorrenze di `"table": "..."` con il nome dell'azione che le contiene.
Nessuna modifica ai flussi: sola lettura, nessun salvataggio.

## Elenco per flusso

### RINA - Search Items (`f9875f51-7db3-f111-aaac-70a8a537aa21`) — 712 righe

| Azione | Entita' (tabella OData) |
|---|---|
| Lista_articoli | ReleasedProductsV2 |
| Lista_categorie | AVAEcoResCategoryTranslations |
| Lista_assegnazioni | ProductCategoryAssignments |
| Lista_nature | ProductsV2 |
| Lista_prodotti_1 .. _4 | ProductsV2 |
| Lista_altre_LE | ReleasedProductsV2 |
| Lista_traduzioni | ProductTranslations |
| Lista_traduzioni_LE | ProductTranslations |
| Lista_utente | PersonUsers |
| Lista_system_user | SystemUsers |

### RINA - Get Category Accounts (`7fc8cecc-5cb7-f111-aaac-70a8a537aa21`) — 264 righe

| Azione | Entita' |
|---|---|
| Lista_utente | PersonUsers |
| Lista_system_user | SystemUsers |
| Lista_assegnazione | ProductCategoryAssignments |
| Lista_categoria_nome | ProductCategories |
| Lista_matrice | AVACategoryLedgerMatrixEntity |
| Lista_tipi | AccountingTypeConfigs |
| Lista_conti | MainAccounts |

### RINA - Get Item Accounting Types (`8a95aca8-56b0-f111-aaac-70a8a537aa21`) — 143 righe

| Azione | Entita' |
|---|---|
| Lista_categoria | ProductCategoryAssignments |
| Lista_matrice | AVACategoryLedgerMatrixEntity |
| Lista_tipi | AccountingTypeConfigs |

Questo flusso **non** legge PersonUsers: non risolve la societa' dell'utente.

### RINA - Create RDA Draft (`cea6509e-6cab-f111-aaac-70a8a537aa21`) — 740 righe

| Azione | Entita' | Operazione |
|---|---|---|
| Lists_items_present_in_table | PersonUsers | lettura |
| Lists_items_present_in_table_1 | Workers | lettura |
| Lists_items_present_in_table_2 | HcmWorkerBiEntities | lettura |
| Lists_items_SystemUsers | SystemUsers | lettura |
| Lists_items_CompanyInfo | CompanyInfoCDREntities | lettura |
| Lists_items_Project | Projects | lettura |
| Lists_items_Articolo / _Articolo_1 | ReleasedProductsV2 | lettura |
| Lists_items_RDA_recente | PurchaseRequisitionHeaders | lettura |
| Crea_record_Testata_... | PurchaseRequisitionHeaders | **creazione** |
| Crea_record_riga | PurchaseRequisitionLinesV2 | **creazione** |
| Delete_record | PurchaseRequisitionHeaders | **cancellazione** |

E' l'unico flusso che scrive: per questo non bastera' il diritto di lettura.
La cancellazione serve al rollback della testata quando la riga non riesce.

### RINA - Check Vendor (`16399eec-c8b4-f111-aaac-70a8a537aa21`) — 125 righe

| Azione | Entita' |
|---|---|
| Lista_utente | PersonUsers |
| Lista_system_user | SystemUsers |
| Lista_fornitore | VendorsV2 |

### RINA - Item Purchase History (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`) — 230 righe

| Azione | Entita' |
|---|---|
| Lista_utente | PersonUsers |
| Lista_societa | SystemUsers |
| Lista_righe_ordine | PurchaseOrderLinesV2 |
| Lista_testate | PurchaseOrderHeadersV2 |
| Lista_fornitori | VendorsV2 |

## Elenco unico — 20 entita'

| # | Entita' | Flussi che la usano | Operazione |
|---|---|---|---|
| 1 | PersonUsers | Search Items, Get Category Accounts, Create RDA Draft, Check Vendor, Item Purchase History | lettura |
| 2 | SystemUsers | gli stessi cinque | lettura |
| 3 | ProductsV2 | Search Items | lettura |
| 4 | ReleasedProductsV2 | Search Items, Create RDA Draft | lettura |
| 5 | ProductTranslations | Search Items | lettura |
| 6 | ProductCategoryAssignments | Search Items, Get Category Accounts, Get Item Accounting Types | lettura |
| 7 | ProductCategories | Get Category Accounts | lettura |
| 8 | AVAEcoResCategoryTranslations | Search Items | lettura |
| 9 | AVACategoryLedgerMatrixEntity | Get Category Accounts, Get Item Accounting Types | lettura |
| 10 | AccountingTypeConfigs | Get Category Accounts, Get Item Accounting Types | lettura |
| 11 | MainAccounts | Get Category Accounts | lettura |
| 12 | Workers | Create RDA Draft | lettura |
| 13 | HcmWorkerBiEntities | Create RDA Draft | lettura |
| 14 | CompanyInfoCDREntities | Create RDA Draft | lettura |
| 15 | Projects | Create RDA Draft | lettura |
| 16 | VendorsV2 | Check Vendor, Item Purchase History | lettura |
| 17 | PurchaseOrderHeadersV2 | Item Purchase History | lettura |
| 18 | PurchaseOrderLinesV2 | Item Purchase History | lettura |
| 19 | PurchaseRequisitionHeaders | Create RDA Draft | lettura + creazione + cancellazione |
| 20 | PurchaseRequisitionLinesV2 | Create RDA Draft | lettura + creazione |

Le prime due sono le piu' critiche: cinque flussi su sei cominciano risolvendo
la societa' dell'utente, quindi senza `PersonUsers` e `SystemUsers` cadono
tutti allo stesso punto, prima ancora di arrivare al dato richiesto.

## Note sui nomi

Nelle tabelle sopra c'e' il **nome pubblico OData**, cioe' quello scritto nella
definizione del flusso e quello con cui si cerca l'entita' in *Gestione dati ->
Entita' dati* di F&O. I messaggi di errore di F&O citano invece il nome della
view (`DirPersonUserEntity` per `PersonUsers`, `EcoResProductV2Entity` per
`ProductsV2`). Le due corrispondenze sono accertate dagli errori osservati; per
le altre diciotto non ho verificato uno per uno il nome della view, e non lo
invento: per concedere i privilegi il nome pubblico e' l'identificativo giusto.

Tre entita' hanno nomi non standard — `AVAEcoResCategoryTranslations`,
`AVACategoryLedgerMatrixEntity`, `AccountingTypeConfigs`, piu'
`CompanyInfoCDREntities` — e sembrano estensioni fatte per RINA. Per queste
il privilegio va probabilmente creato, non solo assegnato.
