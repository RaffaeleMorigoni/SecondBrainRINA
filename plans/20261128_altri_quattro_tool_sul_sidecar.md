# Gli altri quattro flussi portati sull'agente del sidecar — 28/11/2026

Seguito di `20261128_strada_A_esito_funziona.md`. Backup già fatto prima di iniziare
(`backup/20261128_pre_tool_sidecar/dynamics365foprocurementexpert_1_0_0_5.zip`).

## Le descrizioni le ho prese dal backup, non riscritte

I tool esistenti nell'agente custom hanno descrizioni lunghe e curate. Le ho estratte dai
`botcomponents` dentro lo zip della soluzione, per non riscriverle a memoria e non perdere
le istruzioni di comportamento che contengono (per esempio, in *Get Item Accounting Types*,
la regola di elencare tutti i tipi contabili e chiedere all'utente quale usare senza mai
sceglierlo al posto suo).

Nota tecnica utile: nel file `data` di ogni tool compare già `mode: Invoker` — la scelta di
usare la connessione di chi invoca era registrata anche lì.

## I quattro tool aggiunti a `Copilot for finance and operations apps`

Tutti con **Available to: Copilot for finance and operations apps** e
**Credentials to use: End user credentials** (che è il valore predefinito).

| Tool | Input | Come sono riempiti |
|---|---|---|
| RINA - Check Vendor | `VendorAccount`, `UserEmail` | AI · **`User.PrincipalName`** |
| RINA - Get Item Accounting Types | `ItemNumber` | AI |
| RINA - Get Category Accounts | `CategoryOrItem`, `UserEmail` | AI · **`User.PrincipalName`** |
| RINA - Item Purchase History | `ItemNumber`, `UserEmail` | AI · **`User.PrincipalName`** |

`UserEmail` di default arriva su *Dynamically fill with AI*: l'ho spostato su *Custom value*
con la variabile di sistema `User.PrincipalName`, altrimenti il modello si inventerebbe
l'indirizzo di chi sta chiedendo.

Agente pubblicato: *"Your agent was published at 4:28 PM on 11/28/2026."*

## Le connessioni

Nella pagina **Manage your connections** i quattro nuovi tool risultavano *Not Connected*,
come previsto: la connessione è per tool e per utente. Autorizzati tutti e quattro.
Stato finale per `C_110912@rina.org`:

| Tool | Stato |
|---|---|
| RINA - Search Items | Connected |
| RINA - Item Purchase History | Connected |
| RINA - Get Item Accounting Types | Connected |
| RINA - Get Category Accounts | Connected |
| RINA - Check Vendor | Connected |
| RINA - Create RDA Draft | **Stale** — non è nostro, è dell'agente *RDA Creation Assistant* |

## Le prove fatte

Dal pannello Copilot di F&O, società RSPA:

**Tipo contabile** — *"Come viene contabilizzato l'articolo SE356001.0001?"*
> MMD | L'articolo SE356001.0001 – Corsi di lingua è contabilizzato come:
> • 1 - I - Costo OPEX indiretto
> L'articolo non è attualmente rilasciato nella società RSPA e deve quindi essere
> richiesto/esteso prima di poter essere utilizzato.

**Storico acquisti** — *"Chi ha fornito in passato l'articolo SE356001.0001 e a che prezzo?"*
> MMD | Per l'articolo SE356001.0001 – Corsi di lingua non risultano acquisti precedenti
> nella società RSPA; quindi non risultano né fornitori storici né prezzi di acquisto.

Prima di ciascuna, l'agente ha chiesto la connessione: conferma che il meccanismo
dell'identità utente vale anche per i tool nuovi, non solo per il primo.

## Cosa ho verificato e cosa no

**Verificato a runtime**: `Search Items`, `Get Item Accounting Types`, `Item Purchase History`.

**Non provati a runtime**: `Check Vendor` e `Get Category Accounts`. Sono configurati in
modo identico agli altri e risultano connessi, ma non li ho interrogati. Vanno provati
con un codice fornitore e una categoria reali.

**Una cosa da tenere d'occhio**: sullo storico acquisti l'agente ha concluso che non ci
sono acquisti precedenti. La descrizione del tool prescrive di leggere prima l'output
`Status` e di non trarre quella conclusione se `Status` non è OK. Qui la risposta è
plausibile — l'articolo non è rilasciato in RSPA — ma non ho controllato il valore di
`Status` in quella run.

## Resta aperto

L'agente custom `RINA Procurement & MMD Assistant` ha ancora i suoi tool attivi. Finché è
così, il sidecar ha due strade per la stessa domanda e può prendere quella vecchia, che
non passa l'identità dell'utente. **Da decidere se spegnerne i tool.** È la cosa che
adesso tiene aperta la porta sul comportamento che volevamo chiudere.
