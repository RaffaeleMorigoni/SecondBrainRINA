# Item Purchase History — perche' non restituisce mai dati

**Data**: 07/12/2026
**Ambiente**: `rina-uat-clm` (UAT)
**Flusso**: `Item Purchase History` — `25dfc123-bac1-f111-aaaf-7ced8d12eeda`
**Agente**: Procurement & MMD Assistant — `dfd051a3-a19f-f111-b8dc-7ced8d12eeda`

Il flusso non e' piu' lento: le due run del 07/12 alle 14:52 sono durate **2 e 13 secondi**, entrambe `Succeeded` (il 07/12 alle 10:10 una run era durata 15m41s). Ma le domande che ne dipendono — 33, 45, 46, 47 della batteria da 50 — continuano a ricevere "non risultano dati verificati".

Ho aperto le due run, letto la definizione del flusso e interrogato direttamente OData di F&O. Le cause sono **tre, indipendenti**. La prima da sola basta a rendere il flusso incapace di rispondere.

---

## Causa 1 — In UAT nessun articolo ammesso ha storico ordini

L'azione `Verifica natura` non controlla se l'articolo esiste: controlla se e' di natura **`Hybrid`**.

```
table:   ProductsV2
$filter: AVY0587_PurchaseNature eq Microsoft.Dynamics.DataEntities.AVYCR11352_ItemPurchaseNature'Hybrid'
         and ProductNumber eq '<ItemNumber>'
$top:    1
```

Se la verifica non trova nulla, il filtro successivo usa una sentinella:

```
$filter: dataAreaId eq '<societa>' and ItemNumber eq 'ZZNONEZZ'
```

Ho confrontato i due insiemi via OData sulla sessione F&O:

| insieme | numerosita' |
|---|---|
| Articoli di natura `Hybrid` in UAT | **606** |
| Articoli distinti presenti su righe d'ordine d'acquisto (campione 5.000 righe, cross-company) | **137** |
| **Intersezione** | **0** |

I 137 articoli con storico sono tutti della codifica legacy (`Np…`, `ptec.…`, `pvar.…`, `pexp.…`). I 606 `Hybrid` sono tutti della nuova codifica (`PS…`, `MA…`, `SE…`, `EX…`).

**I due insiemi non si toccano. In UAT, allo stato attuale, `Item Purchase History` non puo' restituire nulla, per costruzione** — nemmeno correggendo tutto il resto.

Serve un dato di prova: almeno un ordine d'acquisto su un articolo `Hybrid`.

---

## Causa 2 — Il flusso usa la societa' sbagliata

Il filtro degli ordini costruisce `dataAreaId` cosi':

```
toLower(string(first(outputs('Lista_societa')?['body/value'])?['Company']))
```

`Lista societa` legge la tabella utenti con `$filter UserID eq '<utente>'` e ne prende il campo `Company`, che e' la **societa' predefinita dell'utente**, non quella della sessione F&O in corso.

Prova dalla run delle 14:52:15:

- Sessione F&O di Chiara: `?cmp=rsse`
- `Lista societa` → `value.0.Company = RSPA`
- filtro eseguito: `dataAreaId eq 'rspa' and ItemNumber eq 'MA101021.0001'`
- esito: HTTP 200, **zero righe**

Non e' un dettaglio: in UAT RSSE ha 3.783 righe d'ordine nel campione, RSPA solo 365. L'utente guarda una societa' e il flusso ne interroga un'altra.

**La correzione e' gia' scritta nell'altro flusso.** `Search Items` ha quattro parametri di trigger:

| parametro | descrizione |
|---|---|
| Keywords | Item code, or up to 4 single keywords… |
| UserEmail | Email (UPN) of the user who is chatting… |
| **CompanyId** | **Legal entity (dataAreaId) of the F&O session the user is currently in** |
| UserLanguage | Code of the language the user actually wrote their own message in |

`Item Purchase History` ne ha solo due: `ItemNumber` e `UserEmail`. Basta allinearlo: aggiungere `CompanyId` al trigger e usarlo al posto di `Lista societa`. Si eliminano anche due chiamate OData dal percorso critico (`Lista utente` e `Lista societa`).

---

