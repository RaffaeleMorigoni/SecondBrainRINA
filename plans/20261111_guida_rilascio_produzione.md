# Rilascio in produzione — Procurement & MMD Assistant

**Data:** 11/11/2026
**Stato:** guida preparatoria, nessuna operazione eseguita
**Aggiornata il 10/12/2026** dopo l'audit del repo: aggiunti 1.6-1.10, corretti 1.3, A.2, A.4, A.5, punto 10 e il giudizio finale. Secondo giro sullo stato di dicembre: 1.3 (modello del padre), 1.6 (MCP), 1.11 (identità dei flussi), A.5 e 10-bis.

---

## 0. Il punto che cambia tutto il piano

Questo agente **non è un singolo oggetto esportabile**. È composto da cinque strati, e solo due viaggiano dentro una solution:

| strato | si esporta? | come arriva in prod |
|---|---|---|
| Agente figlio custom (`b4a1f29d-c9f8-4c8d-889c-f1906ea65b5f`) | **sì** | solution managed |
| Flussi Power Automate (`RINA - Search Items` + gli altri) | **sì** | solution managed |
| **Istruzioni dell'orchestratore padre** (`Copilot for finance and operations apps`) | **no** | **da ricopiare a mano** |
| **Knowledge** (Excel codici, guida CAPEX/OPEX) | **no** | **da ricaricare a mano** |
| Condivisioni agli utenti, modello, Express mode, connection reference | **no** | **da riconfigurare per ambiente** |
| **Strumenti registrati sull'orchestratore** (i tool del sidecar, con `CompanyId` = `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`; le registrazioni verso i figli con i loro input; gli MCP) | **no**: sono configurazione dell'orchestratore | **da ricreare a mano, input, credenziali e stato On/Off compresi** |

L'orchestratore padre è l'agente **di sistema** di F&O: esiste già in ogni ambiente, con le sue istruzioni vuote o di default. Le nostre 7.989 caratteri di istruzioni sono configurazione di *quell'ambiente*, non un artefatto nostro. In produzione vanno riscritte.

**Conseguenza pratica: più della metà del lavoro di rilascio è manuale, e quindi sbagliabile.** Il piano sotto serve a renderlo ripetibile.

---

## 1. Blocchi da chiudere PRIMA di fissare la data

### 1.1 Il limite 8.000 caratteri — bloccante

Le istruzioni del padre sono a **7.989 / 8.000**. Undici caratteri di margine.

Perché è bloccante e non un dettaglio: dopo il go-live il primo difetto segnalato dal business si corregge in quelle istruzioni, e **non c'è spazio per correggerlo**. Peggio: il campo tronca a 8.000 **senza avvisare**, quindi un incollaggio un po' lungo decapita silenziosamente l'ultimo blocco — e l'ultimo blocco è dove stanno le regole che contano.

Azione: prima del rilascio, una passata di compattazione delle istruzioni del padre per riportarle sotto **7.000**, a parità di comportamento, verificata con la suite di regressione. Serve margine di manovra, non estetica.

### 1.2 Risposte non deterministiche — da dichiarare, non bloccante

