# Call del 19/11, 9:30 — utenza tecnica

Emanuela spiega le motivazioni e chiede il nostro ok a procedere. Foglio da leggere cinque
minuti prima.

---

## In una frase

**Oggi l'agente gira con le credenziali di chi l'ha pubblicato.** Finché siamo in UAT è un
fastidio; in produzione è un punto di rottura, perché lega un servizio aziendale alla persona
che ha premuto Publish.

---

## Perché serve: tre ragioni concrete, tutte verificate

**1. Lo dice la piattaforma, non noi.** La schermata di pubblicazione di Copilot Studio
riporta testualmente:

> *Your agent runs tools that use the author's credentials. Anyone you share with can use the
> original author's credentials to access information or complete a task.*

Oggi quell'autore è una persona fisica. Se quella persona cambia password, perde la licenza o
lascia il progetto, **l'agente si ferma per tutti**.

**2. L'abbiamo già visto rompersi, oggi.** L'errore `DataLossPreventionViolation` di Emanuela
nasce proprio da una connessione legata a un utente: l'agente ha provato ad aprirla a nome di
chi stava chattando, e la policy dell'ambiente non l'ha permesso. Con un'identità di servizio
correttamente abilitata quel passaggio non esiste.

**3. Tracciabilità.** Oggi le letture su F&O risultano fatte a nome della persona. Con
un'utenza dedicata si distingue ciò che fa l'agente da ciò che fa un utente — che è anche
quello che chiederà Sicurezza.

---

## Il punto da sollevare, che vale più degli altri

**L'utenza tecnica da sola può peggiorare il difetto della società, non risolverlo.**

Oggi il flusso di ricerca, quando non riceve la società della sessione, ripiega sulla
**società predefinita dell'utente collegato**. È la causa del difetto aperto: in RSSE l'agente
dichiara "da richiedere" articoli che sono rilasciati.

Se domani tutte le chiamate girassero con l'utenza tecnica, quel ripiego userebbe **la società
predefinita dell'utenza tecnica — una sola, uguale per tutti gli utenti dell'azienda.** Oggi
sbaglia per chi non è su RSPA; dopo sbaglierebbe allo stesso modo per chiunque.

**Quindi l'ordine conta:** prima si fa arrivare al flusso la società della sessione, poi si
passa all'utenza tecnica. Invertendo, il difetto si fossilizza e diventa più difficile da
vedere, perché sarà identico per tutti.

Non è un'obiezione all'utenza tecnica: è una condizione sulla sequenza.

---

## Cosa deve saper fare l'utenza, se ci chiedono i requisiti

- **leggere in F&O** `ReleasedProductsV2`, `ProductsV2`, le categorie e la matrice di
  contabilizzazione **in tutte le legal entity** (`cross-company`), non in una sola;
- **sola lettura**: in wave 1 l'agente non crea e non cancella nulla. Se il ruolo assegnato
  può scrivere, chiediamo di restringerlo;
- **licenza** adeguata per Power Automate e Copilot Studio, altrimenti i flussi non partono;
- **non soggetta a MFA interattivo né a scadenza password**, o le connessioni si romperanno da
  sole a intervalli regolari;
- **ammessa dalla policy DLP** per il connettore Fin & Ops: è il punto che oggi ha bloccato
  Emanuela.

---

## Domande da fare

1. **È un account utente o un'identità applicativa (service principal)?** Cambia tutto: il
   secondo non ha password da far scadere.
2. **Chi detiene le credenziali**, e come le otteniamo per configurare le connessioni senza
   che girino per mail o chat?
3. **Quali ruoli F&O** avrà, e su quali legal entity?
4. **Sarà anche proprietaria degli agenti**, o solo delle connessioni? Chi potrà pubblicare?
5. **Come si passa da UAT a produzione** con quell'utenza: la rifacciamo da zero in produzione
   o si esporta la soluzione?
6. **Il DLP cambia** con l'utenza tecnica, o la policy resta quella che oggi blocca gli
   utenti?

---

## Cosa non accettare senza dirlo

- un'utenza **con permessi di scrittura** in F&O "per comodità";
- un'utenza **limitata a una sola legal entity**: non funzionerebbe per nessuno degli altri;
- una data di rilascio fissata prima che il difetto della società sia chiuso. L'utenza tecnica
  non lo risolve.

---

## Se chiedono "quindi quando andiamo in produzione"

Nessuna data. Mancano: il difetto della società, l'utenza tecnica, l'ambiente di
pre-produzione, la decisione sul criterio PS/SE e quella sulle società senza catalogo. I
primi due sono tecnici e si chiudono; gli ultimi due sono decisioni loro.
