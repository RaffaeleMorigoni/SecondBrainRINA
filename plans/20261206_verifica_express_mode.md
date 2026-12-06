# Verifica: Express mode e' applicabile a `RINA - Item Purchase History`?

**Data:** 06/12/2026
**Ambiente:** `rina-uat-clm` (`a485debc-a3ef-e411-8613-fcec887d964f`)
**Flusso:** `RINA - Item Purchase History` (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`)

## Risposta breve

**No, oggi non e' attivabile** — ma non per colpa del flusso. Il flusso
rispetta tutti i requisiti di forma; e' **l'ambiente** che non supporta
ancora la funzione.

E va detto subito, perche' cambia le aspettative: **Express mode non
sarebbe comunque la cura del guasto in corso**. Express accorcia il tempo di
esecuzione; il guasto attuale e' a monte dell'esecuzione (nessuna run viene
creata). Express sarebbe un margine di sicurezza sulla latenza, non una
riparazione.

## I requisiti, uno per uno

Dalla documentazione Microsoft
([Speed up agent flow execution with express mode (preview)](https://learn.microsoft.com/microsoft-copilot-studio/agent-flow-express-mode)):

| Requisito | Stato | Riscontro |
|---|---|---|
| Trigger `When an agent calls a flow` | **OK** | il trigger del flusso e' esattamente `When an agent calls the flow` |
| Azione di risposta `Respond to agent` | **OK** | ultima azione dell'ambito: `Rispondi all'agente` |
| Piano Copilot Studio associato al flusso | **NO** | la pagina dei dettagli riporta `Plan: The user who runs the flow` |
| Ambiente sulla nuova architettura Power Automate | **NO** | vedi sotto |

## Il test di disponibilita'

La documentazione indica un controllo preciso: aprire il flusso nel designer
e cercare l'interruttore Express mode sulla scheda del trigger. *"If express
mode doesn't appear, your environment doesn't support this feature yet."*

Aperto il designer e ispezionata la scheda del trigger `When an agent calls
the flow`, scheda per scheda:

- **Parameters**: solo `ItemNumber` e `UserEmail`;
- **Settings**: Concurrency control, Trigger conditions, Secure inputs,
  Secure outputs, Custom tracking ID;
- nessun interruttore Express mode, ne' sulla scheda ne' nel pannello
  Details del flusso.

Quindi `rina-uat-clm` **non e' ancora stato migrato alla nuova architettura**.
Microsoft sta effettuando la migrazione automaticamente e non e' prevista
nessuna azione da parte nostra; alcuni flussi dell'ambiente possono pero'
ritardarla (vedi [Power Automate environments move to new
architecture](https://learn.microsoft.com/power-automate/environment-architecture)).
E' l'unica leva su cui RINA potrebbe agire per anticipare i tempi.

## Se domani diventasse disponibile: il flusso sarebbe idoneo?

Sulla forma, si'. Struttura attuale, 12 azioni dentro l'ambito `Leggi
storico acquisti`:

```
When an agent calls the flow
  Leggi storico acquisti  (scope)
      Lista utente  ->  Lista societa        \  rami paralleli
      Verifica natura                        /
      Lista righe ordine
      Componi ordini
      Lista testate
      Componi fornitori
      Lista fornitori
      Testo righe
      Testo testate
      Testo fornitori
      Rispondi all'agente
```

Confronto con i limiti di Express:

- **Azioni**: 12, contro un tetto consigliato di 100. Ampio margine.
- **Delay e webhook**: assenti. Sono gli unici blocchi in fase di
  pubblicazione, e non ci riguardano.
- **Cicli**: nessun `Apply to each` ne' `Do until`.
- **Limite variabili (1.024 caratteri)**: non applicabile. `Componi ordini`,
  `Testo righe`, `Testo testate`, `Componi fornitori` e `Testo fornitori`
  sono azioni **Compose**, non variabili.
- **Tempo di esecuzione (2 minuti)**: oggi il flusso gira in 28-35 secondi.
  Dentro il limite, ma senza molto margine — ed e' proprio questo che
  renderebbe Express desiderabile.

**L'unico rischio reale e' il limite di 64 KB per risposta di connettore.**
La documentazione e' esplicita: Express conviene ai flussi *logic heavy* e
sconsiglia quelli *data heavy*. Questo flusso sta nel mezzo: la logica e'
leggera, ma `Lista righe ordine`, `Lista testate` e `Lista fornitori`
restituiscono righe da F&O. Su un articolo molto acquistato la risposta
di `Lista righe ordine` puo' superare i 64 KB, e in quel caso Express
fallisce a runtime.

Non e' un no: e' un "da misurare". Se Express diventasse disponibile, il
modo corretto di procedere sarebbe accenderlo, provarlo sugli articoli con
piu' storico e, se emergesse il limite, ridurre il payload — selezionando
esplicitamente i campi nelle azioni `Lista...` invece di riportare tutte le
colonne, e filtrando piu' stretto a monte. Sono interventi che hanno senso
comunque, Express o no.

## Conclusione operativa

1. Express mode non e' attivabile oggi: manca la migrazione dell'ambiente.
2. Non risolverebbe il guasto in corso neanche se lo fosse.
3. Resta valida e utile, indipendentemente da Express, la riduzione del
   payload delle azioni `Lista...`: meno colonne, filtri piu' stretti.
4. La strada per il guasto attuale resta l'escalation a Microsoft, con le
   prove raccolte in [20261203_ticket_microsoft.md](20261203_ticket_microsoft.md).
