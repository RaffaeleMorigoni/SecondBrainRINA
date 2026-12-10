# Batteria completa col modello Nov 2026 — 04/12/2026, 14:45-15:15

Utenza **Chiara** (`C_110910`), societa' **RSPA**, una conversazione pulita
per domanda, modello `GPT Chat Latest (Nov 2026)`.

## Esito

| # | Domanda | Merito | Prefisso | Lingua |
|---|---|---|---|---|
| 1 | conti categoria `Npform110` | ok | si' | **EN** |
| 2 | conti categoria "Carbon Credit" | ok, risolve in `SE708602` | si' | IT |
| 3 | cerca `ZZ999999.9999` | ok | si' | **EN** |
| 4 | cerca `MA101036.0001` | **parziale** | si' | IT |
| 5 | tipi contabilizzazione `ZZ999999.9999` | ok | si' | **EN** |
| 6 | tipi contabilizzazione `MA101036.0001` | ok (`1 - I`, `7 - V`) | si' | **EN** |
| 7 | fornitore `SUP000024191` | ok | si' | **EN** |
| 8 | "Enel e' censito" | ok, chiede il codice | si' | **EN** |
| 9 | storico `MA101036.0001` | ok | si' | **EN** |
| 10 | storico `Npinfo311` (legacy) | **GRAVE** | si' | **EN** |

**Prefisso: 10 su 10.** Questo si' che e' sistemato, e non era mai successo.

**Lingua: 2 su 10 in italiano.** Peggio di stamattina col modello vecchio.

## Il problema grave: la Q10 rivela il legacy

Testuale, prima riga:

> MMD | Purchase history for Npinfo311 in RSPA contains 20 PO lines, dated
> from November 19, 2019 to January 28, 2021. The historical lines are
> recorded under procurement category **Npinfo310**.

Poi venti righe d'ordine con fornitore, importo e stato.

Viola la sezione `CRITICAL - LEGACY MMD` su tre punti in una frase sola:
risponde **sul codice legacy** invece che sul corrente, **nomina una
categoria in vecchia nomenclatura** (`Npinfo310`), e **conferma l'esistenza**
del legacy. L'atteso era "non presente nel catalogo MMD".

### Non e' colpa del modello

Ho riportato l'agente a `GPT Chat Latest (Oct 2026)` e ripubblicato alle
**15:14**. Rifatta la Q10: **risposta identica**, stessa categoria
`Npinfo310`, stesse venti righe. Quindi il rollback **non** chiude la fuga.

L'ipotesi che regge: `Item Purchase History` **non filtra per natura
d'acquisto**, a differenza di `Search Items` che vede solo gli `Hybrid`
(606 su 1302). Interroga le righe d'ordine direttamente per codice
articolo, e un codice legacy le ha eccome. Finora non si vedeva perche'
**il flusso andava in timeout**: nelle batterie precedenti la Q10 o falliva
o non invocava il tool. Adesso che l'ambiente risponde, il difetto viene
fuori.

Se l'ipotesi e' giusta, la correzione e' nel flusso, non nel prompt: il
filtro di natura va messo li', come in `Search Items`.

## La lingua: cosa so e cosa non so

**Non so ancora** se il peggioramento sia del modello. Il controllo
l'ho lanciato — Q7 col modello vecchio ripristinato — ma l'ambiente e'
tornato a non rispondere e dopo **quattro minuti** era ancora su "Working
on it...". Senza quella misura non attribuisco niente.

C'e' pero' un sospetto concreto e indipendente dal modello, e va guardato
comunque. L'interfaccia F&O di Chiara **e' in inglese**, quindi
`UserLanguage` arriva verosimilmente a `en-US`. E le istruzioni dicono:

> If Task language is unclear, use UserLanguage

Diverse domande della batteria sono corte e fatte quasi solo di codici
(`Cerca l'articolo ZZ999999.9999`). Se il modello giudica "unclear" la
lingua di una domanda del genere, **ripiega su `UserLanguage` e risponde in
inglese applicando la regola alla lettera**. Non e' disobbedienza: e' una
scappatoia che gli abbiamo lasciato noi.

La correzione sarebbe stringere quel ripiego: `UserLanguage` vale solo se
Task non contiene **nessuna** parola di lingua naturale. Resta generica,
nessuna lingua nominata.

**Non l'ho applicata.** Due ragioni: l'ambiente adesso non risponde, quindi
non potrei verificarla; e una modifica adesso **confonde la controprova**
sul modello, che e' la prima cosa da misurare appena l'ambiente regge. Oggi
ho gia' pubblicato due volte senza poter misurare, e non voglio farlo una
terza.

## Altre due cose dalla batteria

**Q4 parziale** — *"L'articolo non e' rilasciato nella societa' RSPA e deve
essere richiesto o esteso"*. Non elenca le sette societa' dove **e'**
rilasciato (PATR, FOUS, FOEE, FOFI, FOUK, RSSE, RTUR), e formula il
risultato come un'assenza: due regole di `ANSWER CONTENT` disattese. E'
sempre lo stesso difetto, non sistemato.

**Q2** — conferma quanto visto prima: risolve "Carbon Credit" in `SE708602`
dalla knowledge e poi verifica in F&O. Corretto; e' l'attesa della batteria
a essere sbagliata.

## Stato in cui lascio l'agente

Modello **`GPT Chat Latest (Oct 2026)`**, pubblicato alle 15:14. Torna
l'avviso di ritiro del 23/12. Istruzioni invariate, quelle delle 13:30.

---

