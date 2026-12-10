# Quando ha smesso di funzionare — 03/12/2026

Domanda di Raffaele: *"perche' prima andava tutto?"*. Sono andato a rileggere i
tempi scritti nei documenti dei giorni scorsi invece di rispondere a memoria.
La risposta e' che **non e' sempre stato cosi': e' peggiorato**, e il
peggioramento si puo' datare quasi all'ora.

## La curva, dai documenti

| Quando | Cosa misurava | Tempo |
|---|---|---|
| **02/12, 12:46–12:49** | `Get Category Accounts`, **30 run di fila**, tutte `Succeeded` | **da 691 ms a 6 s** per run intera |
| **02/12, 15:05–15:25** | batteria wave 1 admin, 10 risposte su 10 corrette | run dei flussi **da 21 s a 1m22s** |
| **03/12, mattina** | singole letture dentro i flussi | **~21 s ciascuna**, i flussi sfondano i 2 minuti |
| **03/12, 17:12** | prova HTTP diretto, query reale | riuscita **dopo 7m 0s e 3 tentativi** |
| **03/12, 17:19** | prova HTTP diretto, **una riga sola** | ancora in corso a **11m 46s** |
| **03/12, 18:0x** | stesse query **dal browser** | **274 ms** e **1.177 ms** |

Tre ordini di grandezza, in ventotto ore, sullo stesso ambiente, con lo stesso
connettore, sugli stessi flussi.

Il 2 dicembre a mezzogiorno **il connettore rispondeva in 691 millisecondi**.
Non "era gia' lento e non ce ne eravamo accorti": era normale, ed e'
documentato in `20261202_batteria_test_chiara_timeout.md`, dove quelle trenta
run le avevo contate per tutt'altro motivo (il ciclo di invocazioni).

## Dove si e' rotto, esattamente

Fra le **12:49** e le **15:05 del 2 dicembre**. Prima di quella finestra, run
sotto il secondo; dopo, venti secondi e oltre.

Il 2 dicembre alle 15:05 il problema **c'era gia' tutto**, e l'avevo scritto
senza capirlo, in una riga di nota ai margini della batteria:

> *"Una nota sui tempi: fra i 20 e i 110 secondi per risposta, con le run dei
> flussi fra 21s e 1m22s."*

Una run da **1 minuto e 22 secondi** su un limite di 2 minuti e' il 68% del
budget. Quel giorno dieci domande su dieci hanno risposto giusto, e io ho
archiviato la lentezza come "gia' nota". Era gia' il guasto, a un passo dal
muro.

## Perche' allora passava e oggi no

Non perche' sia cambiato qualcosa nei flussi. Perche' **la stessa lentezza e'
continuata a crescere** e ha superato la soglia:

- a 0,7 s per chiamata, sei letture in fila fanno 4 secondi: passa;
- a 21 s per chiamata, sei letture in fila fanno 126 secondi: **non passa**,
  il limite e' 120;
- a "nessuna risposta", non passa niente, nemmeno una riga sola.

La correzione dei rami che ho fatto stamattina ha tolto tre chiamate inutili su
quattro ed era giusta — ma e' servita a guadagnare margine su un guasto che nel
frattempo cresceva piu' in fretta del margine.

## La prova piu' forte di tutte, che avevo gia' in mano

Dal `20261202_batteria_test_chiara_timeout.md`, run delle 11:57 e 12:00:

> Tutte e quattro le azioni `Lista prodotti` sono **`Forbidden`**, ciascuna
> **28–38 secondi**. [...] `Lista prodotti 4` ha impiegato **1 minuto e 28
> secondi** per tornare `Forbidden`.

Un **403 Forbidden** e' un rifiuto di autorizzazione: non esegue nessuna query,
non legge nessun dato, non tocca nessuna tabella. Dovrebbe tornare in
millisecondi.

**Ci ha messo da 28 a 88 secondi.**

Questo chiude una questione che avevo lasciato aperta da ieri: il tempo **non
si perde nel recuperare il dato**, perche' in quelle run di dato non ne veniva
recuperato nessuno. Si perde prima, nel mettersi in contatto. Ed e' la stessa
cosa che oggi, peggiorata, non si chiude piu' affatto.

## Cosa ne faccio

1. **Il ticket Microsoft si rafforza**: non e' piu' "e' lento", e' *"il 2
   dicembre alle 12:46 rispondeva in 691 ms, il 3 dicembre non risponde"*, con
   la finestra del degrado circoscritta a due ore e un quarto. Aggiunto al
   testo.
2. **Il 403 da 88 secondi entra nel ticket** come prova che il tempo non e'
   nell'esecuzione della query.
3. **Niente di tutto questo si risolve riscrivendo i flussi.** Confermato, e
   adesso con una data.
