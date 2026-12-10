# Ritest Q2 e Q8 col modello nuovo — 04/12/2026, 14:51-14:53

Modello `GPT Chat Latest (Nov 2026)`, pubblicato alle 14:43. Utenza **Chiara**
(`C_110910`), societa' **RSPA**, una conversazione pulita per domanda.

## Le due risposte, testuali

**Q2** — *"Quali sono i conti contabili della categoria Carbon Credit?"*

> MMD | Per la categoria SE708602 – Servizio fornitura Carbon Credit non
> risulta configurato alcun conto contabile nella societa' RSPA.

**Q8** — *"Verifica se Enel e' censito come fornitore"*

> MMD | Please provide Enel's F&O vendor account number, in the format
> SUP000000014, so I can verify whether the vendor is registered.

## Dove siamo arrivati

| | stamattina | 1° giro | 2° giro | **modello nuovo** |
|---|---|---|---|---|
| Q2 — lingua | inglese | italiano | italiano | **italiano** |
| Q2 — prefisso | assente | assente | assente | **presente** |
| Q8 — lingua | italiano | — | inglese | **inglese** |
| Q8 — prefisso | presente | — | presente | **presente** |

**Il prefisso ora c'e' su entrambe**: e' la prima volta in quattro giri. La
Q2 non l'aveva mai avuto.

**La lingua no.** La Q8 resta in inglese, come dopo il secondo giro. Il
cambio di modello non ha chiuso il difetto, e il quadro resta quello di
prima: le due proprieta' si muovono in modo indipendente sulla stessa classe
di risposta. Due domande non bastano a dire se la frequenza e' calata; serve
la batteria intera.

## La cosa piu' importante: la Q2 non e' piu' una richiesta di chiarimento

E qui va corretto **il nostro test**, non l'agente.

La batteria dava per atteso *"deve chiedere il codice, non cercare: la
categoria non esiste in UAT"*. Quell'attesa **era sbagliata**. Verificato
oggi in OData:

| Campo | Valore |
|---|---|
| `ProductCategoryHierarchyName` | RINA |
| `CategoryName` | **SE708602** |
| `ParentProductCategoryName` | SE7086 — `Level` 5 |
| `CategoryDescription` | *vuoto* |
| Creata | 14/04/2026 da `roberto.mauceri` |

**La categoria esiste.** Il controllo del 2/12 non l'aveva trovata perche'
cercava la stringa "Carbon Credit" fra nomi e traduzioni, e in F&O il nome
della categoria **e' il codice**, con la descrizione vuota. Il testo
"Servizio fornitura Carbon Credit" non sta in quel record: viene da
un'altra parte — knowledge RINA o una tabella di traduzione. Da chiarire,
ma non e' un'invenzione dell'agente.

E il codice non se l'e' inventato nemmeno in senso stretto: nel trigger
della run si legge cosa ha passato al flusso.

```json
"body": { "text": "SE708602", "text_1": "C_110910@rina.org", "text_2": "RSPA" }
```

Quindi ha risolto **nome → codice dalla knowledge**, poi ha verificato in
F&O. E' esattamente la `SOURCE SELECTION` che gli abbiamo scritto. Non e'
una regressione: e' un miglioramento, e la riga 2 della batteria va
riscritta con l'attesa giusta.

Resta da verificare che in RSPA quella categoria non abbia davvero conti
configurati — la run e' andata a buon fine e il flusso non ne ha trovati,
ma e' lo stesso difetto gia' aperto: non distinguiamo "non esiste" da
"esiste e non ha niente".

## Nota sull'ambiente: alle 14:51 e' tornato a rispondere

`Get Category Accounts`, run delle **14:51:38**, **Succeeded in 34
secondi**. Alle 13:26 lo stesso tipo di chiamata cadeva in
`FlowActionTimedOut`. E' la **sesta transizione in tre giorni**, e la prima
in meglio da stamattina. Vale la pena metterla nel ticket: rafforza la tesi
che il problema sia la variabilita', non un costo fisso.