## Causa 3 — La sentinella e' muta, e l'agente inventa i codici

Quando `Verifica natura` non trova l'articolo, il flusso non si ferma: esegue comunque la query con `ItemNumber eq 'ZZNONEZZ'`, che per definizione non trova nulla. All'agente arriva una lista vuota, identica a quella di un articolo reale senza ordini. L'agente non puo' distinguere i due casi e risponde sempre "non risultano dati verificati".

E' quello che e' successo nella run delle **14:52:42, durata 2 secondi**: il trigger ha ricevuto

```
ItemNumber = Npassi111
UserEmail  = C_110910@rina.org
```

`Npassi111` **non esiste**. Esiste `Npasso111`, che ha 7 righe d'ordine in RSSE. L'agente ha storpiato il codice — verosimilmente modellandolo sul placeholder `Npcons111` che compare nella descrizione del parametro del trigger (`F&O released product number of one requisition line, e.g. Npcons111`).

Due conseguenze distinte:

- il flusso dovrebbe restituire un esito esplicito (`articolo inesistente` / `natura non ammessa` / `nessun ordine`) invece di una lista vuota indistinguibile;
- l'agente dovrebbe risolvere il codice con `Search Items` prima di chiamare lo storico, e mai passare un codice non verificato. Conviene anche togliere l'esempio dalla descrizione del parametro, o marcarlo chiaramente come tale.

---

## Interventi proposti, in ordine

1. **Creare in UAT almeno un ordine d'acquisto su un articolo `Hybrid`** (per esempio `PS101002.0002`), nella societa' di test. Senza questo nessuna correzione e' verificabile.
2. **Aggiungere `CompanyId` al trigger** di `Item Purchase History` e usarlo nel filtro al posto di `Lista societa`; rimuovere `Lista utente` e `Lista societa`. Allinea il flusso a `Search Items` e accorcia il percorso critico.
3. **Rendere esplicito l'esito negativo**: distinguere "articolo inesistente", "natura non ammessa" e "nessun ordine", e restituirlo all'agente.
4. **Istruire l'agente** a risolvere sempre il codice con `Search Items` prima di chiamare lo storico; correggere la descrizione del parametro `ItemNumber`.

Nessuna modifica e' stata applicata: il flusso e' stato solo letto.

---

## Nota a margine

`Search Items` ha gia' il parametro `UserLanguage` con la descrizione giusta. Il difetto della lingua (domande 22 e 29 risposte in inglese) non e' quindi un buco di progetto: il parametro esiste e va capito perche' non produce l'effetto atteso.

---

## Dato di prova creato — e la prova end-to-end del difetto

**07/12/2026, sessione di Chiara (`C_110910@rina.org`), societa' RSSE.**

Ordine d'acquisto creato in UAT:

| campo | valore |
|---|---|
| Ordine | **RSSEPO24020137** |
| Societa' | **RSSE** |
| Fornitore | SUP000027050 — ALD AUTOMOTIVE ITALIA SRL |
| Progetto | 0002077 — test1 |
| Riga 1 — articolo | **MA101001.0001** (natura `Hybrid`) — Fornitura materiale cancelleria |
| Quantita' / prezzo | 25 × 12,50 EUR = **312,50 EUR** |
| Data di consegna richiesta | 22/12/2026 |
| Stato | Open order / Approved — riga `Backorder` |

E' il primo ordine su un articolo `Hybrid` dell'ambiente: sblocca la causa 1.

Subito dopo, stessa sessione, ho chiesto all'agente:

> **Quali ordini di acquisto ci sono per l'articolo MA101001.0001?**

Risposta dell'agente:

> "Per l'articolo MA101001.0001 - Fornitura materiale cancelleria **non risultano ordini di acquisto precedenti nella societa' RSSE**."

La run corrispondente (`08584049449505862916838683736CU20`) ha eseguito:

```
$filter: dataAreaId eq 'rspa' and ItemNumber eq 'MA101001.0001'
```

**L'agente dichiara RSSE e interroga RSPA.** La risposta non e' solo vuota: e' falsa e porta con se' il nome della societa' sbagliata, quindi l'utente non ha alcun modo di accorgersene. Questo e' il controllo negativo della causa 2, ora riproducibile in un passaggio.

