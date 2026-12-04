# Correzione — prefisso `MMD | ` mancante sulle richieste di chiarimento

04/12/2026, agente *RINA Procurement & MMD Assistant*, UAT `rina-uat-clm`.

## Il difetto

Q2 della batteria (`Mi serve il codice della categoria RINA "Carbon Credit"
(non il nome descrittivo) per verificare i conti contabili configurati.`)
riceve una richiesta di chiarimento **senza il prefisso `MMD | `**. Tutte le
risposte vere lo hanno; solo le domande di ritorno all'utente no.

## Perche' non bastava ripetere la regola

Nelle istruzioni DOPO4 la regola c'era gia' **tre volte**:

| Sezione | Testo |
|---|---|
| AMBIGUOUS | `Ask only for the minimum clarification required, prefixed "MMD | ", ...` |
| ANSWER CONTENT | `EVERY response ... clarification requests and refusals included.` |
| FINAL CHECK | `Before responding check: the prefix "MMD | ", ...` |

Tre occorrenze, e l'agente la saltava lo stesso. Aggiungerne una quarta nello
stesso posto non avrebbe cambiato niente: **il problema e' dove stava, non
quante volte**. Tutte e tre vivevano dentro sezioni che parlano di *contenuto
della risposta*, e una domanda di ritorno all'utente il modello non la tratta
come una risposta — la tratta come un'interruzione prima della risposta.

## La modifica

Una sola regola, spostata al livello piu' alto come sezione propria, subito
dopo INPUT e prima di LANGUAGE:

```
OUTPUT PREFIX

Every reply to a substantive Task begins with "MMD | ", clarification requests and refusals included.
```

e tolta dal corpo di ANSWER CONTENT, dove stava prima. Saldo: **-6 caratteri**.
Il contatore dell'editor passa da 7988/8000 a **7856/8000**.

Restano intatte le occorrenze in AMBIGUOUS e in FINAL CHECK: non le ho tolte
perche' presidiano i due momenti in cui il modello decide di chiedere e
rilegge prima di emettere.

`substantive Task` esclude i messaggi conversazionali (saluti, ringraziamenti),
che la sezione CONVERSATIONAL tratta a parte e che non devono prendere il
prefisso.

## Come l'ho scritta in Copilot Studio

L'editor delle istruzioni tiene **tutto il prompt in un unico nodo di testo**:
niente paragrafi separati, quindi il triplo click seleziona tutto e
`form_input` non funziona (l'elemento e' un DIV, non un campo di form).
Riscrivere i 7.800 caratteri con `type` funziona ma congela il renderer per
circa dieci minuti.

Ho fatto invece una modifica chirurgica: `Range`/`Selection` per posizionare
la selezione sul paragrafo da togliere, poi **tasti veri** (`Delete`, `type`)
per modificare il contenuto, cosi' l'editor riceve eventi autentici. Durata:
secondi.

Verifica prima di salvare: estratto l'`innerText` dell'editor, normalizzate le
righe vuote, confrontati lunghezza e hash con il file
`backup/20261204_istruzioni_agente_DOPO5_PROPOSTA.txt` — **7852 caratteri,
hash 3761216075, identici**.

## Stato: pubblicata e verificata

Salvata da me, pubblicata da Raffaele (il click su *Publish* era stato
bloccato dal classificatore della modalita' automatica).

## Verifica, 04/12/2026 dopo la pubblicazione

F&O ricaricato, pannello Copilot, sessione fresca.

**Q2** — `Mi serve il codice della categoria RINA "Carbon Credit" (non il nome
descrittivo) per verificare i conti contabili configurati.`

> MMD | Il codice della categoria RINA per "Servizio fornitura Carbon Credit"
> e' SE708602.

Prefisso presente, italiano. Ma **questa run non prova niente sul difetto**:
stavolta l'agente non ha chiesto chiarimenti, ha risposto diretto. Il caso da
verificare era un altro, e me lo sono dovuto costruire.

**Domanda volutamente ambigua, come primo messaggio di una pagina appena
ricaricata** — `Mi controlli se e' utilizzabile?`

> MMD | Mi serve il codice account fornitore in F&O (ad esempio SUP000000014)
> per verificare se e' attivo e utilizzabile.

Richiesta di chiarimento vera, **con il prefisso**. Difetto chiuso.

## Una cosa imparata sul pannello, che vale per i test

Il pulsante **"Inizia di nuovo"** del pannello Copilot **non azzera il
contesto**. Dopo averlo premuto ho chiesto "Mi controlli se e' utilizzabile?"
e l'agente ha risposto sull'articolo della domanda precedente
(`SE708602.0001`), senza chiedere nulla: la continuita' ha retto attraverso il
"nuovo" thread.

Per avere davvero contesto vuoto serve **ricaricare la pagina di F&O**. E'
la stessa azione che gia' serviva per prendere una versione appena pubblicata:
il reload e' l'unico confine reale fra una sessione e l'altra.

## Per tornare indietro

`backup/20261204_istruzioni_agente_DOPO4_PROPOSTA.txt` e' la versione
pubblicata alle 20:21 del 04/12.
