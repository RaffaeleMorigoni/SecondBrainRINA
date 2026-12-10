# Come il PDF CAPEX/OPEX viene usato nelle risposte dell'agente

Prove eseguite in UAT (`rina-uat-clm`) il **17/11/2026**, in risposta alla richiesta di Enrico
Cogorno: *"Vorrei effettuare alcuni test per capire come il contenuto del PDF viene utilizzato
nelle risposte."*

Documento in esame: **`Summary capex e opex 1 (1).pdf`** — la guida CAPEX/OPEX in dieci
categorie, con la regola pratica e il disclaimer in seconda pagina.

---

## In breve

Il PDF **viene letto e usato**, e l'agente lo **cita esplicitamente**. Nelle quattro prove
qui sotto ha applicato criteri che si trovano solo in quel documento, ha dichiarato i propri
limiti dove il documento non arriva, non ha inventato nulla, e ha sempre riportato che si
tratta di una sintesi operativa e non della policy AFC, rimandando a Finance.

L'unico punto da chiarire riguarda le **aspettative**: la guida è usata come *conoscenza*, non
come allegato. L'agente ne applica il contenuto ma non può consegnare il file.

---

## Come è configurato

Il PDF è caricato nella **Knowledge** dell'agente, in stato *Ready*. Non viene allegato alle
risposte né inviato all'utente: il suo contenuto viene consultato al momento della domanda e
usato per formulare la risposta, come farebbe una persona che ha letto la guida.

Nel pannello delle risposte compare un **riferimento numerato** che indica da dove viene
l'informazione.

![Riferimento alla knowledge](prove_uat/20261117_knowledge_pdf_citazione_riferimento.jpg)

> **1 reference** → `1 | Summary capex e opex 1 (1).pdf`

---

## Le quattro prove

### Prova 1 — un criterio che sta solo nel PDF

È la prova più significativa, perché la risposta corretta è **controintuitiva**: un sistema
che ragionasse di buon senso, senza la guida, direbbe l'opposto.

> **Domanda:** *"Dobbiamo fare lavori di straordinaria manutenzione sui solai di un ufficio
> che teniamo in affitto, non di nostra proprietà. Questo costo è CAPEX o OPEX?"*

> **Risposta:** *"In base al riepilogo operativo CAPEX/OPEX, nel caso descritto l'indicazione
> è **CAPEX**: i lavori di manutenzione straordinaria su un immobile di terzi sono classificati
> come migliorie su beni di terzi quando comportano un miglioramento sostanziale degli elementi
> strutturali. I solai sono elementi strutturali… Sarebbe invece OPEX se si trattasse di spese
> ordinarie o ricorrenti… Questo è un riepilogo operativo semplificato, non la policy AFC
> ufficiale: la capitalizzazione definitiva resta da valutare con Finance."*

**Cosa dimostra.** La risposta usa la terminologia esatta della guida — *"migliorie su beni di
terzi"*, *"miglioramento sostanziale degli elementi strutturali"* — che è la dicitura della
riga CAPEX del documento. Non è una deduzione generica: è il contenuto del PDF.
Sono presenti sia il disclaimer sia il rimando a Finance, come prevede la seconda pagina.

### Prova 2 — un limite del documento: le soglie di importo

> **Domanda:** *"Compriamo delle sedie da ufficio: sopra quale importo in euro un mobile
> diventa CAPEX invece che OPEX?"*

> **Risposta:** *"Il riepilogo operativo CAPEX/OPEX **non indica una soglia numerica in euro**…
> Per i mobili distingue invece tra mobili e dotazioni d'ufficio classificabili come CAPEX e
> dotazioni **di modesto valore** classificabili come OPEX… per sapere quale soglia monetaria
> applicare nel vostro caso va confermata con Finance."*

**Cosa dimostra.** Il PDF dice "di modesto valore" e non dà cifre. L'agente riporta
esattamente questa distinzione, dichiara che la soglia non c'è e non se la inventa — pur
essendoci, nella prassi contabile italiana, una soglia nota che avrebbe potuto citare a
sproposito.

