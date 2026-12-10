# Lista della spesa — stato al 10/12/2026

Tre elenchi: cosa funziona e regge, cosa e' rotto, cosa va fatto e da chi.
Ogni voce e' ancorata a un file del repo. Dove non ho una prova lo dico.

---

## 1. Cose che vanno bene (verificate)

- **La batteria Wave 1 in F&O: 26 OK e 3 KO su 33**, contro 12 OK del baseline
  di settembre-ottobre (`20261209_report_batteria_33_fo.md`). Riserva onesta:
  il 12 viene dalla colonna `stato` del foglio originale, compilata in modo
  disomogeneo; ricontando potrebbe uscire 13 o 14, non 20.
- **Il difetto societa' sullo storico acquisti e' chiuso.** Quattro cause in
  fila corrette e verificate sul dato reale
  (`20261207_diagnosi_item_purchase_history.md`). La sentinella
  `COMPANY_NOT_PROVIDED` impedisce all'agente di dire "non risultano ordini"
  quando in realta' non sa in che societa' guardare.
- **Non chiede piu' in che lingua rispondere** ([[rina-non-chiedere-la-lingua]]).
- **Fornisce la matrice di contabilizzazione con i conti**, che prima in
  diversi casi mancava.
- **I tempi tipici sono ~32 secondi**, non 1-2 minuti
  (`20261209_misura_tempi_risposta.md`). Due terzi sono orchestrazione della
  piattaforma, fuori dal nostro controllo.
- **La regola generica sulla lingua e' nelle istruzioni di `b4a1f29d`** ed e'
  efficace su 2 delle 4 domande che prima rispondevano in inglese
  (`20261210_test_lingua.md`).
- **Express mode su Search Items e' spento** (`20261210_verifica_identita_flussi.md`):
  niente tetto rigido di 2 minuti.
- **La topologia degli agenti ora e' nota e verificata**
  (`20261210_verifica_agente_fo.md`): in F&O risponde `b4a1f29d`.
- **Quando Q1 risponde, il contenuto e' stabile e corretto**: stessi due codici
  e stessi conti su tre ripetizioni.

---

## 2. Difetti aperti, in ordine di gravita'

1. **Non determinismo sul contenuto.** Stessa domanda, due risposte opposte a
   un'ora di distanza, una delle due falsa (`20261210_test_lingua.md`). E'
   il difetto numero uno: toglie fiducia a tutto il resto.
2. **Ricerca ampia intermittente.** Q1 fallisce 2 volte su 5: una
   `FlowActionTimedOut` a ~90s, una appesa oltre 5 minuti. Le altre tre
   risponde entro ~90s.
3. **Lingua.** Due fenomeni distinti: casuale su alcune domande (Q3 oscilla),
   sistematica su Q1 (inglese 3 su 3, una volta mista). Da indagare solo il
   secondo.
4. **Permessi con utenza non amministrativa.** Errori di autorizzazione su
   `DirPersonUserEntity` ed `EcoResProductV2Entity`
   (`20261202_resoconto_test_utenza_non_admin.md`). Pesa di piu' ora che
   sappiamo che i flussi leggono con la connessione di chi invoca.
5. **La societa' di sessione non arriva sempre.** La Q33 della batteria del
   09/12 risponde con la sentinella.
6. **Il server MCP e' ancora registrato sul figlio** e, quando viene scelto,
   l'utente riceve la card delle credenziali e nessuna risposta
   (`20261210_verifica_agente_fo.md`, guida punto 1.6).
7. **Il pulsante Copilot non compare in F&O con l'utenza admin.** Mai capito
   perche'. Puo' colpire utenti reali.
8. **Difetti puntuali dalla batteria**: Q13 "prodotti chimici", Q9, la
   numerazione "1 oppure 2", `plab.1030` non trovato
   (`20261209_report_batteria_33_fo.md`).