Le parole chiave con cui l'agente interroga l'anagrafica cambiano a ogni esecuzione: la stessa domanda può dare esiti diversi. Non impedisce il rilascio (l'agente è uno strumento di supporto alla scelta del codice, non un calcolo contabile), ma va **dichiarato formalmente** nel verbale di accettazione, altrimenti al primo caso discordante diventa un difetto post-go-live.

### 1.3 Il modello "Latest" si muove sotto i piedi — rischio da presidiare

L'agente gira su **GPT Chat Latest**. Non è una versione fissata: è un'etichetta che Microsoft fa avanzare. Il 30 ottobre GPT-5.5 Chat è stato ritirato con preavviso breve e abbiamo dovuto migrare; **succederà di nuovo**, e in produzione significa che il comportamento dell'agente può cambiare in un giorno senza che nessuno abbia toccato niente.

Non è del tutto evitabile. Esistono opzioni a versione fissa (il 30/10 sono stati provati GPT-5 Chat e Claude Sonnet 4.6), ma l'unica col formato giusto è risultata Chat Latest: la scelta è un compromesso, non un obbligo, e va rivalutata prima del go-live.

**Scadenza vicina (10/12):** `GPT Chat Latest (Oct 2026)` si ritira il **23/12/2026**. Il 04/12 è stato portato a Nov 2026 solo l'agente `dfd051a3`; la baseline del padre del 17/11 lo dà su Oct 2026 e nel repo non c'è un cambio successivo. Verificare il modello del padre prima del 23/12 (`memoria/rina-ritiro-gpt55-30-ottobre.md`).

Va messo a contratto come rischio noto, con un presidio: rilanciare la suite di regressione dopo ogni avviso di ritiro modello.

### 1.4 Selettività dopo il fix onsite — aspettare il riscontro

Il fix del 10/11 ha reso l'agente più selettivo: la domanda sulla manutenzione è passata da sei codici proposti a uno. Per una richiesta precisa è giusto, per una generica potrebbe essere troppo stretto. **Ho chiesto riscontro ai tester e non è ancora arrivato.** Non andrei in produzione senza quella conferma: è l'unica modifica recente di cui non conosco l'impatto sul campo.

### 1.5 Limiti noti da mettere per iscritto, non da risolvere

- Domanda in una lingua con interfaccia F&O in inglese: può rispondere in inglese.
- Ricerca per parole in francese: intermittente.
- Società con solo codici legacy (RCSM, RSPA): l'agente non trova codici MMD nuovi perché **non ci sono**. Non è un difetto suo.

### 1.6 I due server MCP — bloccante (aggiunto il 10/12)

All'11/11 `MCP Dynamics 365 ERP Procurement & MMD` e `MCP Dynamics 365 ERP RDA` risultavano
**On**. **Stato a dicembre:** l'MCP Procurement è stato spento il 18/11 ed è ancora Off il 04/12;
l'MCP verso `RDA Creation Assistant` risulta On il 28/11 (agente spento). In produzione vanno
ricreati **spenti**. Non ereditano le credenziali dell'autore: quando l'orchestratore li sceglie, l'utente
riceve la card *"Open connection manager to verify your credentials"* e non ottiene risposta
(caso reale del 28/10, sessione registrata come *Resolved*). Non servono a nessuna funzione e
scavalcano flussi, traduzioni e filtro società. **Decisione nostra: spegnerli** (o connetterli
consapevolmente) prima del go-live. Vedi `memoria/rina-mcp-dynamics-solo-nel-test.md`.

### 1.11 Con quale identità leggono i flussi — decidere con RINA (aggiunto il 10/12)

Dal 27/11 i cinque flussi in UAT sono su *Provided by run-only user* e gli strumenti su *End user
credentials*: ogni utente legge F&O con i propri diritti (`memoria/rina-flussi-utenza-finale-privilegi.md`).
Conseguenze per la produzione: serve un **ruolo F&O** con i privilegi sulle entità lette dai sei
flussi (censimento in `plans/20261201_censimento_entita_sei_flussi.md`), la **policy DLP** deve
consentire la connessione dell'utente, e la suite Evaluation non è più eseguibile. L'alternativa
è un'utenza di servizio (punto A.5), con le letture fatte con diritti non dell'utente. È una
scelta di sicurezza da fare con RINA. Il recap del 09/12 dice che "l'utenza non incide": va
verificato quale modalità è attiva oggi prima di scriverla nella baseline.

### 1.7 Codici mostrati che non vengono dalla ricerca — da chiudere o dichiarare

Il difetto aperto più grave al 03/11 (`plans/20261103_punto_esatto.md`, punto C.1): quando la
ricerca torna vuota l'agente può rispondere con codici presi da Knowledge o dal modello, in un
formato impeccabile. Il fix del 10/11 (*"only the items that answer the request… If none of them
fits, say so"*) va nella direzione giusta ma non è stato verificato su questo caso.
Prima del go-live: una verifica di provenienza (codici in risposta contro output delle
`Lista prodotti`) su almeno tre casi. Se resta aperto, va nel verbale come limite noto.

### 1.8 Quale agente si collauda — da chiarire

La suite da 50 casi gira su `dfd051a3`, e nel pannello di test `CompanyId` arriva vuoto, così il
flusso ripiega sulla società predefinita. **Quindi la suite non è il collaudo del percorso di
produzione**: i passi 3 e 15 vanno fatti anche in F&O, con i casi canonici — come si è fatto il
09/12 con la batteria delle 33 domande (`plans/20261209_report_batteria_33_fo.md`).

*Precisazione (10/12):* in F&O risponde la **copia incorporata `b4a1f29d`**, verificato il 29/11
(`plans/20261129_flusso_puo_ricavare_societa.md`, Addendum 4). Quello che resta da verificare è
**quale registrazione** invochi i flussi: dal 28/11 quattro strumenti sono registrati anche
sull'orchestratore. Il rapporto della batteria di dicembre non riporta gli id, quindi serve una
traccia F&O con id di agente, registrazione e flusso prima di decidere cosa portare in prod.

### 1.9 Express mode — decidere prima, non riattivare per default

Le note si contraddicono (`memoria/rina-express-mode-attivo.md`): il 15/10 è stato spento perché
impone un tetto di **2 minuti netti** (ricerca ampia TimedOut a 02:00 con Express, 00:51 senza), il
21/10 risulta riattivato, il 29/10 una run è andata in TimedOut a 00:02:00. Misurare con e senza
(tre run per lato, ricerca ampia compresa) e scrivere l'esito nella baseline.

### 1.10 Strumenti in solution ma non registrati

All'11/11 `RINA - Item Purchase History` era nella solution e acceso ma **non registrato su nessun
agente**; `Check Vendor` solo verso RDA Creation Assistant, che è spento. Search Items è
registrato quattro volte con stati incoerenti (`plans/20261111_inventario_solution.md`).
Lo stato è poi cambiato due volte: i due interruttori di Search Items sono stati invertiti il
**17/11** (`memoria/rina-search-items-padre.md`), e il **28/11** una registrazione è stata
riattivata sul padre insieme ad altri quattro strumenti, Item Purchase History compreso, con
*End user credentials* (`plans/20261128_altri_quattro_tool_sul_sidecar.md`). Quello dell'11/11
non è lo stato attuale, ma **nemmeno il 17/11 lo è**: il censimento va rifatto oggi, voce per
voce, prima di decidere cosa portare in prod.
Decidere quali registrazioni portare in prod e scriverle nella baseline: in produzione si
ricreano a mano.

---

## 2. Prerequisiti sui DATI di produzione

Questi sono i veri fallimenti silenziosi: tutto si installa, niente funziona, e nessuno capisce perché. **Da verificare in prod prima del go-live, non dopo.**

1. **Codici MMD nuovi presenti** nelle legal entity dove lavorano gli utenti. Se una società ha solo codici legacy, l'agente lì è inutile — e va detto prima.
2. **`ProductSearchName` popolato in italiano.** La ricerca gira su quel campo, per prima parola. Se in prod è vuoto o in altra lingua, la ricerca non trova nulla.
3. **`ProductTranslations`** presenti: sono la via d'uscita sul problema lingua.
4. **Descrizioni delle categorie nuove.** In UAT le 591 categorie nuove esistono ma sono mute: se in prod è lo stesso, la ricerca aggancia solo le legacy.
5. **Lavoratore collegato all'utenza** per chi userà il flusso RDA: senza quello la RDA non parte e l'Originator resta vuoto.
6. **Rilasci inter-societari** (parametro Cross Company) coerenti con UAT, o le etichette *disponibile / da richiedere* diranno il falso.

---

## 3. Procedura, nell'ordine

### Fase A — preparazione (giorni prima)

1. **Congelare UAT.** Dal momento in cui si fa l'export, nessuna modifica in UAT: ogni ritocco successivo è una divergenza da riportare a mano.
2. **Baseline documentata.** Snapshot di: istruzioni del padre (testo integrale), istruzioni del figlio, descrizioni di tutti gli strumenti e del trigger, **registrazioni degli strumenti con destinatario, stato e valori degli input**, descrizione del connected agent, elenco knowledge con l'agente su cui stanno, modello selezionato, stato Express mode. Questo è l'unico modo per ricostruire la configurazione manuale senza dimenticare pezzi.
   **Attenzione (10/12, corretta):** le copie più recenti **non** sono quelle di ottobre: il repo contiene le baseline del **17/11** in `agent/` (`20261117_baseline_istruzioni_padre.md`, 7.989/8.000, e `20261117_baseline_istruzioni_figlio_procurement_mmd.txt`), più i testi `_v2` dello stesso giorno. Vanno usate quelle. Resta però il problema del conteggio: la copia del 28/10 ha 8.030 caratteri nel file contro 7.775 dichiarati, e lo stato pubblicato a fine 17/11 risulta 7.408 sul padre e 31.085 sul figlio — numeri che non tornano con nessuna delle copie. La punteggiatura resa dalla pagina è un'ipotesi, non una causa dimostrata. Lo snapshot va preso **copiando dall'editor**, con il conteggio dell'editor annotato, e versionato in `plans/backup/`. Già che ci sei: nel padre il blocco `PROCUREMENT RESULTS` è attaccato al precedente senza a capo (`…before or after it.PROCUREMENT RESULTS`).
3. **Suite di regressione eseguita in UAT** e esiti registrati: è il metro di confronto, altrimenti in prod non sai distinguere un difetto nuovo da uno preesistente.
4. **Solution.** Esiste già: *Dynamics 365 F&O Procurement Expert*, unmanaged, publisher HUDi, versione 1.0.0.2 (`plans/20261111_verifica_solution_UAT.md`). Va **ripulita** prima dell'export: contiene l'orchestratore managed di Microsoft e due connection reference `msdyn_fnocopilot`, che in prod andrebbero a toccare l'app Microsoft. Aprire lo zip 1.0.0.2 per capire se l'export porta con sé le istruzioni del padre.
5. **Connection reference.** Tenere solo le nostre (le due `msdyn_fnocopilot` non vanno portate). Censire le connessioni usate dai flussi e decidere **con quale utenza di servizio** gireranno in produzione. Questa è una decisione da prendere con RINA, non da noi: fino al 27/11 in UAT giravano sull'utenza `C_110912`, poi su *Provided by run-only user* (punto 1.11). Se in prod si sceglie l'utenza di servizio, serve dedicata, con i permessi F&O corretti e una password che non scade; se si sceglie l'utente finale, servono ruolo F&O e policy DLP.

### Fase B — rilascio

6. Export della solution da UAT **come managed**.
7. Import in produzione. Durante l'import si mappano le connection reference sulle connessioni di prod (create prima, al punto 5).
8. **Riscrittura delle istruzioni dell'orchestratore padre** in prod, dalla baseline. Attenzione: incollare, poi **rileggere l'ultimo blocco** per verificare che non sia stato troncato.
9. **Ricaricamento della knowledge.** Verificare che risultino *Ready* (non basta caricarle: devono completare l'indicizzazione).
10. **Selezione del modello** e **Express mode** secondo la decisione del punto 1.9 (non riattivarlo per default): sono per ambiente e non seguono la solution.
10-bis. **Strumenti sull'orchestratore**: ricreare le registrazioni come da baseline. Due cose imparate a novembre: (a) Search Items intestato **solo** al padre bypassa le regole del figlio (corretto il 17/11, `memoria/rina-search-items-padre.md`); (b) i tool del sidecar e quelli del figlio **non sono alternativi**: spegnendo quelli del figlio la ricerca smette di funzionare (29/11, `memoria/rina-company-sessione-dataareaid.md`). `UserEmail` = `User.PrincipalName` (si trova cercando "Principal", non "User."); `CompanyId` = `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` esiste solo sui tool del sidecar. Controllare la colonna Errors della lista Tools. MCP spenti (punto 1.6).
11. **Verifica delle variabili globali** lingua: devono esistere e comportarsi come in UAT.
12. **Publish.**

### Fase C — abilitazione utenti

13. **Due autorizzazioni distinte, entrambe necessarie:** la condivisione dell'agente in Copilot Studio **e** l'accesso a F&O. Senza la prima l'utente vede *"You don't have access to talk to this bot"* anche se in F&O entra regolarmente.
14. Partire con un **gruppo pilota ristretto** (5-10 persone, le stesse che hanno testato), non con tutti. Allargare dopo una settimana pulita.

### Fase D — verifica in produzione

15. Rilanciare **la stessa suite di regressione** usata in UAT, in prod, con un'utenza reale e la società giusta. Confronto riga per riga con la baseline UAT.
16. Controllare in Power Automate che i flussi partano davvero e con quali parametri: in prod i permessi e le connessioni sono diversi, ed è lì che si rompono.

---

## 4. Rollback

Da decidere **prima**, non durante.

- **Solution managed:** si disinstalla, e porta via agente figlio e flussi. Pulito.
- **Istruzioni del padre:** non c'è versioning. Il rollback è reincollare la baseline. **Per questo il punto A.2 non è burocrazia:** senza lo snapshot del testo precedente non si torna indietro.
- **Via di fuga immediata:** togliere la condivisione dell'agente agli utenti. Spegne l'accesso in un minuto senza smontare niente, ed è la prima mossa se in prod qualcosa va storto.
- **Knowledge:** rimuovibili singolarmente. Ricordare che competono con la ricerca: una knowledge di troppo fa rispondere l'agente senza interrogare F&O.

---

## 5. Dopo il go-live

- **Il monitoraggio conserva 29 giorni.** Oltre quella finestra una segnalazione non è più indagabile: va detto ai tester, perché cambia il valore di segnalare subito.
- Guardare **Analytics > Sessions**, non Activity. E attenzione: l'esito *Resolved* può nascondere una sessione fallita.
- Dall'Analytics **non si ricava chi ha testato**: si ottengono volumi e DAU, non identità. Se serve sapere chi, va chiesto.
- Presidiare gli avvisi di ritiro modello (vedi 1.3).

---

## 6. Da chiarire con RINA prima di procedere

1. **Chi esegue il rilascio** — noi, il loro team Power Platform, o a quattro mani? Cambia tutta la logistica.
2. **Esiste già un ambiente di produzione F&O + Power Platform** configurato, o va predisposto?
3. **Utenza di servizio** per le connessioni dei flussi in produzione: chi la crea, con quali permessi.
4. **Chi firma l'accettazione** e su quale perimetro: in particolare se i limiti noti del punto 1.5 e il non determinismo del 1.2 sono accettati.
5. **Data obiettivo** e finestra: il rilascio ha una parte manuale, meglio non farla di venerdì sera.

---

## 7. Il mio giudizio in una riga

Tecnicamente si può rilasciare. **Non lo farei prima di aver fatto queste cose:** liberato spazio nelle istruzioni del padre (1.1), spento o connesso gli MCP (1.6), preso dall'editor uno snapshot integrale e fedele di padre, figlio e strumenti (A.2), ricevuto il riscontro dei tester sulla selettività (1.4), e verificato i prerequisiti sui dati di produzione (sezione 2). Sono giorni, non settimane. Senza la prima, il primo difetto post-go-live non è correggibile; senza lo snapshot, non c'è rollback.
