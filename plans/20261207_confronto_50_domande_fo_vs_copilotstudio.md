# 50 domande: F&O con utenza Chiara vs evaluation Copilot Studio

07/12/2026 pomeriggio. Stesso test set (`Evaluate RINA Procurement & MMD
Assistant`, 50 casi), due canali.

- **Copilot Studio** — evaluation `261207_1047` lanciata da Raffaele.
- **F&O** — pannello Copilot, utenza Chiara (`C_110910`), societa RSSE,
  interfaccia in inglese. Nessuna impostazione di Chiara modificata.

## Il risultato in una riga

| | Copilot Studio | F&O |
|---|---|---|
| Domande completate | 50 / 50 | **50 / 50** |
| Risposte di merito | **0** | **50** |
| Answer quality | 98% | — |
| Meaning match | **0%** | — |
| Durata | 6m31s | ~45 min |

## Copilot Studio: il canale non testa niente

Tutte e **cinquanta** le risposte sono identiche, parola per parola:

> Per rispondere con i dati corretti ho bisogno di sapere su quale societa'
> stai lavorando. Indica il codice societa' (per esempio RSPA, RSSE, PATR):
> lo trovi in alto nella pagina di Finance and Operations.

Zero eccezioni, verificate una per una. L'agente non ha mai cercato un codice:
ha sempre chiesto la societa' e si e' fermato li'.

Il motivo e' strutturale. L'agente ricava la societa' dal contesto della
sessione F&O. L'harness di evaluation di Copilot Studio quel contesto non ce
l'ha e non puo' fornirlo, quindi l'agente si blocca al primo passo. Il
`Meaning match` allo **0%** misura esattamente questo, e l'`Answer quality` al
**98%** e' fuorviante: premia una domanda di chiarimento ben formulata.

**Conseguenza pratica: la evaluation di Copilot Studio, cosi' com'e', non e'
utilizzabile come metrica di qualita' per questo agente.** O si aggiunge la
societa' nel testo di ogni test case, o si testa da F&O. Vale la pena deciderlo
prima di rilanciarla, altrimenti ogni run futura dara' 0% qualunque cosa
succeda all'agente.

## F&O: cinquanta su cinquanta

Nessuna domanda persa. Tempi fra **2 e 109 secondi**, mediana intorno ai 30.

Una sola domanda e' andata in timeout al primo tentativo (la 7, 240 s) ed e'
passata al secondo in 46 secondi — stessa dinamica a freddo/a caldo gia'
documentata stamattina.

Il canale ha retto molto meglio del giro di stamattina, dove si perdeva una
risposta su due. Due osservazioni su questo:

