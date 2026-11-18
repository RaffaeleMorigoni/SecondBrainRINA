# Call del 19/11, 9:30 — utenza tecnica

**La richiesta è nostra**: abbiamo chiesto noi che il rilascio in produzione non avvenga con
l'utenza nominale di Raffaele ma con un'utenza tecnica di RINA. In call tocca a noi spiegare
il perché. Emanuela vuole capire la motivazione prima di dare l'ok a procedere.

**Da chiarire subito, perché è l'equivoco più probabile:** non c'entra nulla con le utenze
degli utenti finali. Chi usa l'agente continua a entrare con il proprio account, con i propri
permessi. L'utenza tecnica è **l'identità che possiede e pubblica l'agente**, non quella con
cui le persone lo usano.

---

## La motivazione, in una frase

Oggi l'agente, i cinque flussi e tutte le loro connessioni sono **intestati a una persona
fisica, consulente esterno a tempo**. In UAT è accettabile. In produzione significa che un
servizio aziendale dipende dall'account di qualcuno che un giorno non ci sarà.

---

## Le quattro ragioni, in ordine di forza

**1. Il giorno che il mio account si disattiva, l'agente si ferma.**
Non è un'ipotesi prudenziale: è il funzionamento della piattaforma. La schermata di
pubblicazione lo dichiara testualmente —

> *Your agent runs tools that use the author's credentials.*

Le connessioni verso Dynamics sono intestate a chi le ha create. Account disattivato,
password scaduta o licenza non rinnovata: le connessioni cadono e l'agente smette di
rispondere **a tutti gli utenti insieme**, senza che nessuno abbia toccato niente.

**2. Oggi nessuno in RINA può intervenire senza di me.**
Pubblicare una correzione, riattivare uno strumento, rigenerare una connessione: sono tutte
operazioni che passano dal mio account. Per un sistema in produzione è un punto di rottura
organizzativo prima ancora che tecnico. Con l'utenza tecnica in mano a RINA, il giorno che
serve intervenire RINA può farlo — con noi o senza di noi.

**3. È un tema di sicurezza loro, non solo nostro.**
Se il rilascio lo faccio io con le mie credenziali, un consulente esterno ha accesso
operativo a un ambiente di produzione, e ogni azione dell'agente risulta compiuta da una
persona fisica esterna. Con l'utenza tecnica, l'accesso alla produzione resta a RINA e i log
distinguono ciò che fa il servizio da ciò che fa una persona. **Questo è l'argomento che
parla la lingua del team Sicurezza**, ed è il motivo per cui li abbiamo tirati in mezzo.

**4. Continuità del progetto.**
Alla fine dell'incarico, un agente intestato a me va rifatto o ereditato di corsa. Intestato
a un'utenza di RINA, cambia solo chi ci mette mano.

---

## Se chiedono "e gli utenti finali?"

Rispondere netto: **non cambia niente per loro.** Entrano con il proprio account, vedono i
dati che i loro permessi consentono, lavorano nella loro legal entity. L'utenza tecnica è
proprietaria dell'agente e delle connessioni verso Dynamics, non sostituisce l'identità di
chi fa la domanda.

Una precisazione da fare noi, prima che la scoprano dopo: **le letture su Dynamics
avverranno a nome dell'utenza tecnica.** Per questo deve poter leggere le entità di prodotto
e la matrice **in tutte le legal entity**, e per questo il contesto dell'utente — prima di
tutto la società in cui sta lavorando — deve arrivare all'agente **come parametro**, non
essere dedotto da chi è collegato.

Il che porta all'unica condizione che poniamo noi.

---

## L'unica condizione sulla sequenza

**Prima il contesto, poi l'utenza tecnica.**

Oggi, quando la società della sessione non arriva alla ricerca, il flusso ripiega sulla
società predefinita dell'utente collegato. È il difetto aperto in RSSE. Passando all'utenza
tecnica, quel ripiego userebbe la società predefinita dell'**utenza tecnica**: una sola,
identica per tutti. Oggi sbaglia per alcuni, dopo sbaglierebbe per tutti — e sarebbe più
difficile accorgersene, proprio perché uniforme.