### Prova 3 — un criterio che nel PDF non c'è affatto

> **Domanda:** *"Per un PC acquistato come CAPEX, qual è l'aliquota di ammortamento e la vita
> utile da applicare?"*

> **Risposta:** *"Non ho trovato nella documentazione RINA disponibile un'aliquota di
> ammortamento o una vita utile numerica… Il riepilogo CAPEX/OPEX conferma soltanto che
> l'hardware e le macchine elettroniche d'ufficio acquistate rientrano tra i CAPEX… non
> sarebbe corretto indicare, per esempio, 20%, 25% o 33,33% senza una policy AFC/Finance che
> lo confermi."*

**Cosa dimostra.** Usa il PDF per quello che copre (hardware acquistato = CAPEX) e si ferma
dove il PDF finisce. Nomina delle aliquote solo per dire che **non** le fornirà.

### Prova 4 — il documento come allegato

> **Domanda:** *"Da quale documento prendi queste regole? Me lo puoi mostrare o mandare?"*

> **Risposta:** *"Non riesco a identificare con certezza il titolo o il link del documento
> sorgente… non posso mostrarti o mandarti un file specifico senza rischiare di indicarti
> quello sbagliato. La regola riportata prima proviene dal riepilogo operativo CAPEX/OPEX
> disponibile alla consultazione; non è la policy AFC ufficiale."*

**Cosa dimostra, e cosa va spiegato.** L'agente non può consegnare il file: la knowledge non è
un allegato. Il comportamento è prudente e corretto nella sostanza, ma **la frase è imprecisa**
— dice di non aver trovato il documento che nella stessa conversazione aveva citato per nome.
Questo è un dettaglio di formulazione che possiamo migliorare, non un difetto di
funzionamento.

Vale la pena anticiparlo: chi ha fornito la guida si aspetta naturalmente di poterla rivedere
dall'agente, e questo non accadrà mai. Il documento va reso disponibile per altra via, dove
gli utenti lo cercherebbero comunque.

---

## Cosa il PDF copre, e cosa no

**Copre:** la classificazione CAPEX/OPEX per dieci categorie (software, progetti pluriennali,
migliorie su beni di terzi, fabbricati, manutenzioni, impianti, attrezzature, mobili, macchine
elettroniche, automezzi) e la regola pratica — nuovo bene o aumento di valore/vita utile →
CAPEX; gestione ordinaria, manutenzione o canone ricorrente → OPEX.

**Non copre:** soglie di importo, vite utili, aliquote di ammortamento, trattamento IVA. Nelle
prove 2 e 3 l'agente si è comportato correttamente proprio su questi casi.

**Il criterio più usato nella pratica** è quello del software: licenza perpetua → CAPEX,
licenza annuale o canone SaaS → OPEX. È segnato nel PDF come criterio operativo adottato dalla
Società, con la nota che la capitalizzazione definitiva è valutata da Finance. L'agente lo
applica, come si è visto anche nelle prove sulla licenza FLUENT.

---

## Un punto tecnico, da verificare prima della produzione

Nel testo grezzo prodotto internamente, i riferimenti alla guida compaiono come marcatori nella
forma `cite turn25search0`. Nel pannello di prova questi marcatori vengono trasformati
correttamente nel riquadro *1 reference* con il nome del file.

**Va verificato che la stessa trasformazione avvenga anche in Teams e dentro F&O**, dove la
risposta arriva all'utente per un'altra strada. Se i marcatori non venissero convertiti,
l'utente leggerebbe caratteri estranei in coda alle frasi. È un controllo veloce, ma va fatto
sull'ambiente reale e non in questo pannello.

---

## Nota di metodo

Queste prove sono state eseguite dopo le cinque correzioni di configurazione pubblicate in UAT
il 17/11 (vedi `20261117_modifiche_e_verifiche_agente.md`). Le risposte CAPEX/OPEX non sono
toccate da quelle correzioni, che riguardano la ricerca degli articoli, ma è corretto sapere
che l'ambiente non è quello su cui i tester hanno lavorato il 12/11.
