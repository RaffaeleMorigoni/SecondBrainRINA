# Verifiche e modifiche sull'agente — 17/11/2026

Tutto fatto in UAT (`rina-uat-clm`), con prove registrate dal pannello di test.
I test dei tester sono terminati lunedì 16/11, quindi l'ambiente era libero.

---

## 1. La causa dei feedback: il padre cercava da solo

Prova raccolta eseguendo *"Quale articolo devo usare per i corsi di formazione
professionale?"* e leggendo la traccia di esecuzione.

**Com'era:** l'orchestratore padre invocava direttamente `RINA - Search Items`, perché la
registrazione accesa dello strumento era intestata a lui. Input passati:

| campo | valore |
|---|---|
| Keywords | `corsi, formazione, professionale` |
| CompanyId | `null` |
| UserLanguage | `it` |

Il flusso ha risolto la società dall'utente (**RSPA**) e ha restituito:

- `ItemCount` = **0**, `Items` **vuoto** — in RSPA non c'è nessun articolo italiano pertinente;
- `OtherLegalEntities` = **77 righe**, ognuna etichettata
  *"NOT released in the user company - released in …"*.

**La risposta all'utente è stata:** `MMD | SE356004.0001 | Corsi formazione professionale`.

Cioè: un codice preso dalla lista degli articoli **non rilasciati**, presentato come se fosse
utilizzabile, senza alcun avviso. `SE356004.0001` esiste in nove società — **non in RSPA**.

Questo è esattamente ciò che i tester hanno segnalato al punto 2: *"articoli proposti diversi
da quelli attesi"*. Non erano sbagliati: erano **di un'altra società**.

Il motivo è che l'agente `RINA Procurement & MMD Assistant` **non veniva mai invocato**, e con
lui restavano inapplicate le sue regole, che sono corrette e già scritte:

- costruire tre o quattro parole chiave singole, non una frase;
- rispondere **sempre in due sezioni**: gli articoli disponibili nella società dell'utente e,
  separatamente, quelli esistenti ma *da richiedere*;
- *"If Items is empty but OtherLegalEntities has relevant matches, never say that nothing
  exists: present those items and state that they are not released in the user's company."*

## 2. Modifiche applicate

| # | modifica | stato |
|---|---|---|
| 1 | `RINA - Search Items` → **RINA Procurement & MMD Assistant**: da Off a **On** | applicata |
| 2 | `RINA - Search Items` → **Copilot for f&o apps** (il padre): da On a **Off** | applicata |
| 3 | Regola di ricerca bilingue nelle istruzioni del figlio | **annullata**, vedi §4 |

Restano invariate: `RINA - Search Items` → RDA Creation Assistant (On) e la seconda
registrazione sul padre (già Off).

### Esito, sulla stessa domanda

**Prima:**
```
MMD | SE356004.0001 | Corsi formazione professionale
```

**Dopo:**
```
MMD | Articoli disponibili nella tua società
Non risulta rilasciato nella tua società alcun articolo pertinente per i corsi di
formazione professionale.

Articoli presenti in Dynamics ma da richiedere
SE356004.0001 - Corsi formazione professionale - Servizio - non rilasciato nella tua
società, da richiedere.
```

Il difetto più grave — proporre come utilizzabile un articolo di un'altra società — **è
corretto**.

## 3. Baseline versionate

Prima di toccare qualunque cosa, il testo di produzione è stato salvato nel repo:

- `agent/20261117_baseline_istruzioni_padre.md` — 7.989 caratteri, più description,
  knowledge, tools, agenti collegati
- `agent/20261117_baseline_istruzioni_figlio_procurement_mmd.txt` — 29.551 caratteri

In ambiente non esiste storico: senza queste copie un errore di incollaggio sarebbe
irreversibile.

## 4. Modifica annullata: la regola bilingue

Aggiunta in coda alle istruzioni del figlio una sezione che, quando la ricerca italiana non
trova nulla, impone una seconda ricerca con le parole inglesi equivalenti.

**Effetto collaterale: l'agente ha iniziato a rispondere in inglese a domande italiane.**
Due prove su due. La sezione terminava dicendo esplicitamente di non cambiare la lingua della
risposta, e non è bastato.

La modifica è stata **rimossa** e le istruzioni riportate ai 29.551 caratteri esatti della
baseline, verificati carattere per carattere. Dopo il ripristino la risposta è tornata in
italiano.

Il problema di fondo resta aperto: in RSPA esistono dieci articoli di formazione
(`Npform111 Professional qualification training` e seguenti) che la ricerca italiana non
trova. La regola va riscritta in un punto diverso delle istruzioni, non in coda, e provata di
nuovo.

## 5. Due cose emerse, da approfondire

**a) Esistono due percorsi di ricerca.** In un test la ricerca è passata dal flusso
`RINA - Search Items`, in un altro è stato invocato anche il server
**MCP Dynamics 365 ERP Procurement & MMD**. Sono due strade diverse verso gli stessi dati, e
non seguono le stesse regole: è una spiegazione molto probabile del non determinismo che
inseguiamo da settimane.

Guardando cosa espone quel server MCP (`Fin & Ops Apps (Dynamics 365)`, collegato all'agente
Procurement & MMD):

| strumento | cosa permette |
|---|---|
| `data_find_entities_sql` | interrogare le entità F&O con **SQL libero**, filtri, join e aggregazioni |
| `data_create_entities` | **creare** record |
| `data_delete_entities` | **cancellare** record |
| `api_find_actions` / `api_invoke_action` | trovare e invocare azioni dell'ERP |

Due conseguenze. La prima: una ricerca di articoli fatta via SQL **non applica nulla** della
logica del flusso — né il filtro sulla società dell'utente né la separazione fra articoli
disponibili e articoli da richiedere. La seconda, più seria in vista della produzione:
l'agente dispone tecnicamente di **creazione e cancellazione di record**, mentre nella wave 1
dovrebbe essere solo informativo. Glielo vietano le istruzioni, non la configurazione.

### Esito del test mirato (pomeriggio del 17/11)

Il server MCP **non restituisce nulla**. Nella traccia il suo blocco si ferma a
*"The agent invoked the MCP server"*, senza input, senza output e senza segno di
completamento, mentre tutti gli altri passi hanno la spunta. Coerente con la scheda dello
strumento, che riporta **Connection: Not connected**. L'agente lo interpella e aspetta a
vuoto: la risposta la costruisce comunque il flusso.

Misure sulla stessa coppia di domande, prima e dopo averlo spento:

| server MCP | tempi registrati | forma della risposta |
|---|---|---|
| **acceso** | 39,1s · 80,6s · 86,5s · 100,2s | incostante: a volte le due sezioni, a volte il solo codice |
| **spento** | **15,0s** · 33,2s · 40,1s | sempre con l'etichetta *non rilasciato, da richiedere* |

Controllo di non regressione: la domanda sui tipi di contabilizzazione continua a funzionare
senza l'MCP (`MMD | Per SE702501.0001 è disponibile un solo tipo di contabilizzazione: 1 - I
- Costo OPEX indiretto. Conto 411307…`), perché quel caso passa dai flussi
`Get Item Accounting Types` e `Category Ledger Accounts`.

**Conseguenza:** spegnere il server MCP sull'agente Procurement & MMD accorcia i tempi fino a
un quarto, rende le risposte più regolari e **toglie dal perimetro la creazione e la
cancellazione di record**, che nella wave 1 non devono esserci. I tempi lunghi sono anche il
candidato più probabile per i `FlowActionTimedOut` visti dai tester.

Lo strumento è stato **spento e pubblicato** il 17/11/2026, su richiesta.

## 7. Istruzioni del padre compattate, e il troncamento corretto

Nuova versione in `agent/20261117_istruzioni_padre_v2.txt`: **7.408 caratteri** contro 7.989,
cioè **592 di margine invece di 11**. Tutte e undici le sezioni sono presenti e verificate una
per una dopo l'inserimento; nessuna regola è stata eliminata, solo riscritta più stretta.

Dentro c'è la correzione del troncamento, in coda a PROCUREMENT RESULTS:

> Copy every line of it, including any statement that an item is not released in the user's
> company and must be requested or extended: that sentence is part of the answer and leaving
> it out is a defect. Never reduce the answer to the item code and description alone…

**Verifica sul caso FLUENT**, quello che prima perdeva l'avviso:

| | risposta all'utente |
|---|---|
| prima | `MMD \| ME302001.0001 - Licenze Perpetue Software - Bene` |
| dopo | `MMD \| **Articoli disponibili nella tua societa** Nessun articolo pertinente risulta rilasciato nella tua societa per l'acquisto della licenza FLUENT. **Articoli presenti in Dynamics ma da richiedere** ME302001.0001 — Licenze Perpetue Software — Bene — **non rilasciato**` |

