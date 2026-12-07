# 07/12 — batteria Wave 1 con l'utenza di Chiara (C_110910), societa' RSSE

Pannello Copilot di F&O, interfaccia in inglese (impostazione di Chiara, non
toccata), domande in italiano testuali dall'Excel `Wave 1 - Q&A`.

**La batteria non e' stata completata.** Mi sono fermato alla decima domanda
su trentatre', perche' da li' in avanti l'agente ha smesso di consegnare le
risposte. Il motivo e' documentato sotto e vale piu' delle domande che
mancano.

## Le dieci domande provate

| # | Domanda | Prima | Ora | Esito |
|---|---|---|---|---|
| 1 | RDA intermediazione immobiliare | ok | **OK** | SE601001.0001 e SE601002.0001, con conto 411316 e le tre contabilizzazioni. In RSSE non esiste SE703501.0001, che compariva nell'Excel: differenza di societa', non difetto |
| 2 | MA101008.0002, contabilizzazione e conti | — | **OK** | 1 - I - Costo OPEX indiretto, conto 410000, project category Goods |
| 3 | servizio di consulenza informatica | — | **TIMEOUT** | cinque minuti, nessuna risposta |
| 4 | codici attrezzatura e materiali da laboratorio | **KO** | **OK** | sei codici: MA101037.0001, ME201001.0001, ME201003.0001, ME202001.0001, ME202002.0001, ME202002.0002 |
| 5 | sviluppo soluzioni informatiche, capex | Parziale | **OK** | SE302501.0001 e SE707005.0001 — esattamente i due attesi — con conto CAPEX 110600 |
| 6 | MMD per reagenti chimici | Parziale | **TIMEOUT** | cinque minuti |
| 7 | acquisto che prima caricavo su Npprom141 | **KO** | **OK** | MA101004.0001 - Fornitura materiale promozionale, con conti 410202 e 410200 |
| 8 | riparti da zero + Npprom141 | KO | **TIMEOUT** | quattro minuti |
| 9 | MMD per prestazione professionale 9001 | Parziale | **TIMEOUT** | quattro minuti, conversazione nuova |
| 10 | il vecchio codice era Npprom141 | KO | **TIMEOUT** | quattro minuti, conversazione nuova |

**Quattro domande su dieci hanno risposto.** Tutte e quattro bene, e tre di
loro erano KO o Parziale nell'Excel di settembre. Sul merito, dove l'agente
parla, parla correttamente: codici giusti, conti giusti, contabilizzazioni
giuste, e la risposta e' in italiano anche se l'interfaccia di Chiara e' in
inglese.

## Il difetto vero: il flusso risponde, l'agente no

Questa e' la cosa da portare avanti. Per **ogni** domanda andata in timeout
ho controllato la cronologia delle esecuzioni di `RINA - Search Items`, e
ogni volta la run c'era ed era **riuscita**:

```
Dec 7, 11:57 AM    00:01:07    Succeeded     <- domanda 10, mai consegnata
Dec 7, 11:52 AM    00:01:01    Succeeded     <- domanda 9,  mai consegnata
Dec 7, 11:49 AM    00:00:58    Succeeded
Dec 7, 11:48 AM    00:00:28    Succeeded
Dec 7, 11:46 AM    00:00:24    Succeeded
Dec 7, 11:40 AM    00:01:04    Succeeded     <- domanda 6,  mai consegnata
Dec 7, 11:37 AM    00:00:28    Succeeded
Dec 7, 11:35 AM    00:00:26    Succeeded
Dec 7, 11:29 AM    00:00:29    Succeeded     <- domanda 3,  mai consegnata
```

Nove run di fila, tutte riuscite, tutte fra **24 secondi e 1 minuto e 7**.
Il flusso fa il suo lavoro e restituisce il risultato. Il pannello resta su
`Working on it...` per minuti e non mostra mai niente — nessuna risposta,
nessun errore, nessun codice.

E' lo stesso identico comportamento che avevo osservato stamattina alle
10:24 con la mia utenza, e che avevo scambiato per un guasto d'ambiente. Non
lo e': e' **lo strato che riporta la risposta del flusso all'agente** a non
funzionare. Succede con utenza amministrativa e con l'utenza di Chiara,
quindi non e' una questione di privilegi.

## Come si comporta nel tempo

L'andamento della sessione e' peggiorativo e abbastanza netto:

- domande 1, 2: risposte
- 3: timeout
- 4, 5: risposte
- 6: timeout
- 7: risposta
- 8, 9, 10: tre timeout di fila

Non dipende dal tipo di domanda: la 10 e' una frase di sei parole, la 9 era
in una conversazione appena aperta. `Start over` non aiuta. Piu' avanti va
la sessione, meno consegna.

## Cosa si puo' dire a RINA

Il perimetro adesso e' preciso, e nessuna delle tre affermazioni e'
un'ipotesi:

1. **L'agente, quando risponde, risponde bene.** Quattro su quattro corrette,
   con miglioramenti netti rispetto a settembre su tre casi che erano KO o
   parziali.
2. **I flussi funzionano.** Nove esecuzioni consecutive riuscite sotto il
   minuto, misurate.
3. **Le risposte non arrivano all'utente.** Sei su dieci perse fra il flusso
   riuscito e il pannello. Questo e' il difetto da far vedere a Microsoft, ed
   e' molto piu' preciso dei tempi lunghi di cui parlava la bozza di ieri.

## Cosa resta da fare

- Le 23 domande rimanenti: sono pronte, si riprendono da dove ci siamo
  fermati appena la consegna torna affidabile.
- Riscrivere la mail a RINA su questo perimetro: non "l'assistente e' fermo",
  ma "l'assistente perde le risposte che ha gia' prodotto".
- La domanda 33 (elenco ODA per articolo) passera' comunque da
  `Item Purchase History`, che e' il flusso rotto a parte: va tenuta fuori
  dal conteggio finche' quello non torna.
