# Perche' le run non partono — 03/12/2026, pomeriggio

Seguito di `20261203_batteria_wave1_dopo_correzione.md`. Ambiente UAT
`rina-uat-clm`.

## La prova che chiude la questione

Ho lanciato `RINA - Get Item Accounting Types` **a mano dalla interfaccia di Power
Automate**, con il pulsante *Run*, **con l'utenza amministrativa** `C_110912`,
parametri `ItemNumber = MA101036.0001`, `CompanyId = RSPA`.

Esito dopo novanta secondi: **`BadGateway`**.

La run c'e' (`Dec 3, 02:59 PM`, durata `00:02:00`, `TimedOut`). Aperta: trigger
verde a 0 s, e poi **nessuna delle sette azioni e' mai partita**.

Qui non c'e':

- **nessun agente** — il flusso e' stato lanciato dalla sua pagina;
- **nessuna utenza non privilegiata** — l'ha lanciato l'amministratore;
- **nessuna query lenta** — non e' stata eseguita nemmeno la prima azione;
- **nessun problema di disegno** — il disegno non viene mai raggiunto.

Resta una cosa sola: **l'ambiente non riesce ad avviare le run.** E' un problema
di piattaforma, non nostro.

## Cosa sembrava e cosa e' davvero

Avevo scritto ieri che **ogni chiamata al connettore costa una ventina di
secondi**. **E' sbagliato.** Letta la run riuscita del 02/12 alle 15:20:

| Azione | Durata |
|---|---|
| `Lista utente` | **20 s** |
| `Lista system user` | **0,2 s** |
| `Lista assegnazione` | 0,3 s |
| `Lista categoria nome` | 0,2 s |
| `Lista matrice` | 0,2 s |

E la run **riuscita oggi** alle 14:28, con l'utenza di **Chiara**:

| Azione | Durata |
|---|---|
| `Lista categoria` | **20 s** |
| `Lista matrice` | 0,3 s |
| `Lista tipi` | 0,2 s |

Il profilo e' identico nei due casi: **la prima chiamata al connettore Dynamics
costa venti secondi, tutte le successive costano frazioni di secondo.** E' il
costo di apertura della connessione, pagato una volta sola — non un costo per
chiamata.

Due conseguenze:

1. **Non c'e' differenza fra utenza amministrativa e utenza normale.** Il
   sospetto che Chiara pagasse un prezzo che l'amministratore non paga era
   infondato.
2. **Il disegno dei flussi non e' il collo di bottiglia.** Quando le run partono,
   cinque letture in sequenza costano venti secondi in tutto, non cento.

In `Search Items` compaiono piu' azioni da 21 s perche' i rami paralleli aprono
ciascuno la propria connessione: una apertura per catena, non una per chiamata.

## Quando funziona e quando no

| Momento | Utenza | Esito |
|---|---|---|
| 02/12, tutto il giorno | admin e Chiara | run che chiudono in 20-30 s |
| 03/12, 10:41 | Chiara | TimedOut, 1 azione su N |
| 03/12, 14:28 | Chiara | **Succeeded in 20 s** |
| 03/12, 14:38 | Chiara | TimedOut, **zero azioni** |
| 03/12, 14:41 | Chiara | TimedOut, zero azioni |
| 03/12, 14:59 | **admin, lancio manuale** | TimedOut, zero azioni, `BadGateway` |

Quindi **si', qualcosa funziona ancora come prima**: la run delle 14:28 e' andata
a buon fine in venti secondi, con l'utenza di Chiara, dopo i privilegi e dopo la
correzione. L'impianto e' sano. Da li' in avanti, pero', non parte piu' niente,
e non parte **per nessuno**.

Ho verificato che non e' una finestra di throttling a breve: **venti minuti di
pausa** e la domanda successiva e' scaduta lo stesso.

## Un dettaglio che non torna

Alcune domande danno `FlowActionTimedOut` in chat **senza generare alcuna run**.
Verificato sulle cronologie: `Check Vendor` e `Item Purchase History` non hanno
**nessuna run oggi**, e l'ultima domanda sulle contabilizzazioni ha risposto con
l'errore senza che comparisse una run.

E una volta e' successo il contrario: il flusso e' **riuscito in 20 secondi** e
Copilot e' rimasto su *"Working on it..."* per **nove minuti** senza mai mostrare
la risposta.

Il canale fra l'agente e Power Automate, in entrambe le direzioni, perde
messaggi. Va guardato, ma viene **dopo**: finche' le run non partono, non si puo'
distinguere cosa sia colpa di chi.

## Cosa si puo' escludere, adesso

- I **privilegi**: concessi, verificati, non sono piu' in gioco. La richiesta a
  Emanuela resta valida e va mandata lo stesso.
- Le **query su F&O**: in OData diretto rispondono in mezzo secondo, e dentro i
  flussi, quando partono, in frazioni di secondo.
- Il **disegno dei flussi**: la correzione dei rami ha fatto quello che doveva —
  verificato sulla run — e non e' lei a far scadere il flusso.
- L'**utenza**: fallisce anche con l'amministratore.

## Cosa fare

1. **Segnalare a RINA che l'ambiente UAT non avvia le run di Power Automate.**
   E' la cosa da dire oggi, con la prova del lancio manuale: non e' una
   questione di configurazione dell'assistente.
2. **Riprovare domani** la batteria, prima di toccare altro. Se le run ripartono
   da sole, era un disservizio della piattaforma e il punteggio vero della wave 1
   e' ancora da misurare.
3. Tenere da parte, per quando le run ripartono: le risposte senza fonte (punto 9)
   e il canale agente-flusso che perde messaggi.

## Nota sul metodo

La misura decisiva e' stata **lanciare il flusso a mano**, togliendo di mezzo
l'agente. Tre giorni di ipotesi su privilegi, query e disegno si sono chiuse in
novanta secondi. Quando un sintomo arriva attraverso una catena lunga, conviene
accorciarla prima di spiegarla.
