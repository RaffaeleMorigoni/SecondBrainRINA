# 07/12 — correzione: non e' tutto fermo, e' fermo un flusso solo

Raffaele ha fatto domande all'agente stamattina e **rispondono**. Ho
verificato e ha ragione lui: la mia conclusione di un'ora fa — "ambiente
fermo da tre giorni" — **e' sbagliata**. Va corretta prima che quella mail
parta.

## Cosa dicono le run, guardate flusso per flusso

`RINA - Search Items`, il flusso che risponde alle domande di ricerca
articolo, **gira normalmente oggi**:

```
Dec 7, 10:55 AM    00:00:30    Succeeded
Dec 7, 10:51 AM    00:00:27    Succeeded
Dec 7, 10:49 AM    00:00:36    Succeeded
Dec 7, 10:24 AM    00:01:08    Succeeded
```

`RINA - Item Purchase History`, lo storico acquisti, **no**:

```
Dec 7, 10:10 AM    00:15:41    Failed
Dec 6, 01:11 PM    00:07:21    Failed
Dec 5, 02:27 PM    00:00:35    Succeeded
```

Stesso ambiente, stessa connessione, stessa utenza, stessa mattina. Uno
chiude in trenta secondi, l'altro muore dopo un quarto d'ora.

## E la mia domanda delle 10:24?

**E' andata a buon fine in 68 secondi.** E' la quarta riga della lista di
`Search Items`. Il flusso ha risposto; il pannello Copilot della mia
sessione F&O e' rimasto su `Operazione in corso...` per otto minuti e non ha
mai mostrato la risposta che era gia' pronta.

Quindi quello che ho osservato stamattina non era l'ambiente fermo: era
**la mia sessione F&O avvelenata**. Era la sessione ricostruita dopo la
scadenza e il nuovo login, cioe' esattamente il caso che avevamo gia'
documentato — solo un ricaricamento a pagina intera pulisce una sessione in
quello stato. Non l'ho fatto e ho letto il risultato come un guasto di
piattaforma.

Raffaele lavorava invece su una sessione sana, in societa' **RSSE**, e ha
anche lanciato un **Evaluate in Copilot Studio: 98%**, tutto con utenza
admin.

## Cosa resta vero

Il guasto esiste, ma e' **molto piu' stretto** di come l'avevo scritto:

- non e' l'ambiente, non e' il connettore, non e' l'autenticazione — se lo
  fossero, `Search Items` non chiuderebbe in trenta secondi;
- e' `Item Purchase History`, e dentro quel flusso e' **`Verifica natura`**:
  27 secondi nella run sana del 05/12, **7 minuti e 10 secondi** in quella
  fallita del 06/12. Tutte le altre letture della stessa run tornavano in
  3-4 secondi;
- il peggioramento e' reale e monotono su quel flusso: 35 secondi, 7 minuti,
  15 minuti in tre giorni.

## Seconda correzione: Express mode c'e'

Ieri avevo concluso che l'ambiente non supporta Express mode perche' sul
flusso `Item Purchase History` non comparivano ne' il toggle ne' la voce nei
dettagli. Sbagliato: sulla pagina di `Search Items` c'e' la riga
**Express mode (Preview): Disabled** e un banner esplicito:

> Based on the run history, this flow qualifies for Express mode, which
> allows it to run much faster.

Quindi l'ambiente **lo supporta**. E' `Item Purchase History` a non
qualificarsi — e il criterio, dice il banner stesso, e' *la cronologia delle
esecuzioni*. Un flusso che impiega quindici minuti non puo' qualificarsi per
una modalita' con un tetto di due minuti.

Non e' una porta chiusa dalla piattaforma: e' una conseguenza della
lentezza. Se `Verifica natura` tornasse ai suoi 27 secondi, il flusso
rientrerebbe nei parametri.

## Cosa va rifatto prima di mandare la mail

1. Riscrivere la mail: il problema **non** e' "l'assistente e' fermo", e'
   "una funzione su quattro e' inutilizzabile e peggiora ogni giorno".
   Severita' piu' bassa, perimetro preciso.
2. Togliere dal ticket l'affermazione che le chiamate dell'agente non
   lasciano run: oggi ne lasciano, e riescono.
3. Misurare `Verifica natura` da sola: quale entita' interroga, con che
   filtro, e quanto costa la stessa query dal browser. E' diventata la
   domanda centrale, non piu' un dettaglio.
