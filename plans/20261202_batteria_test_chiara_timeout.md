# Batteria di test con l'utenza di Chiara — 02/12/2026, ore 11:55–12:05

Sessione F&O autenticata come **C_110910 (Chiara DAMBROSIO)**, societa' **RSPA**,
pannello Copilot nativo di F&O. Ruoli allineati a quelli di RM018 il 01/12.

## Esiti osservati

| # | Domanda | Risposta dell'agente | Run del flusso |
|---|---|---|---|
| 1 | "Quali sono i conti contabili della categoria Carbon Credit?" | ~2 minuti di *"Working on it..."*, poi **`FlowActionTimedOut`** (11:59:19 UTC) | `Get Category Accounts`: **nessuna run del 2/12** (l'ultima e' del 1/12 alle 18:22) |
| 2 | "Cercami l'articolo SE707501.0002" (conversazione nuova) | **`FlowActionBadGateway`** (12:01:00 UTC) | `Search Items`: `2 Dec, 11:57 — 00:02:00 — **TimedOut**` e `2 Dec, 12:00 — 00:00:39 — **Failed**` |

I test 3, 4 e 5 (fornitore per nome, fornitore per codice, codice nudo al secondo turno)
**non sono stati eseguiti**: l'estensione Chrome si e' disconnessa.

## Quello che questi due esiti dicono già

**Il quadro e' diverso da ieri.** Ieri i fallimenti erano netti e immediati: il flusso
partiva, l'azione sbatteva su `User is not authorized to read view DirPersonUserEntity`
e tornava `FlowActionBadGateway` in una ventina di secondi. Oggi compaiono **timeout**:
due minuti pieni su `Search Items` e un `FlowActionTimedOut` lato agente.

**Due incongruenze da non appianare:**

1. Il test 1 riguardava `Get Category Accounts`, ma quel flusso **non registra alcuna
   esecuzione del 2 dicembre**. Nello stesso minuto (11:57) c'e' invece una run di
   `Search Items` durata due minuti. Quindi o l'orchestratore ha instradato la domanda
   sui conti contabili verso un altro tool, oppure la run delle 11:57 appartiene a
   qualcosa che non ho chiesto io. Finche' non leggo il body del trigger di quella run
   **non lo so**, e non ho ancora potuto leggerlo.
2. Il `FlowActionTimedOut` del test 1 non ha un fallimento corrispondente da nessuna
   parte. Un timeout lato agente senza run lato flusso somiglia piu' a un problema di
   **invocazione** che di privilegio.

**Non concludo che sia un problema nuovo.** I timeout potrebbero essere una variante
dello stesso difetto di privilegio (l'azione ritenta e sfonda il limite) o un effetto
del nuovo accesso di Chiara sulle connessioni *invoker*. Le due cose si distinguono
leggendo l'errore della run `Failed` delle 12:00 e il percorso della run `TimedOut`
delle 11:57, che e' esattamente il passo rimasto in sospeso.

## Da riprendere

1. Aprire la run `2 Dec, 12:00` (Failed, 39s) di `Search Items` e leggere l'errore
   dell'azione: se e' ancora `EcoResProductV2Entity`, il privilegio resta la causa.
2. Aprire la run `2 Dec, 11:57` (TimedOut, 2 min) e vedere **su quale azione** si e'
   fermata e **quale body** aveva il trigger (il body dice da quale percorso e' arrivata).
3. Verificare lo stato delle connessioni *invoker* di Chiara dopo il nuovo accesso.
4. Eseguire i test 3, 4 e 5.
