# Cambio del modello dell'agente — 04/12/2026, 14:43

Agente `RINA Procurement & MMD Assistant`, ambiente UAT `rina-uat-clm`,
bot id `dfd051a3-a19f-f111-b8dc-7ced8d12eeda`.

## Cosa ho cambiato

| | |
|---|---|
| **Prima** | `GPT Chat Latest (Oct 2026)` — in ritiro il **23/12/2026** |
| **Dopo** | `GPT Chat Latest (Nov 2026)` |
| Pubblicato | 04/12/2026, **14:43**, da Raffaele MORIGONI |

Fatto da *Overview > Select your agent's model*. Dopo la selezione la UI ha
risposto "Your request completed successfully" e **l'avviso rosso di ritiro e'
sparito**. Poi Publish, senza spuntare *Force newest version*: quella casella
forza la versione nuova anche nelle conversazioni Teams gia' aperte, e non
c'e' motivo di interromperle.

## Perche' questo e non un altro

Il menu offre otto modelli:

- **OpenAI** — GPT Chat Latest (Oct 2026), GPT Chat Latest (Nov 2026),
  GPT-6 Luna Quick response, GPT-6 Luna Think deeper
- **Anthropic** — Claude Sonnet 4.6, Claude Opus 4.6, 4.7, 4.8

Ho scelto **il salto piu' corto**: stessa famiglia, stessa descrizione
("Great for most tasks"), scadenza tolta. Due ragioni.

1. **Serve poter attribuire il risultato.** I difetti aperti sono di forma —
   prefisso `MMD | ` e lingua, applicati a intermittenza. Se cambio famiglia
   di modello e insieme tutto il resto, qualunque cosa succeda alla prossima
   batteria non so a cosa darla. Un passo controllato alla volta.
2. **La latenza e' gia' il vincolo che morde.** In questo ambiente i flussi
   cadono in timeout dalle 12:46, e dalle 13:26 cade anche il piu' leggero.
   Un modello a ragionamento profondo (`Think deeper`, gli Opus) aggiunge
   tempo di generazione sopra chiamate che gia' non rientrano nei limiti.
   Finche' l'OData non e' a posto, **non e' il momento** di spendere latenza.

Se dopo il ritest il prefisso e la lingua restano ballerini, il passo
successivo e' un modello piu' forte sulle istruzioni — e allora conviene
provarlo quando l'ambiente regge, non adesso.

## Avviso lasciato aperto, volutamente

*Agent status* segnala un **Warning**:

> The model for this agent has changed, but no evaluation has been run since.
> Run one to verify quality before publishing.

Non ho lanciato la valutazione automatica. Farebbe girare una serie di
conversazioni contro un ambiente che in questo momento va in timeout: il
risultato misurerebbe l'OData, non il modello. La nostra verifica e' la
batteria delle dieci domande, da rifare quando l'ambiente risponde.

## Da fare appena l'ambiente regge

1. **Ritest di lingua e prefisso** sulle due domande che si muovevano:
   Q2 ("categoria Carbon Credit", richiesta di chiarimento) e Q8 ("Enel e'
   censito?"). Sono le due che hanno invertito il difetto fra un giro e
   l'altro, quindi sono il test sensibile.
2. **Le due correzioni mai misurate**: legacy (Q10, nessuna relazione
   enunciata col codice digitato) ed elenco delle sette societa' (Q4).
3. **Batteria completa** solo dopo, per avere un confronto pulito con il
   6 pieno / 2 parziale della batteria di stamattina.

Il ritest di oggi non si e' potuto fare: la sessione F&O di Chiara e' scaduta
e il riavvio chiede di nuovo il login.

## Ritorno indietro

Basta riselezionare `GPT Chat Latest (Oct 2026)` nello stesso menu e
ripubblicare. Le istruzioni non sono state toccate: restano quelle delle
13:30, con il backup in `backup/20261204_istruzioni_agente_DOPO2.txt`.
