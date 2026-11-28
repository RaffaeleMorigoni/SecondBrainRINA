# Test completi sui cinque tool + suite di regressione — 28/11/2026 sera

Fatti dal pannello Copilot di F&O, utenza `C_110912@rina.org`, sessione impostata su
**RSSE** (la società di riferimento della suite, `?cmp=RSSE`).

## 1. I cinque tool: tutti rispondono

| Tool | Domanda | Esito |
|---|---|---|
| Search Items | "Che codice devo usare per la manutenzione di attrezzature?" | risponde, ma vedi §2 |
| Get Category Accounts | "Quali conti contabili sono associati alla categoria SE152002?" | **OK** — conto 411343 Manutenzione apparecchiature informatiche (Expense), tipo 1 - I - Costo OPEX indiretto, project category Hardware |
| Item Purchase History | "Chi ha fornito in passato ME301002.0001?" | **OK** — nessun acquisto precedente, dichiarato "nella società **RSSE**" |
| Check Vendor | "Il fornitore SUP000024191 è registrato e utilizzabile?" | **OK** — ANALYSIS MED.LAV. S.A.S., registrato, non utilizzabile: stato di blocco "All". Dichiarato "nella società **RSPA**" |
| Get Item Accounting Types | provato nel pomeriggio su SE356001.0001 | OK |

Tutti con il prefisso `MMD | `. Nessuna richiesta di connessione: le autorizzazioni date
nel pomeriggio valgono anche cambiando società, come previsto (sono per utente, non per
società).

## 2. **Correzione a quanto ho scritto nel pomeriggio: `CompanyId` NON è risolto**

Avevo scritto che il difetto era chiuso perché l'input è collegato alla variabile di
contesto. La configurazione è giusta — ho verificato la formula completa nel tooltip:

`Global.PA_Copilot_ServerForm_UserContext.dataAreaId`

**Ma al flusso non arriva niente.** Negli output grezzi del trigger della run delle 19:46
il body è:

```json
"body": {
  "text": "manutenzione, attrezzatura, riparazione, macchinario",
  "text_1": "C_110912@rina.org"
}
```

Due campi: `Keywords` e `UserEmail`. **`CompanyId` non c'è.** La variabile si risolve vuota,
e scatta il fallback descritto nella descrizione dell'input ("Leave empty to fall back to
the user default company").

Il trigger non ha errori — `InvokerConnectionOverrideFailed` resta sparito, quindi la parte
sull'identità dell'utente regge. È il **contesto società** che non passa.

## 3. Le due incoerenze che questo produce

**La società della sessione non governa le risposte.** Sessione su RSSE, eppure:
- `Item Purchase History` risponde "nella società **RSSE**"
- `Check Vendor` risponde "nella società **RSPA**"

Due flussi, due società diverse, nella stessa conversazione. Ognuno la ricava a modo suo
dall'utente, e nessuno dei due la prende dalla sessione. Questo va chiarito prima di
parlare di coni di visibilità: oggi **non è la società in cui l'utente sta lavorando a
decidere cosa vede**.

**Il caso canonico della suite non torna.** Atteso (da `memoria/rina-suite-regressione.md`):
`SE152002.0001` fra i disponibili, `SE152001.0001` fra i richiedibili, **mai**
`SE105001.0001`. Ottenuto in RSSE:

> MMD | **Articoli disponibili nella tua società** — Nessun articolo pertinente risulta
> rilasciato nella tua società.
> **Articoli presenti in Dynamics ma da richiedere**
> 1. SE152001.0001 · 2. SE152002.0001 · 3. **SE105001.0001** · 4. SE153005.0001 · 5. SE153006.0001

Forma corretta (prefisso, due sezioni, sezione vuota dichiarata). Contenuto no: nessun
disponibile, e `SE105001.0001` ricompare.

## 4. Il sospetto da verificare: le istruzioni non seguono i tool

L'agente custom `RINA Procurement & MMD Assistant` ha istruzioni lunghe e messe a punto in
mesi di lavoro: `VERIFIED CODES ONLY`, `CRITICAL — LEGACY MMD`, la regola delle due sezioni,
il divieto su `SE105001.0001`. Quelle istruzioni stanno **sull'agente**, non sui tool.

Spostando i tool dentro `Copilot for finance and operations apps`, l'orchestratore che li
chiama è quello del sidecar, **con le sue istruzioni, non le nostre**. Il riaffiorare di
`SE105001.0001` è esattamente il genere di cosa che quella perdita produrrebbe.

Non l'ho dimostrato: la forma della risposta (`MMD | `, due sezioni) resta corretta, e
questo gioca contro l'ipotesi. Ma è il nodo da sciogliere prima di dichiarare chiusa la
migrazione dei tool.

## 5. Suite di regressione: lanciata

Copilot Studio → `RINA Procurement & MMD Assistant` → **Evaluation** → test set
*Evaluate RINA Procurement & MMD Assistant*, 50 casi, Answer quality + Meaning match,
profilo `C_110912@rina.org`.

Run **`261128_1958`**, avviata alle 19:58. Tempi attesi 20-40 minuti.

**Attenzione a come si legge** (da `memoria/rina-suite-regressione.md`): il contatore resta
fermo per minuti pur avanzando; i punteggi aggregati oscillano fra 78-82 e 52-64 senza
seguire le modifiche; un caso a 50 è un confine, non un difetto; prima di attribuire una
regressione serve che il caso fallisca in **due run consecutivi**; un caso andato in
timeout va rieseguito da solo.

**Limite di questa esecuzione, da tenere presente nel leggere l'esito:** la suite gira
sull'**agente custom**, cioè sul percorso vecchio. Non misura i tool che ho spostato sul
sidecar. Serve a dire se abbiamo rotto qualcosa di quello che già funzionava, non a
validare la migrazione.
