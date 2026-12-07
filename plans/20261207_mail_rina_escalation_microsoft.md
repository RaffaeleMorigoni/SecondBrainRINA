# Mail a RINA — perimetro del guasto ed escalation a Microsoft

Da mandare a mio nome. Destinatario principale **Emanuela** (contatto
dell'ambiente), in copia **Giorgio** e **Chiara**.

Seconda stesura. La prima, scritta la mattina del 07/12, diceva "l'assistente
e' fermo da tre giorni": era sbagliata, e l'ho bloccata nel pomeriggio. Vedi
[20261207_correzione_non_e_tutto_fermo.md](20261207_correzione_non_e_tutto_fermo.md)
e [20261207_batteria_wave1_secondo_giro.md](20261207_batteria_wave1_secondo_giro.md).

Assorbe anche la richiesta del 03/12
([20261203_richiesta_rina_lcs_e_throttling.md](20261203_richiesta_rina_lcs_e_throttling.md)).

**Prima di mandarla** va rifatto anche il testo del ticket in inglese
([20261203_ticket_microsoft.md](20261203_ticket_microsoft.md)): e' ancora
impostato sul perimetro vecchio ed e' l'allegato a cui questa mail rimanda.

---

**Oggetto:** UAT rina-uat-clm — assistente Procurement: 504 sulle chiamate a
freddo e risposte perse. Serve un ticket Microsoft

Ciao Emanuela,

ti aggiorno sull'assistente **Procurement & MMD** in UAT (`rina-uat-clm`).
Comincio dalla notizia buona, perche' c'e' ed e' quella che conta di piu'.

**L'assistente risponde, e risponde meglio di settembre.** Oggi ho rifatto con
Chiara una parte della batteria Wave 1: su undici domande, **sette corrette, una
parziale, una confermata negativa e due perse**. Fra le corrette ce ne sono
cinque che a settembre erano *KO* o *Parziale* — i codici di laboratorio, i
reagenti chimici, la prestazione ISO 9001, lo sviluppo software a CAPEX, il
codice legacy Npprom141. Sul merito il lavoro fatto si vede.

Il problema non e' quindi la qualita' delle risposte. E' che **una parte delle
risposte non arriva all'utente**, e per quello serve Microsoft: e' un problema
di piattaforma, non nostro. Il ticket lo puo' aprire solo chi ha il contratto di
supporto, quindi RINA. Il testo in inglese lo scrivo io, con tutte le misure
dentro, pronto da incollare nel modulo.

Metto in copia Giorgio e Chiara perche' questo e' il motivo per cui la batteria
procede a singhiozzo.

---

## Difetto 1 — la prima chiamata dopo una pausa finisce in 504

Questo e' il piu' importante, perche' e' **riproducibile a comando** e ha un
codice d'errore esplicito. Basta ricaricare la pagina di F&O e fare la prima
domanda: quella fallisce quasi sempre. La seconda, identica, funziona.

L'utente vede questo:

> Sorry, the bot can't talk for a while. It's something the bot's owner needs to
> address. **Error code: FlowActionTimedOut.**
> Conversation ID: 7zi8ofDtaIrJKkquhZIrYl-eu — Time (UTC): 12/7/2026 12:07:44 PM

Lato Power Automate la run corrispondente (`RINA - Search Items`, 07/12 ore
13:06, durata **1m49s**, *Failed*) dice testualmente:

> Action `Rispondi_all_agente` failed: the client application timed out waiting
> for a response from service. This means that workflow took longer to respond
> than the alloted timeout value. (...) client application will get an **HTTP
> status code 504 Gateway Timeout**.

Dentro lo scope `Cerca articoli`, le tre diramazioni parallele hanno pagato
tutte una penale enorme sulla **prima** chiamata OData:

| Azione             | A freddo | A caldo      |
|--------------------|----------|--------------|
| `Lista prodotti 1` | 26 s     | sotto il secondo |
| `Condition`        | 45 s     | sotto il secondo |
| `Lista categorie`  | 33 s     | sotto il secondo |
| **scope totale**   | **1m49s**| **~25 s**    |

Rimandata la stessa identica domanda a flusso caldo, ha risposto in un minuto.
Non e' il peso dei dati, non e' la complessita' della query: e' il **primo
accesso** a F&O che costa decine di secondi, e il client molla prima.

La stessa cosa, in grande, affossa il flusso `RINA - Item Purchase History`, che
e' chiamato di rado e quindi parte sempre a freddo. Sta peggiorando di giorno in
giorno:

```
05/12  14:27    00:00:35    Succeeded
06/12  13:11    00:07:21    Failed      (504)
07/12  10:10    00:15:41    Failed
```

Nella run di ieri c'e' anche un **502 BadGateway** sul primo tentativo di una
lettura, rifiutato dopo 1m45s e riuscito al secondo tentativo dopo altri 5m25s.
Nella run di oggi, quindici minuti e cinque secondi sono stati spesi su
`PersonUsers $top=1`, che e' la query piu' banale dell'intero flusso.

Per togliere ogni dubbio sulla nostra parte, **ho misurato dal browser** la
query che sospettavo (quella sul campo custom della natura d'acquisto):
sei esecuzioni, **224, 183, 337, 241, 520, 177 millisecondi**. Mediana circa 230
ms. Il campo custom non costa niente. Il problema non e' la query.

## Difetto 2 — risposte prodotte e mai consegnate

Questo e' piu' insidioso perche' **non produce nessun errore**.

Domande 8 e 18 della batteria: in Power Automate le run di `Search Items`
esistono tutte e sono **tutte riuscite**, fra 25 e 56 secondi. Il pannello di
F&O resta su `Working on it...` per minuti e non mostra mai niente: nessuna
risposta, nessun errore, nessun codice. L'utente non ha modo di capire che la
risposta c'era.

Le finestre esatte di oggi: **13:30 (29 s, Succeeded)**, **13:33 (56 s,
Succeeded)**, ed entrambe perse.

Cosa ho verificato per restringere il campo:

- **non e' una questione di privilegi** — succede identico con la mia utenza
  amministrativa e con l'utenza di Chiara;
- **non e' la lunghezza della conversazione** — ho ripetuto la domanda 18 dopo
  *Start over*, in una conversazione appena aperta: persa di nuovo, con la run
  riuscita in 56 secondi;
- **non e' l'altro flusso** — `Item Purchase History` non ha nessuna esecuzione
  oggi dopo le 10:10, quindi non e' coinvolto;
- **non dipende dalla domanda** — le stesse domande, in altri momenti, hanno
  risposto correttamente.

Resta lo strato che riporta il risultato del flusso all'agente.

## Una nota su Express mode

Correggo una cosa che avevo detto la settimana scorsa: **Express mode e'
supportato in questo ambiente**. `Search Items` lo mostra fra le proprieta' e il
portale scrive che il flusso *"qualifies for Express mode"*. `Item Purchase
History` non lo mostra perche' non si qualifica, e il criterio e' la cronologia
delle esecuzioni: un flusso che impiega quindici minuti non puo' qualificarsi
per una modalita' pensata per i due minuti. E' un circolo vizioso, non una
limitazione della licenza.

---

## Cosa chiedo

1. **Aprire il ticket Microsoft** con il testo che vi mando in allegato.
   Prodotto *Dynamics 365 Finance and Operations*, ambiente `rina-uat-clm`,
   severita' **B**: l'assistente e' usabile ma inaffidabile, e siamo in UAT, la
   produzione non e' coinvolta.
   Se preferisci lo apri tu e metti me come contatto tecnico: le misure le ho
   tutte io e rispondo alle controdomande del supporto in giornata.

2. **I log di LCS**, che e' la prova che a noi manca. Servono i *Raw logs* sotto
   *Environment monitoring > Activity*, in particolare **Requests throttled**.
   Le finestre da guardare (ora italiana):

   - **07/12, 13:06** — il 504 su `Rispondi_all_agente`, il caso meglio
     documentato
   - **07/12, 13:30 e 13:33** — le due run riuscite la cui risposta non e'
     arrivata
   - **07/12, dalle 10:10** — `Item Purchase History`, 15m41s
   - **06/12, dalle 13:11** — `Item Purchase History`, 7m21s, col 502 dentro
   - **05/12, 14:27** — run sana in 35 secondi, da usare come riferimento
   - **04/12, 13:26 - 18:09** — l'episodio in cui l'ambiente e' peggiorato ed e'
     tornato normale da solo, probabilmente il piu' informativo di tutti

   Non serve darmi l'accesso: va benissimo che quei log li guardiate voi, le
   finestre esatte sono quelle sopra. Se invece volete darmi visibilita' in
   lettura sul progetto LCS dell'UAT, l'utenza e' `C_110912@rina.org` — ci
   entro, ma non vedo nessun progetto perche' non sono membro del vostro.

3. **Una conferma su un'impostazione dell'ambiente**, aperta dal 03/12. In
   *Amministrazione sistema > Impostazioni > Mapping priorita' limitazione* c'e'
   **un solo record** ed e' incompleto: tipo di autenticazione *Applicazione
   Microsoft Entra ID*, **ID client vuoto**, ID utente vuoto, priorita'
   **Bassa**, che e' la soglia piu' aggressiva delle tre. Non l'ho modificato:
   sono entrato solo per leggere i campi.
   Sapete se e' voluto e da quando c'e'? Non so dire se un ID client vuoto sia
   inerte o valga come jolly su tutte le applicazioni — nel secondo caso ogni
   integrazione a token applicativo di quell'ambiente girerebbe a priorita'
   Bassa, e la penale di prima chiamata avrebbe una spiegazione immediata. La
   domanda e' anche nel ticket, cosi' risponde Microsoft se voi non avete lo
   storico.

## Nel frattempo

La batteria Wave 1 va avanti: ventidue domande su trentatre' sono gia' passate
fra stamattina e oggi pomeriggio, e proseguo con le restanti. Dove una domanda
si perde la rifaccio, quindi i tempi si allungano ma il lavoro non si ferma.

Sul nostro lato ho un intervento gia' individuato che riduce l'esposizione al
difetto 1 senza aspettare Microsoft: in `Item Purchase History` c'e' una lettura
dedicata che si puo' eliminare, recuperando lo stesso dato dalla chiamata che il
flusso fa gia'. Non risolve la causa, ma toglie una chiamata a freddo dal
percorso critico. Procedo se siete d'accordo.

C'e' poi un difetto nostro, non di piattaforma, che segnalo qui per completezza:
**l'assistente risponde nella lingua dell'interfaccia invece che in quella della
domanda**. Con l'interfaccia di Chiara in inglese, oggi la maggior parte delle
risposte a domande italiane e' arrivata in inglese, e in un caso in un ibrido
(`Fuel Supply [Fornitura di Carburanti]`). Era gia' annotato a settembre, lo
sistemo io.

In produzione non chiedo e non tocco niente finche' l'UAT non e' a posto.

Grazie,
Raffaele
