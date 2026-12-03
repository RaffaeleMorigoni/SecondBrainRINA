# Richiesta privilegi a Emanuela — da mandare a nome di Chiara

Scritta perche' la mandi Chiara, quindi in prima persona sua. Ambiente UAT
`rina-uat-clm`. L'elenco viene dalla lettura della definizione di tutti e sei i
flussi, non da una stima: dettaglio completo in
`20261202_resoconto_test_utenza_non_admin.md`.

---

Ciao Emanuela,

ti scrivo per una richiesta di privilegi in **UAT (rina-uat-clm)**, legata
all'assistente Procurement & MMD che stiamo provando.

Il problema in due righe: l'assistente legge i dati di F&O **con l'identita'
dell'utente che fa la domanda**, non con un'utenza di servizio. Finche' le prove
le abbiamo fatte con un'utenza amministratore tutto funzionava; appena si usa
un'utenza normale, la maggior parte delle funzioni si ferma. L'errore che torna
e' sempre dello stesso tipo:

> User is not authorized to read view **DirPersonUserEntity**. Request denied.

Non e' un problema di configurazione dell'assistente: e' il diritto di lettura
sulle entita' dati che manca all'utente finale. Abbiamo verificato che **nessuno
dei ruoli di un addetto acquisti tipo** (abbiamo preso i sette di Roberto
Mantese come riferimento) concede quel diritto.

Per non doverti disturbare piu' volte, abbiamo censito **tutte** le entita' che
i flussi interrogano. Sono venti.

**Le due piu' urgenti** sono `PersonUsers` e `SystemUsers`: cinque flussi su sei
cominciano risolvendo la societa' dell'utente, quindi finche' mancano quelle
cadono tutti nello stesso punto, prima ancora di arrivare al dato richiesto.

**In sola lettura (18)**

PersonUsers, SystemUsers, ProductsV2, ReleasedProductsV2, ProductTranslations,
ProductCategoryAssignments, ProductCategories, AVAEcoResCategoryTranslations,
AVACategoryLedgerMatrixEntity, AccountingTypeConfigs, MainAccounts, Workers,
HcmWorkerBiEntities, CompanyInfoCDREntities, Projects, VendorsV2,
PurchaseOrderHeadersV2, PurchaseOrderLinesV2

**In lettura e scrittura (2)** — servono solo alla creazione della bozza di RdA,
che e' la fase successiva. Se preferisci puoi lasciarle per dopo, ma te le
segnalo ora cosi' le valuti insieme alle altre:

PurchaseRequisitionHeaders (lettura, creazione e cancellazione),
PurchaseRequisitionLinesV2 (lettura e creazione)

Sulla cancellazione: non e' un'operazione che l'utente puo' chiedere. Serve
soltanto a disfare una testata gia' creata quando l'inserimento della riga
fallisce, per non lasciare richieste d'acquisto monche.

Due cose su cui ci serve il tuo parere, perche' non sono decisioni nostre:

1. **Dove agganciare i privilegi.** Un ruolo dedicato all'assistente, da
   assegnare a chi lo usa, oppure l'estensione dei ruoli Procurement
   esistenti? La prima strada ci sembra piu' pulita da revocare, ma decidi tu
   secondo come sono organizzati i ruoli in RINA.
2. **Quattro nomi non sono standard** — `AVAEcoResCategoryTranslations`,
   `AVACategoryLedgerMatrixEntity`, `AccountingTypeConfigs`,
   `CompanyInfoCDREntities`. Sembrano estensioni fatte per RINA, quindi li' il
   privilegio probabilmente va creato e non solo assegnato: ci confermi se e'
   cosi' e se e' fattibile?

I nomi sono quelli pubblici, come si cercano sotto *Gestione dati → Entita'
dati*. Per ora ci interessa **solo UAT**: in produzione non chiediamo niente
finche' le prove non sono chiuse.

Se ti e' piu' comodo sentirci a voce per i due punti sopra, dimmi quando hai
mezz'ora.

Grazie,
Chiara
