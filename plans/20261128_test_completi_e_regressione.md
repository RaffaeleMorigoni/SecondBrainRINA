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

> **Smentita del 29/11 — questa sezione 2 è superata.** Aperta la run delle 10:15 del
> 29/11 (`08584056631823558522158306356CU26`), nel body del trigger c'è un terzo campo:
> `"text_2": "RSSE"`. **`CompanyId` dal sidecar arriva.** Il body a due campi letto il
> 28/11 era di una invocazione dall'agente custom, non dal sidecar. Dettagli in
> `20261129_test_fo_cinque_tool.md`.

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

---

# Esito della suite: **crollo, e la causa è il difetto `CompanyId`**

Run `261128_1958`, 50 casi su 50, 9 minuti e 22 secondi.

| | 08/10 | 09/10 ripristino | 09/10 + regola | **28/11 oggi** |
|---|---|---|---|---|
| Answer quality | 82% | 78% | 80% | **36%** |
| Meaning match | 52% | 60% | 52% | **6%** |

**Questo non è rumore.** La banda di oscillazione documentata è 78-82 e 52-64; qui siamo a
36 e 6. Pass 1, Fail 30.

## La causa, dichiarata dal giudice stesso

Primo caso aperto (acquisto di un servizio di consulenza informatica):

> **Not answered:** The agent response does not try to help with the user's request to buy
> an IT consulting service. **It only mentions that the company ID is filled automatically,
> which is unrelated to the request.**

Secondo caso (richiesta di codici articolo):

> **Not answered:** The agent response does not provide any of the requested item codes and
> **instead asks for unrelated session information**, so it does not attempt to help with
> the question.

Due casi su due: l'agente **non risponde e chiede la società**. È esattamente il
comportamento che avevo visto stamattina nel riquadro di test di Copilot Studio
(`20261128_test_connessione_utente_finale.md`), e che avevo derubricato a difetto noto che
"viene a galla". La suite ne misura il costo: **da 80% a 36%**.

## Perché è successo adesso

`CompanyId`, sull'agente custom, è su *Dynamically fill with AI* con la descrizione
*"Filled automatically by the agent, never ask the user. Leave empty to fall back to the
user default company."* Finché la connessione era la mia, il modello taceva e il fallback
silenzioso faceva il resto. Da quando la connessione è passata all'invoker, il modello ha
cominciato a chiedere. In un canale conversazionale qualcuno può rispondere; **nella
valutazione a risposta singola no, e il caso muore lì**.

## Dove si vede e dove no

- **In F&O**: non si vede. Il sidecar risponde regolarmente, perché là il tool è un altro e
  il fallback funziona.
- **Nel riquadro di test e nella valutazione**: si vede, ed è devastante.

Ennesima conferma della lezione già in memoria: **la conferma in un canale non vale per
gli altri.**

## La correzione che proporrei

Togliere `CompanyId` da *Dynamically fill with AI* sull'agente custom. Non ha senso
chiedere a un modello un dato che non può conoscere. Due vie:

1. **Custom value con stringa vuota** — deterministico, fa scattare il fallback sulla
   società predefinita dell'utente, cioè il comportamento che la suite misurava a 80%.
2. **Rimuovere l'input dal tool** se il flusso lo tollera vuoto.

Poi **rieseguire la suite due volte**, come prescrive la memoria, prima di dichiarare
chiusa la regressione.

## Nota di metodo

La suite ha fatto il suo mestiere: un difetto che in F&O non si vede, e che stamattina
avevo considerato secondario, qui si è rivelato il più costoso della giornata.

---

# Correzione applicata e due run di conferma

## Cosa ho cambiato

Agente custom `RINA Procurement & MMD Assistant`, tool `RINA - Search Items`: **rimosso
l'input `CompanyId`**. Era l'unico tool dei cinque ad averlo. Non l'ho messo a valore vuoto
perché il campo *Custom value* esige un valore (`Missing required property 'Value'`) e la
scheda *Formula* del selettore non era raggiungibile nella larghezza di finestra attuale:
rimuovere la riga ottiene lo stesso effetto in modo più pulito — l'input non viene passato
e il flusso usa il fallback sulla società predefinita dell'utente.

Salvato e **agente ripubblicato**.

## I due run

| | prima | run 1 `261128_2034` | run 2 `261128_2046` |
|---|---|---|---|
| Answer quality | 36% | **20%** | **20%** |
| Meaning match | 6% | **8%** | **8%** |
| Pass / Fail | 1 / 30 | 2 / 38 | 2 / 38 |

Nella run 2 ho anche **selezionato esplicitamente la connessione** Fin & Ops nel dialog
*Manage profile and connections* (c'erano tre connessioni `C_110912@rina.org`, tutte
verdi). **Non ha cambiato nulla**: numeri identici. Due run consecutive con gli stessi
valori: è segnale, non la variabilità documentata.

## La correzione ha funzionato. Il problema è un altro.

Il caso che prima falliva con *"it only mentions that the company ID is filled
automatically"* adesso è:

- **Answer quality: Pass**
- Tools: **SearchItems** (il tool viene invocato)
- Meaning match: Fail 0 — *"The Agent answer is in English, but the Expected response is
  in Italian"*

Quindi il difetto `CompanyId` **è chiuso**: l'agente non chiede più la società e usa lo
strumento. Resta un problema di lingua, che è un difetto noto e separato.

## Il blocco vero: nella valutazione la connessione non si stabilisce

Sugli altri casi il verdetto ora dice:

> **Not answered:** The agent response does not provide any information about the requested
> code or service. **It only asks the user to connect and verify credentials.**

È la scheda di consenso. In F&O un utente la vede e preme Consenti; **nella valutazione a
risposta singola non c'è nessuno che possa farlo**, e il caso muore. Selezionare la
connessione nel profilo di esecuzione non basta.

**Conseguenza da mettere agli atti: finché i flussi restano su *Provided by run-only user*,
la suite di regressione in Copilot Studio non è utilizzabile come strumento di misura.**
Non è un difetto dell'agente: è lo strumento di test che non sa superare il passo di
consenso. È un costo collaterale della scelta sull'identità utente, e va deciso:

1. **Tenere l'identità utente e rinunciare alla suite automatica**, tornando alla verifica
   manuale dei casi in F&O (più lenta, meno sistematica).
2. **Un secondo set di flussi con connessione fissa**, dedicato alla sola valutazione.
   Costoso da mantenere allineato, e misurerebbe un percorso diverso da quello in esercizio.
3. **Verificare con Microsoft** se il profilo di valutazione può portarsi dietro una
   connessione già autorizzata: il dialog lascia pensare di sì, ma nei fatti non ha
   funzionato.

## Quello che resta aperto, in ordine

1. La scelta qui sopra: **suite automatica o identità utente**. Oggi non si hanno entrambe.
2. La lingua: l'agente risponde in inglese nel canale di valutazione.
3. `SE105001.0001` che ricompare nel caso canonico in F&O.
4. Le due società incoerenti fra `Item Purchase History` (RSSE) e `Check Vendor` (RSPA).
5. I tool dell'agente custom ancora attivi accanto a quelli del sidecar.