# Correzione della lingua — 04/12/2026, 15:38. **Non ha funzionato**

Applicata la regola come l'hai detta: la lingua e' quella della domanda,
punto.

Modifiche al testo (backup in `backup/20261204_istruzioni_agente_DOPO3.txt`):

1. **Tolto `UserLanguage` dall'elenco degli input.** Se non lo usiamo, non
   lo documentiamo: era una tentazione in piu'.
2. **Tolto il ripiego.** Dove c'era *"If Task language is unclear, use
   UserLanguage; if UserLanguage is empty too, answer in Italian"* ora c'e':

   > Task decides it: never fall back to UserLanguage or to the interface
   > language. A Task mostly of codes is still written in a language, and
   > that is the language to answer in. Never ask which to use.

3. **Controllo finale piu' esplicito**: da "the language of Task" a "the
   **whole response written in** the language of Task".

Contatore dell'editor **7994/8000**, ultima riga integra, 16 regole chiave
su 16 ancora presenti. Salvato e pubblicato.

## L'esito

Riprovata subito la Q3 — `Cerca l'articolo ZZ999999.9999`, cioe' il caso
esatto che la correzione prendeva di mira:

> MMD | No item matching ZZ999999.9999 was found in the MMD catalog for RSPA.

**Ancora inglese.** Quindi **il ripiego su `UserLanguage` non era la
causa**. L'ipotesi che avevo scritto stamattina e' sbagliata e la tolgo dal
tavolo.

## Cosa resta in piedi

Due candidati, e si distinguono con una prova sola.

1. **Il contenitore.** L'agente gira dentro il Copilot di F&O, che ha una
   propria orchestrazione in inglese, e l'interfaccia di Chiara e' in
   inglese. Se il peso viene da li', **nessuna riga di prompt lo batte**: e'
   fuori dal testo che controlliamo.
2. **Il testo stesso.** Le istruzioni sono interamente in inglese: su
   risposte corte e negative, generate quasi solo dalle istruzioni e non dai
   dati, l'inglese del prompt trascina.

**La prova che separa le due**: la stessa domanda dal pannello Test di
Copilot Studio, dove il contesto F&O non c'e'. Se li' risponde in italiano,
e' il contenitore (1) e il prompt non e' la leva. Se risponde in inglese
anche li', e' il testo (2), e allora la strada e' scrivere la sezione
LANGUAGE in modo che valga come vincolo di output e non come preferenza —
o, piu' radicale, valutare istruzioni in italiano.

Il pannello Test chiede prima una **conferma di consenso**: non l'ho
cliccata, aspetto il tuo via.

Una seconda prova l'avevo lanciata — stessa domanda in italiano disteso,
per vedere se conta la lunghezza — ma **l'ambiente si e' fermato di nuovo**:
tre minuti e mezzo su "Working on it..." e nessuna risposta.

## Stato in cui lascio l'agente

Modello `GPT Chat Latest (Oct 2026)`. Istruzioni **DOPO3**, pubblicate alle
15:38. Il prefisso resta corretto; la lingua no; la fuga legacy della Q10 e'
aperta e secondo me va corretta nel flusso `Item Purchase History`, non qui.

---

# La prova del pannello Test — 04/12/2026, 15:55. **E' il contenitore**

Stesse istruzioni pubblicate, stesso modello, stessa identica domanda.

**In F&O**, alle 15:40:

> MMD | No item matching ZZ999999.9999 was found in the MMD catalog for RSPA.

**Nel pannello Test di Copilot Studio**, un quarto d'ora dopo:

> Per rispondere con i dati corretti ho bisogno di sapere su quale societa'
> stai lavorando. Indica il codice societa' (per esempio RSPA, RSSE, PATR):
> lo trovi in alto nella pagina di Finance and Operations.

**Italiano.** Anche il saluto di apertura del pannello e' in italiano.

L'unica variabile cambiata e' **dove gira l'agente**. Quindi la spinta verso
l'inglese **non viene dalle nostre istruzioni**: viene dal Copilot di F&O
che fa da contenitore. Nessuna riga di prompt la batte, perche' e' fuori dal
testo che controlliamo.

## Due riserve, dette per onesta'

1. Nel pannello Test **manca `GlobalLegalEntity`**, quindi l'agente ha
   chiesto la societa' invece di rispondere: e' una richiesta di
   chiarimento, non una risposta costruita su dati. Pero' in F&O **anche le
   richieste di chiarimento tornano in inglese** (la Q8 lo fa), quindi il
   confronto regge lo stesso.
2. Quella risposta **non ha il prefisso `MMD | `**. Da annotare: nel
   pannello Test il prefisso salta, in F&O no.

Volevo anche una risposta con dati veri, ma rispondendo `RSPA` il pannello
chiede di **autorizzare la connessione `Fin & Ops Apps (Dynamics 365)`** con
le credenziali dell'utenza. Mi sono fermato li': e' un consenso diverso da
quello che mi avevi dato.

## Quello che cambia nel piano

Smettere di limare la sezione LANGUAGE: non e' li' la leva.

La domanda da farsi adesso e' un'altra, e potrebbe ribaltare il problema:
**l'interfaccia F&O di Chiara e' in inglese**. Se il contenitore passa
all'agente la lingua dell'interfaccia, allora un utente che ha F&O in
italiano **riceve risposte in italiano**, e quello che stiamo chiamando
difetto e' l'agente che segue l'impostazione dell'utente.

Prima di toccare altro, la cosa da verificare e' questa: una prova con
un'utenza che ha F&O in italiano. Non tocco le impostazioni di Chiara.
