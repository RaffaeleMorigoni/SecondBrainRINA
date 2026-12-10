# Correzione dei due difetti rimasti sulla Q10 — 04/12/2026

Dopo la correzione del prefisso restavano aperti, sulla risposta alla Q10
(`storico acquisti di Npinfo311`), due difetti di formulazione. Non del
flusso: dell'agente.

> MMD | Per l'articolo **Npinfo311** non risultano acquisti precedenti nella
> **societa' corrente**.

1. **Rimanda indietro il codice legacy** che l'utente ha digitato.
2. **Dice "societa' corrente"** invece di nominare RSPA.

Entrambi violano regole gia' scritte nel prompt. Come per il prefisso, il
problema non era l'assenza della regola ma la sua formulazione.

## Difetto 1 — l'eco del codice legacy

La sezione CRITICAL - LEGACY MMD diceva gia' che un identificativo legacy non
deve **mai** comparire in una risposta, `whatever tool returned it`. Quella
chiusa e' precisa e, letta alla lettera, parla **di cio' che torna dagli
strumenti**: il codice che ha scritto l'utente non e' tornato da nessuno
strumento, e il modello si sentiva libero di ripeterlo — per cortesia
conversazionale, visto che l'utente stesso l'aveva appena scritto.

Aggiunta in coda al paragrafo:

```
This covers the code the user typed: never echo it back, in any sentence.
```

## Difetto 2 — "societa' corrente"

ANSWER CONTENT diceva:

```
Name the user's company explicitly instead of saying "your company".
```

Vietava **una** perifrasi, quella citata. L'agente ne ha usata un'altra —
"societa' corrente" — e formalmente non ha infranto niente. La regola e' stata
riscritta per vietare la categoria, non l'esempio:

```
Name the user's company by its code, never a generic phrase such as "your company" or "the current company".
```

## Il filo che unisce le tre correzioni di oggi

Prefisso, eco del legacy, nome della societa': in tutti e tre i casi la regola
c'era gia'. Quello che mancava era, di volta in volta, la **posizione** (la
regola del prefisso viveva dentro sezioni sul contenuto della risposta), la
**copertura** (il divieto sul legacy parlava degli strumenti, non dell'utente)
o il **livello di astrazione** (un esempio vietato al posto della categoria).

E' il modo in cui conviene leggere i difetti che restano: prima di aggiungere
una regola, guardare perche' quella che c'e' non morde.

## Caratteri

+114 rispetto a DOPO5. Contatore dell'editor: **7966/8000** (era 7856).
Testo verificato contro il file prima del salvataggio: 7966 caratteri,
hash 3617454421, identici.

File: `backup/20261204_istruzioni_agente_DOPO6_PROPOSTA.txt`.
Rollback: `backup/20261204_istruzioni_agente_DOPO5_PROPOSTA.txt`.

## Stato

- **Salvato**: si'.
- **Pubblicato: NO.** Il click su *Publish* e' stato rifiutato dal
  classificatore della modalita' automatica, come era gia' successo per DOPO5.
  Il dialogo *Publish this agent* e' aperto nella scheda di Copilot Studio.
