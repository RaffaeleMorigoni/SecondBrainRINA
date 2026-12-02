# Agente Procurement & MMD — esito dei test con un'utenza non amministrativa

Ambiente: **rina-uat-clm** (UAT), società RSPA
Data dei test: **1 dicembre 2026**
Utenza usata: C_110910 (Chiara DAMBROSIO)

---

## In breve

Abbiamo provato l'agente per la prima volta con un'utenza che **non** ha il
ruolo *Amministratore di sistema*, cioè nelle condizioni in cui lo useranno gli
addetti acquisti. **Quattro funzioni su sei non arrivano a rispondere**: si
fermano su un controllo di sicurezza di F&O, perché agli utenti non
amministratori manca il diritto di lettura sulle entità dati che i flussi
interrogano.

Non è una cosa che si è rotta adesso. Era invisibile perché fino al 27 novembre
i flussi leggevano F&O con una connessione amministrativa, e perché i test
successivi sono stati fatti con un'utenza che il ruolo di amministratore ce
l'aveva.

**Serve un intervento di RINA sui privilegi di sicurezza.** Senza quello
l'agente non è utilizzabile da nessun addetto acquisti, nemmeno dai profili già
in uso oggi.

---

## Perché abbiamo fatto questo test

Il 1° dicembre è stato rimosso il ruolo *Amministratore di sistema* all'utenza
di Chiara. È stata l'occasione per verificare una cosa che fino a quel momento
non era mai stata provata: **come si comporta l'agente per un utente normale.**

Per rendere il test realistico abbiamo allineato i ruoli di quell'utenza a
quelli di un addetto acquisti reale, **Roberto Mantese (RM018)**: IT Project
Controller, Gestione Pagamento Anticipato, Procurement, Approvatore RdA,
Requestor e receiver base FO e WEB. Lo stato dei ruoli precedente è stato
salvato e si può ripristinare in qualsiasi momento.

Abbiamo inoltre autorizzato per quell'utenza le connessioni dei flussi, che
ogni utente deve attivare per sé: non era un effetto della rimozione del ruolo,
semplicemente non erano mai state attivate.

---

## Che cosa è successo

| Domanda all'agente | Esito |
|---|---|
| Conti contabili di una categoria di acquisto | **Bloccato** — errore di autorizzazione |
| Ricerca di un articolo per codice | **Bloccato** — errore di autorizzazione |
| Verifica di un fornitore | **Bloccato** — errore di autorizzazione |
| Storico acquisti di un articolo | **Bloccato** — si ferma prima, sulla ricerca articolo |
| Tipi di contabilizzazione (domanda generica) | Risponde correttamente chiedendo il codice articolo |

Quello che l'utente vede è un messaggio generico — *"the bot can't talk for a
while, it's something the bot's owner needs to address"* — che non spiega
niente. La causa vera si legge solo nella cronologia tecnica dei flussi:

> User is not authorized to read view **DirPersonUserEntity**. Request denied.

> User is not authorized to read view **EcoResProductV2Entity**. Request denied.

La prima è l'entità che permette al flusso di capire **in quale società si trova
l'utente che sta scrivendo**. È il primo passo di cinque flussi su sei: se
quella lettura è negata, tutto il resto non parte nemmeno.

**L'errore si ripresenta identico con i ruoli di Mantese**, e in Configurazione
sicurezza nessuno di quei sette ruoli risulta concedere quel diritto.

### Perché allora i test di Mantese andavano a buon fine

Perché fino al 27 novembre **i flussi non leggevano F&O con l'utenza di chi
faceva la domanda**: la connessione *Fin & Ops Apps* era impostata su un'utenza
amministrativa (`C_110912`), quindi ogni lettura arrivava a F&O con quei
privilegi, chiunque stesse usando l'agente.

Il 27 novembre quella connessione è passata a *Provided by run-only user*, cioè
all'identità di chi invoca — era una modifica necessaria, perché l'agente deve
vedere i dati della società dell'utente e non quelli di un amministratore. Da
quel momento il controllo di sicurezza di F&O si applica davvero, e il
privilegio mancante viene a galla.