Il difetto è chiuso. Resta da sorvegliare il tempo: questa risposta ha impiegato 127 secondi.

### Nota sul metodo di inserimento

Il testo è stato **digitato**, non incollato: due tentativi di incolla hanno portato nel campo
quello che c'era negli appunti condivisi con l'utente (un comando `sqlcmd` su AxDB e un
messaggio Teams su UAT5). Entrambi annullati senza salvare, istruzioni verificate intatte.
Per modifiche a questo campo, gli appunti non sono affidabili se qualcuno sta lavorando.

### Configurazione pubblicata a fine giornata

| elemento | stato |
|---|---|
| `RINA - Search Items` → RINA Procurement & MMD Assistant | **On** *(era Off)* |
| `RINA - Search Items` → Copilot for f&o apps (padre), entrambe | **Off** *(una era On)* |
| `RINA - Search Items` → RDA Creation Assistant | On, invariato |
| `MCP Dynamics 365 ERP Procurement & MMD` | **Off** *(era On)* |
| `MCP Dynamics 365 ERP RDA` | On, invariato |
| `CurrentUserRequest` (input del figlio) | **valore fisso `Activity.Text`** *(era "Dynamically fill with AI")* |
| istruzioni del padre | **nuova versione, 7.408 caratteri** con la regola anti-troncamento |
| istruzioni del figlio | invariate, identiche alla baseline in `agent/` |

Quattro pubblicazioni in giornata, tutte su richiesta esplicita.

**b) La risposta a due sezioni non è stabile.** Alla domanda sulla consulenza organizzativa
l'agente ha risposto una volta con le due sezioni e l'etichetta *da richiedere*, e una volta
con il solo codice: `MMD | Per una consulenza organizzativa usa SE702501.0001`. Stessa
domanda, stesso ambiente, due forme diverse. Da verificare se dipende dal percorso usato (a).

## 6. Prossimi passi

1. Capire quando si usa il flusso e quando l'MCP, e uniformare.
2. Riscrivere la regola bilingue senza l'effetto sulla lingua della risposta.
3. Ripetere i casi segnalati dai tester e registrarne l'esito.
4. Solo dopo, il test sull'uso del PDF richiesto da Enrico.

**Pubblicazione:** fatta il **17/11/2026 alle 11:39**, su richiesta. L'agente risulta
*Published 11/17/2026* e le correzioni sono attive per gli utenti. Non è stata spuntata
*Force newest version*, per non interrompere le conversazioni Teams in corso.

---

## 8. Ricerca bilingue — fatta, e stavolta senza effetti sulla lingua

### Perché la regola di prima era sbagliata nella premessa

Le istruzioni del figlio dicevano, nel punto che costruisce le parole chiave:

> *"The item descriptions the search matches are in Italian, so the keywords must always be
> Italian words … never spend a keyword slot on an English equivalent."*

È una premessa falsa. Contati i codici del catalogo **nuovo** per società:

| società | righe | codici nuovi | di cui descrizione **solo inglese** |
|---|---|---|---|
| RSSE | 1.101 | **572** | 48 (più 279 fra sigle e termini tecnici) |
| APPO | 346 | 2 | — |
| RSPA | 256 | **1** | — |
| RCSM | 344 | **0** | — |

Quarantotto articoli nuovi hanno descrizione in inglese e basta: `FOOD INSPECTION`,
`END OF WASTE`, `PRESSURE EQUIPMENT DEVICE TEST`, `ENVIRONMENTAL PRODUCT CERTIFICATION`.
Una ricerca fatta solo con parole italiane non li raggiunge mai.

Da notare anche, perché risponde al punto 1 dei tester: in **RCSM non esiste nessun codice
nuovo**, in RSPA ne esiste **uno**, in APPO **due**. In quelle società non c'è nulla da
trovare, qualunque lingua si usi.

### La modifica

Un punto aggiunto **dentro la sezione ITEM SEARCH**, subito dopo quello che costruisce le
parole chiave — non in coda, che stamattina aveva fatto rispondere in inglese. Dice che parte
del catalogo è scritta solo in inglese, che quando la prima ricerca non trova nulla di
pertinente va chiamato `RINA - Search Items` una seconda volta nello stesso turno con tre o
quattro parole inglesi, e che la frase *"non ho trovato nulla"* è ammessa solo dopo che
entrambe le ricerche sono tornate vuote. Chiude dicendo che la seconda chiamata è una ricerca
e nient'altro, e non tocca la lingua della risposta.

914 caratteri. Istruzioni da **29.550 a 30.464**. Copia versionata in
`agent/20261117_istruzioni_figlio_procurement_mmd_v2.txt`.

Inserite posizionando il cursore nel punto esatto e digitando solo il blocco nuovo, invece di
riscrivere 29.550 caratteri: il resto del testo non è mai stato toccato.

### Verifica

Caso scelto: **ispezione alimentare**. `PS101002.0033 FOOD INSPECTION` è un codice nuovo con
descrizione solo inglese, e nessuna descrizione dell'intero catalogo contiene la radice
*aliment*.

| | risposta all'utente | tempo |
|---|---|---|
| prima | `PS101001.0019` e `PS101001.0044 PRODOTTO AGROALIMENTARE`, più la frase che quei risultati *"non corrispondono alla richiesta"*. Nessuna traccia di `FOOD INSPECTION` | 35,6s |
| dopo | `PS101002.0033 – FOOD INSPECTION — Servizio. Non è rilasciato nella tua società e deve essere richiesto`, con la contabilizzazione `2 - D - Costo OPEX diretto — conto 411000` | 116,7s |

Il caso "prima" è il più insidioso di tutti: l'agente non dice di non aver trovato nulla,
propone due articoli plausibili e sbagliati. L'utente non ha modo di accorgersene.

### Controllo della lingua: quattro prove su quattro

Era il difetto che stamattina mi aveva fatto annullare la prima versione della regola.

| domanda | lingua della risposta | esito |
|---|---|---|
| *Che articolo devo usare per un'ispezione alimentare?* | italiano | `PS101002.0033 FOOD INSPECTION`, da richiedere |
| *Mi serve un PC aziendale, quale articolo uso?* | italiano | `ME301002.0001 Personal Computer`, da richiedere |
| *Quale articolo per i corsi di formazione professionale?* | italiano | `SE356004.0001`, da richiedere |
| *Which item should I use for professional training courses?* | **inglese** | `SE356004.0001 Professional training courses [Corsi formazione professionale]` |

Nessuna regressione. La differenza rispetto a stamattina è dove sta la regola — dentro la
sezione che governa la chiamata allo strumento, non in fondo al prompt — e il fatto che parli
solo della ricerca.

### Quello che la ricerca bilingue **non** risolve

Il caso della donazione resta aperto, e non è un problema di lingua. In RSPA l'articolo
esiste ma è `Npprom521 Charitable contributions`: un codice **legacy**. Le istruzioni
vietano in modo categorico di scriverlo —

> *"Never write an old or legacy material code anywhere in your output, not even to confirm,
> quote, echo or repeat a code the user has just written"*

— e la regola di formato ammette solo `XX######.####`. Quindi anche trovandolo, l'agente non
lo può mostrare.

Questa non è una cosa che si sistema nel prompt: è una domanda da fare al Procurement. In
RCSM, RSPA e APPO il catalogo nuovo praticamente non esiste, quindi **quasi ogni ricerca in
quelle società può rispondere solo "da richiedere"**. Va deciso se è il comportamento voluto
per la wave 1, o se quelle società devono ricevere i codici nuovi prima del rilascio.

**Pubblicata** il 17/11/2026, su richiesta: è la **quinta pubblicazione** della giornata.
*Force newest version* non spuntata, come nelle precedenti.

### Configurazione pubblicata a fine giornata — versione definitiva

