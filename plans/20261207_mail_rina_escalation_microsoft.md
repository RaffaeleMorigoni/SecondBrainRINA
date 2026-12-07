# Mail a RINA — prove raccolte ed escalation a Microsoft

Da mandare a mio nome. Destinatario principale **Emanuela** (contatto
dell'ambiente), in copia **Giorgio** e **Chiara** perche' il blocco ferma la
batteria di test della Wave 1 che stiamo portando avanti insieme.

Sostituisce e assorbe la richiesta del 03/12
([20261203_richiesta_rina_lcs_e_throttling.md](20261203_richiesta_rina_lcs_e_throttling.md)):
quella chiedeva l'accesso a LCS mentre il problema era ancora intermittente,
questa chiede di aprire il ticket perche' non si risolve piu' da solo.

> ## NON MANDARE — da riscrivere
>
> Il 07/12 verso le 11:00 e' venuto fuori che l'impianto di questa mail e'
> sbagliato: **l'assistente non e' fermo**. `Search Items` risponde in
> trenta secondi, e' `Item Purchase History` a non funzionare. Vedi
> [20261207_correzione_non_e_tutto_fermo.md](20261207_correzione_non_e_tutto_fermo.md).
> La mail va rifatta su un perimetro stretto: una funzione su quattro,
> in peggioramento, con `Verifica natura` come sospetto unico.

**Verificato stamattina 07/12 alle 10:10:** l'ambiente e' ancora fermo. La
run di controllo lanciata a mano dopo quasi cinque minuti non aveva ancora
ricevuto risposta da nessuna chiamata. La mail e' aggiornata con questo dato
e si puo' mandare com'e'.

Il testo del ticket per Microsoft, in inglese, e' in
[20261203_ticket_microsoft.md](20261203_ticket_microsoft.md): e' l'allegato a
cui la mail rimanda.

---

**Oggetto:** UAT rina-uat-clm — assistente Procurement fermo da tre giorni:
serve aprire un ticket Microsoft

Ciao Emanuela,

ti scrivo perche' sull'assistente **Procurement & MMD** in UAT
(`rina-uat-clm`) siamo fermi da tre giorni su un problema di piattaforma, e
per andare avanti serve un ticket a Microsoft. Lo puo' aprire solo chi ha il
contratto di supporto, quindi RINA. Il testo l'ho scritto io, in inglese, con
tutte le misure dentro: lo trovi in allegato, pronto da incollare nel
modulo.

Metto in copia Giorgio e Chiara perche' la batteria di test della Wave 1 e'
bloccata da questo, non dalle domande.

**Cosa succede.** L'assistente non riesce piu' a far partire i flussi che
interrogano F&O. L'utente vede questo:

> Il bot non puo' parlare al momento. Il problema deve essere risolto dal
> proprietario del bot. Codice errore: FlowActionTimedOut.

**La prova piu' pesante che ho** e' che in Power Automate, per quelle
chiamate, **non risulta nessuna esecuzione**. Non e' un flusso che va in
timeout: e' un flusso che non parte. Sono cinque invocazioni di fila che non
lasciano traccia, dal 05/12 mattina al 06/12.

**Come ho isolato il guasto.** Venerdi' 05/12 alle 14:27 ho lanciato lo
stesso flusso, nello stesso ambiente, con gli stessi dati in ingresso, ma
**a mano dal portale Power Automate** invece che dall'assistente: e' andato a
buon fine in 33 secondi. Quindi il flusso e' attivo, la connessione a F&O
funziona, F&O risponde e l'ambiente non si rifiuta di eseguire flussi.
L'unica variabile che distingue un'esecuzione che avviene da una che non
avviene e' **chi la chiama**.

**Cosa ho escluso, con le misure in mano:**

- **non e' una nostra modifica** — il flusso e' stato toccato l'ultima volta
  il 04/12 alle 18:52 e dopo quella modifica ha girato due volte senza
  errori, alle 19:01 e alle 20:23;
- **non e' l'agente** — nella stessa sessione in cui le chiamate ai flussi
  restano appese, una domanda che non richiede flussi riceve risposta
  corretta in pochi secondi;
- **non e' il collegamento da ripubblicare** — ho ripubblicato l'agente il
  06/12 e ricaricato F&O a pagina intera: identico, nessuna esecuzione
  creata;
- **non e' il peso dei dati** — ho misurato il payload dell'azione che legge
  le righe d'ordine: e' limitata a 20 righe con 13 campi espliciti, e i corpi
  misurati pesano **291 byte**. Non c'e' niente da alleggerire.

**Due cose sono peggiorate rispetto alla settimana scorsa.**

La prima: **il guasto non si ripara piu' da solo.** Tutti gli episodi
precedenti rientravano nell'arco di qualche ora — il piu' chiaro e' quello
del 04/12, degradato alle 13:26 e tornato sano alle 18:09, senza che noi
facessimo niente. Questo e' iniziato il 05/12 verso le 09:00 ed e' ancora
qui mentre ti scrivo: tre giorni pieni, due notti di inattivita' in mezzo.

La seconda: **ora cadono anche le esecuzioni manuali.** Sabato 06/12 alle
13:11 ho lanciato a mano lo stesso flusso che il giorno prima chiudeva in 35
secondi: e' **fallito dopo 7 minuti e 21 secondi**, in 504 Gateway Timeout.
Le letture da F&O sono andate tutte a buon fine, ma due di loro da sole hanno
mangiato tutto il tempo — una **7 minuti**, un'altra **84 secondi**, dove il
giorno prima costavano 27 secondi e mezzo secondo. La distinzione pulita di
venerdi' — agente rotto, esecuzione manuale sana — non vale piu'.

Stamattina, **domenica 07/12 alle 10:10**, ho rifatto la stessa prova con gli
stessi identici dati della run sana di venerdi': dopo quasi cinque minuti non
era tornata **nessuna** delle chiamate. Siamo al terzo giorno consecutivo, ed
e' l'episodio piu' lungo da quando ho iniziato a misurare, il 2 dicembre.

**Cosa chiedo.**

1. **Aprire il ticket Microsoft** con il testo in allegato. Prodotto
   *Dynamics 365 Finance and Operations*, ambiente `rina-uat-clm`,
   severita' **B**: le esecuzioni non partono o restano appese e l'assistente
   e' inutilizzabile, ma siamo in UAT e la produzione non e' coinvolta.
   Se preferisci, il ticket lo apri tu e metti me come contatto tecnico: le
   misure le ho tutte io e rispondo alle controdomande del supporto in
   giornata.

2. **I log di LCS**, che e' la prova che a noi manca. Servono i *Raw logs*
   sotto *Environment monitoring > Activity*, in particolare
   *Requests throttled*. Le finestre da guardare sono queste (ora italiana):

   - 05/12, 08:56 - 09:10 — le prime chiamate senza nessuna esecuzione
   - 05/12, 14:27 — l'esecuzione manuale riuscita, come riferimento sano
   - 06/12, 09:44 — la chiamata dopo la ripubblicazione dell'agente
   - 06/12, dalle 13:11 — l'esecuzione manuale finita in errore dopo 7m21s
   - 07/12, dalle 10:10 — la run di controllo di stamattina, ancora ferma
   - 04/12, 13:26 - 18:09 — l'episodio in cui l'ambiente si e' ripreso da
     solo, probabilmente il piu' informativo di tutti

   Non serve necessariamente darmi l'accesso: va benissimo anche che quei log
   li guardiate voi, le finestre esatte sono quelle sopra. Se invece volete
   darmi visibilita' in lettura sul progetto LCS dell'UAT, l'utenza e'
   `C_110912@rina.org` — ci entro, ma non vedo nessun progetto perche' non
   sono membro del vostro.

3. **Una conferma su un'impostazione dell'ambiente**, che resta aperta dal
   03/12. In *Amministrazione sistema > Impostazioni > Mapping priorita'
   limitazione* c'e' **un solo record** ed e' incompleto: tipo di
   autenticazione *Applicazione Microsoft Entra ID*, **ID client vuoto**, ID
   utente vuoto, priorita' **Bassa**, che e' la soglia piu' aggressiva delle
   tre. Non l'ho modificato: sono entrato solo per leggere i campi.
   Sapete se e' voluto e da quando c'e'? Non so dire se un ID client vuoto
   sia inerte o valga come jolly su tutte le applicazioni — nel secondo caso
   ogni integrazione a token applicativo di quell'ambiente girerebbe a
   priorita' Bassa. La domanda e' anche nel ticket, cosi' risponde Microsoft
   se voi non avete lo storico.

**Nel frattempo.** La batteria delle 33 domande della Wave 1 resta in attesa:
le ho pronte e parto appena l'ambiente risponde, senza bisogno di
riorganizzare niente. Il lavoro sull'agente che non dipende dall'ambiente
(istruzioni, correzioni ai flussi, documentazione) va avanti normalmente.

In produzione non chiedo e non tocco niente finche' l'UAT non e' a posto.

Grazie,
Raffaele