Quindi i test precedenti erano validi su quello che volevano verificare (le
risposte dell'agente), ma **non dicevano nulla sui privilegi dell'utente
finale**, perché quei privilegi non venivano usati.

**Riscontro documentale.** Il registro delle prove interne
(`20261008_UAT_RINA_FO_INTERNO.xlsx`) raccoglie trenta osservazioni, **tutte
datate 8 ottobre 2026**; Roberto Mantese compare in dieci di esse. Sono sette
settimane prima del cambio del 27 novembre, quindi quelle prove sono state
fatte quando le letture usavano ancora la connessione amministrativa. Non
risultano registri di prove successivi.

Un punto correlato, **verificato e rientrato**: nel controllo delle utenze del
22 settembre (`RINA - Abilitazione buyer e tester UAT.xlsx`) l'utenza RM018
risultava attiva ma senza record persona collegato, e senza quel record
l'assistente non ricava la società. Il collegamento **è stato creato il 24
settembre** ed è oggi a posto: l'entità `PersonUsers`, cioè quella che il
flusso interroga, restituisce per `RM018@RINA.ORG` la persona
`ROBERTO GIUSTO MANTESE` (PartyNumber `000901877`, valido dal 24/09/2026), e lo
stesso PartyNumber è quello del lavoratore matricola 99506. `SystemUsers` dà
società `RSPA` e utenza attiva.

Quindi al profilo di Mantese **non manca altro che il privilegio di lettura**:
anagrafica, persona, lavoratore e società sono in ordine.

---

## Che cosa serve

Non è un privilegio singolo da aggiungere: è l'intero insieme di dati che
l'agente consulta a non essere accessibile a chi non è amministratore. Per
evitare di scoprirli uno alla volta abbiamo letto la definizione di tutti e sei
i flussi e censito ogni entità interrogata.

**Sono venti entità.** Diciotto servono in sola lettura; due, usate solo dalla
creazione della bozza di RdA, servono anche in scrittura
(`PurchaseRequisitionHeaders` e `PurchaseRequisitionLinesV2`).

Le due più urgenti sono `PersonUsers` e `SystemUsers`: le usano cinque flussi su
sei, ed è lì che oggi si ferma tutto.

Quattro entità hanno nomi non standard (`AVAEcoResCategoryTranslations`,
`AVACategoryLedgerMatrixEntity`, `AccountingTypeConfigs`,
`CompanyInfoCDREntities`): sembrano estensioni fatte per RINA, quindi lì il
privilegio andrà probabilmente creato e non solo assegnato.

L'elenco completo, flusso per flusso, è pronto e allegato alla richiesta
inviata al team sicurezza.

**L'alternativa**, se ci sono riserve sull'esporre qualcuna di quelle
anagrafiche, è modificare i flussi perché recuperino gli stessi dati per altra
via: è sviluppo e un nuovo giro di test, ma non tocca la sicurezza. È una scelta
di RINA, non nostra.

---

## Un problema diverso, già corretto

Alla domanda *"verifica se il fornitore Enel è già censito"* l'agente rispondeva
**"non è stato possibile verificare"** senza aver eseguito nessun controllo —
il caso più insidioso, perché non c'è nessun messaggio d'errore e un utente
leggerebbe "non verificabile" e tirerebbe dritto, magari creando un duplicato.

La causa non era un guasto: lo strumento cerca il fornitore **per codice conto**
(tipo `SUP000000014`), non per nome. Mancando il codice, l'agente non aveva
nulla da passargli — ma lo comunicava male.

**Corretto il 1° dicembre**: ora l'agente chiede il codice conto invece di
dichiarare un esito negativo. Verificato sul campo.

Resta una domanda per RINA: **un addetto acquisti ragiona per nome** ("Enel"),
non per codice. Se la ricerca del fornitore per nome serve, va aggiunta al
flusso — è sviluppo, e vogliamo una conferma prima di farla.

---

## Altre due cose osservate, minori ma da sistemare

**La lingua non è costante.** A parità di utente e di domande poste in italiano,
alcune risposte arrivano in inglese. Varia da una risposta all'altra, non dipende
dall'utente.

**Quando l'agente chiede un dato e l'utente lo fornisce da solo, lo strumento non
riparte.** Rispondendo con il solo codice (`SUP000000014`) l'agente non esegue la
verifica; se invece il codice è dentro una frase ("verifica il fornitore con
conto SUP000000014") funziona. È un comportamento dell'orchestratore già
incontrato in passato, su cui stiamo lavorando a parte.

---

## Stato dell'utenza di test

L'utenza di Chiara è attualmente configurata con i ruoli di Mantese e con le
connessioni dei flussi autorizzate. **Consigliamo di lasciarla così**: riproduce
il caso d'uso reale ed è l'unico modo per accorgersi di problemi come questi
prima che li incontrino gli utenti. Lo stato precedente è salvato e il
ripristino è immediato, se preferite il contrario.


---

## Allegato — elenco completo delle entità interrogate dai sei flussi

I nomi sono quelli pubblici, come si cercano in F&O sotto
*Gestione dati → Entità dati*. Sono venti in tutto. L'elenco viene dalla
lettura della definizione di tutti e sei i flussi, non da una stima.

### In sola lettura (18)

| # | Entità | Usata da |
|---|---|---|
| 1 | PersonUsers | Search Items, Get Category Accounts, Create RDA Draft, Check Vendor, Item Purchase History |
| 2 | SystemUsers | gli stessi cinque |
| 3 | ProductsV2 | Search Items |
| 4 | ReleasedProductsV2 | Search Items, Create RDA Draft |
| 5 | ProductTranslations | Search Items |
| 6 | ProductCategoryAssignments | Search Items, Get Category Accounts, Get Item Accounting Types |
| 7 | ProductCategories | Get Category Accounts |
| 8 | AVAEcoResCategoryTranslations | Search Items |
| 9 | AVACategoryLedgerMatrixEntity | Get Category Accounts, Get Item Accounting Types |
| 10 | AccountingTypeConfigs | Get Category Accounts, Get Item Accounting Types |
| 11 | MainAccounts | Get Category Accounts |
| 12 | Workers | Create RDA Draft |
| 13 | HcmWorkerBiEntities | Create RDA Draft |
| 14 | CompanyInfoCDREntities | Create RDA Draft |
| 15 | Projects | Create RDA Draft |
| 16 | VendorsV2 | Check Vendor, Item Purchase History |
| 17 | PurchaseOrderHeadersV2 | Item Purchase History |
| 18 | PurchaseOrderLinesV2 | Item Purchase History |

### In lettura e scrittura (2) — solo per la creazione della bozza di RdA

| # | Entità | Operazioni |
|---|---|---|
| 19 | PurchaseRequisitionHeaders | lettura, creazione e **cancellazione** |
| 20 | PurchaseRequisitionLinesV2 | lettura e creazione |

La cancellazione della testata non è un'operazione che l'utente richiede: serve
a disfare la testata già creata quando l'inserimento della riga fallisce, per
non lasciare RdA monche.

### Note per chi concede i privilegi

**Le due da fare per prime** sono `PersonUsers` e `SystemUsers`: cinque flussi
su sei cominciano risolvendo la società dell'utente, quindi finché mancano
quelle cadono tutti nello stesso punto, prima di arrivare al dato richiesto.
Nei messaggi d'errore di F&O compaiono con il nome della vista:
`PersonUsers` è `DirPersonUserEntity`, `ProductsV2` è `EcoResProductV2Entity`.

**Quattro nomi non sono standard** — `AVAEcoResCategoryTranslations`,
`AVACategoryLedgerMatrixEntity`, `AccountingTypeConfigs`,
`CompanyInfoCDREntities`: sembrano estensioni fatte per RINA, quindi lì il
privilegio andrà probabilmente creato e non solo assegnato.

**Sulle restanti sedici** non abbiamo verificato una per una la corrispondenza
con il nome della vista interna, e non la ipotizziamo: per concedere i diritti
il nome pubblico è l'identificativo giusto.