Dopo l'aggiunta di `CompanyId` al trigger, la stessa domanda deve restituire l'ordine RSSEPO24020137 con 25 pezzi a 12,50 EUR.

**Da ripulire a fine collaudo**: ordine `RSSEPO24020137` in RSSE.

---

## Correzione applicata — 09/12/2026

Backup della definizione originale (trigger + scope, 12 azioni) in
`plans/backup/20261209_item_purchase_history_PRE-FIX.json`, catturato dal Code view prima di toccare il flusso.

### Cosa e' stato cambiato nel flusso `Item Purchase History`

1. **Nuovo parametro di trigger `CompanyId`** (chiave interna `text_2`, obbligatorio),
   descrizione allineata a quella di `Search Items`:
   *"Legal entity (dataAreaId) of the F&O session the user is currently in. Filled automatically by the agent, never ask the user."*

2. **Tre filtri** passano dalla societa' di default dell'utente alla societa' della sessione.
   In `Lista righe ordine`, `Lista testate` e `Lista fornitori`:

   ```
   -  toLower(string(first(outputs('Lista_societa')?['body/value'])?['Company']))
   +  toLower(trim(triggerBody()?['text_2']))
   ```

   Nota emersa in corso d'opera: i filtri da correggere erano **tre**, non uno.
   `Lista testate` e `Lista fornitori` leggevano la stessa societa' sbagliata; con il solo
   `Lista righe ordine` corretto l'agente avrebbe trovato le righe ma non testate e fornitori.

3. **Sentinella `status` della Response** riallineata: non controlla piu' `Lista_societa`
   ma il parametro di trigger, e il messaggio diventa `COMPANY_NOT_PROVIDED` invece di
   `USER_NOT_RESOLVED`.

`Lista utente` e `Lista societa` **restano nel flusso** ma non alimentano piu' nessun filtro.
Toglierle e' un intervento separato: due chiamate OData in meno sul percorso critico.

Flow checker: 0 errori, 0 warning. Flusso salvato e **pubblicato**.

### Cosa e' stato cambiato in Copilot Studio

Nel tool `RINA - Item Purchase History` il nuovo input `CompanyId` e' stato impostato su
**Custom value → `Global.CompanyId`**, esattamente come fa `Search Items`.
Tool salvato, agente **ripubblicato** (09/12/2026).

### Verifica di regressione — DA FARE

La prova non e' ancora stata eseguita: ricaricando F&O la sessione e' scaduta e si e' fermata
sul selettore account, quindi serve il login manuale.

Test: in F&O, sessione **RSSE**, chiedere all'agente
*"Quali ordini di acquisto ci sono per l'articolo MA101001.0001?"*

Atteso: l'ordine **RSSEPO24020137**, 25 pz a 12,50 EUR, fornitore ALD AUTOMOTIVE ITALIA SRL.
Prima della correzione la stessa domanda rispondeva *"non risultano ordini... nella societa' RSSE"*
mentre interrogava `rspa`.

---

## Seconda sessione di correzione — 09/12/2026 (pomeriggio)

La prova di regressione da F&O ha fatto emergere **altri tre difetti**, tutti a valle del primo.
Vanno letti in sequenza: ognuno nascondeva il successivo.

### Difetto 2 — il connettore non esce dalla societa' della connessione

Con `CompanyId = RSSE` passato correttamente, il flusso girava ma **restituiva zero righe**.
Verificato con due chiamate OData sulla sessione F&O, stesso filtro:

```
dataAreaId eq 'rsse' and ItemNumber eq 'MA101001.0001'
  senza cross-company -> 0 righe
  con   cross-company -> 1 riga: RSSEPO24020137, 25 pz
```

Il connettore Fin & Ops, senza `cross-company`, resta dentro la societa' di default
dell'utente della connessione. Filtrare una societa' diversa non basta: non la vede.

**Correzione**: parametro avanzato `Cross Company = Yes` su `Lista righe ordine`,
`Lista testate` e `Lista fornitori`. `Verifica natura` (ProductsV2) non lo richiede:
e' un'entita' globale senza `dataAreaId`.

### Difetto 3 — `FlowActionBadRequest` dal canale F&O

