# 07/12 — tentativo di batteria Wave 1, fermato alla prima domanda

Ho provato a lanciare la batteria massiva delle 33 domande della Wave 1
contro l'agente nel pannello Copilot di F&O. **Non e' partita.** Qui sta
quello che ho misurato, perche' come misura dello stato dell'ambiente vale
comunque.

## Cosa ho fatto

Sessione F&O nuova (quella precedente era scaduta, login rifatto), pannello
Copilot aperto da zero, conversazione vuota. Prima domanda della lista,
testuale come nell'Excel:

```
Quale codice posso usare per fare una RDA di intermediazione immobiliare,
dammi tutti i dettagli relativi agli articoli che posso utilizzare?
```

Inviata alle **10:26**. Dopo **otto minuti** il pannello mostrava ancora
`Operazione in corso...`, senza risposta e senza errore. Non e' nemmeno
arrivato il `FlowActionTimedOut` dei giorni scorsi: il client resta appeso a
tempo indefinito, come il 03/12.

A quel punto ho fermato. Mandare le altre 32 domande avrebbe prodotto 32
blocchi identici: nessuna informazione in piu' e un'ora di sessione buttata.

## La misura che e' uscita comunque

In parallelo era in corso la run manuale di controllo lanciata alle 10:10 su
`Item Purchase History` (`MA101036.0001`, `C_110912@rina.org`), gli stessi
dati che venerdi' chiudevano in 35 secondi.

```
Dec 7, 10:10 AM    00:15:41    Failed
Dec 6, 01:11 PM    00:07:21    Failed
Dec 5, 02:27 PM    00:00:35    Succeeded
```

**15 minuti e 41 secondi.** Il doppio abbondante di ieri, ventisei volte la
run sana di venerdi'. L'andamento dei tre giorni e' monotono: 35 secondi,
7 minuti, 15 minuti.

## Cosa serve perche' la batteria si possa fare

Niente che dipenda da noi. Serve che l'ambiente risponda. Il materiale e'
pronto e non va rifatto:

- le 33 domande estratte e numerate, con gli esiti dell'Excel accanto per il
  confronto 1:1;
- l'agente pubblicato e corretto, con le istruzioni riscritte del 04/12;
- i flussi rivisti, con i rami paralleli e i filtri gia' sistemati.

Appena l'ambiente torna, la batteria parte senza preparazione.
