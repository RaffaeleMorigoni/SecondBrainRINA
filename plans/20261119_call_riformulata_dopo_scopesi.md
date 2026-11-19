# Call del 19/11 — riformulata dopo la risposta di Scopesi

**Cosa e' cambiato.** Scopesi: *"il meeting e' per approfondire l'attuale connessione e le
azioni che questa compie su dynamics, al fine di capire se c'e' la possibilita' di non usare
l'utenza tecnica, che sicurezza ha attualmente bocciato in seconda istanza."*

Due fatti nuovi: **Sicurezza ha bocciato l'utenza tecnica, due volte**, e **la call non e'
piu' "spiegaci perche' serve", e' "dimostraci cosa fa la connessione"**.

Ripresentare la richiesta com'era e' una mossa persa. Ma la domanda che fanno ha una
risposta che abbiamo gia' in mano, verificata stamattina.

---

## 1. Cosa fa davvero la connessione su Dynamics — la risposta, verificata

Verificato stamattina in Copilot Studio su tutti e cinque gli strumenti, campo
**Credentials to use**:

**Tutti e cinque i flussi girano con le credenziali dell'utente finale**, non con le mie.
Nessuno e' su *Maker-provided*. Le azioni su Dynamics sono **di sola lettura**: anagrafica
articoli, categorie, matrice di contabilizzazione, dati di registrazione fornitore. In wave 1
l'agente non crea e non cancella nulla, e il server MCP, che era l'unico componente capace di
scrivere, e' **spento da ieri**.

**Quindi, detto in call:** *"la connessione non legge niente a nome di un'utenza privilegiata.
Legge a nome di chi fa la domanda, con i permessi che ha gia', in sola lettura."*

Questa e' la risposta alla domanda di Sicurezza, e probabilmente **e' anche la ragione per
cui hanno bocciato**: avranno immaginato un'identita' condivisa che legge tutte le societa'.
Non e' quello che succede, e non e' quello che serve.

---

## 2. La richiesta si puo' ridurre, e molto

Nel foglio di ieri avevo chiesto un'utenza con **lettura su tutte le legal entity, senza MFA
e senza scadenza password**. Sono esattamente le tre cose che Sicurezza boccia sempre, e ha
fatto bene a bocciarle. **Quella parte della richiesta la ritiro io, in call, prima che la
ridicano loro.**

Perche' si puo' ritirare: se i flussi restano su *End user credentials*, l'identita'
proprietaria **non serve che legga i dati**. Serve che **possieda gli oggetti** — agente,
flussi, soluzione — e che li pubblichi.

| | richiesta di ieri | richiesta di oggi |
|---|---|---|
| lettura F&O su tutte le societa' | si' | **no** |
| MFA disattivato | si' | **no** |
| password senza scadenza | si' | **no** |
| proprieta' di agente, flussi e soluzione | si' | si' |
| licenze Power Platform | si' | si' |

*(Da verificare con Avanade, non da affermare: se per pubblicare e testare serva comunque una
connessione Dynamics del proprietario, e con quale ampiezza. Io ho verificato
l'impostazione, non il comportamento a runtime con un utente diverso da me.)*

---

## 3. L'alternativa che probabilmente chiude la partita

Se l'ostacolo e' *"utenza tecnica"* intesa come **credenziale condivisa e non nominale**,
allora la via d'uscita non e' insistere: e' **un account nominale di una persona di RINA**
come proprietario dell'agente.

Risolve tutto quello che ci serviva davvero — l'agente non dipende piu' da un consulente
esterno, qualcuno in RINA puo' intervenire, il rilascio in produzione non lo fa un esterno —
e **non chiede a Sicurezza nessuna delle tre cose che boccia**: niente credenziale condivisa,
niente MFA disattivato, niente password eterna.

Da proporre cosi': *"se il problema e' l'utenza non nominale, va benissimo una persona di
RINA. A noi serve che il proprietario non sia un esterno a tempo, non che sia un robot."*

---

## 4. "Non possiamo deployarlo con quella di Raf?"

**Tecnicamente si', funziona.** E se RINA decide cosi', si fa. Ma va messo a verbale cosa
significa, una volta sola e senza drammatizzare:

- il giorno che il mio account si disattiva o la licenza non viene rinnovata, **l'agente si
  ferma per tutti insieme**;
- finche' dura, **ogni correzione in produzione passa da me**: nessuno in RINA puo'
  pubblicare;
- **un consulente esterno resta titolare di un servizio in produzione** — che e' il punto su
  cui Sicurezza avra' da ridire comunque, solo piu' avanti e con l'agente gia' live.

**La posizione da tenere:** non e' un no. E' *"si fa, ed e' una vostra decisione; mettiamola
agli atti e diamoci una data entro cui cambiare proprietario, cosi' non diventa definitiva
per inerzia."*

Un modo per sbloccare senza perdere il punto: **si rilascia con il mio account e si fissa il
passaggio di proprieta' come attivita' successiva, con una data.** Non lega nessuno oggi e
non lascia il tema aperto a tempo indeterminato.

---

## 5. A che serve la call di adesso

Serve, ma con un'altra agenda. Nell'ordine:

1. **PreProd** — e' la cosa che blocca davvero e che **nessuno ha mai rifiutato**. C'e'? Si
   puo' avere? Entro quando? Senza, l'import della soluzione lo facciamo la prima volta
   direttamente in produzione, e non e' una cosa che vogliamo fare.
2. **Cosa fa la connessione su Dynamics** — la risposta del punto 1 qui sopra, che e' quello
   che Scopesi ha chiesto.
3. **La proprieta'** — richiesta ridotta (punto 2), alternativa dell'account nominale
   (punto 3), e se non passa nemmeno quella, il punto 4 con la data.

**Da non fare:** riaprire con Sicurezza la richiesta bocciata negli stessi termini. L'hanno
gia' respinta due volte; la terza la perdiamo e ci portiamo dietro il resto.

---

## 6. Il punto che resta aperto, e va detto in call

Se i flussi usano le credenziali dell'utente finale, **ogni utente ha bisogno di una propria
connessione verso Dynamics**, e al primo uso gli viene chiesta.

Ieri Emanuela ha ricevuto `DataLossPreventionViolation` in Teams. Ho spento il server MCP e
la prova e' andata a buon fine — **ma quella prova l'ho fatta io, che la connessione ce l'ho
gia'**. Non dimostra che per lei funzioni.

**Se la richiesta di connessione veniva dai flussi e non dall'MCP, la policy DLP blocca gli
utenti finali** — e allora il primo problema da risolvere non e' la proprieta' dell'agente,
e' la policy. E' una domanda per Avanade, ed e' piu' urgente dell'utenza.
