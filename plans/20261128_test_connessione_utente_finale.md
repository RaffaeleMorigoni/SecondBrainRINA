# Test a runtime — con quale utenza gira la connessione

Data: 28/11/2026 · Riquadro **Test your agent** di Copilot Studio, utenza
`C_110912@rina.org` (la mia, cioè l'autore).

## Esito 1 — l'agente chiede la società

Domanda posta: *"Cerca gli articoli disponibili per Corsi di formazione"*.

Risposta dell'agente, prima di qualunque chiamata:

> "Qual è il codice della società (dataAreaId) della sessione F&O?"

È un comportamento **nuovo e contrario alle istruzioni**, che su `CompanyId`
dicono *"Filled automatically by the agent, never ask the user."* Succede perché
l'input è su *Dynamically fill with AI* per un dato che l'AI non può conoscere:
finora il modello taceva e lasciava scattare il fallback sulla società
predefinita dell'autore (RSPA); ora che la connessione non è più la mia,
quel fallback non è più scontato e il modello chiede.

Non è un peggioramento: è il difetto noto che viene a galla invece di restare
nascosto dietro un valore sbagliato ma plausibile.

## Esito 2 — la prova che la connessione è dell'utente finale

Risposto `RSPA`, è comparsa una scheda che **prima della modifica non esisteva**:

> **Connettiti per continuare**
> "Userò **le tue credenziali** per stabilire una connessione e ottenere le
> informazioni che stai cercando."
> **Fin & Ops Apps (Dynamics 365)**
> Questa connessione può: Update a record, Get a record — *Visualizza tutto 8*
> "La connessione ad altri servizi con le tue credenziali può esporre i tuoi
> dati a rischi per la privacy e la sicurezza. **Una volta stabilita la
> connessione, ricorderemo le tue impostazioni e le useremo la prossima volta.**"
> [Consenti] [Annulla]

Questa è la conferma cercata. Fino a ieri il flusso partiva in silenzio sulla
connessione dell'autore e nessuna scheda appariva. Ora l'agente si ferma e
chiede le credenziali **di chi sta parlando** — qui le mie perché sto provando
io, ma la richiesta è rivolta all'utente della sessione, chiunque sia.

La frase *"ricorderemo le tue impostazioni e le useremo la prossima volta"*
risponde al "sempre": il consenso è **per singolo utente** e viene ricordato per
quell'utente, non condiviso con gli altri.

## Cosa questo test non prova

Gira con la mia utenza, quindi **non** dimostra che un'utenza diversa veda un
perimetro diverso. Per quello serve una persona che non sia io, idealmente su
una società diversa da RSPA. Resta il passo mancante.

## Stato

Non ho premuto **Consenti**: è una concessione di permessi sul connettore e
preferisco che sia una decisione esplicita, non un effetto collaterale di un
test. La scheda è rimasta aperta.
