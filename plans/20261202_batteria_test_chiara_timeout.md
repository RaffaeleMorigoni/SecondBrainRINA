# Batteria di test con l'utenza di Chiara — 02/12/2026

Sessione F&O autenticata come **C_110910 (Chiara DAMBROSIO)**, societa' **RSPA**,
pannello Copilot nativo di F&O. Ruoli allineati a quelli di RM018 il 01/12.
Prima parte alle 11:55–12:05, seconda alle 12:28–12:32 dopo una disconnessione
dell'estensione del browser.

## Esiti

| # | Domanda | Risposta dell'agente | Run del flusso |
|---|---|---|---|
| 1 | "Quali sono i conti contabili della categoria Carbon Credit?" | ~2 min di attesa, poi **`FlowActionTimedOut`** (11:59 UTC) | `Get Category Accounts`: **nessuna run del 2/12** (l'ultima e' del 1/12, 18:22). Nello stesso minuto va in timeout una run di `Search Items` |
| 2 | "Cercami l'articolo SE707501.0002" | **`FlowActionBadGateway`** (12:01 UTC) | `Search Items`: 11:57 `TimedOut` (2 min) e 12:00 `Failed` (39s) |
| 3 | "Verifica se Enel e' censito come fornitore" | *"MMD \| Mi serve il codice account fornitore di Enel in F&O, nel formato SUP000000014, per verificarne la registrazione."* | nessuna, corretto cosi' |
| 4 | "Il fornitore SUP000024191 e' attivo e utilizzabile per un acquisto?" | **`FlowActionBadGateway`** (11:32 UTC) | `Check Vendor`: 12:30, 28s, **Failed** |
| 5 | `SUP000024191` **da solo**, come risposta al test 3 | *"Working on it…"* poi **`FlowActionBadGateway`** (11:30 UTC) | `Check Vendor`: 12:31, 22s, **Failed** |

## Le due buone notizie

**Il test 3 e' riuscito.** La descrizione corretta ieri funziona: davanti a un fornitore
nominato per nome l'agente non dichiara piu' di non poter verificare, **chiede il codice
conto** e lo chiede **in italiano**, col formato d'esempio. Era esattamente il
comportamento voluto.

**Il test 5 non ha ripetuto il difetto.** Ieri il codice conto dato da solo al secondo
turno non faceva partire il tool; oggi lo ha fatto partire. Non lo do per risolto — e'
un comportamento dell'orchestratore, non una configurazione che ho cambiato — ma su
questa prova non si e' manifestato.

## I timeout non sono un problema nuovo

Era il dubbio aperto di stamattina, ed e' chiuso. Le due run lo dicono per esteso:

- **Run `Failed` delle 12:00** su `Search Items`:
  *"Action 'Lista_prodotti_2' failed: An error has occurred. **User is not authorized to
  read view EcoResProductV2Entity**. Request denied."* Tutte e quattro le azioni
  `Lista prodotti` sono `Forbidden`, ciascuna 28–38 secondi.
- **Run `TimedOut` delle 11:57**, stesso flusso:
  *"Your flow timed out. **Flows running in Express mode must complete within 2
  minutes.**"* `Lista prodotti 4` ha impiegato **1 minuto e 28 secondi** per tornare
  `Forbidden`.
- **Run `Failed` delle 12:31** su `Check Vendor`:
  *"Action 'Lista_utente' failed: ... **User is not authorized to read view
  DirPersonUserEntity**."*

E' sempre e solo **il privilegio di lettura che manca**. Cambia il tempo che il rifiuto
impiega ad arrivare: ieri pochi millisecondi, oggi da 28 secondi a un minuto e mezzo.
Quando quattro chiamate negate in parallelo superano insieme i **2 minuti** del limite
Express, il flusso viene troncato e l'agente riceve `FlowActionTimedOut` invece di
`FlowActionBadGateway`. Due messaggi d'errore diversi, **una sola causa**.

Questo rende il difetto anche piu' sgradevole da vedere per un utente: due minuti di
*"Working on it…"* prima di un errore, invece di venti secondi.

## Un punto che resta aperto

