# Punto prima della call — 17/11/2026

Foglio da leggere cinque minuti prima. Due registri diversi: cosa dire ai colleghi e cosa
dire a RINA. Non sono la stessa cosa, e non per reticenza: a loro serve la causa, a noi
serve il meccanismo.

---

## In tre frasi

I feedback dei tester del 12 novembre avevano **sei cause distinte**, tutte trovate e tutte
corrette oggi, con una prova prima e una dopo per ciascuna.

**Due segnalazioni su tre non erano difetti dell'agente:** i codici che i tester si
aspettavano non esistono nelle loro società.

Quello che resta aperto **non si risolve lavorando sull'agente**: è il catalogo assente in
tre società su quattro, e una decisione su quanto può durare una risposta.

---

# Parte 1 — Con i colleghi

## Cosa è successo davvero

Nessuno dei difetti era "l'agente va tarato meglio". Erano sei cose concrete:

1. **La ricerca era intestata all'agente sbagliato.** Lo strumento `Search Items` risultava
   collegato all'orchestratore invece che all'agente specializzato. Conseguenza: girava
   senza nessuna delle regole che gli avevamo scritto — niente separazione fra articoli
   disponibili e da richiedere, parole chiave grezze, società non passata. **È la causa
   della maggior parte dei feedback.** Una regola scritta nelle istruzioni di un agente non
   vale nulla se lo strumento è registrato su un altro.
2. **Il server MCP non rispondeva.** Stato *Not connected*: l'agente lo interpellava e
   aspettava a vuoto. Costava fino a **100 secondi**. Spento: 15-40 secondi e risposte
   regolari. In più ci toglie di mezzo creazione e cancellazione record, che in questa fase
   non devono esserci.
3. **`CurrentUserRequest` era "Dynamically fill with AI"**: l'agente non riceveva le parole
   dell'utente ma una riscrittura, a volte vuota. È la causa delle risposte in lingua
   sbagliata che inseguiamo da settimane.
4. **Le istruzioni dell'orchestratore erano a 7.989 caratteri su 8.000** e il campo tronca
   in silenzio: l'ultimo blocco era mutilato. Riscritte a 7.408.
5. **La ricerca lavorava solo in italiano**, mentre 48 codici nuovi hanno la descrizione
   solo in inglese. Ora prova anche in inglese prima di dire che non trova nulla.
6. **La nota PS/SE** chiesta da Roberto: aggiunta e verificata.

## La cosa che dobbiamo dirci

**Due di queste cause erano già scritte nelle nostre note, e non erano state chiuse.**

- `rina-currentuserrequest-non-aggiornato` (30/10): *"CurrentUserRequest è AI-filled e non
  si aggiorna"*. Diagnosticato tre settimane fa.
- `rina-rspa-anagrafica-mmd-vuota`: *"in UAT RSPA ha 1 solo MMD nuovo: i test li faranno
  vedere come bug"*. **Aveva previsto esattamente i feedback del 12 novembre.**

Non è una questione di colpe: è che la diagnosi e la chiusura sono due cose diverse, e fra
l'una e l'altra si perde tempo e credibilità. Vale la pena decidere come teniamo il conto
di quello che abbiamo già capito e non ancora corretto.

## Cosa serve da noi adesso

- **Le prove su RCSM e APPO si possono fare**, e questo punto e' chiuso: non serve
  un'altra utenza. L'utenza di test entra in entrambe le societa' cambiando legal entity, e
  **da dentro F&O** l'agente riceve la societa' della sessione. Il limite era del pannello
  di prova di Copilot Studio, dove `CompanyId` arriva **vuoto** (`{}`) e la societa' viene
  dedotta dall'utente, quindi esce sempre RSPA. Verificato il 17/11 su APPO: risposta
  corretta a due sezioni, con l'etichetta *non rilasciato* e la nota SE.
  **Conseguenza di metodo: i casi legati alla societa' vanno provati in F&O, mai nel
  pannello.**
- **I marcatori di citazione della knowledge: verificati in F&O, e c'e' un difetto.** Non
  escono caratteri strani, ma la citazione compare come un **`1` isolato** in coda alle
  frasi, senza il riquadro "1 reference" che si vede nel pannello. E' un link
  (`title="Citation-1"`), ma **cliccandolo si apre una pagina vuota**: non mostra la fonte.
  Per l'utente e' un numero orfano che non spiega nulla. Da segnalare: spiega anche il
  "marcatore 1 isolato" annotato il 21/10 come sospetto.
- **Decidere cosa facciamo sui tempi**, perché ogni regola che aggiungiamo ne costa.

---

# Parte 2 — Con Enrico, Emanuela e Roberto

## L'ordine in cui lo direi

