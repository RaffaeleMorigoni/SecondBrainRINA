# Verifica: con quale identita' leggono i flussi — 10/12/2026

**Dove:** Power Automate, ambiente `rina-uat-clm`
(`a485debc-a3ef-e411-8613-fcec887d964f`), utenza `C_110912@rina.org`.
**Modo:** sola lettura. Aperto il pannello *Manage run-only permissions* di
ciascun flusso e chiuso con **Cancel**. Niente salvato, niente modificato.

## Risposta breve

**Le letture girano con la connessione dell'utente finale, non con la mia.**
L'affermazione del recap del 09/12 era sbagliata, ed e' ora smentita in
ambiente.

## Quello che ho letto

### `RINA - Item Purchase History` (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`)

| voce | valore |
|---|---|
| Primary owner | Raffaele MORIGONI |
| Plan | The user who runs the flow |
| Status | On |
| *Use flow author's connection for new actions* | **non spuntato** |
| Connections Used - Fin & Ops Apps (Dynamics 365) | **Provided by run-only user** |

Testo della piattaforma sotto il connettore: *"Run-only users will be asked to
provide their own connection to this connector."*

### `RINA - Search Items` (`ffcf795e-dd0a-a226-157a-615527d451ab`)

Identico sui tre punti che contano: author's connection **non spuntato**,
Fin & Ops Apps (Dynamics 365) = **Provided by run-only user**, Plan = *The user
who runs the flow*.

In piu': **Express mode (Preview) = Disabled**, con il banner della piattaforma
che suggerisce di attivarlo. Questo chiude la domanda aperta dall'audit: su
Search Items oggi Express mode **e' spento**, coerente con la disattivazione
del 03/12.

## Cosa cambia

1. **La rettifica a Giorgio e' corretta e ora e' verificata**, non piu' solo
   sospettata: `plans/20261210_rettifica_giorgio_utenza.md`.
2. **L'utenza di chi chatta incide**, e spiega gli errori di autorizzazione su
   `DirPersonUserEntity` e `EcoResProductV2Entity` visti a inizio dicembre con
   un'utenza non amministrativa: non erano un caso, sono la condizione normale.
3. **Prima del go-live serve una prova con un'utenza rappresentativa**, non
   amministrativa, con il consenso alla connessione gia' dato. Un test fatto
   con un'utenza privilegiata non dice niente su quello che vedra' un tester.

## Un dato di controllo trovato per strada

Nella run history di Item Purchase History, la run del **09/12 alle 11:45 da
47s risulta `Test succeeded`**, non `Succeeded`: conferma che era la prova
manuale con RSSE passata a mano e non una chiamata partita da F&O. Le run da
F&O di quel giorno sono quelle delle 13:16 (1m04) e delle 15:54 (9s).

## Cosa resta aperto

- **Quale agente e quale registrazione** invocano i flussi da F&O: qui non si
  legge. Serve una traccia con gli id, vedi `memoria/rina-tre-agenti.md`.
- Il flusso dichiara una **connection reference** nella solution: in produzione
  la mappatura va rifatta, e la scelta *run-only user* va riprodotta
  esplicitamente, perche' non e' il valore predefinito di un import.