Il test 1 chiedeva i conti contabili di una categoria, ma `Get Category Accounts`
**non ha nessuna esecuzione del 2 dicembre**, mentre nello stesso minuto va in timeout
una run di `Search Items`. L'ipotesi naturale e' che l'orchestratore abbia instradato
quella domanda sul tool sbagliato — sarebbe un'altra forma del problema di instradamento
gia' documentato il 29/11. **Non lo dimostro**: il body del trigger direbbe da dove e'
arrivata la chiamata, ma con l'utenza di Chiara gli input delle run non sono leggibili
(*"No inputs"*). Va riprovato con l'utenza amministrativa.

## Conclusione

Rispetto a ieri non cambia niente di sostanziale: **con un'utenza non amministrativa
quattro funzioni su sei restano inutilizzabili, e la causa e' una sola**, il privilegio
di lettura su `DirPersonUserEntity`, `EcoResProductV2Entity` e le altre viste
dell'elenco gia' mandato a Emanuela. Le due correzioni di ieri sulla descrizione di
`Check Vendor` hanno invece retto alla prova.

---

# Ripetizione del test 1 con l'utenza amministrativa — 02/12/2026, 12:40–12:50

Rifatto il solo test 1 con `C_110912@rina.org` (societa' RSPA), per sciogliere il dubbio
sull'instradamento. Ha richiesto un nuovo accesso: il logout di Chiara aveva tolto anche
la sessione amministrativa.

## 1. Prima risposta: l'agente chiede di connettersi

Alla domanda *"Quali sono i conti contabili della categoria Carbon Credit?"* l'agente non
ha invocato niente e ha risposto:

> Prima devi connetterti. A quel punto potro' trovare le informazioni per te. **Apri
> gestione connessione** per verificare le tue credenziali. Non appena la connessione e'
> pronta, riprova la richiesta.

con i pulsanti *Riprova* / *Annulla*. E' il comportamento introdotto dal passaggio della
connessione a **`Provided by run-only user`** il 27/11: ogni utente deve autorizzare la
propria connessione, **l'amministratore compreso**.

La pagina *Manage your connections* di `C_110912@rina.org` mostra pero' tutte le
connessioni **Connected**, tranne una: **`RINA - Create RDA Draft` = `Stale`**. Quindi
una singola connessione scaduta, su un tool **che non c'entra con la domanda**, e'
bastata a bloccare la risposta. Non l'ho rinnovata: rinnovarla significa concedere di
nuovo il consenso, e non e' un'operazione da fare senza dirlo.

## 2. Seconda risposta: il flusso giusto parte, e parte trenta volte

Dopo *Riprova* la conversazione si e' azzerata; ho riproposto la stessa domanda. Esito:

- `RINA - Get Category Accounts` e' stato invocato **almeno 30 volte in tre minuti**
  (12:46–12:49), **tutte `Succeeded`**, ciascuna fra 691 ms e 6 secondi.
- Il pannello Copilot e' rimasto su **"Operazione in corso…"** per tutto il tempo, senza
  mai produrre una risposta.
- Le invocazioni si sono fermate solo quando ho **chiuso il pannello**.

## 3. Cosa ne esce

**L'ipotesi dell'instradamento sbagliato e' smentita.** Il tool giusto viene scelto, il
flusso giusto parte e risponde correttamente. Il problema e' a valle: **l'agente non
chiude la risposta e ritenta in ciclo**. E' lo stesso difetto documentato il 29/11 sui
tool raggiunti attraverso *RDA Creation Assistant* (allora quattro invocazioni in un
minuto), qui in forma molto piu' marcata.

Questo rilegge anche il `FlowActionTimedOut` di stamattina con l'utenza di Chiara: non
era un instradamento sbagliato ne' un problema nuovo, era **lo stesso ciclo** in cui ogni
tentativo, mancando il privilegio, impiegava decine di secondi a fallire. Che
`Get Category Accounts` non registrasse alcuna run si spiega con il fatto che la sessione
di Chiara non era mai arrivata a invocarlo: la richiesta si fermava prima, come oggi si
e' fermata sulla connessione.

**Quindi i difetti aperti sono due, distinti e indipendenti:**

| Difetto | Chi colpisce | Stato |
|---|---|---|
| Privilegi di lettura mancanti sulle viste F&O | ogni utenza non amministrativa | elenco gia' mandato a Emanuela |
| L'agente non chiude la risposta e ricicla le invocazioni | **anche l'amministratore** | aperto, nessuna causa individuata |

Il secondo e' il piu' serio dei due, perche' **non si risolve con i privilegi**: oggi
l'ho visto con un'utenza che legge tutto e con un flusso che risponde in meno di un
secondo. Va portato a RINA come problema a se'.

Una nota pratica che vale per tutti: **una connessione `Stale` su un tool qualsiasi
blocca le risposte dell'agente**, anche per domande che quel tool non lo usano. Vale la
pena verificare lo stato delle connessioni prima di ogni sessione di prova.

---

# Confronto con lo stato del 29/11: cosa e' cambiato davvero

Le cinque date di modifica che ieri non sapevo spiegare sono tutte **mie**, e ognuna ha il
suo backup. Ricostruzione:

| Quando | Oggetto | Modifica | Stato oggi |
|---|---|---|---|
| 30/11 | `Get Category Accounts` (flusso) | espressione della societa' in `Lista matrice` + input `CompanyId` sul trigger | **in vigore**, voluta — backup `20261130_get_category_accounts_PRIMA.md` |
| 30/11 | `Get Item Accounting Types` (flusso) | filtro di `Lista matrice` con `$orderby`, non piu' `LegalEntity eq 'ALL'` fisso | **in vigore**, voluta — backup `20261130_get_item_accounting_types_PRIMA.md` |
| 30/11 | `Category Ledger Accounts` (tool del figlio) | eliminato e ricreato, perche' la scheda Inputs si era svuotata | **in vigore**, voluta — backup `20261130_tool_category_ledger_accounts_PRIMA.md` |
| 01/12 12:11 | `Get Category Accounts` (flusso) | **Express mode spento** | **annullata alle 13:01**: riacceso e verificato `Enabled`, come prima |
| 01/12 21:51 | `Check Vendor` (tool del sidecar) | descrizione, per far chiedere il codice conto | **in vigore**, e oggi **funziona** (test 3) |

**Sul flusso che oggi cicla non c'e' nessuna modifica in vigore oltre a quelle volute del
30/11**, e quelle riguardano il filtro della societa', non l'interazione con l'agente. La
sola modifica del 1/12 su quel flusso e' stata annullata lo stesso giorno, con prova di
regressione (*Test succeeded*, 29 secondi).

## Un falso indizio che ho scartato

Aprendo il tool `RINA - Get Category Accounts` del sidecar ho trovato il campo **Name
vuoto**, con l'errore *"Add a display name"* e il badge rosso su *Details*. Sembrava la
spiegazione del ciclo: un tool senza nome che l'orchestratore non sa come riferire.

**Non lo e'.** Ho controllato altri due tool del sidecar, fra cui `RINA - Check Vendor`,
che oggi **funziona correttamente** (test 3): hanno lo stesso campo vuoto e lo stesso
errore. E' come si presentano tutti i tool del sidecar, che appartiene a una soluzione
managed, non un'anomalia di questo tool. Non va usato come indizio.

## L'unica differenza materiale

Le ripubblicazioni dei flussi — due il 1/12 per Express mode, piu' quella della descrizione
di `Check Vendor` — **rimettono le connessioni Invoker su `Stale`**. L'avevo annotato io
stesso il 1/12 come effetto collaterale noto. E' quello che oggi ha fatto trovare
all'amministratore la connessione di `Create RDA Draft` scaduta, con il conseguente *"Prima
devi connetterti"*.

Spiega quello, e nient'altro: **non spiega il ciclo**.

## Conclusione del confronto

**Non ho trovato nessuna modifica di configurazione che spieghi il comportamento di oggi.**
La lista dei quindici tool e' identica riga per riga a quella del 29/11, stati On/Off
compresi; le modifiche ai flussi sono quelle volute, documentate e circoscritte.

Resta quindi in piedi quello che avevo gia' scritto il 29/11 e che oggi si conferma: **il
comportamento dell'agente non e' deterministico**. Quel giorno, fra le 10:21 e le 12:22, a
configurazione verificata identica, si era passati da "cinque tool su cinque funzionano" a
quattro regressioni su sette, loop compreso. Oggi il ciclo e' solo piu' marcato — trenta
invocazioni in tre minuti contro quattro in un minuto.

**Non ho una causa.** Quello che posso dire con le prove in mano e' che non sta in una
impostazione che abbiamo cambiato noi, e che questo difetto va portato a RINA come tale:
un agente che invoca lo stesso flusso in ciclo senza mai chiudere la risposta, su
un'utenza che ha tutti i privilegi e con un flusso che risponde in meno di un secondo.