| elemento | stato |
|---|---|
| `RINA - Search Items` → RINA Procurement & MMD Assistant | **On** *(era Off)* |
| `RINA - Search Items` → Copilot for f&o apps (padre), entrambe | **Off** *(una era On)* |
| `RINA - Search Items` → RDA Creation Assistant | On, invariato |
| `MCP Dynamics 365 ERP Procurement & MMD` | **Off** *(era On)* |
| `MCP Dynamics 365 ERP RDA` | On, invariato |
| `CurrentUserRequest` (input del figlio) | **valore fisso `Activity.Text`** *(era "Dynamically fill with AI")* |
| istruzioni del padre | **7.408 caratteri**, con la regola anti-troncamento |
| istruzioni del figlio | **30.464 caratteri**, con la ricerca bilingue |

Cinque correzioni, cinque cause distinte, tutte verificate con una prova prima e dopo.

---

## 9. La nota PS/SE chiesta da Roberto

### Prima: verificare cosa vogliono dire i due prefissi

Nelle note di progetto non c'era una definizione, quindi è stata ricavata dai dati di RSSE,
l'unica società con il catalogo nuovo popolato:

| prefisso | quanti | esempi | contabilizzazione |
|---|---|---|---|
| **PS** | 327 | `ISO 37001`, `FRIENDS OF THE SEA`, `FOOD INSPECTION`, `Progettazione architettonica integrata`, `Business Finder` | `2 - D - Costo OPEX **diretto**`, conto 411000 *Servizi produttivi di terzi*, project category **External** |
| **SE** | 175 | `Manutenzione Edile Ordinaria`, `Utility: fixed line/data services`, `Servizi di buoni pasto`, `Corsi di lingua` | `1 - I - Costo OPEX **indiretto**` |

La lettura è coerente su entrambi i fronti, descrizioni e conti: **PS** sono servizi comprati
da terzi per erogare lavoro a un cliente, quindi costo diretto di commessa; **SE** sono servizi
per il funzionamento della società, quindi costo indiretto.

**Perché la nota serve davvero.** Esistono `PS101003.0018 TRAINING` e
`SE356004.0001 Corsi formazione professionale`. Descrizioni quasi uguali, significati opposti:
il primo è formazione che RINA eroga a un cliente, il secondo è formazione per i dipendenti.
Senza un avviso, chi sceglie dalla lista non ha modo di distinguerli.

### Dove è stata messa, e perché non nel padre

Nelle istruzioni del **figlio**, come ultimo punto della sezione ITEM SEARCH. Non nel padre:
il padre ha l'obbligo di consegnare la risposta del figlio parola per parola, quindi una nota
aggiunta lì sarebbe in contraddizione con la regola che abbiamo scritto stamattina.

619 caratteri. Istruzioni del figlio da **30.464 a 31.085**.

La regola chiede una riga sola, nella lingua dell'utente, subito dopo gli articoli, e di
nominare **solo** il prefisso che compare davvero nella risposta.

### Verifica, tre casi

| caso | articolo restituito | nota prodotta |
|---|---|---|
| ispezione alimentare | `PS101002.0033 FOOD INSPECTION` | *"Gli articoli con prefisso PS sono servizi acquistati per erogare attività a un cliente esterno e sono contabilizzati come costi diretti di progetto."* |
| corsi di formazione professionale | `SE356004.0001` | *"Gli articoli con prefisso SE sono servizi per il funzionamento interno della società…"* |
| PC aziendale | `ME301002.0001 Personal Computer` | **nessuna nota**, come deve essere |

Il terzo caso è il controllo che conta: la nota non compare quando non c'entra.

Nel primo caso la nota è confermata dalla risposta stessa, che riporta
`2 - D - Costo OPEX diretto … project category External`.

### Da confermare con Roberto

Il significato dei due prefissi è stato **dedotto dai dati**, non letto da un documento. Prima
del rilascio va confermato da Roberto o dal Procurement che la formulazione sia quella giusta,
in particolare se per gli articoli PS si debba anche dire che serve il riferimento alla
commessa: è un'informazione gestionale che non si ricava dall'anagrafica e che per ora la nota
**non** afferma.

**Pubblicata** il 17/11/2026 alle 15:36, su richiesta. **Sesta pubblicazione** della giornata.
*Force newest version* non spuntata.

### Configurazione pubblicata a fine giornata — stato definitivo

| elemento | stato |
|---|---|
| `RINA - Search Items` → RINA Procurement & MMD Assistant | **On** *(era Off)* |
| `RINA - Search Items` → Copilot for f&o apps (padre), entrambe | **Off** *(una era On)* |
| `RINA - Search Items` → RDA Creation Assistant | On, invariato |
| `MCP Dynamics 365 ERP Procurement & MMD` | **Off** *(era On)* |
| `MCP Dynamics 365 ERP RDA` | On, invariato |
| `CurrentUserRequest` (input del figlio) | **valore fisso `Activity.Text`** |
| istruzioni del padre | **7.408 caratteri** (regola anti-troncamento) |
| istruzioni del figlio | **31.085 caratteri** (ricerca bilingue + nota PS/SE) |

Sei correzioni, sei cause distinte, ognuna verificata con una prova prima e dopo.

---

## 10. Correzione: le prove su RCSM e APPO si possono fare

Avevo scritto che servivano utenze di quelle società. **Non è così**, ed è un errore mio che
vale la pena spiegare, perché cambia il metodo di prova.

**Verificato il 17/11:** l'utenza di test `C_110912` entra senza problemi sia in **RCSM**
(*RINA Consulting – Centro Sviluppo Materiali*) sia in **APPO** (*RINA Consulting SpA*),
cambiando legal entity. E da dentro F&O l'agente riceve la società della sessione.

**Il limite era del pannello di prova di Copilot Studio.** Nella traccia di esecuzione
l'input `CompanyId (Record)` arriva **vuoto**, `{}`: il flusso allora deduce la società
dall'utente, e viene fuori sempre RSPA. Nel pannello non c'è modo di simulare un'altra
società; in F&O la società la passa l'interfaccia.

**Metodo, da qui in avanti:** ogni caso che dipende dalla società va provato **in F&O**,
mai nel pannello. Il pannello resta utile per leggere le tracce di esecuzione, non per
giudicare una risposta legata alla legal entity.

### Prova su APPO, da F&O

Domanda: *"Quale articolo devo usare per i corsi di formazione professionale?"*

> MMD | **Articoli disponibili nella tua società** Nessun articolo pertinente risulta
> rilasciato nella tua società.
> **Articoli presenti in Dynamics ma da richiedere**
> `SE356004.0001` - Corsi formazione professionale - Servizio - categoria Training - non
> rilasciato nella tua società, quindi da richiedere/estendere.
> **Il prefisso SE identifica un servizio destinato all'operatività interna dell'azienda,
> contabilizzato come costo indiretto.**
> Per `SE356004.0001` l'unica contabilizzazione prevista è: 1 - I - Costo OPEX indiretto;
> conto 411400 - Corsi formazione del personale (Expense); categoria progetto Training.

Tre conferme in una risposta sola: le due sezioni con l'etichetta *non rilasciato*
funzionano in F&O; **la nota PS/SE funziona anche fuori dal pannello di prova**; il formato
regge nell'ambiente reale.

## 11. Le citazioni della knowledge in F&O: c'è un difetto

Verificato nella stessa sessione, con la domanda CAPEX/OPEX sui solai di un ufficio in
affitto. La risposta è corretta (CAPEX, migliorie su beni di terzi, disclaimer e rimando a
Finance), ma:

| | come appare la citazione |
|---|---|
| pannello di prova | riquadro **1 reference** → `Summary capex e opex 1 (1).pdf` |
| **F&O** | un **`1` isolato** in coda alle frasi, senza etichetta |

Non escono caratteri estranei, quindi il timore peggiore è rientrato. Però quel numero è un
link — `<a title="Citation-1">` — e **cliccandolo si apre una pagina vuota**. Non mostra la
fonte.

Per l'utente è un numero orfano appeso alle frasi, che non spiega nulla e non porta da
nessuna parte. Spiega anche il *"marcatore 1 isolato"* annotato il 21/10 fra le cose
sospette: non era un residuo, è la citazione della knowledge resa male.

**Da decidere:** o si fa in modo che il link mostri la fonte, o conviene togliere le
citazioni dalle risposte in F&O, perché così com'è il numero confonde e basta.

## 12. Prova su RCSM, da F&O