**1. Il PDF: sì, viene usato, e l'agente lo cita.**
La prova da raccontare è una sola, perché è quella che chiude la questione: domanda sui
lavori straordinari sui solai di **un ufficio in affitto**, risposta **CAPEX**, con la
motivazione delle migliorie su beni di terzi. È controintuitivo — senza il documento si
direbbe OPEX, visto che l'immobile non è di proprietà. Quella risposta non può venire da
altro che dal PDF.
E ai limiti del documento si ferma: sulle soglie in euro dice che la guida non le contiene,
sull'ammortamento cita le percentuali solo per dire che non le fornisce.

**2. Da chiarire subito, perché è un'aspettativa sbagliata:** la guida è conoscenza, non un
allegato. L'agente ne applica il contenuto ma non potrà mai consegnare il file. Se vogliono
che gli utenti lo consultino, va reso disponibile per altra via.

**3. I feedback: due su tre non erano difetti.** Dirlo con il numero, che è inattaccabile:
il catalogo nuovo è popolato in RSSE con 572 codici; in APPO ce ne sono 2, in RSPA 1, in
RCSM nessuno. L'agente non proponeva quei codici perché non ci sono.

**4. Il resto erano difetti veri e sono corretti.** Non elencare tutte e sei: raccontarne
due, in termini di effetto per l'utente —
*"proponeva un articolo di un'altra società senza dirlo"* e *"non trovava articoli che
esistono, perché la descrizione è in inglese"*.

**5. La nota di Roberto è fatta**, e chiedergli la conferma sul significato dei prefissi.

**6. I due punti che decidono loro**, da mettere alla fine perché è lì che serve la
risposta: i tempi, e le società senza catalogo.

## Cosa NON dire

- **Nessuna data di rilascio.** Enrico ha deciso di non procedere e le verifiche gli hanno
  dato ragione: rilanciare su quando partire ci mette in una posizione peggiore.
- **Niente architettura interna** — orchestratore, agente figlio, server MCP, prompt. A loro
  serve la causa e l'effetto. Se chiedono il dettaglio, c'è il registro.
- **Non dire "ora funziona"** in generale. Dire: funziona sui casi che ho provato, e le
  prove sono tutte su RSPA.

## Le domande che faranno, e cosa rispondere

**"Quando andiamo in produzione?"**
Non dare una data. Mancano: le prove sui casi di RCSM e APPO (fattibili da noi, bastano
poche ore), la sistemazione del link di citazione che in F&O apre una pagina vuota, e le
due decisioni di cui sopra. Appena ci sono, il quadro è completo.

**"Perché ci sono voluti tanti giri per arrivarci?"**
Perché le cause erano sei e si mascheravano a vicenda: finché la ricerca girava senza le sue
regole, qualunque correzione al testo delle istruzioni non poteva dare effetto. È il motivo
per cui sembrava un problema di messa a punto e non lo era.

**"È affidabile adesso?"**
Sui casi provati sì, e ogni correzione ha una prova prima e dopo. Le prove sono su RSPA:
sulle altre società non posso ancora dire nulla.

**"I tempi sono accettabili?"**
Onestamente no, nei casi complessi. Siamo scesi molto togliendo il componente che non
rispondeva, ma le regole aggiunte per correggere i difetti costano secondi. È il compromesso
su cui serve la loro indicazione.

## Le domande da fare a loro

1. **Le società senza catalogo nuovo**: è il comportamento voluto per questa fase, o RCSM,
   RSPA e APPO devono ricevere i codici nuovi prima del rilascio? *(è la domanda più
   importante della call)*
2. **Roberto**: la formulazione della nota PS/SE è corretta? Per i PS va detto anche che
   serve il riferimento alla commessa?
3. ~~Utenze di RCSM e APPO~~ — **non serve piu'**: le prove si fanno cambiando legal
   entity da F&O.
4. **`SE707501.0002`** — codice atteso da un tester che non esiste in nessuna società: da
   dove viene?
5. **Carbon Credit in RSPA**: cercato in tutte le descrizioni, non esiste. Va creato?
6. **Emanuela**: cosa è stato comunicato ai tester su cosa l'agente può e non può fare in
   questa fase? Parte delle segnalazioni nasce da lì.

---

## I numeri da avere in testa

| | |
|---|---|
| codici nuovi: RSSE / APPO / RSPA / RCSM | **572 / 2 / 1 / 0** |
| codici nuovi con descrizione solo inglese | **48** |
| articoli PS / SE in RSSE | **327 / 175** |
| correzioni fatte e pubblicate oggi | **6** |
| tempi: con il componente guasto → senza | **fino a 100s → 15-40s** |
| tempo sul caso più complesso, oggi | **116s** |
| istruzioni orchestratore | 7.989 **/ 8.000** → riscritte a **7.408** |
