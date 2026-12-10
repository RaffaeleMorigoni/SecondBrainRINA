# Rettifica a Giorgio sulla frase dell'utenza — 10/12/2026

**Perche':** nel recap del 09/12 (`20261209_recap_colleghi.md`) avevo scritto che l'utenza
Admin "non fa differenza, e non potrebbe farla, perche' le letture girano sulla connessione
configurata nel flusso". L'affermazione e' infondata. Smentita da: la configurazione del 27/11
(*Provided by run-only user* sui cinque flussi), `mode: Invoker` nei file dei tool, le
registrazioni del 28/11 sull'orchestratore con *End user credentials*, e gli errori di
autorizzazione su `DirPersonUserEntity` e `EcoResProductV2Entity` con utenza non amministrativa
di inizio dicembre. Il bug sul `cross-company` dimostrava solo che il connettore eredita la
societa' predefinita del proprietario della connessione, non chi sia quel proprietario.

**Testo da mandare (Teams, prima persona, senza tabelle):**

---

Giorgio, torno su una cosa che ti ho scritto ieri e che ho verificato male.

Ti avevo detto che l'utenza non fa differenza perche' le letture girano sulla connessione
configurata nel flusso. Non e' cosi', o almeno non posso dirlo: dal 27 novembre i flussi sono
configurati per leggere con la connessione di chi li invoca, e quattro strumenti registrati il
28 usano le credenziali dell'utente finale. Quindi l'utenza puo' incidere, e in un caso lo
abbiamo gia' visto: a inizio dicembre, con un'utenza senza privilegi amministrativi, due
entita' davano errore di autorizzazione.

Sui tempi quello che ti ho detto resta: nelle cinque ripetizioni non ho visto differenze. Ma un
confronto vero fra Admin e utenza normale non esiste, perche' con l'Admin il pulsante Copilot in
F&O non compare nemmeno e tutti i test li ho fatti con l'utenza di Chiara.

L'ho verificato in Power Automate: su Item Purchase History e su Search Items il connettore
Dynamics e' impostato su "Provided by run-only user", e la spunta per usare la connessione
dell'autore non c'e'. Quindi e' confermato, legge con la connessione di chi invoca. Quello che
manca e' un giro di prova con un'utenza rappresentativa, non amministrativa: prima del go-live
serve comunque, perche' e' la condizione in cui lavoreranno i tester.

Il resto del recap tiene: i ~32 secondi, i due terzi di orchestrazione, e il fatto che il
problema vero sia la non determinismo e non la velocita'.

---

**Nota:** non confondere i due piani. Sulla **latenza** non ho misurato differenze; sui
**permessi** l'utenza incide ed e' documentato. Non promettere quale delle due identita' sia in
uso finche' non e' letto in Power Automate.
