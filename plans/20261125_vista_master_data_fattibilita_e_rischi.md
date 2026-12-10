# Vista Master Data al posto dell'Excel: fattibilita' e rischi — 25/11/2026

*Revisione critica della nota precedente. Li' avevo risposto «si'» dopo una verifica di
connettivita'. Questa e' la verifica di fattibilita', e la risposta e' piu' sfumata.*

---

## Prima di tutto: non sappiamo ancora cosa fa l'Excel

**L'agente legge gia' i Master Data di Dynamics.** Ho aperto il flusso `RINA - Search Items`:
interroga l'entita' **`ProductsV2`** del connettore Fin & Ops, con filtro sul campo
personalizzato `AVY0587_PurchaseNature eq ...'Hybrid'`, `$top 40`, `$select ProductNumber`,
e lancia **quattro interrogazioni in parallelo** su parole diverse.

Quindi *"usare la vista di Dynamics invece dell'Excel"* **non e' una capacita' nuova** per
gli articoli: c'e' gia'. Ne segue che l'Excel serve a qualcos'altro — la mappatura
vecchio/nuovo, la matrice di contabilizzazione, o un elenco curato.

**Finche' non sappiamo quale di queste, "si'" e' una risposta che non possiamo permetterci**,
perche' le tre cose hanno costi diversissimi.

---

## Cosa ho verificato, con i numeri

### La ricerca testuale funziona, ma solo per prefisso

`contains` e `startswith` **non sono supportati**: Dynamics risponde *"The type
'System.String' for the query operator is not Queryable!"*. Funziona invece il jolly in coda:
`ProductSearchName eq 'Corsi*'` → **8 risultati in RSSE**, maiuscole/minuscole indifferenti.

**Ed e' qui il problema.** Il jolly cerca **dall'inizio del campo**. La prova:
`ProductSearchName eq 'formazione*'` → **zero risultati**, pur esistendo
*«Corsi formazione professionale»*. Una parola a meta' descrizione non si trova.

E' esattamente il motivo per cui il flusso attuale spezza la frase e lancia quattro query in
parallelo: **sta compensando a mano un limite del motore.**

### I tempi sono il vero ostacolo

| operazione | tempo |
|---|---|
| ricerca per prefisso su `ReleasedProductsV2` (RSSE) | **7,3 s** |
| ricerca per prefisso su `ProductsV2` | **13,5 s** |
| conteggio su `ProductsV2` | 1,5 s |
| **scarico completo RSSE, 1.101 righe, 3 campi** | **3,0 s** |

Due conseguenze contro-intuitive ma importanti:

1. **Scaricare tutto costa meno che cercare.** 1.101 righe in 3 secondi contro 7-13 secondi
   per una singola ricerca filtrata. Se si va su questa strada, l'impostazione giusta e'
   scaricare e filtrare a valle, non interrogare per parole.
2. Siamo gia' a **53 secondi** per una ricerca da F&O. Ogni lettura in piu' si somma li'.

### Senza indicare la societa', risponde la societa' predefinita dell'utente

Sessione del browser su **RSSE**, interrogazione senza filtro: **256 righe = RSPA**, la mia
societa' predefinita. E' il difetto aperto, riprodotto in una riga, e vale per qualunque
lettura nuova che aggiungiamo.

---

## I rischi, in ordine di quanto farebbero male

**1. Se l'Excel e' una fonte di conoscenza, lo scambio perde la ricerca semantica.**
E' il rischio piu' serio e il meno visibile adesso. Un file in conoscenza si cerca per
significato: *"servizio online di autovalutazione"* trova righe pertinenti anche senza
parole in comune. Un'entita' OData **non lo sa fare**: trova per prefisso esatto. Dopo lo
scambio, domande che oggi funzionano smetterebbero di funzionare — e ce ne accorgeremmo in
test, non prima.

**2. La «limitazione della visibilita'» potrebbe peggiorare, non migliorare.**
Dynamics contiene **anche la vecchia codifica**: fra le righe di RSSE ci sono
`Npassi234 Medical check-up`, `Npasso111 Mandatory membership`. Se l'Excel era un elenco
curato, sostituirlo con la vista **allarga** quello che l'utente vede. Da chiarire col
business, perche' e' il contrario di quello che hanno chiesto.

**3. Ereditiamo i buchi dell'anagrafica e perdiamo la leva per rimediare.**
Il catalogo nuovo e' popolato praticamente solo in RSSE (1.101 righe contro 346, 344, 256
delle altre, e quelle sono quasi tutte legacy). Con un file possiamo compensare; con la vista
no: quello che non c'e' in Dynamics non c'e'. **Se l'Excel esisteva proprio per questo,
toglierlo riapre un problema che avevamo gia' documentato.**

**4. Costruiamo sopra due cose rotte.**
Gli utenti finali oggi **non riescono a collegarsi a Dynamics** (blocco DLP), e la societa'
della sessione non arriva ai flussi. Aggiungere una funzione che dipende da entrambe
significa consegnare qualcosa che in UAT non possiamo nemmeno provare con un utente vero.

**5. Lo facciamo senza pre-produzione.**
Nuova funzione, nessun ambiente intermedio: il primo collaudo reale sarebbe in produzione.

---

## Quanto costa, onestamente

| scenario | lavoro |
|---|---|
| l'Excel serviva per **cercare articoli** | **gia' fatto**, basta spiegare che c'e' gia' |
| l'Excel serviva come **elenco di riferimento** (categorie, mappature) e va letto per chiave | **1-2 giorni**: una query, un'azione nel flusso, le istruzioni |
| l'Excel serviva per **cercare per significato** | **non e' un travaso**: serve riprogettare la ricerca, 1-2 settimane, con il rischio del punto 1 |

A cui si somma, in tutti i casi: la chiusura del difetto della societa' e lo sblocco DLP,
che non sono nostri nei tempi.

---

## Cosa risponderei

**Non "si'" e non "no": "si', a queste condizioni"**, dove le condizioni sono domande a cui
devono rispondere loro.

1. **A cosa serve oggi l'Excel, esattamente?** Se e' la ricerca degli articoli, la vista di
   Dynamics la usiamo gia' — e il tema non esiste. Se e' altro, dipende da cosa.
2. **Il business ha presente che la vista contiene anche i codici della vecchia codifica?**
   Perche' allarga quello che l'utente vede, non lo restringe.
3. **Accettano che nelle societa' diverse da RSSE la vista sia quasi vuota di codici nuovi?**
   E' il dato reale, e con la vista non abbiamo modo di compensarlo.

**La proposta alternativa**, che e' anche quella tecnicamente piu' solida: **tenere le due
cose insieme.** Il file per trovare i candidati per significato, Dynamics per verificare
esistenza, rilascio nella societa' e visibilita'. E' esattamente come l'agente lavora oggi
sugli articoli, e non butta via la parte che funziona.

**E in ogni caso: prima il difetto della societa' e lo sblocco DLP, poi questo.** Non per
prudenza: perche' senza quei due non possiamo nemmeno collaudare quello che costruiamo.