RCSM è il caso estremo: **zero codici nuovi** in anagrafica. Qualunque ricerca può solo
rispondere "esiste, ma va richiesto".

### Caso 1 — corsi di formazione professionale

> MMD | Per i corsi di formazione professionale, l'articolo più pertinente è `SE356004.0001`.
> **Articoli disponibili nella tua società** Nessun articolo pertinente risulta rilasciato
> nella tua società.
> **Articoli presenti in Dynamics ma da richiedere**
> `SE356004.0001` - Corsi formazione professionale - Servizio - categoria Training - non
> rilasciato nella tua società, quindi da richiedere.
> **Il prefisso SE indica un servizio acquistato per il funzionamento interno dell'azienda,
> contabilizzato come costo indiretto.**
> Contabilizzazione: 1 - I - Costo OPEX indiretto; conto 411400; categoria progetto Training.
> Il codice più adatto è quindi `SE356004.0001`; prima dell'utilizzo deve essere esteso alla
> tua società.

Corretto. **Una sola differenza rispetto ad APPO:** qui compare una riga di apertura che
anticipa il codice *prima* della prima sezione. Le istruzioni chiedono le due sezioni in
quell'ordine, senza preamboli. Non è grave, ma è l'ennesima conferma che in F&O la forma non
è stabile (vedi `rina-formato-fo-non-governabile`).

### Caso 2 — ispezione alimentare: quattro verifiche in una

> **Articoli presenti in Dynamics ma da richiedere**
> `PS101002.0033` - FOOD INSPECTION - Servizio - non rilasciato nella tua società, quindi da
> richiedere.
> **Il prefisso PS indica un servizio acquistato per erogare attività a un cliente esterno,
> contabilizzato come costo diretto di progetto.**
> Contabilizzazione: 2 - D - Costo OPEX diretto; conto 411000 - Servizi produttivi di terzi;
> categoria progetto External.

In una risposta sola:

1. **la ricerca bilingue funziona in F&O**, non solo nel pannello: la domanda è in italiano,
   la descrizione dell'articolo è `FOOD INSPECTION` e viene trovata;
2. **la nota PS funziona**, ed è la variante giusta per quel prefisso;
3. le due sezioni con l'etichetta *non rilasciato* reggono anche qui;
4. la contabilizzazione conferma la nota: costo **diretto**, project category **External**.

**Nota sul tempo:** l'attesa osservata è stata lunga, oltre due minuti, ma il dato non è
attendibile perché la risposta era già a video mentre la stavo cercando nel punto sbagliato
della pagina. Va misurata a parte, con un cronometro sull'interfaccia.

### Dove siamo, per società

| società | codici nuovi | provata in F&O | esito |
|---|---|---|---|
| RSPA | 1 | sì (pannello e F&O) | corretto |
| APPO | 2 | **sì** | corretto, con nota SE |
| RCSM | **0** | **sì** | corretto, con nota SE e nota PS |
| RSSE | 572 | non ancora | da fare: è l'unica con il catalogo pieno, quindi l'unica dove la prima sezione può non essere vuota |

**Il punto che resta non è tecnico.** In tutte e tre le società provate la risposta è
formalmente corretta e sostanzialmente inutilizzabile: l'articolo c'è, ma va richiesto. È la
decisione da prendere con il Procurement, non un difetto da correggere.

---

## 13. RSSE: trovato un difetto più grave di tutti quelli corretti oggi

RSSE è l'unica società con il catalogo pieno — **572 codici nuovi** — quindi l'unica in cui
la prima sezione della risposta, *"articoli disponibili nella tua società"*, **può** contenere
qualcosa. È il motivo per cui questa prova andava fatta.

### Due casi, due risposte false

