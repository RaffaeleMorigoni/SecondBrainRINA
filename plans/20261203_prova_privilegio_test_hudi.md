# Prova del privilegio creato da noi — 03/12/2026

Ambiente UAT `rina-uat-clm`, societa' RSPA. Scopo: verificare *prima* di
chiedere a RINA che l'impianto della richiesta sia quello giusto, cioe' che
concedere la lettura sulle **viste entita' dati** sblocchi davvero i flussi.

## Cosa abbiamo creato

| Oggetto | Contenuto |
|---|---|
| Privilegio `[TEST HUDI] MMD Assistant - lettura entita dati` | `DirPersonUserEntity` e `SystemUserEntity`, **sola lettura**; ogni altra operazione "Non impostare" |
| Ruolo `[TEST HUDI] MMD Assistant` | contiene solo quel privilegio |
| Assegnazione | `C_110910` (Chiara DAMBROSIO), modalita' **Manuale** |

Entrambi pubblicati con **"Pubblica selezione"**, mai "Pubblica tutto": in coda
ci sono tre oggetti `[RINew]` di RINA non pubblicati, che non abbiamo toccato.

Scelta deliberata: **due entita' sole**, non le diciotto della richiesta. Cosi'
l'esito e' interpretabile e ogni errore successivo ci da' il nome esatto della
prossima entita', invece di farcelo indovinare.

## Esito: l'impianto e' corretto

Prima domanda, `Quali sono i conti contabili della categoria Npform110?`
L'errore in chat **cambia**: da `FlowActionBadGateway` a `FlowActionTimedOut`.
Stessa cosa su `Cerca l'articolo MA101036.0001`, che e' un flusso diverso.

Il cambio di codice non e' cosmetico. Letto sulla run di `Search Items`
(03/12, 10:46, durata 00:02:00):

- **`Serve la societa'` e' verde.** E' il passo che ieri falliva, ed e' quello
  che legge `DirPersonUserEntity`. Il privilegio ha funzionato.
- `Filtra parole` verde.
- `Lista prodotti 1` fallisce dopo 28 secondi, **403 Forbidden**:

  > An error has occurred. User is not authorized to read view
  > **EcoResProductV2Entity**. Request denied.

- Le altre tre letture parallele (`Lista prodotti 2/3/4`) restano appese, e il
  flusso scade.

## Perche' adesso scade invece di fallire

Power Automate lo dice in chiaro in testa alla run:

> Your flow timed out. Flows running in **Express mode** must complete within
> 2 minutes.

Ieri il flusso moriva al primo passo in meno di un secondo; oggi arriva al
ramo parallelo, una lettura viene rifiutata, le altre restano in attesa e si
sfonda il limite dei due minuti. **Il timeout e' un sintomo del progresso**,
non un problema nuovo.

Nota a margine utile per dopo: con questo impianto un singolo rifiuto in un
ramo parallelo costa due minuti di attesa all'utente invece di un errore
immediato. Vale la pena guardarlo quando i privilegi saranno a posto.

## Cosa cambia per la richiesta a Emanuela

`20261203_richiesta_privilegi_emanuela.md` smette di essere una richiesta al
buio. Possiamo dire che:

1. il diritto che manca e' sulla **vista entita' dati**, non sulla tabella —
   la tabella `DIRPERSONUSER` gli utenti la leggono gia', tramite
   `DirectoryClientEssentials` dentro il ruolo standard "Utente di sistema";
2. concedere la lettura sulla vista entita' **sblocca il passo**, verificato
   in UAT su due entita';
3. l'elenco delle diciotto non e' una stima: ogni entita' mancante si presenta
   da sola, con il nome AOT esatto, nel messaggio di errore della run.

## Dove siamo rimasti

Per aggiungere `EcoResProductV2Entity` e le altre al privilegio serve la
Configurazione sicurezza (`mi=SysSecConfiguration`), che richiede l'utenza
amministrativa `C_110912`: la sua sessione Entra e' scaduta e il rientro
chiede la password.

Attenzione nel selettore account: **Chiara risulta ancora "Signed in"** e
rientra senza password. Non disconnetterla, altrimenti serve la sua password
per rifare le prove.
