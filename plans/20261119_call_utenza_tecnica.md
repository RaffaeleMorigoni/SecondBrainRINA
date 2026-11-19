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

## L'alternativa: far leggere F&O con l'identita' dell'utente finale

Questa domanda in call arrivera', e conviene portarla noi: **si potrebbe evitare l'utenza
tecnica facendo in modo che la ricerca su F&O giri con le credenziali dell'utente che fa la
domanda?**

**Tecnicamente si.** Copilot Studio permette di configurare la connessione di uno strumento
in due modi: con le credenziali di chi ha creato l'agente (e' il modo attuale — lo dichiara
la schermata di pubblicazione, *"Your agent runs tools that use the author's credentials"*),
oppure con **autenticazione dell'utente finale**, dove ciascun utente si collega con la
propria identita' al primo uso.

**E in un paio di aspetti sarebbe anche meglio.** Vale riconoscerlo, non difendere la nostra
proposta per partito preso:

- la sicurezza di F&O lavorerebbe da sola: ogni utente leggerebbe solo quello a cui ha
  diritto, nella propria legal entity, senza che l'agente debba filtrare nulla;
- la tracciatura in Dynamics sarebbe per persona, non tutta a nome di un'utenza di servizio;
- il ripiego sulla societa' predefinita, che oggi e' il nostro difetto aperto, diventerebbe
  **molto meno sbagliato**: ripiegherebbe sulla societa' predefinita dell'utente, che per la
  maggior parte delle persone e' quella giusta. Non sostituisce la correzione — chi cambia
  legal entity in F&O vedrebbe ancora la propria predefinita — ma l'errore smetterebbe di
  essere sistematico.

**Perche' comunque non sostituisce la richiesta.** Qui sta il punto da far passare: quello
che chiamiamo "utenza" sono **due problemi distinti**, e l'autenticazione utente ne risolve
solo uno.

1. **Chi legge Dynamics.** Questo lo risolve, ed e' il merito sopra.
2. **Chi possiede e pubblica agente, flussi e soluzione.** Questo **non lo tocca affatto.**
   Anche con l'autenticazione utente, l'agente e i cinque flussi restano intestati al mio
   account personale. Il giorno che si disattiva, i flussi restano orfani, la soluzione non
   e' piu' aggiornabile e nessuno in RINA puo' pubblicare una correzione. Ed e' esattamente
   il problema per cui ci serve l'utenza: **il deploy in produzione.**

**E nel breve costa di piu', non di meno.** Tre cose concrete:

- **la policy DLP va comunque adeguata, e per tutti.** Oggi blocca la connessione verso Fin &
  Ops: con l'autenticazione utente servirebbe consentirla a ogni utente, non a una sola
  utenza. Chiediamo a Sicurezza piu' di quanto chiediamo adesso;
- **ogni utente deve poter usare un connettore premium**, quindi la licenza va verificata
  persona per persona invece che una volta sola;
- **ogni utente vedrebbe la richiesta di consenso al primo uso** — e' letteralmente la
  finestra *"Connettiti per continuare"* che ieri, con il DLP attuale, ha prodotto l'errore
  di Emanuela in Teams. Chi la rifiuta non riceve risposta, e diventa una segnalazione.

**Come la metterei in call**, in due frasi: *"non stiamo chiedendo un'utenza tecnica per
scavalcare i permessi degli utenti. Stiamo chiedendo un proprietario. Chi legge Dynamics e'
una decisione separata, e se preferite farla fare a ciascun utente ne discutiamo volentieri
— ma va vista con Sicurezza e con le licenze, e non prima di aver chiuso il difetto della
societa'."*

Cosi' il tema non sembra un'alternativa che abbiamo ignorato, ed e' loro la scelta sul punto
che li riguarda.

*(Da verificare prima di prometterlo: che lo strumento sul connettore Fin & Ops in questo
agente supporti l'autenticazione utente e con quale licenza. Se in call lo chiedono, dire
che va verificato, non che si puo'.)*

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
