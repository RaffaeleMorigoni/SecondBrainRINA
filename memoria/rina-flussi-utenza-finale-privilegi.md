---
name: rina-flussi-utenza-finale-privilegi
description: "Dal 27/11 i flussi leggono F&O con l'utenza di chi chatta: servono privilegi sulle entita' lette e la suite Evaluation non regge piu'"
metadata:
  type: project
---

Ricostruito il 10/12/2026 dai piani di fine novembre e inizio dicembre.

**Cosa e' cambiato il 27/11.** Nei cinque flussi (Search Items, Get Item Accounting Types,
Item Purchase History, Get Category Accounts, Check Vendor) la connessione *Fin & Ops Apps* e'
passata da `C_110912@rina.org` (utenza amministrativa, cioe' la nostra) a
**Provided by run-only user**. Sugli strumenti in Copilot Studio: **End user credentials**.
Motivo: l'agente deve vedere i dati con i diritti dell'utente, non dell'amministratore.
Dettaglio in `plans/20261127_modifica_applicata_utenza_utente_finale.md`.

**Conseguenze accertate**
- **Privilegi**: un'utenza non amministrativa riceve
  `User is not authorized to read view DirPersonUserEntity` (PersonUsers) e
  `EcoResProductV2Entity` (ProductsV2). Elenco completo delle entita' lette dai sei flussi in
  `plans/20261201_censimento_entita_sei_flussi.md`; ruolo di prova `[TEST HUDI] MMD Assistant`
  in `plans/20261203_privilegi_completati_e_secondo_muro.md`. **In produzione serve un ruolo
  F&O per gli utenti dell'agente.**
- **DLP**: ogni utente deve creare una propria connessione, e la policy puo' impedirlo
  ([[rina-dlp-knowledge-bloccata]]).
- **Suite**: nel canale Evaluation nessuno puo' dare il consenso, i casi finiscono
  `Not answered` ([[rina-suite-regressione]]).
- **Le prove con `C_110912` non dicono nulla sui privilegi dell'utente finale**: per questo le
  batterie di dicembre sono fatte con l'utenza di Chiara (`C_110910`).

**Contraddizione da chiudere.** `plans/20261209_misura_tempi_risposta.md` (punto 3) e il recap
ai colleghi del 09/12 dicono che "l'utenza usata non incide: le letture girano sulla connessione
del flusso". Nessun commit riporta i flussi sulla connessione dell'autore. Verificare in Power
Automate, flusso per flusso, *Run-only user > Connections Used*, prima di ripeterlo al SAL.

**Why:** cambia la guida di rilascio (utenza di servizio contro ruolo per utente) e il modo di
leggere ogni prova. **How to apply:** prima di confrontare due prove, annotare con quale utenza
sono state fatte e in quale modalita' era la connessione.

**Verificato in ambiente il 10/12/2026.** Su `RINA - Item Purchase History` e
`RINA - Search Items` il pannello *Manage run-only permissions* riporta
*Use flow author's connection for new actions* **non spuntato** e, sotto *Connections Used*,
`Fin & Ops Apps (Dynamics 365)` = **Provided by run-only user**. Quindi non e' piu' un'ipotesi:
le letture girano con la connessione di chi invoca. Dettaglio in
`plans/20261210_verifica_identita_flussi.md`.
