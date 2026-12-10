# La sessione stantia, e la lingua che invece e' risolta — 04/12/2026, 16:10

## Cos'e' successo

Il pannello Copilot di F&O **tiene la versione dell'agente che era
pubblicata quando la pagina e' stata caricata**. Il pulsante "nuova
conversazione" **non** la aggiorna: riparte il thread, non la sessione. Lo
si vede dal `Conversation ID`, che resta lo stesso fra una "nuova
conversazione" e l'altra.

Solo **ricaricando la pagina F&O** si prende la versione nuova.

## Cosa invalida

Due conclusioni che ti ho dato nell'ultima ora, **tutte e due sbagliate**.

1. *"La correzione sulla lingua non ha funzionato"* — misurata alle 15:40 su
   un pannello aperto **prima** della pubblicazione delle 15:38. Girava
   ancora sul testo vecchio.
2. *"E' il contenitore: in F&O inglese, nel pannello Test italiano"* — il
   confronto non reggeva, perche' i due lati avevano **versioni diverse
   delle istruzioni**. Il pannello Test prendeva la nuova, F&O la vecchia.

## La lingua e' sistemata

Ricaricata la pagina, stesse domande, utenza Chiara, societa' RSPA:

| Domanda | Prima (sessione vecchia) | Dopo il ricarico |
|---|---|---|
| `Cerca l'articolo ZZ999999.9999` | inglese | **italiano** |
| `Verifica se Enel e' censito come fornitore` | inglese | **italiano** |
| `Il fornitore SUP000024191 e' attivo e utilizzabile?` | inglese | **italiano** |

Testuali:

> MMD | Il codice fornito non risulta un NEW MMD attivo. Descrivi brevemente
> il materiale o servizio che stai cercando, cosi' posso cercare l'articolo
> corretto.

> MMD | Mi serve il numero account fornitore Enel in formato F&O, ad esempio
> SUP000000014, per verificarne il censimento.

> MMD | Il fornitore SUP000024191, ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI,
> risulta censito in RSPA ma non e' attualmente utilizzabile.

Tre su tre, **con il prefisso**. La regola che hai dettato — la lingua e'
quella della domanda, senza ripieghi — funziona.

Resta da rifare la batteria intera su sessione fresca per avere il conto
pieno, e la terza risposta non dice **perche'** il fornitore non e'
utilizzabile (lo stato `All` di sospensione): dettaglio da guardare.

## L'errore `IntegratedAuthenticationNotSupportedInChannel`

Comparso alle 15:59, riprodotto alle 16:02, 16:07 e 16:08 — e **immediato**,
non un timeout. Colpiva **ogni** domanda, anche quelle che venti minuti
prima rispondevano.

**Dopo il ricarico della pagina e' sparito.** Era la sessione, non l'agente.

Sull'origine ho un sospetto che mi riguarda: alle 15:55, provando il
pannello Test, ho fatto partire la richiesta di autorizzare la connessione
`Fin & Ops Apps (Dynamics 365)` e **l'ho lasciata in sospeso** invece di
chiuderla. L'errore inizia subito dopo. Non e' provato, ma la coincidenza
e' stretta e la riporto.

Quello che resta utile saperlo: **una sessione puo' avvelenarsi**, l'errore
colpisce tutto, e l'unico rimedio e' ricaricare la pagina. Per i tester va
scritto nelle istruzioni d'uso.

## Configurazione trovata guardando: lo strumento MCP

Fra i sei strumenti dell'agente c'e' **MCP Dynamics 365 ERP** (Model Context
Protocol), aggiunto 15 giorni fa:

- **Disabled**
- **Connection: Not connected**
- **Credentials to use: End user credentials**
- Ask the end user before running: No

Le credenziali dell'utente finale sono esattamente cio' che il canale
Copilot di F&O non sa fornire. Non ho la prova che sia lui a generare
l'errore — e' disabilitato — ma e' l'unico pezzo configurato cosi', e se un
giorno lo riaccendiamo in quel canale non funzionera'. Da sapere prima,
non dopo.

## La fuga legacy invece e' vera, e resiste a tutto

Rifatta la Q10 su sessione fresca, modello Oct 2026, istruzioni DOPO3:

> MMD | Per l'articolo richiesto risultano 20 righe di storico acquisti in
> RSPA, dal 19/11/2019 al 28/01/2021, relative a "Ricambi IT" e alla
> categoria **Npinfo310**. I fornitori presenti nello storico sono RICOH
> ITALIA S.R.L., MANTERO SISTEMI S.R.L., ...

Adesso e' in italiano, ma **rivela sempre la categoria legacy**. Quindi la
fuga non dipende ne' dal modello, ne' dalla versione delle istruzioni, ne'
dalla sessione: e' il flusso `Item Purchase History` che restituisce righe
di un codice legacy perche' **non filtra per natura d'acquisto**, al
contrario di `Search Items`. Si corregge li'.

## Regola operativa da qui in avanti

**Dopo ogni pubblicazione, ricaricare la pagina F&O prima di provare.**
Senza questo, qualunque misura e' sul testo vecchio. Oggi mi ha portato a
due conclusioni sbagliate di fila.