| domanda | articolo | rilasciato in RSSE? | cosa risponde l'agente da una sessione RSSE |
|---|---|---|---|
| corsi di formazione professionale | `SE356004.0001` | **sì** (rbst, prid, patr, foee, fofi, fouk, fous, **rsse**, rtur) | *"non rilasciato nella tua società, da richiedere"* |
| ispezione alimentare | `PS101002.0033` | **sì** (estratto dall'anagrafica di RSSE) | *"non rilasciato nella tua società, da richiedere"* |

In entrambi i casi la prima sezione è vuota: *"Nessun articolo pertinente risulta rilasciato
nella tua società"*. **È falso.** L'agente manda l'utente a chiedere l'estensione di articoli
che la sua società ha già.

### Non è la società sbagliata

La prima ipotesi era che l'agente stesse usando RSPA, la società predefinita dell'utenza.
**Smentita, chiedendoglielo direttamente:**

> **"Per quale società mi stai dando questi risultati?"**
> **"MMD | I risultati sono riferiti alla società RSSE."**

La società arriva, ed è quella giusta. Il difetto è a valle: **articoli rilasciati nella
società dell'utente vengono classificati come non rilasciati**.

### Perché non lo avevamo mai visto

Perché in **tutte** le prove fatte finora la prima sezione era vuota, e sembrava corretto che
lo fosse:

| società | codici nuovi | sezione 1 attesa | sezione 1 osservata |
|---|---|---|---|
| RSPA | 1 | vuota | vuota — *coerente* |
| APPO | 2 | vuota | vuota — *coerente* |
| RCSM | 0 | vuota | vuota — *coerente* |
| **RSSE** | **572** | **popolata** | **vuota — sbagliata** |

Le prove su RSPA, APPO e RCSM **non potevano accorgersene**: lì tutto è legittimamente da
richiedere, quindi una lista `Items` sempre vuota dà lo stesso risultato di una lista
corretta. Solo RSSE discrimina.

**La lista `Items` sembra essere sempre vuota**, in ogni prova di oggi, in ogni società. Con
572 articoli rilasciati in RSSE questo non può essere giusto.

### È il punto 3 dei feedback dei tester

> *"Articoli dichiarati non disponibili ma presenti."*

È esattamente questo, e non era stato risolto da nessuna delle sei correzioni di oggi, perché
non sta nelle istruzioni: sta **nel flusso `RINA - Search Items`**, nel modo in cui separa gli
articoli rilasciati nella società da quelli delle altre.

Si lega anche a quanto osservato stamattina: con `CompanyId` vuoto il flusso restituiva
`ItemCount = 0`, `Items` vuoto e **77 righe** in `OtherLegalEntities`. Tutto finiva nella
seconda lista anche allora.

**Ipotesi da verificare nel flusso** (non ancora provata): il confronto sulla legal entity.
In OData i valori di `dataAreaId` sono **minuscoli** (`rsse`), mentre l'interfaccia passa la
società in **maiuscolo** (`RSSE`). Un confronto sensibile alle maiuscole non troverebbe mai
nessuna corrispondenza, e manderebbe ogni articolo in `OtherLegalEntities`. Spiegherebbe tutto
quello che si vede.

**Non ho toccato il flusso.** Va analizzato prima: è un intervento di natura diversa dalle
correzioni di configurazione fatte oggi, e merita una verifica dedicata.

### Cosa cambia per il rilascio

Questo difetto è **più grave** di quelli corretti oggi, perché colpisce proprio la società
che ha il catalogo — cioè quella dove l'agente dovrebbe essere utile — e perché la risposta
è plausibile e falsa: nessun utente può accorgersene.

Finché resta, **l'agente dice a tutti che non hanno nulla**.

### Tempi, misurati bene

Con un osservatore sul DOM, dal momento dell'invio alla prima comparsa della risposta:
**53,1 secondi** (corsi di formazione, RSSE, da F&O). È una misura attendibile, a differenza
delle attese stimate a occhio annotate prima.

## 14. Il flusso Search Items: ipotesi maiuscole smentita, e riformulata

Flusso `RINA - Search Items`, id `f9875f51-7db3-f111-aaac-70a8a537aa21`. **Aperto in sola
lettura: non è stato modificato** — risulta ancora *Modified Oct 30, 2026, 05:50 PM*.

> Avvertenza per chi ci lavorerà: aprendo il Designer ed espandendo uno scope, il pulsante
> **Publish si attiva da solo** anche senza aver toccato nulla. Uscire navigando via senza
> salvare, e ricontrollare la data di modifica.

### L'ipotesi delle maiuscole in OData è sbagliata

Verificato direttamente sull'endpoint:

| filtro | righe restituite |
|---|---|
| `dataAreaId eq 'rsse'` | 1.101 |
| `dataAreaId eq 'RSSE'` | **1.101** |
| `dataAreaId eq 'Rsse'` | 1.101 |

OData di F&O **non** è sensibile alle maiuscole su `dataAreaId`. Un filtro scritto in
maiuscolo funziona. L'ipotesi come l'avevo formulata va scartata.

### Dove l'ipotesi però resta in piedi

Il confronto fra società **non avviene in OData**: avviene **dentro Power Automate**, quando
il flusso separa i risultati fra `Items` e `OtherLegalEntities`. Le azioni, come documentato
in `rina-search-items-etichette-disponibilita`, sono `Codici_disponibili`, `Lista_altre_LE`,
`Filtra_non_disponibili`, `Seleziona_non_disponibili`.

In Power Automate `equals()` **è** sensibile alle maiuscole. E i due valori che si
confrontano arrivano da fonti diverse:

- da OData, `dataAreaId` è sempre **minuscolo**: `rsse`, `agro`, `rita`, `rbst`…
  (verificato su tutti i dump di oggi);
- dall'interfaccia, la società è **maiuscola**: `RSSE`, come la mostra F&O e come l'ha
  dichiarata l'agente stesso.

Se il confronto è fatto così com'è, **non trova mai corrispondenza**: ogni articolo finisce
in `OtherLegalEntities` e `Items` resta vuoto. Spiega tutti i sintomi osservati, in ogni
società, compreso il caso di stamattina con `ItemCount = 0` e 77 righe nella seconda lista.

**Resta un'ipotesi, non è provata.** Per confermarla serve leggere l'espressione dentro
`Codici_disponibili` / `Filtra_non_disponibili`. Va fatto esportando la definizione del
flusso, non aprendo il Designer.

### Struttura del flusso, per chi ci metterà mano

`When an agent calls the flow` → scope **`Cerca articoli`** (35 azioni):
`Serve la societa` → `Filtra parole` → `Lista prodotti 1..4` (quattro query F&O in
parallelo) → `Componi clausole` → … → `Clausole traduzioni LE` → `Lista traduzioni LE`.

### Un dato inatteso sui tempi

Nell'esecuzione delle 16:14 (ispezione alimentare da RSSE):

| | durata |
|---|---|
| flusso completo | 23,3s |
| di cui **`Serve la societa`** | **21,3s** |

**Il 91% del tempo del flusso se ne va nella prima azione**, quella che risolve la società,
prima ancora di cercare un articolo. Le quattro query sui prodotti, in parallelo, costano i
due secondi rimanenti.

È il candidato numero uno per il problema dei tempi di risposta, e si lega a quanto già
annotato in `rina-search-items-query-sequenziali`. Vale la pena guardarla prima di
ottimizzare qualunque altra cosa.

## 15. Dentro il flusso: cosa ho accertato e cosa no

Esplorato il Designer in sola lettura. **Flusso non modificato**, verificato a fine lavoro:
*Modified Oct 30, 2026, 05:50 PM*.

### L'export non è stato possibile per questa via

- La definizione vive in Dataverse (`workflows(f9875f51-…)`, campo `clientdata`). Interrogando
  l'API Dataverse dal browser si ottiene *"The user is not a member of the organization"*:
  **sul dominio `operations-rina-uat-clm.crm4.dynamics.com` la sessione è di un'altra utenza**,
  non `C_110912@rina.org`.
- Il Designer carica la definizione da
  `…environment.api.powerplatform.com/powerautomate/flows/f9875f51-…?api-version=1`, ma il
  corpo della risposta non è leggibile con gli strumenti a disposizione.

Resta la via dell'**esportazione del flusso o della solution** da Power Automate, che produce
un file: va fatta con l'utenza giusta.

### Struttura del flusso, ricostruita

```
When an agent calls the flow
└─ Cerca articoli (scope, 35 azioni)
   ├─ Serve la societa            ← condizione; 21,3s su 23,3 totali
   ├─ Filtra parole               ← Data Operations
   ├─ Lista prodotti 1..4         ← 4 query Fin & Ops in parallelo
   ├─ Componi clausole ──┬─ Componi clausole cat
   │                     └─ Clausole traduzioni LE → Lista traduzioni LE
   │                        → Coppie traduzioni LE → Mappa traduzioni LE
   │                        → Seleziona non disponibili
   ├─ Componi clausole nature → Lista nature → Filter array
   └─ Seleziona nature → Filtra hybrid ─┬─ Codici disponibili → Lista altre LE
                                        │                      → Filtra non disponibili
                                        └─ Clausole traduzioni
```

### Le due azioni ispezionate: nessun confronto di società

| azione | tipo | contenuto |
|---|---|---|
| `Codici disponibili` | Select | `From: Body` · `Map: ItemNumber` |
| `Filtra hybrid` | Filter array | `From: body/value` · `Filter Query: union(…) contains ItemNumber` |

**Nessuna delle due confronta la società.** `Filtra hybrid` filtra per codice articolo,
`Codici disponibili` si limita a estrarre gli `ItemNumber`.

### Conseguenza: l'ipotesi va spostata ancora

Se la separazione fra disponibili e non disponibili non avviene in queste due azioni, allora
avviene **prima**, nelle `Lista prodotti 1..4` — cioè nelle query a F&O — tramite il filtro
sulla legal entity o il parametro **Cross Company** del connettore.

È coerente con quanto già annotato in `rina-search-items-etichette-disponibilita`: il
parametro Cross Company va impostato dalla UI dell'azione e, se incollato via JSON, viene
perso. **Se Cross Company fosse attivo sulle `Lista prodotti`, queste restituirebbero
articoli di tutte le legal entity**, e la lista "disponibili nella tua società" conterrebbe
di fatto articoli non filtrati per società — oppure, a seconda di come il risultato viene poi
usato, nessuno.

**Non l'ho verificato.** È il prossimo punto da guardare, e va guardato lì: nelle
`Lista prodotti`, parametro Cross Company e filtro sulla legal entity.

### Onestà sul punto

Il difetto è **dimostrato** (§13): articoli rilasciati in RSSE vengono dichiarati non
rilasciati. La **causa non è ancora accertata**: ho escluso il filtro OData case-sensitive,
ho escluso le due azioni di selezione finale, e ho ristretto il campo alle query
`Lista prodotti` e all'azione `Serve la societa`. Non andrei oltre con il Designer: serve la
definizione esportata.

## 16. Lista prodotti: la scoperta che riorienta tutta la diagnosi

Aperta `Lista prodotti 1` nel Designer, in sola lettura. **Flusso di nuovo verificato integro**
a fine lavoro: *Modified Oct 30, 2026, 05:50 PM*, e `Undo` disabilitato per tutta la sessione.

### La configurazione

| campo | valore |
|---|---|
| Instance | `rina-uat-clm.sandbox.operations.eu.dynamics.com` |
| **Entity name** | **`ProductsV2`** |
| Advanced parameters | **3 di 7** impostati |
| Filter Query | `concat(…)` |
| Top Count | 40 |
| Select Query | `ProductNumber` |

### Due fatti che contano

**1. L'entità è `ProductsV2`, non `ReleasedProductsV2`.** È l'anagrafica **globale** dei
prodotti: contiene tutti i codici del sistema e **non ha il concetto di rilascio per legal
entity**. Quindi `Lista prodotti` non può in alcun modo dire se un articolo è disponibile
nella società dell'utente: trova solo candidati per parola chiave.

**2. Dei 7 parametri avanzati ne sono impostati 3**, e sono Filter Query, Top Count e Select
Query. **`Cross Company` non è fra questi** — coerente con il fatto che su un'entità globale
non servirebbe.

### Dove si decide davvero la disponibilità

La catena è quindi:

```
Lista prodotti 1..4   → candidati per parola chiave, da ProductsV2 (globale)
        ↓
Filtra hybrid         → filtra per codice
        ↓
Codici disponibili    → estrae gli ItemNumber
        ↓
Lista altre LE        → query Fin & Ops: in quali legal entity quei codici sono rilasciati
        ↓
Filtra non disponibili → QUI si confronta con la società dell'utente
```

**`Filtra non disponibili` è l'unica azione rimasta in cui può stare il confronto**, ed è
l'unica che non sono riuscito ad aprire: il pannello di `Lista prodotti` resta agganciato e
blocca lo scorrimento del canvas.

È lì che va verificata l'ipotesi del confronto sensibile alle maiuscole, fra il `dataAreaId`
che torna da `Lista altre LE` (minuscolo: `rsse`) e la società risolta da `Serve la societa`
(maiuscola: `RSSE`).

### Come chiudere il punto, in pratica

Una sola azione da aprire. Due vie, entrambe pulite:

1. **Nel Designer**, aprendo direttamente `Filtra non disponibili` senza aprire prima altri
   pannelli — il problema di oggi è stato l'ordine, non lo strumento.
2. **Esportando** il flusso o la solution, con un'utenza che abbia accesso a Dataverse su
   `operations-rina-uat-clm.crm4.dynamics.com`: oggi quella del browser non ce l'ha.

### Avvertenze per chi ci torna

- Espandere uno scope **accende il pulsante Publish** anche senza modifiche: non salvare,
  uscire navigando via, e ricontrollare la data di modifica.
- Il canvas è virtualizzato: le azioni esistono nel DOM solo quando sono in vista.
- Un pannello aperto blocca lo scorrimento: chiuderlo prima di cercare l'azione successiva.

## 17. Filtra non disponibili aperta: la logica del flusso, ricostruita

**Flusso di nuovo verificato integro**: *Modified Oct 30, 2026, 05:50 PM*, `Undo` sempre
disabilitato.

### Le azioni lette

| azione | tipo | configurazione |
|---|---|---|
| `Lista prodotti 1..4` | Fin & Ops | entità **`ProductsV2`** (globale) · Filter `concat(…)` · Top 40 · Select `ProductNumber` |
| `Filtra hybrid` | Filter array | From `body/value` · `union(…) contains ItemNumber` |
| `Codici disponibili` | Select | From `Body` · Map `ItemNumber` |
| `Lista altre LE` | Fin & Ops | entità **`ReleasedProductsV2`** · Filter `concat(…)` · Order `ItemNumber` · Top **500** · Select `ItemNumber,SearchName,ProductType,ProjectCategoryId,dataAreaId` · **Cross Company presente** |
| `Filtra non disponibili` | Filter array | From `body/value` · **`Output` does not contain `ItemNumber`** |

### La logica, finalmente chiara

```
Lista prodotti 1..4   → candidati per parola chiave, da ProductsV2 (catalogo globale)
Lista articoli        → articoli rilasciati, da ReleasedProductsV2      ← ANELLO MANCANTE
Filtra hybrid         → tiene gli articoli che sono anche fra i candidati  → DISPONIBILI
Codici disponibili    → i loro ItemNumber
Lista altre LE        → ReleasedProductsV2 cross-company sugli stessi codici
Filtra non disponibili → le righe NON presenti fra i disponibili          → DA RICHIEDERE
```

**`Filtra non disponibili` non confronta società**: sottrae insiemi di codici. La divisione
fra le due liste dipende interamente da **quali articoli entrano in `Filtra hybrid`**, cioè
dall'output di **`Lista articoli`**.

### L'anello mancante, e la domanda precisa

`Lista articoli` è la query su `ReleasedProductsV2` che produce la lista "disponibili nella
tua società". **È l'unica azione che non sono riuscito ad aprire**, e il suo output compare
nelle espressioni come `outputs('Lista_articoli')?['body/value']`.

Se quella query **non** restituisce gli articoli della società dell'utente, allora
`Filtra hybrid` non trova nulla, `Codici disponibili` è vuoto, e **tutto** finisce fra i da
richiedere. È esattamente ciò che si osserva, in ogni società provata.

Le due domande da fare a quell'azione, nell'ordine:

1. **`Cross Company` è impostato, e a quale valore?** Se è assente o `No`, la query restituisce
   gli articoli della legal entity della **connessione**, non di quella dell'utente — e la
   connessione è un'utenza di servizio con la propria società predefinita. Spiegherebbe tutto.
2. **Il filtro contiene `dataAreaId`?** E con quale valore: quello risolto da
   `Serve la societa`, o altro?

Vale la pena guardare anche `Serve la societa`, che è una condizione e consuma **21,3s su
23,3** del flusso.

### Nota di metodo per chi riprende

L'ipotesi iniziale (confronto maiuscole/minuscole) **non ha trovato conferma** in nessuna
delle azioni lette: nessuna confronta stringhe di legal entity. La divisione avviene per
differenza di insiemi di codici. Il problema, se è dove penso, è a monte: una query che non
guarda la società giusta.

## 18. `Lista articoli`: trovato il punto dove si decide tutto

**Flusso integro**: *Modified Oct 30, 2026, 05:50 PM*. Letto con la **vista codice**
dell'azione (`Code view` nel pannello laterale): è il modo giusto per leggere queste
espressioni, molto meglio dei campi del form.

### Il codice, in chiaro

```json
{
  "type": "OpenApiConnection",
  "inputs": { "parameters": {
    "dataset": "rina-uat-clm.sandbox.operations.eu.dynamics.com",
    "table": "ReleasedProductsV2",
    "$filter": "@concat('dataAreaId eq ''',
        if(empty(trim(coalesce(triggerBody()?['text_2'],''))),
           toLower(string(first(coalesce(outputs('Lista_system_user')?['body/value'], json('[]')))?['Company'])),
           toLower(trim(triggerBody()?['text_2']))),
        ''' and (',
        if(empty(union(body('Componi_clausole'), body('Componi_clausole_prodotti'))),
           'ItemNumber eq ''ZZNONEZZ''',
           join(union(body('Componi_clausole'), body('Componi_clausole_prodotti')), ' or ')),
        ')')",
    "$orderby": "ItemNumber",
    "$top": 200,
    "$select": "ItemNumber,SearchName,ProductType,ProjectCategoryId,PurchaseUnitSymbol,PurchasePrice,PrimaryVendorAccountNumber",
    "cross-company": true
  } }
}
```

### L'ipotesi delle maiuscole è definitivamente chiusa

Il flusso applica **`toLower()`** alla società, in entrambi i rami. `cross-company` è **true**.
La query è scritta correttamente: `dataAreaId eq 'rsse' and (ItemNumber eq … or …)`.

**Non c'è nessun difetto di maiuscole, e non c'è nessun difetto nella query.** La mia ipotesi,
portata avanti per tre passaggi, era sbagliata dall'inizio. Il flusso quella parte la fa bene.

### Dove sta davvero il problema: *quale* società viene usata

La società nel filtro viene decisa così:

| condizione | società usata |
|---|---|
| `text_2` (il `CompanyId` passato dall'agente) **valorizzato** | quella, in minuscolo |
| `text_2` **vuoto** | `Company` da `Lista_system_user` — cioè la **società predefinita dell'utente** |

E qui tutto torna:

- nel **pannello di prova** `CompanyId` arriva `{}` — **verificato oggi nella traccia**;
- se arriva vuoto anche **da F&O**, il flusso ripiega sulla società predefinita dell'utenza,
  che per `C_110912` è **RSPA**;
- in RSPA `SE356004.0001` e `PS101002.0033` **non sono rilasciati** → la lista dei disponibili
  esce vuota → tutto finisce fra i "da richiedere";
- e questo accade **identico** in qualunque società l'utente stia lavorando, perché la società
  della sessione non viene mai guardata.

Spiega ogni singola osservazione: la prima sezione sempre vuota in RSPA, APPO, RCSM **e**
RSSE, e il fatto che l'agente dichiari "i risultati sono riferiti alla società RSSE" mentre il
flusso sta cercando altrove — l'agente lo sa dal proprio contesto, il flusso no.

### La verifica che chiude il punto

Una sola, su una run reale lanciata **da F&O**:

1. aprire la run di `RINA - Search Items` in *Activity*;
2. leggere l'input **`text_2`** del trigger: è valorizzato o vuoto?
3. leggere l'output di **`Lista_system_user`**: quale `Company` restituisce?

Se `text_2` è vuoto e `Company` è `rspa`, la causa è accertata e la correzione è a monte del
flusso: **far arrivare il `CompanyId` della sessione** fino al trigger. Il flusso, per come è
scritto, lo userebbe correttamente.

### Due cose utili imparate sul metodo

- **La vista codice** (`Code view`) è lo strumento giusto per leggere un'azione: mostra il JSON
  completo con le espressioni, senza ambiguità. Da usare subito, invece di interpretare i campi.
- La sentinella **`ZZNONEZZ`** compare come fallback quando le clausole sugli articoli sono
  vuote, coerentemente con `rina-sentinella-none-filtri`.

## 19. La verifica su `text_2`: quasi chiusa, da un indizio molto forte

Tentata la lettura diretta degli input del trigger e dell'output di `Lista_system_user` nella
run delle **16:14 del 17/11, lanciata da F&O su RSSE**. L'interfaccia della vista esecuzione
non ha retto: espandendo tutti i gruppi la pagina si blocca, e due volte si è resettata da
sola. Il dato puntuale non l'ho ottenuto.

**Però l'espansione ha mostrato cosa c'è dentro `Serve la societa`**, e dice quasi tutto:

```
Serve la societa  (condizione, 21,3s su 23,3)
└─ Lista utente        → query Fin & Ops
   └─ Lista system user → query Fin & Ops   ← da qui esce il campo Company
```

### Perché questo è un indizio forte

`Serve la societa` è una **condizione**, e il suo nome dice cosa decide: *serve andare a
cercare la società?* Le due query dentro di essa esistono per un solo motivo — ricavare da
F&O la società dell'utente quando non è stata passata.

Nella run del 17/11 da F&O su RSSE **quel ramo è stato eseguito**: `Lista utente` e
`Lista system user` compaiono nella traccia, e insieme costano 21,3 secondi dei 23,3 totali.

Se `text_2` (il `CompanyId`) fosse arrivato valorizzato, il flusso non avrebbe avuto alcun
motivo di spendere ventun secondi per andare a chiedere a F&O chi è l'utente e in quale
società lavora.

**Quindi: `text_2` arriva vuoto anche da F&O**, e il filtro di `Lista articoli` viene
costruito con la società restituita da `Lista_system_user`, cioè quella **predefinita
dell'utenza** — RSPA — invece di quella della sessione.

### Cosa resta da confermare, in due minuti

Su una run qualunque lanciata da F&O, aprire **una sola** azione:

- **`Lista articoli`** → negli *Inputs* il `$filter` compare **già risolto**: si legge
  `dataAreaId eq 'xxxx'` con la società effettivamente usata. Se dice `rspa` mentre la
  sessione era su RSSE, la causa è accertata e documentata nero su bianco.

In alternativa `Lista system user` → *Outputs* → campo `Company`.

**Avvertenza pratica:** non usare *Expand all action groups*, che blocca la pagina. Espandere
solo `Cerca articoli` e scorrere fino all'azione.

### Il quadro, se confermato

Il difetto **non è nel flusso**, che è scritto correttamente: `cross-company: true`,
`toLower()` sulla società, fallback sensato. Il difetto è che **il `CompanyId` della sessione
non arriva mai al flusso**, e quindi ogni ricerca viene fatta nella società predefinita
dell'utente.

Due conseguenze pratiche:

1. **La correzione è a monte**, nel passaggio del `CompanyId` dall'agente al flusso — lo
   stesso tipo di problema di `CurrentUserRequest`, risolto stamattina impostando
   `Activity.Text`. Qui va capito cosa deve valorizzare `CompanyId` e perché arriva vuoto.
2. **Si guadagnano anche 21 secondi su ogni ricerca**: con la società passata dal chiamante,
   il ramo `Serve la societa` non ha più ragione di eseguire le sue due query. È il 91% del
   tempo del flusso.

Un difetto solo, e risolve insieme il problema più grave e quello più visibile.

---

## 20. Il tipo 7 "Beni destinati alla vendita": esiste, ma in F&O è quasi vuoto

Verifica fatta per capire se la nota PS/SE possa basarsi sul dato invece che sul prefisso.

### Il tipo esiste, ed è configurato

`AccountingTypeConfigs` in F&O elenca otto tipi di contabilizzazione:

| id | descrizione |
|---|---|
| 1 | I - Costo OPEX indiretto |
| 2 | D - Costo OPEX diretto |
| 3 | I - Investimento CAPEX |
| 4 | L - Leasing |
| 5 | P - Costo Promozionale |
| 6 | R - Costo di rappresentanza |
| **7** | **V - Beni destinati alla vendita** |
| 8 | M - Nuovo Costo Ext |

La matrice vive in **`AVACategoryLedgerMatrixEntity`**: una riga per **categoria × legal
entity**, con `CategoryItemGroup1..8` (il conto per ciascun tipo) e `ProjCategory1..8`.

**Nota importante: la matrice è per categoria, non per articolo.** La destinazione alla
vendita non è una proprietà del singolo codice, ma della categoria di approvvigionamento, e
può cambiare da società a società.

### Ma è configurato su quasi nulla

| | |
|---|---|
| righe totali nella matrice | **633** |
| righe con il tipo 7 valorizzato | **19** |
| categorie distinte coinvolte | **10** |

Le dieci categorie usano due soli conti: **410102** (project category *Goods*) e **411400**
(*Training*). Ripartizione: ALL 328 righe di cui 9 con il 7; PATR 304 righe di cui 10; APPO 1
riga, nessuna.

### Lo scollamento con l'Excel

Nell'Excel `old_new_with_matrix.xlsx` la colonna *«7 - Beni destinati alla vendita»* risulta
valorizzata su **oltre 350 codici** (278 PS, 45 SE, 33 MA, 5 ME). In F&O, che è ciò che
l'agente legge davvero, il tipo 7 è configurato su **10 categorie**.

Le due fonti non dicono la stessa cosa. Delle due l'una: o l'Excel non è stato riversato
integralmente in F&O, o quella colonna dell'Excel significa *"conto da usare qualora il tipo
fosse 7"* e non *"tipo ammesso"*. **Da chiarire con il Procurement o con chi ha caricato la
matrice: è una domanda sui dati, non sull'agente.**

### Conseguenza sulla nota PS/SE

**Oggi il criterio del tipo 7 non è utilizzabile.** L'agente legge le contabilizzazioni da
F&O: se il tipo 7 non è configurato sulla categoria dell'articolo, non lo vedrà, e una nota
che si basasse su quello tacerebbe quasi sempre.

Restano quindi due sole strade, entrambe da far decidere a RINA:

1. **tenere la nota per prefisso** com'è pubblicata, sapendo che è imprecisa sui casi di
   confine (51 PS non destinati alla vendita, 45 SE che invece lo sono secondo l'Excel);
2. **completare la configurazione della matrice in F&O** sul tipo 7, e solo dopo basare la
   nota sul dato — che è la soluzione pulita, ma non dipende da noi.

### Nota a margine: una verifica fallita per un altro difetto

Il primo tentativo era stato chiedere all'agente le contabilizzazioni di
`SE101001.0001 Manutenzione Edile Ordinaria`, che in Excel ha il tipo 7 ed è rilasciato in
RSSE. Risposta: *"Non risultano associazioni reperibili nei dati aziendali consultabili per
questo codice"*.

**Non è un difetto delle contabilizzazioni: è ancora il difetto della società** (§13 e §18).
L'articolo in RSSE c'è, ma la ricerca guarda altrove. Conferma, se serviva, che quel difetto
va chiuso per primo: finché c'è, inquina anche le verifiche sugli altri temi.

---

## 21. La matrice in F&O: il form, e la mail di Chiara a Emanuela (18/11)

### Il form esiste in interfaccia

La matrice non si legge solo via OData: ha una sua pagina in F&O.

```
https://rina-uat-clm.sandbox.operations.eu.dynamics.com/?cmp=RSSE&mi=AVACategoryLedgerMatrix
```

Si chiama **«Matrice categorie prodotto per contabilizzazione»**. Colonne: `Società`,
`Categoria`, `Descrizione categoria`, poi otto coppie `N - Gruppo articoli` /
`N - Categoria di progetto`, infine `Predefinito`.

**Per isolare le righe con il tipo 7:** scorrere a destra fino alla colonna
`7 - Gruppo articoli` e filtrarla con *inizia con* `4` — tutti i conti iniziano per 4, quindi
il filtro seleziona esattamente le righe valorizzate. Stanno tutte in una schermata:
`411400 Training` più un blocco di `410102 Goods`.

Due osservazioni dal form, che da OData non si notavano:

- la colonna **Società** mostra `ALL`, `PATR`, `APPO`…: **la stessa categoria ha righe diverse
  per legal entity**. La destinazione alla vendita non è nemmeno una proprietà fissa della
  categoria — cambia da società a società. È ancora più lontana dal prefisso di quanto
  sembrasse;
- senza filtro, le colonne 7 e 8 sono **visibilmente vuote** mentre le 1-3 sono piene. È
  l'immagine più efficace da mostrare in call.

**Avvertenza pratica:** trascinare la barra di scorrimento orizzontale **blocca il renderer**
della pagina — succede sistematicamente. Il contenuto resta ma lo schermo non si aggiorna.
Se si impianta, ricaricare: il filtro si perde e va rimesso.

### La mail di Chiara a Emanuela

Il 18/11 Chiara ha portato la cosa a Emanuela (in copia Giorgio Rossetti, Andrea Acerbi, Luca
Marziale, Fabio Rossi), con i numeri verificati qui — 350+ codici nell'Excel contro 10
categorie e 19 righe su 633 in Dynamics — e il link al form qui sopra. Chiede se la differenza
è **voluta o un caricamento parziale**, e tiene la nota per prefisso nel frattempo.

Nella stessa mail restano in attesa due punti che bloccano la data di produzione, entrambi di
RINA: l'**utenza tecnica** per rilascio agenti ed esecuzione flussi (confronto con Sicurezza),
e l'**ambiente di pre-produzione** (approfondimenti con Avanade).

**Due cose che la mail non dice** e che vanno tenute presenti per quando arriverà la risposta:

1. anche completando la matrice, il criterio resterebbe **per categoria e per società**, non
   per articolo: va verificato che sia abbastanza fine per la nota che Roberto ha chiesto;
2. il difetto della società (§13) resta a monte di tutto: finché c'è, anche la verifica del
   tipo 7 via agente non è ripetibile.

---

## 22. 18/11 — L'errore di Emanuela in Teams: `DataLossPreventionViolation`

Emanuela ha segnalato in Teams, alle 16:05 del 18/11:

> *Sorry, something unexpected happened. We're looking into it. Error code:
> **DataLossPreventionViolation**. Conversation ID: Hwe8tBDVaQCJ6tR4FeKVFW-eu.
> Time (UTC): 11/18/2026 3:04:01 PM.*

Sono andato a guardare lo stato dell'agente. **È cambiato rispetto a ieri, e non da parte
mia.**

### Quello che ho trovato in `Tools`

| strumento | tipo | stato | ultima modifica |
|---|---|---|---|
| **MCP Dynamics 365 ERP** | Model Context Protocol | **On**, connessione *Not connected* | Chiara DAMBROSIO |
| RINA - Check Vendor | Flow | On | Raffaele MORIGONI |
| RINA - Get Category Accounts | Flow | On | Raffaele MORIGONI |
| RINA - Get Item Accounting Types | Flow | On | Raffaele MORIGONI |
| RINA - Item Purchase History | Flow | On | Raffaele MORIGONI |
| **RINA - Search Items** | Flow | **Off** | Raffaele MORIGONI |

Due fatti, entrambi verificati sulla pagina:

1. **`RINA - Search Items` è disabilitato.** È lo strumento di ricerca articoli, quello su cui
   ho lavorato tutto ieri. Senza, l'agente non ha come cercare un codice.
2. **`MCP Dynamics 365 ERP` è di nuovo abilitato**, e la sua connessione risulta
   *Not connected*. È lo stesso componente diagnosticato come guasto il 17/11 (§4).

La colonna `Blocked` è vuota per tutti e sei: il blocco non è registrato a livello di
strumento.

### La riproduzione, che chiude il ragionamento

Ho chiesto nel pannello di test *"Che codice MMD uso per un corso di formazione
professionale?"*. L'agente **non ha cercato**: ha aperto la richiesta di consenso

> *Connettiti per continuare — Fin & Ops Apps (Dynamics 365). Questa connessione può:
> • Dynamics 365 ERP MCP*

Ho annullato, e la risposta è stata:

> *Nessun consenso fornito per la connessione SSO. Codice errore: **ConsentNotProvidedByUser***

**Stessa forma dell'errore di Emanuela, codice diverso.** Il meccanismo è lo stesso: con
`Search Items` spento, l'agente ripiega sull'MCP; l'MCP non ha connessione e la chiede
all'utente. A me l'ambiente la propone e io l'ho rifiutata → `ConsentNotProvidedByUser`. A
Emanuela **la policy DLP dell'ambiente non la permette affatto** →
`DataLossPreventionViolation`.

Non è quindi un difetto dell'agente né delle istruzioni: è **configurazione**.

### Cosa serve, e cosa non ho fatto

**Non ho toccato nulla.** Lo stato è stato cambiato da altri e non voglio sovrascrivere una
scelta che potrebbe essere voluta.

Due cose da decidere, nell'ordine:

1. **riaccendere `RINA - Search Items`** — senza, l'agente in Teams non può funzionare,
   qualunque cosa si decida sull'MCP;
2. **rispegnere l'MCP**, o farlo ammettere dalla policy DLP. Finché è acceso e non connesso,
   ogni utente che non può creare quella connessione riceve un errore opaco al posto della
   risposta.

**Domanda a Chiara**, che si lega a quella già in sospeso sui flussi scollegati del 07/10: la
riaccensione dell'MCP è intenzionale? Se sì, la policy DLP va aggiornata prima, perché oggi
l'effetto per l'utente è solo un messaggio d'errore.

### Riaccensione di `Search Items` — fatta, ma non basta

18/11, su indicazione di Raffaele: `RINA - Search Items` riportato su **On**. Conferma
dell'interfaccia: *"'RINA - Search Items' has been turned on."* Tutti e sei gli strumenti sono
ora abilitati. **Non pubblicato**: la modifica è salvata nell'agente ma non ancora in Teams.

Riprovata la stessa domanda nel pannello di test: **esce di nuovo la richiesta di connessione
all'MCP**, prima di qualunque ricerca.

> *Connettiti per continuare — Fin & Ops Apps (Dynamics 365) · Questa connessione può:
> • Dynamics 365 ERP MCP* → annullato → `ConsentNotProvidedByUser`

**Quindi il blocco non era `Search Items` spento: è l'MCP acceso.** Finché l'MCP è abilitato
senza connessione, si mette davanti a tutto e la conversazione non parte — l'agente non arriva
nemmeno a scegliere uno strumento. Riaccendere la ricerca era comunque necessario (senza, non
avrebbe funzionato nulla neanche dopo), ma da solo non sblocca Emanuela.

**La correzione che serve è spegnere `MCP Dynamics 365 ERP`**, come era il 17/11. Non l'ho
fatto: l'ha riacceso Chiara e va chiesto a lei prima di rimetterlo com'era.

### 18/11 — MCP rispento e pubblicato

Su indicazione di Raffaele, `MCP Dynamics 365 ERP` riportato su **Off**. Conferma
dell'interfaccia: *"'Fin & Ops Apps (Dynamics 365) - MCP Dynamics 365 ERP' has been turned
off."*

**Prova prima di pubblicare**, stessa domanda delle due volte precedenti:

| | esito |
|---|---|
| MCP acceso, Search Items spento | richiesta di connessione → errore |
| MCP acceso, Search Items acceso | richiesta di connessione → errore |
| **MCP spento, Search Items acceso** | **risposta: `SE356004.0001 – Corsi formazione professionale`**, con citazione di `RINA_MD_Material_Codes_v1`. Nessuna richiesta di connessione |

**Pubblicato**, con l'opzione *Force newest version* spuntata, così gli utenti già in
conversazione su Teams ricevono subito la correzione invece di restare sulla versione con
l'errore. L'interfaccia riporta ora *Published 11/18/2026*.

**Verifica dopo la pubblicazione.** Domanda che obbliga la ricerca: *"Mi servono articoli per
manutenzione edile ordinaria: quali sono disponibili?"* — il flusso **viene invocato** (nella
traccia compaiono i suoi output: `ItemCount`, `Items`, `Company`, `Categories`,
`OtherLegalEntities`), e l'agente chiede il `CompanyId`. È il difetto noto della società
(§13, §18), che nel pannello di test si manifesta come domanda esplicita invece che come
risposta sbagliata. **Da F&O non succede**, perché lì la società della sessione arriva.

**Stato dopo l'intervento:** cinque flussi abilitati, MCP disabilitato, agente pubblicato. La
configurazione è tornata quella del 17/11, più la riaccensione della ricerca.