Non è un'obiezione: è la ragione per cui quel difetto va chiuso prima del passaggio, e lo
stiamo già facendo.

---

## Cosa chiediamo, concretamente

Un'utenza di servizio di RINA che:

- **possieda** agenti, flussi e connessioni, al posto del mio account;
- legga in F&O prodotti, categorie e matrice di contabilizzazione **in tutte le legal
  entity**, in **sola lettura** — in wave 1 l'agente non crea e non cancella nulla;
- **non sia soggetta a MFA interattivo né a scadenza password**, altrimenti le connessioni si
  rompono da sole a intervalli regolari e siamo punto e a capo;
- **sia ammessa dalla policy DLP** per il connettore Fin & Ops — è la stessa policy che oggi
  ha bloccato Emanuela con il messaggio d'errore di ieri;
- abbia **licenza** Power Automate e Copilot Studio adeguata.

---

## Come la usiamo: i passi, in ordine

Serve averli in testa perche' Emanuela chiedera' "e quindi cosa dobbiamo fare?". La risposta
non e' "createla e basta": meta' dei passi sono loro, meta' nostri.

**Lato RINA, in quest'ordine:**

1. **creano l'utenza** — account di servizio o identita' applicativa — e le assegnano le
   **licenze** Power Automate e Copilot Studio;
2. le assegnano i **ruoli in F&O**: sola lettura su prodotti, categorie e matrice di
   contabilizzazione, **su tutte le legal entity**;
3. **adeguano la policy DLP** dell'ambiente perche' quell'utenza possa usare il connettore
   Fin & Ops. Se si salta questo passo, ci ritroviamo esattamente l'errore di ieri;
4. ci mettono in condizione di usarla: **non via mail ne' chat**. O un referente RINA fa
   l'accesso insieme a noi in sessione condivisa, oppure le credenziali passano da un
   gestore di password o da un vault.

**Lato nostro, dopo:**

5. con quell'utenza si **ricrea la connessione** verso Dynamics in Power Platform;
6. si **trasferisce la proprieta'** di agente e flussi dal mio account all'utenza tecnica, e
   si **ripubblica** una volta sola;
7. si **riverifica in UAT su piu' legal entity** prima di toccare la produzione: e' il
   momento in cui si vede se i ruoli sono davvero su tutte le societa' o su una sola. Nella
   nostra esperienza di ieri, questo e' il passo che salta fuori rotto;
8. per la produzione: **si esporta la soluzione** da UAT e si importa in produzione **con
   l'utenza tecnica**, ricostruendo li' le connessioni. L'ambiente di pre-produzione, se
   arriva, serve proprio a provare questo passaggio senza farlo la prima volta in produzione.

**Quanto costa:** i passi 5-7 sono mezza giornata se i permessi sono giusti al primo colpo.
Il rischio non e' nostro, e' nel punto 2: se l'utenza nasce con una sola legal entity, si
torna indietro e si riparte.

---

## Le domande da fare a loro

1. account utente o identità applicativa (service principal)? Il secondo è preferibile:
   niente password da far scadere.
2. chi detiene le credenziali, e come le riceviamo per configurare le connessioni senza farle
   girare per mail o chat?
3. il passaggio UAT → produzione: rifacciamo le connessioni in produzione o esportiamo la
   soluzione?
4. la policy DLP viene adeguata insieme all'utenza, o resta quella attuale?

---

## Se chiedono una data di rilascio

Nessuna data. L'utenza tecnica è uno dei cinque punti aperti: restano il difetto della
società, l'ambiente di pre-produzione, il criterio PS/SE e la decisione sulle società senza
catalogo nuovo. I primi due sono tecnici e si chiudono; gli altri due sono decisioni loro.
