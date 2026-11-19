# Verifica: le credenziali usate dagli strumenti dell'agente — 19/11/2026, prima della call

Verificato direttamente in Copilot Studio, ambiente `rina-uat-clm`, agente
**RINA Procurement & MMD Assistant**, scheda **Tools**. Non ho modificato nulla: il pulsante
*Save* e' rimasto disattivato per tutta la verifica.

## L'opzione esiste, e si chiama "Credentials to use"

Nel dettaglio di ogni strumento, sotto **Additional details**, c'e' il campo:

> **Credentials to use** — *Control whether this action uses credentials you provide, or
> those of the end user.*

Due valori possibili, e basta:

- **End user credentials**
- **Maker-provided credentials**

## Lo stato di fatto: sono gia' tutti su "End user credentials"

| strumento | tipo | credenziali | abilitato |
|---|---|---|---|
| RINA - Check Vendor | Flow | **End user credentials** | On |
| RINA - Get Ca... | Flow | **End user credentials** | On |
| RINA - Get Ite... | Flow | **End user credentials** | On |
| RINA - Item P... | Flow | **End user credentials** | On |
| RINA - Search Items | Flow | **End user credentials** | On |
| MCP Dynamics 365 ERP | Model Context Protocol | — | **Off** (spento ieri) |

Nessuno dei cinque flussi e' su *Maker-provided*. **L'autenticazione utente finale non e' una
cosa da chiedere: e' la configurazione attuale.**

## Cosa cambia per la call

**1. La domanda "si puo' evitare l'utenza tecnica facendo leggere F&O con l'identita'
dell'utente?" ha una risposta piu' netta di quella che avevo dato ieri: quella parte e' gia'
cosi'.** Quindi non e' un'alternativa da valutare — e' lo stato attuale, e non ha evitato il
problema della proprieta'. Il che **rafforza** la richiesta, non la indebolisce: dimostra sul
campo che chi legge Dynamics e chi possiede l'agente sono due cose separate.

**2. La frase da usare**: *"le letture su F&O gia' oggi avvengono con l'identita' di chi fa
la domanda — quella parte e' a posto. Quello che chiediamo riguarda chi possiede e pubblica
l'agente, che e' un'altra cosa e oggi sono io."*

**3. Correzione a quello che ho scritto nel foglio della call.** Il paragrafo *"le letture su
Dynamics avverranno a nome dell'utenza tecnica"* **non e' corretto cosi' com'e'**, perche'
presuppone un passaggio a *Maker-provided* che non e' in programma. Se si lascia
*End user credentials*, le letture restano a nome dell'utente, e l'utenza tecnica serve solo
come proprietaria. Da dire bene in call, perche' cambia la risposta alla domanda sulla
sicurezza.

## Un punto aperto, e va detto prima che Emanuela riprovi

Se i flussi usano le credenziali dell'utente finale, **ogni utente deve avere una propria
connessione verso Dynamics**, e al primo uso gli viene chiesta.

Ieri ho concluso che l'errore `DataLossPreventionViolation` di Emanuela venisse dal server
MCP acceso e non connesso, e dopo averlo spento la prova e' andata a buon fine. **Ma quella
prova l'ho fatta io**, e io una connessione verso Dynamics ce l'ho gia', perche' i flussi li
ho creati io. **Non dimostra che per Emanuela funzioni.**

Se la richiesta di connessione che lei vedeva veniva dai flussi e non dall'MCP, il problema e'
ancora li', ed e' la policy DLP a bloccarla.

**Conseguenza pratica:** quando Emanuela riprova, la risposta e' un dato, non una conferma di
cortesia. Se le ricompare *"Connettiti per continuare"* o lo stesso errore, la causa e' la
policy DLP sul connettore Fin & Ops per gli utenti finali — e diventa il primo punto per
Avanade, prima ancora dell'utenza tecnica.

## Cosa non ho verificato

- A cosa si riferisca oggi l'avviso in pubblicazione *"Your agent runs tools that use the
  author's credentials"*, dato che i cinque flussi sono su *End user credentials*. Potrebbe
  riguardare l'MCP (ora spento), le fonti di conoscenza, o essere generico. **Non affermarlo
  in call.**
- Su **RINA - Get Ite...** il pannello ha mostrato il campo *Name* vuoto con un errore
  *"Add a display name"* e l'agent flow senza etichetta. Sembra un caricamento parziale della
  pagina, non un difetto: non ho salvato nulla. **Da riaprire e riguardare a mente fredda.**
