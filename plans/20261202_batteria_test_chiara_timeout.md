# Batteria di test con l'utenza di Chiara — 02/12/2026

Sessione F&O autenticata come **C_110910 (Chiara DAMBROSIO)**, societa' **RSPA**,
pannello Copilot nativo di F&O. Ruoli allineati a quelli di RM018 il 01/12.
Prima parte alle 11:55–12:05, seconda alle 12:28–12:32 dopo una disconnessione
dell'estensione del browser.

## Esiti

| # | Domanda | Risposta dell'agente | Run del flusso |
|---|---|---|---|
| 1 | "Quali sono i conti contabili della categoria Carbon Credit?" | ~2 min di attesa, poi **`FlowActionTimedOut`** (11:59 UTC) | `Get Category Accounts`: **nessuna run del 2/12** (l'ultima e' del 1/12, 18:22). Nello stesso minuto va in timeout una run di `Search Items` |
| 2 | "Cercami l'articolo SE707501.0002" | **`FlowActionBadGateway`** (12:01 UTC) | `Search Items`: 11:57 `TimedOut` (2 min) e 12:00 `Failed` (39s) |
| 3 | "Verifica se Enel e' censito come fornitore" | *"MMD \| Mi serve il codice account fornitore di Enel in F&O, nel formato SUP000000014, per verificarne la registrazione."* | nessuna, corretto cosi' |
| 4 | "Il fornitore SUP000024191 e' attivo e utilizzabile per un acquisto?" | **`FlowActionBadGateway`** (11:32 UTC) | `Check Vendor`: 12:30, 28s, **Failed** |
| 5 | `SUP000024191` **da solo**, come risposta al test 3 | *"Working on it…"* poi **`FlowActionBadGateway`** (11:30 UTC) | `Check Vendor`: 12:31, 22s, **Failed** |

## Le due buone notizie

**Il test 3 e' riuscito.** La descrizione corretta ieri funziona: davanti a un fornitore
nominato per nome l'agente non dichiara piu' di non poter verificare, **chiede il codice
conto** e lo chiede **in italiano**, col formato d'esempio. Era esattamente il
comportamento voluto.

**Il test 5 non ha ripetuto il difetto.** Ieri il codice conto dato da solo al secondo
turno non faceva partire il tool; oggi lo ha fatto partire. Non lo do per risolto — e'
un comportamento dell'orchestratore, non una configurazione che ho cambiato — ma su
questa prova non si e' manifestato.

## I timeout non sono un problema nuovo

Era il dubbio aperto di stamattina, ed e' chiuso. Le due run lo dicono per esteso:

- **Run `Failed` delle 12:00** su `Search Items`:
  *"Action 'Lista_prodotti_2' failed: An error has occurred. **User is not authorized to
  read view EcoResProductV2Entity**. Request denied."* Tutte e quattro le azioni
  `Lista prodotti` sono `Forbidden`, ciascuna 28–38 secondi.
- **Run `TimedOut` delle 11:57**, stesso flusso:
  *"Your flow timed out. **Flows running in Express mode must complete within 2
  minutes.**"* `Lista prodotti 4` ha impiegato **1 minuto e 28 secondi** per tornare
  `Forbidden`.
- **Run `Failed` delle 12:31** su `Check Vendor`:
  *"Action 'Lista_utente' failed: ... **User is not authorized to read view
  DirPersonUserEntity**."*

E' sempre e solo **il privilegio di lettura che manca**. Cambia il tempo che il rifiuto
impiega ad arrivare: ieri pochi millisecondi, oggi da 28 secondi a un minuto e mezzo.
Quando quattro chiamate negate in parallelo superano insieme i **2 minuti** del limite
Express, il flusso viene troncato e l'agente riceve `FlowActionTimedOut` invece di
`FlowActionBadGateway`. Due messaggi d'errore diversi, **una sola causa**.

Questo rende il difetto anche piu' sgradevole da vedere per un utente: due minuti di
*"Working on it…"* prima di un errore, invece di venti secondi.

## Un punto che resta aperto

Il test 1 chiedeva i conti contabili di una categoria, ma `Get Category Accounts`
**non ha nessuna esecuzione del 2 dicembre**, mentre nello stesso minuto va in timeout
una run di `Search Items`. L'ipotesi naturale e' che l'orchestratore abbia instradato
quella domanda sul tool sbagliato — sarebbe un'altra forma del problema di instradamento
gia' documentato il 29/11. **Non lo dimostro**: il body del trigger direbbe da dove e'
arrivata la chiamata, ma con l'utenza di Chiara gli input delle run non sono leggibili
(*"No inputs"*). Va riprovato con l'utenza amministrativa.

## Conclusione

Rispetto a ieri non cambia niente di sostanziale: **con un'utenza non amministrativa
quattro funzioni su sei restano inutilizzabili, e la causa e' una sola**, il privilegio
di lettura su `DirPersonUserEntity`, `EcoResProductV2Entity` e le altre viste
dell'elenco gia' mandato a Emanuela. Le due correzioni di ieri sulla descrizione di
`Check Vendor` hanno invece retto alla prova.
