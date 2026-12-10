# Baseline di misura del determinismo — 10/12/2026, 21:50-23:05

Misura **prima** di qualunque modifica, come previsto dal punto E di
`20261210_piano_determinismo.md`. Serve a dire, dopo ogni leva, se abbiamo
migliorato o peggiorato. Senza questa riga di partenza qualunque conclusione
successiva varrebbe quanto i "23 secondi" di Express mode.

**Condizioni:** pannello Copilot di F&O, utenza Chiara `C_110910`, societa' RSSE,
cinque domande per cinque ripetizioni, **ogni ripetizione in una conversazione
pulita** (ricarica completa della pagina). Nessuna modifica all'agente.

Le cinque domande:
- **D1** Che codice devo usare per la manutenzione di attrezzature?
- **D2** vorrei acquistare un servizio di consulenza informatica
- **D3** il codice MA101008.0002 che tipo di contabilizzazione ha e quali conti movimenta
- **D4** Qual e' lo storico acquisti dell'articolo MA101001.0001?
- **D5** Quale codice posso usare per fare una RDA di intermediazione immobiliare, dammi tutti i dettagli...

---

## I numeri da cui ripartire

| metrica | baseline 10/12 |
|---|---|
| Esecuzioni tentate | 25 |
| Risposte ottenute | 23 |
| Appese / fallite | **2** (entrambe su D4) |
| **Codici inventati** | **0 su 23** |
| Risposte in italiano | 14 su 23 (61%) |
| Risposte in inglese | 8 su 23 |
| Risposte miste | 1 su 23 |
| Risposte senza interrogare i dati | 1 su 23 (D2) |
| Run del flusso Search Items | **22, tutte riuscite**, 24-38 s |
| Run del flusso Item Purchase History | **3, tutte riuscite**, 8-52 s |

---

## Il risultato piu' importante: non inventa

**In 23 risposte non e' mai comparso un codice inventato.** Quando non aveva il
dato l'ha detto, e lo ha detto nel modo giusto: su D4 tutte e tre le volte ha
risposto che lo storico *non e' stato letto*, aggiungendo esplicitamente che
questo **non significa che non ci siano acquisti**. E' la sentinella che fa il
suo lavoro.

Questo ridimensiona il problema "inventa" e sposta il peso sulle altre leve. Da
verificare resta il caso mai provato: la ricerca che non restituisce nulla
(punto B2 del piano).

## Il secondo: i flussi non c'entrano

**22 run di Search Items su 22 riuscite**, fra i 24 e i 38 secondi. **3 run di
Item Purchase History su 3 riuscite.** Nessun timeout, nessun errore.

Le due esecuzioni appese di D4 **non hanno generato alcuna run**: si sono
fermate prima di chiamare il flusso. Quindi lentezze e fallimenti visti
dall'utente **non nascono nei nostri flussi**, nascono nell'orchestrazione.
E' un dato che cambia dove ha senso intervenire, e va detto a Microsoft nel
ticket invece delle ipotesi attuali.

## Il terzo: la societa' non arriva allo storico acquisti

Tutte e tre le run di Item Purchase History sono **riuscite**, e tutte e tre
hanno risposto con la sentinella: *"the legal entity was not passed to the
purchase-history lookup"*. In una delle tre l'agente **nomina RSSE nel testo**
della risposta.

Sa in che societa' si trova, e non la mette nell'input del flusso. E' il difetto
piu' concreto e piu' aggredibile emerso stasera.

---

## Esito per domanda

**D1 — manutenzione attrezzature.** 5 risposte su 5, tutte in italiano, 80-90 s.
Nucleo di 5 codici identico 5/5; un sesto codice (`SE303002.0001`) compare 2/5.
**Due regressioni rispetto al baseline del 29/09:** non divide mai in due sezioni
(disponibili / da richiedere) e propone sempre `SE105001.0001`, che quel
baseline escludeva.

**D2 — consulenza informatica.** 4 risposte su 5 **identiche**, stessi 5 codici,
in italiano. La quinta **non ha cercato nulla** e ha richiesto in inglese cosa
cercare, benche' la domanda descrivesse gia' l'oggetto.

**D3 — contabilizzazione di un codice.** **Contenuto identico 5 volte su 5.**
Lingua: 4 italiano (una con un'etichetta in inglese), 1 tutta in inglese.
La risposta falsa vista oggi pomeriggio — *"il codice non risulta tra gli
articoli MMD rilasciati"* — **non si e' ripresentata**: e' un evento raro, non
una moneta lanciata a meta'.

**D4 — storico acquisti.** 3 risposte su 5, **tutte e tre in inglese**, tutte e
tre con la sentinella. 2 esecuzioni appese oltre 5 minuti.

**D5 — intermediazione immobiliare.** 5 risposte su 5, stesso codice principale
`SE601001.0001` e stessi conti 411316 / 411000 / 111600. **Due in italiano**,
tre in inglese. Una mostra la struttura a due sezioni ("Items available in your
company") che D1 non mostra mai.

---

## Due conclusioni di oggi pomeriggio che vanno corrette

1. **"D5/Q1 risponde sempre in inglese, quindi il difetto e' legato alla
   domanda."** Falso: stasera ha risposto in italiano 2 volte su 5. Non e'
   legato alla domanda, e' casuale come il resto.
2. **"Il non determinismo sul contenuto e' il difetto numero uno."** Da
   ridimensionare. Su 23 risposte il contenuto e' risultato stabile ovunque sia
   stato possibile confrontarlo. L'episodio delle due risposte opposte resta
   reale e grave, ma e' **raro**. Il difetto piu' frequente e' un altro: la
   **lingua**, 9 risposte su 23 non in italiano pulito.

---

## Cosa misurare di nuovo dopo ogni modifica

Stesso protocollo, stesse cinque domande, cinque ripetizioni, conversazione
pulita. Si confrontano cinque numeri: codici inventati, risposte in italiano,
esecuzioni appese, risposte senza ricerca, run del flusso fallite.