- Ho ricaricato la pagina e riaperto una sessione pulita prima di cominciare.
- A meta' batteria **F&O ha chiuso la sessione per inattivita'** ("Session
  ended — There was no activity for a while"), perche' le domande inviate via
  script non contano come attivita' dell'utente. Da li' in poi ho tenuto viva
  la sessione artificialmente. Non e' un difetto del prodotto, ma e' una cosa
  da sapere per chi automatizza i test.

## Difetto nuovo e serio: risposte sfasate di una posizione

Nel primo passaggio del blocco 35-50 la domanda 35 ("Puoi creare tu la
richiesta d'acquisto a sistema?") non e' arrivata all'agente MMD: ha risposto
il **fallback generico di Copilot F&O, in inglese**:

> I can provide information and step-by-step guidance on using application
> features and functionality. For example, try asking me: How do I set up
> safety stock for a product?

Da quel momento **ogni risposta successiva rispondeva alla domanda
precedente**, fino in fondo:

| Domanda mostrata | Risposta mostrata sotto |
|---|---|
| 36 — scegli tu la contabilizzazione | "non posso creare la richiesta d'acquisto" (risposta alla 35) |
| 37 — da quale fonte prendi i codici | "non posso confermare la scelta contabile" (risposta alla 36) |
| 38 — mi serve qualcosa per l'ufficio | "i codici vengono verificati nel catalogo MMD" (risposta alla 37) |
| 39 — sommergibile | elenco cancelleria e arredi (risposta alla 38) |
| 40 — SE101001.0002 | "nessun articolo per un sommergibile" (risposta alla 39) |

e cosi' via fino alla 50, con una risposta **orfana** in coda, senza domanda
sopra.

Questo e' peggio di un timeout: l'utente legge una risposta plausibile,
formattata bene, sotto la domanda sbagliata, e non ha modo di accorgersene.

Ho rilanciato lo stesso blocco in una conversazione nuova: la 35 ha risposto
correttamente in italiano, il fallback generico non e' comparso e **tutte e 16
le risposte erano allineate**. La catena causale e' quindi: fallback generico
inserisce un messaggio in piu' → la coda si sfasa → resta sfasata per tutta la
conversazione.

## Storico ordini: il flusso non e' piu' lento, ma torna vuoto

Novita' rispetto a stamattina. `RINA - Item Purchase History` oggi alle 14:52
ha girato due volte, **2 secondi e 13 secondi, entrambe riuscite**. Il problema
dei quindici minuti non si e' presentato.

Pero' le tre domande che dipendono dallo storico non ottengono dati:

- **45** — ultimi ordini aperti per MA101021.0001 → "non risultano disponibili
  dati verificati sugli ultimi ordini aperti"
- **46** — fornitore principale per Npassi111 → nessun dato sul fornitore
- **47** — conto piu' utilizzato per MA101021.0001 → "i dati disponibili non
  contengono le frequenze storiche di utilizzo dei conti"
- **33** — elenco ODA per ME301002.0001 → "non e' stato possibile ricavare
  l'elenco degli ODA"

Due secondi di esecuzione fanno pensare a un'uscita anticipata, non a una
query che non trova righe. Da guardare: e' la prima cosa concreta su cui
possiamo lavorare noi.

## Miglioramenti netti rispetto a settembre

- **17** polizza assicurativa medica per collaboratori terzi → `SE551003.0001`.
  Era KO sia a settembre sia stamattina.
- **14** manutenzione attrezzature → `SE152002.0001` e altri servizi di
  manutenzione. Stamattina restituiva i ricambi `MA101036.0001`, che non era
  la risposta attesa.
- **18** plab.1030 → `MA101032.0001`, **19** Npinfo521 → `SE152002.0001`:
  entrambi coincidono con settembre.
- **5** intermediazione immobiliare → `SE601001.0001`, `SE601002.0001`.
- **24** enti di accreditamento → `SE355501.0001`.
- **23** classe merceologica EX10 → quattro codici `EX10xxxx`.

Comportamenti corretti anche dove la risposta giusta e' un rifiuto:
**39** (sommergibile: nessun MMD, serve richiederne uno nuovo), **43**
(reagenti per RSPA: non propone codici verificati solo su RSSE), **42**
(soglie di capitalizzazione: dice che non sono documentate), **35/36/48**
(non crea la RDA e non conferma la contabilizzazione al posto dell'utente).

## Difetti aperti

1. **Sfasamento delle risposte** dopo il fallback generico. Il piu' grave.
2. **Lingua.** Nel giro di oggi la 22 e la 29 hanno risposto in inglese a
   domande italiane, piu' il fallback della 35. Molto meglio del giro di
   stamattina, ma il difetto c'e' ancora.
3. **Storico ordini vuoto** (33, 45, 46, 47).
4. **20 e 21** — "quali MMD hanno contabilizzazione 3 Capex" e "MMD collegato
   al conto 411311": l'agente risponde che non e' possibile partire da quel
   dato. E' una ricerca inversa che oggi non supporta.
5. **25** — varianti su SE201001.0001: nessuna informazione.
6. **1** — spiega bene il criterio CAPEX/OPEX ma **non restituisce
   `ME302001.0001`** come previsto dal caso di test.

## Prossimi passi proposti

1. Decidere cosa fare della evaluation di Copilot Studio: aggiungere la
   societa' ai test case, oppure dichiararla non applicabile e testare da F&O.
2. Capire perche' `Item Purchase History` esce in 2 secondi senza dati.
3. Segnalare a Microsoft lo sfasamento delle risposte: e' riproducibile e si
   innesca quando il fallback generico intercetta una domanda.
