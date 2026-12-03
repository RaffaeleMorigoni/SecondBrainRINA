# Il throttling, guardato — 03/12/2026

Seguito di `20261203_prova_http_diretto_su_lista_prodotti_1.md`, dove avevo
lasciato in piedi **come ipotesi** che F&O mettesse in coda le chiamate di
integrazione. Sessione amministrativa `C_110912` rientrata, ambiente UAT
`rina-uat-clm`, societa' RSPA.

Esito in una riga: **l'ipotesi non regge come l'avevo formulata**, e lo dico
prima di tutto il resto perche' e' la quarta volta che una spiegazione mia
cade e non voglio che resti in giro mezza viva.

## 1. Quello che il throttling fa davvero, secondo Microsoft

Dalla documentazione del *priority-based throttling* per OData:

> If a request is throttled, the system sends back a response with a
> **retry-after** value.
> [...] the system sends a **"Too many requests"** error.

Cioe': una richiesta limitata torna **subito**, con un codice 429 e
l'indicazione di quando riprovare. **Non resta appesa.** Il nostro sintomo e'
l'opposto: due minuti di silenzio e nessuna risposta.

Quindi il throttling, come e' documentato, non produce quello che vediamo.

## 2. La configurazione in ambiente: c'e' una riga, ed e' monca

*Amministrazione sistema > Impostazioni > **Mapping priorita' limitazione***
(il nome AOT che avevo tirato a indovinare non esiste; la pagina si trova
cercando "limitazione").

Contiene **un solo record**:

| Tipo di autenticazione | ID client | ID utente | Priorita' |
|---|---|---|---|
| Applicazione Microsoft Entra ID | *(vuoto)* | *(vuoto)* | **Bassa** |

Due cose. La prima: e' l'**unica** configurazione di throttling presente, e non
punta a niente — nessun client, nessun utente. La seconda: la priorita' e'
**Bassa**, che e' la soglia di limitazione piu' aggressiva delle tre.

**Non l'ho toccata.** Sono entrato in modifica per leggere i campi e sono
uscito senza salvare.

Non so dire se un record con client ID vuoto valga come jolly su tutte le
applicazioni o sia semplicemente inerte. **Non lo so e non lo invento**: se
valesse come jolly, ogni integrazione a token applicativo di questo ambiente
girerebbe a priorita' Bassa, e andrebbe corretto. E' una domanda per RINA o
per Microsoft, non una conclusione.

## 3. Le misure di oggi, con la sessione nuova

Stesse chiamate di prima, dal browser:

| Chiamata | Tempo | Esito |
|---|---|---|
| `CompanyInfoCDREntities?$top=1` | **1.177 ms** | 200, 1 riga |
| la query esatta di `Lista prodotti 1` | **274 ms** | 200, 1 riga |

E una prova nuova, per vedere se l'ambiente cede sotto carico: **dieci
richieste identiche in parallelo**.

| | |
|---|---|
| Esiti | **10 su 10 a 200** |
| Nessun 429 | nessun header `Retry-After` su nessuna delle dieci |
| Tempo dell'ultima | 1.484 ms |

L'ambiente regge dieci chiamate insieme senza limitarne una. Dalla parte
interattiva non c'e' nessun segno di saturazione.

## 4. Dove mi fermo, e perche'

La prova che chiuderebbe la questione e' il log **"Requests throttled"** nel
monitoraggio di LCS: elenca le richieste che il sistema ha effettivamente
limitato, con data e ora. Avremmo le nostre run da confrontare.

**Non e' accessibile.** Sono entrato in LCS con `C_110912` — l'accesso
funziona — ma la lista progetti e' vuota, sia in *Recent* sia in *All
projects*: quell'utenza non e' membro del progetto LCS di RINA. Serve
che RINA ci aggiunga, oppure che guardi loro.

## 5. Come cambia il quadro

Tolgo il throttling dal tavolo come spiegazione *diretta*: non produce attese,
produce rifiuti immediati, e in ambiente non c'e' nessuna regola che colpisca
qualcosa. Resta un dubbio circoscritto e verificabile — il record monco a
priorita' Bassa — che va chiesto, non dedotto.

Quello che resta vero e misurato e' sempre lo stesso, e adesso e' misurato due
volte a distanza di ore:

1. la richiesta **parte** da Power Automate e il server **non risponde** entro
   due minuti;
2. **ritentando passa** — la prima prova HTTP e' riuscita dopo 7 minuti e 3
   tentativi;
3. **non dipende dal volume** — una riga ha fatto peggio di quaranta;
4. **non dipende dal connettore Dynamics** — identico in HTTP puro;
5. la **stessa identica query**, dallo stesso ambiente, in sessione browser,
   risponde in **274 millisecondi**.

Il punto 5 contro il punto 1 e' il contenuto del ticket Microsoft. Non serve
altro per aprirlo, e non c'e' niente che possiamo ancora provare da soli senza
il log di LCS.

## 6. Cosa chiedere a RINA

1. **Accesso al progetto LCS** dell'ambiente UAT, per leggere *Environment
   monitoring > Activity > Raw logs > Requests throttled*. E' la prova che
   manca.
2. Conferma su quel **record di mapping priorita' incompleto**: e' voluto? Da
   quando c'e'? Se non serve, va tolto; se serve, va completato con il client
   ID a cui si riferisce.
3. Se il log non spiega niente, **apertura del ticket Microsoft** da parte di
   chi ha il contratto di supporto, con le misure di questo documento.
