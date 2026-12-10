# Messaggio per Emanuela — privilegio mancante sull'agente MMD

Da inviare a cura di Raffaele (o di Chiara). Bozza al 01/12/2026.

---

**Oggetto:** Agente Procurement & MMD — serve un privilegio di sicurezza per gli utenti non amministratori

Ciao Emanuela,

abbiamo chiuso i test sull'agente con un'utenza non amministrativa e e' emerso
un punto che va risolto prima di allargare la platea.

**Il fatto.** L'agente non riesce a rispondere alle domande sulle categorie di
acquisto quando chi lo usa non e' amministratore di sistema. Si ferma con un
errore generico ("the bot can't talk for a while"), ma la causa vera, letta
nella cronologia delle esecuzioni, e' questa:

> User is not authorized to read view DirPersonUserEntity. Request denied.

Il flusso che risponde a quelle domande ricava la societa' dell'utente
leggendo la vista `DirPersonUserEntity`. Quella lettura richiede un privilegio
che i profili acquisti non hanno.

**Perche' non ce ne eravamo accorti prima.** Fino al 27 novembre i flussi
leggevano F&O con una connessione amministrativa, uguale per tutti: il
controllo di sicurezza non si applicava mai. Dal 27 novembre le letture usano
l'identita' di chi fa la domanda — modifica necessaria, perche' l'agente deve
vedere i dati della societa' dell'utente — e da li' il problema viene a galla.
I test fatti dopo erano comunque con un'utenza amministrativa, quindi il punto
e' emerso solo ora.

**Quanto e' esteso.** Abbiamo allineato l'utenza di test ai ruoli esatti di
Roberto Mantese (RM018), cioe' il profilo di un addetto acquisti reale:
IT Project Controller, Gestione Pagamento Anticipato, Procurement,
Approvatore RdA, Requestor e receiver base FO e WEB. **L'errore si ripresenta
identico.** Abbiamo anche verificato in Configurazione sicurezza che nessuno
di quei sei ruoli concede la lettura di `DirPersonUserEntity`.

Tradotto: cosi' com'e', con il comportamento attuale **un addetto acquisti con
quel profilo non riesce a usare l'agente** per quelle domande.

**Non e' un caso isolato.** Provando anche le altre funzioni dell'agente con
la stessa utenza e' uscito un secondo blocco dello stesso tipo: la ricerca
articoli fallisce su

> User is not authorized to read view EcoResProductV2Entity. Request denied.

La ricerca articoli funzionava fino al 30 novembre compreso, sempre con utenze
amministrative. Oggi, con un profilo acquisti, non funziona piu'. Stessa cosa
per il controllo del fornitore, che cade anch'esso su `DirPersonUserEntity`.
In pratica **non e' un privilegio mancante, e' tutto il set di entita' usate
dall'agente a non essere accessibile a chi non e' amministratore.**

**Cosa serve.** Una delle due:

1. Concedere agli utenti dell'agente il diritto di **lettura** sulle entita'
   che i flussi interrogano — l'elenco completo e' qui sotto, cosi' si fa un
   intervento solo. Se ci sono riserve sull'esporre qualcuna di queste
   anagrafiche, ditecelo: e' una valutazione vostra, non nostra.
2. In alternativa, modifichiamo noi i flussi perche' leggano gli stessi dati
   per altra via. Richiede sviluppo e un nuovo giro di test, ma non tocca la
   sicurezza.

**L'elenco completo.** Abbiamo letto la definizione di tutti e sei i flussi e
raccolto ogni entita' interrogata. Sono venti. I nomi sono quelli pubblici,
come si cercano in Gestione dati -> Entita' dati.

In sola lettura (18):

PersonUsers, SystemUsers, ProductsV2, ReleasedProductsV2, ProductTranslations,
ProductCategoryAssignments, ProductCategories, AVAEcoResCategoryTranslations,
AVACategoryLedgerMatrixEntity, AccountingTypeConfigs, MainAccounts, Workers,
HcmWorkerBiEntities, CompanyInfoCDREntities, Projects, VendorsV2,
PurchaseOrderHeadersV2, PurchaseOrderLinesV2

In lettura e scrittura, solo per la creazione della bozza di RdA (2):

- `PurchaseRequisitionHeaders` — lettura, creazione e cancellazione (la
  cancellazione serve a disfare la testata quando la riga non riesce)
- `PurchaseRequisitionLinesV2` — lettura e creazione

Le prime due dell'elenco, `PersonUsers` e `SystemUsers`, sono le piu' urgenti:
cinque flussi su sei cominciano risolvendo la societa' dell'utente, quindi
senza quelle due cadono tutti nello stesso punto, prima ancora di arrivare al
dato richiesto. `PersonUsers` e' la vista `DirPersonUserEntity` dell'errore
sopra, `ProductsV2` e' `EcoResProductV2Entity`.

Quattro nomi non sono standard — `AVAEcoResCategoryTranslations`,
`AVACategoryLedgerMatrixEntity`, `AccountingTypeConfigs`,
`CompanyInfoCDREntities`: sembrano estensioni fatte per RINA, quindi li
segnaliamo a parte perche' li' il privilegio andra' probabilmente creato e non
solo assegnato.

Fateci sapere quale strada preferite e procediamo di conseguenza.

Ambiente di riferimento: rina-uat-clm, societa' RSPA.
Flussi interessati: tutti e sei (Get Category Accounts, Get Item Accounting
Types, Search Items, Create RDA Draft, Check Vendor, Item Purchase History).

Grazie,
Raffaele