Dal pannello Copilot di F&O ogni domanda falliva con `FlowActionBadRequest` e **nessuna run**
nello storico: la chiamata veniva rifiutata prima di arrivare al flusso.

Causa: `Global.CompanyId` **non viene mai valorizzata nel canale F&O**. Il topic `Agent Inputs`
la chiede all'utente solo se e' vuota, ma in F&O non scatta. Siccome `CompanyId` era
obbligatorio nel trigger, il parametro assente faceva 400.

**Correzione**: sul trigger, `CompanyId` -> *Make the field optional*
(`text_2` rimosso dall'array `required`). Agente ripubblicato.

### Difetto 4 — `trim(null)`

Reso opzionale il parametro, la chiamata passava ma il flusso falliva con
`InvalidTemplate: The provided parameters for template language function 'trim' are not valid`:
`trim(triggerBody()?['text_2'])` su valore nullo.

**Correzione**, sui tre filtri:

```
-  toLower(trim(triggerBody()?['text_2']))
+  toLower(trim(coalesce(triggerBody()?['text_2'],'')))
```

> Nota operativa: nel designer nuovo il pulsante **Update** dell'editor di espressioni
> **silenziosamente non applica** la modifica, a intermittenza. Succede spesso.
> Dopo ogni Update va riletto il Code view dell'azione: due dei tre filtri erano tornati
> all'espressione vecchia e il bug sembrava non risolto.

### Esito della prova di regressione

In F&O, sessione RSSE, utente Chiara, domanda
*"Quali ordini di acquisto ci sono per l'articolo MA101001.0001?"* — risposta dell'agente:

> MMD | Non riesco a leggere lo storico degli ordini di acquisto per MA101001.0001 perche'
> l'entita' legale della sessione non e' stata acquisita correttamente. Lo storico deve quindi
> essere verificato prima di poter indicare ordini, fornitori e prezzi.

**Il comportamento pericoloso e' chiuso.** Prima l'agente rispondeva con sicurezza
*"non risultano ordini"* interrogando la societa' sbagliata; ora dichiara di non poter leggere.
La sentinella `COMPANY_NOT_PROVIDED` funziona end-to-end.

**Il difetto di fondo resta aperto**: F&O non passa la societa' della sessione all'agente.
E' esattamente il perimetro del ticket Microsoft (`20261203_ticket_microsoft.md`): non esiste
una variabile supportata che porti `dataAreaId` della sessione dentro Copilot Studio.

### Prova che la catena funziona quando la societa' arriva — ESEGUITA

Run `08584047937293751255530610865CU17`, 09/12/2026 11:45, **Test succeeded**, 47 secondi,
tutte e 12 le azioni verdi. Lanciata dal pannello Test del flusso passando i parametri a mano:
`ItemNumber = MA101001.0001`, `UserEmail = C_110910@rina.org`, `CompanyId = RSSE`.

Dato restituito:

| campo | valore |
|---|---|
| Ordine | RSSEPO24020137 |
| Quantita' | 25 pz |
| Prezzo unitario | 12,50 EUR |
| Importo riga | 312,50 EUR |
| Fornitore | SUP000027050 — ALD AUTOMOTIVE ITALIA SRL |

Coincide con il risultato atteso. **La catena dati e' corretta.** Quando la societa' arriva,
il flusso legge il dato giusto nella societa' giusta.

### Prova precedente (superata)

Run `08584047980470129611539276482CU08` (09/12/2026 10:34), lanciata dal pannello di test di
Copilot Studio indicando a mano `RSSE`: trigger con `CompanyId = RSSE`, filtro
`dataAreaId eq 'rsse' and ItemNumber eq 'MA1...'`, statusCode 200, tutte le azioni verdi.
Quella run e' pero' **precedente** a `cross-company` e infatti tornava zero righe.
Va rifatta ora per chiudere la verifica sul dato.

### Prossimi passi

- Decidere il ripiego per il go-live: far chiedere la societa' all'utente anche nel canale F&O
  (il topic `Agent Inputs` oggi non scatta li'), oppure attendere la risposta Microsoft.
- Riscrivere `20261203_ticket_microsoft.md` sul perimetro corretto.