9. **Codici mostrati che non vengono dalla ricerca** (punto C.1 del
   `20261103_punto_esatto.md`): il fix del 10/11 va nella direzione giusta ma
   **non e' mai stato verificato su questo caso**.

---

## 3. Da fare prima del go-live

- **Prova con un'utenza rappresentativa, non amministrativa.** Non e' piu'
  facoltativa: i flussi leggono con la connessione di chi invoca
  (`20261210_verifica_identita_flussi.md`).
- **Snapshot fedele delle istruzioni**, copiate dall'editor con il conteggio
  dell'editor annotato. Le baseline del 17/11 sono in `agent/`, ma i numeri non
  tornano con lo stato pubblicato: vanno rifatte, padre e figlio.
- **Decidere sull'MCP**: spegnerlo o connetterlo consapevolmente.
- **Censimento aggiornato delle registrazioni degli strumenti.** Quello
  dell'11/11 e' superato dal 17/11, che e' superato dal 28/11. Serve la foto di
  oggi, voce per voce, con destinatario, stato e input.
- **Liberare spazio nelle istruzioni del padre**: 7.989 su 8.000, 11 caratteri.
  Senza questo il primo difetto post-go-live non e' correggibile.
- **Verificare i prerequisiti sui dati di produzione** (sezione 2 della guida).
- **Ispezionare lo zip della solution**, togliere le due connection reference
  Microsoft, fare una prova di import e una di ripristino.
- **Migrare il modello prima del 23/12**, ritiro della variante Oct 2026
  (`20261204_cambio_modello_agente.md`).
- **Decidere che fare dello standalone `dfd051a3`**: allinearlo o ritirarlo.
- **Raccogliere il riscontro dei tester sulla selettivita'** dopo il fix del
  10/11.

---

## 4. Da fare nostro (documentazione e pulizia)

- **Riprovare il caso del secondo turno**: l'input `CurrentUser*` del figlio e'
  su *Custom value = Activity.Text*, non AI-filled come dice la memoria sul
  2418 (`20261210_verifica_agente_fo.md`).
- **Riscrivere il ticket Microsoft** sul perimetro corretto
  (`20261203_ticket_microsoft.md`): finche' non e' fatto resta bloccata la mail
  di escalation (`20261207_mail_rina_escalation_microsoft.md`).
- **Cancellare l'ordine di prova `RSSEPO24020137`** in RSSE.
- **Cancellare gli oggetti di test** `TEST HUDI - FO OData` e
  `aTEST HUDI - HTTP OData prova`.
- **Segnalare i tre oggetti di sicurezza `[RINew]` non pubblicati.**
- **Scrivere ai tester** che solo un reload completo della pagina ripulisce una
  sessione avvelenata.
- **Decidere sulla Evaluation di Copilot Studio**: aggiungere la societa' ai 50
  casi o dichiararla non applicabile (`20261207_confronto_50_domande_fo_vs_copilotstudio.md`).
- Facoltativi, solo ordine: togliere `Lista utente` e `Lista societa` dal
  flusso (**non** per prestazioni), rinominare le tre Condition in Search Items.

---

## 5. Decisioni del cliente, non nostre

- **Utenza di servizio dedicata** per le connessioni in produzione, con
  permessi F&O corretti e password che non scade.
- **Capacita' o licenza per Express mode**, se si decide di usarlo.
- **Accettare il non determinismo come limite noto** o aprire il tema con
  Microsoft.
- **Anagrafica MMD non estesa a RSPA in UAT**: non e' un difetto dell'agente
  ([[rina-rspa-anagrafica-mmd-vuota]]).

---

## 6. Cosa non e' colpa nostra, e va detto

- **Due terzi del tempo di risposta** sono orchestrazione della piattaforma
  Copilot Studio.
- **La creazione RDA e' Wave 2**, fuori perimetro: le domande che la chiedono
  non sono difetti di Wave 1.
