# DLP — indagine sui connettori (27/11)

Obiettivo: restare su **End user credentials** (identità dell'utente finale) e capire con
precisione cosa viola la policy, per poter chiedere a Scopesi un intervento mirato invece
che generico.

Esito in breve: **non ho trovato la coppia di connettori che viola**, e ho scoperto che le
due policy rilevanti sono state **modificate oggi**. Sotto i fatti, uno per uno.

Nessuna modifica fatta: tutte le visualizzazioni chiuse con *Cancel*.

## 1. La configurazione è già quella voluta

`RINA - Search Items` in Copilot Studio: *Credentials to use* = **End user credentials**.
Input `UserEmail` = `User.PrincipalName`. In Power Automate il flusso riporta
**Plan: «The user who runs the flow»**. Invariato dal 19/11.

Non c'è nulla da cambiare per «usare l'utenza finale»: è già così.

## 2. Il flusso non fallisce mai

Storico completo delle esecuzioni (28 giorni, ~50 righe lette): **tutte Succeeded**.
Nessun errore, mai. Le ultime: 26/11 fra le 08:28 e le 08:46, otto esecuzioni riuscite;
23/11 nove esecuzioni riuscite; 18/11 e 17/11 idem.

Conseguenza: **il DLP non blocca il flusso**. Quando il flusso parte, arriva in fondo. Il
blocco avviene prima, nel momento in cui Copilot Studio prova a invocarlo per conto
dell'utente.

## 3. Il flusso usa un solo connettore

Connection references: **una sola**, `new_shareddynamicsax_e0100` —
Fin & Ops Apps (Dynamics 365), intestata a `C_110912@rina.org`.

Cade quindi la prima ipotesi: non esiste una coppia di connettori *dentro il flusso* che
possa violare la separazione fra gruppi.

## 4. Dove stanno i connettori nelle due policy

Seconda ipotesi: l'agente Copilot Studio è esso stesso un connettore, e la violazione
nasce fra lui e Fin & Ops. Verificata, e cade anche questa.

**Policy di Default** (tutti gli ambienti tranne 64) — Business 156, Non-business 185
(default), Blocked 1384:

| connettore | gruppo |
|---|---|
| Fin & Ops Apps (Dynamics 365) | Business |
| Microsoft Copilot Studio | Business |
| Microsoft Teams | Business |
| Microsoft Teams + M365 Channel in Copilot Studio | Business |

Tutti nello stesso gruppo: **possono scambiarsi dati**. Nessuna violazione.

**RINA-Testpolicy02** (48 ambienti) — Business 1, Non-business 883, **Blocked 841
(default)**:

| connettore | gruppo |
|---|---|
| Fin & Ops Apps (Dynamics 365) | Non-business |
| Microsoft Copilot Studio e tutti i canali Copilot Studio | Non-business |
| *unico connettore in Business* | Power Platform for Admins V2 |

Anche qui i connettori dell'agente sono tutti nello stesso gruppo, e l'unico in Business
(`Power Platform for Admins V2`) l'agente non lo usa. Nessuna violazione.

## 5. Il fatto nuovo: le policy sono state modificate oggi

| policy | ambiti | modificata da | modificata il |
|---|---|---|---|
| Policy di Default | tutti tranne **64** (erano 62) | Admin MSC02 | **27/11/2026** |
| RINA-Testpolicy02 | **48** ambienti (erano 46) | Admin MSC02 | **27/11/2026** |

Il 20/11 entrambe risultavano modificate l'11/11. Sono state toccate di nuovo **oggi**, e
il numero di ambienti è cambiato in entrambe. Qualcuno ci sta lavorando adesso.

## 6. Cosa resta da escludere

Non ho potuto chiudere il cerchio perché:

- gli ambienti restano invisibili («Environment(s) not owned by the logged in user will not
  be shown in this experience due to security reasons»), quindi **non so quale policy si
  applichi a `rina-uat-clm`**;
- restano 10 policy che non ho esaminato;
- in RINA-Testpolicy02 il gruppo di default è **Blocked**: qualunque connettore non
  assegnato è bloccato in partenza, e con 841 connettori lì dentro basta poco.

## 7. Cosa farei adesso, in quest'ordine

1. **Far riprovare Emanuela o Mantese oggi stesso.** Le policy sono cambiate stamattina:
   la prova costa due minuti e può aver già cambiato esito. Da fare con un utente finale,
   **non** dal mio pannello di test — il mio account ha già una connessione e non
   dimostrerebbe nulla (errore già commesso il 18/11).
2. Se l'errore persiste, chiedere a Scopesi tre cose precise, che ora sono circostanziate:
   - quale policy si applica all'ambiente `rina-uat-clm`;
   - cosa è cambiato nelle due policy oggi 27/11 e perché il numero di ambienti è variato;
   - l'`Activity` dell'agente mostra la violazione con il nome del connettore coinvolto?
     Lui quel dato lo vede, io no.
3. Nessun cambio di configurazione da parte mia: l'impianto è corretto, il blocco è
   altrove.
