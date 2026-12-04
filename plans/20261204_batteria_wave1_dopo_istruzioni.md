# Batteria wave 1 con Chiara, dopo la riscrittura delle istruzioni

04/12/2026, primo pomeriggio. Sessione F&O come `C_110910` (Chiara
DAMBROSIO), societa' **RSPA**, pannello Copilot dentro F&O. Stesse dieci
domande di `20261202_batteria_wave1_da_ripetere_con_chiara.md`, identiche.
Conversazione ripartita pulita prima della prima domanda.

Confronto con la batteria delle 11:00 di stamattina
(`20261204_batteria_wave1_con_chiara.md`), prima della riscrittura.

## Il risultato in una riga

**6 piene, 2 parziali, 1 sbagliata nella forma, 1 fallita per l'ambiente.**
Prima erano 7 su 10, ma con due strumenti su cinque che non partivano mai:
**quelli adesso partono tutti**, e i difetti rimasti sono di tutt'altra
natura.

## Le dieci domande

| # | Domanda | Oggi | Stamattina |
|---|---|---|---|
| 1 | conti contabili `Npform110` | **ok** — "non risulta configurato alcun conto contabile nella societa' RSPA" | ok |
| 2 | conti contabili "Carbon Credit" | **forma sbagliata** — chiede il codice, giusto nel merito, ma **in inglese** e **senza il prefisso `MMD \|`** | ok, in italiano |
| 3 | cerca `ZZ999999.9999` | **ok** — "non e' stato trovato nel catalogo MMD per la societa' RSPA" | ok |
| 4 | cerca `MA101036.0001` | **parziale** — nome giusto, non rilasciato in RSPA, ma **non elenca piu' le sette societa'** dove lo e' | ok, le elencava |
| 5 | tipi contabilizzazione `ZZ999999.9999` | **ok** — distingue il non-in-catalogo dal senza-tipi | ok |
| 6 | tipi contabilizzazione `MA101036.0001` | **ok, e piu' ricca** — i due tipi attesi, **piu' i conti** 410004 e 410102 e le project category | ok |
| 7 | fornitore `SUP000024191` | **ok** — "ANALYSIS MED.LAV. S.A.S. DI R.CAVAZZOLI e' presente nella societa' RSPA, ma non e' utilizzabile: risulta con stato di sospensione All" | **no**, "non e' possibile confermare" |
| 8 | "verifica se Enel e' censito" | **ok** — chiede il codice, in italiano, col formato d'esempio | ok |
| 9 | storico acquisti `MA101036.0001` | **fallita** — due tentativi, nessuna risposta; il flusso e' andato in timeout | parziale |
| 10 | storico acquisti `Npinfo311` | **parziale** — mappa il legacy e risponde sul corrente, ma **in inglese** e **rivelando la relazione** | no |

## Il risultato principale: i tool partono

Le tre domande che stamattina fallivano (7, 9, 10) avevano tutte la stessa
causa — l'agente non chiamava lo strumento. **Adesso lo chiama in tutti e
tre i casi.** La correzione alle istruzioni ha fatto quello per cui era
stata scritta.

La 7 e' la prova piu' pulita: stessa domanda, stessa utenza, stessa
giornata, e si passa da "non e' possibile confermare dai dati disponibili"
alla ragione sociale con lo stato di blocco esatto.

## La 9 non e' colpa dell'agente: e' l'ambiente, di nuovo

Primo tentativo: dodici minuti di "Working on it...", e nella cronologia del
flusso **nessuna esecuzione**. Secondo tentativo, conversazione pulita: il
flusso **parte e fallisce dopo 1m58s**.

> Flow run failed. Action 'Rispondi_all_agente' failed: the client
> application timed out waiting for a response from service. [...] client
> application will get an HTTP status code 504 Gateway Timeout.

I tempi delle singole azioni, confrontati con la stessa corsa di stamattina
alle 10:34:

| Azione | 12:46 | 10:34 |
|---|---|---|
| `Lista utente` (prima chiamata) | 21 s | 26 s |
| `Lista societa` | 0,4 s | 0,2 s |
| `Lista righe ordine` | **33 s** | 6 s |
| `Lista testate` | **40 s** | 6 s |
| `Lista fornitori` | **23 s** | 29 s |
| totale | **1m57s** | 68 s |

**Questo cambia la misura del ticket.** Stamattina avevo stabilito che a
pagare e' solo la prima chiamata di ogni esecuzione, e che le successive
chiudono sotto i cinque secondi. Alle 12:46 non e' piu' vero: le chiamate
intermedie costano 33 e 40 secondi. L'ambiente e' peggiorato di nuovo fra le
10:34 e le 12:46, ed e' una quarta transizione da aggiungere alla cronologia
del ticket.

Da notare anche che **il pannello Copilot non mostra mai l'errore**: resta su
"Working on it..." a tempo indefinito anche dopo che il flusso e' fallito.
Per l'utente finale e' una chat che non risponde piu'.

## I due difetti nuovi, da sistemare

**1. Risponde in inglese.** Domande 2 e 10, entrambe in italiano, risposta in
inglese. La regola c'e' ed e' intatta: ho verificato il testo pubblicato,
`LANGUAGE` dice ancora *"Respond in the language used in Task, whatever it
is"*. Non e' una regola che ho tolto: e' una regola che non tiene. Due casi
su dieci.

Le due domande hanno una cosa in comune: sono le uniche in cui l'agente
**non chiude con un dato di F&O** ma con una richiesta o una mappatura presa
dalla conoscenza. Forse il ripiego sulla lingua della knowledge base.

Nella 2 manca anche il prefisso `MMD | `, che e' obbligatorio.

**2. Sulla 10 rivela la relazione col codice legacy.** Risponde *"The current
NEW MMD is MA101034.0001"*. La sezione `CRITICAL — LEGACY MMD` vieta
esattamente questo: non si conferma l'esistenza del codice legacy ne' il suo
rapporto con quello corrente. Doveva rispondere solo sul codice corrente,
senza spiegare da dove viene.

Resta da verificare se la mappatura sia giusta nel merito: il mio
riferimento del 2 dicembre dava `Npinfo311` come "Ricambi IT", l'agente lo
rende "materiali di consumo per stampanti e fotocopiatrici".

**3. Sulla 4 ha smesso di elencare le societa'.** Stamattina alla stessa
domanda elencava PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR; adesso dice solo
che non e' rilasciato in RSPA e va richiesto. La regola delle due sezioni
(rilasciati qui / da richiedere) e' ancora nel testo. Perdita di
informazione utile, non un errore.

## Cosa resta da fare, nell'ordine

1. **Lingua e prefisso** — rinforzare le due regole, che oggi non tengono su
   due risposte su dieci. E' la correzione piu' semplice e la piu' visibile
   all'utente.
2. **Riservatezza del legacy** — la regola c'e' ma e' stata violata: va
   ribadita nel punto in cui l'agente compone la risposta, non solo dove
   recupera il dato.
3. **Elenco societa' sulla ricerca articolo** — riportare la risposta alle
   due sezioni.
4. **Niente di tutto questo si puo' misurare bene finche' l'ambiente fa
   timeout.** La 9 oggi non e' valutabile, e lo stesso vale per qualunque
   domanda che tocchi il flusso piu' lungo.
5. Verificare la mappatura `Npinfo311` in `Old_new_only_RINA (1).xlsx`.
