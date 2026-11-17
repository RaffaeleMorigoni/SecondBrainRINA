# Verifica dei feedback tester RINA F&O — 17/11/2026

Controllo fatto direttamente sui dati di UAT (`rina-uat-clm`), interrogando l'entità
`ReleasedProductsV2` in cross-company. Nessuna modifica: solo letture.

---

## Il risultato in una riga

**Le società su cui i tester stanno provando l'agente non hanno il catalogo nuovo.**
In RCSM, RSPA e APPO non esiste **nessun** articolo con codice `SE…` e **uno solo** con
codice `PS…`. Hanno solo il catalogo legacy `Np…` (più `PrENG…` e `PRT…` in APPO), con le
descrizioni quasi tutte **in inglese**.

| società | articoli rilasciati | di cui `SE…` | di cui `PS…` | di cui `Np…` | descrizioni in italiano |
|---|---|---|---|---|---|
| RCSM | 344 | 0 | 0 | 233 | 44 su 344 |
| RSPA | 256 | 0 | 0 | 243 | 6 su 256 |
| APPO | 346 | 0 | 1 | 236 | 7 su 346 |
| RSSE *(confronto)* | 1.101 | 175 | 327 | 43 | 235 su 1.101 |

Da qui discendono quasi tutte le segnalazioni.

---

## Punto 1 — Articoli attesi ma non proposti

Verificato codice per codice. **Nessuno dei codici attesi è rilasciato nella società in cui
veniva cercato.**

| codice atteso | descrizione a catalogo | dove è rilasciato | atteso in |
|---|---|---|---|
| `SE707501.0001` | Consulenze tecniche varie | RBST, RENT, PRID, PATR, FOEE, FOFI, FOUK, FOUS, RSSE, RTUR | RCSM / RSPA — **non c'è** |
| `SE707501.0002` | — | **non esiste in nessuna società** | RCSM / RSPA |
| `SE355501.0001` | Enti di accreditamento | le stesse 10 società | RCSM — **non c'è** |
| `PS201021.0001` | Servizi di Surveys Geotecnici, Geofisici, Ambientali a terra | le stesse 10 società | APPO — **non c'è** |

Due conseguenze:

1. **L'agente ha risposto correttamente.** Non poteva proporre quei codici: in quelle
   società non sono acquistabili. Se li avesse proposti, avrebbe generato una RDA non
   lavorabile.
2. **`SE707501.0002` non esiste proprio**, in nessuna legal entity. Il tester si aspetta un
   codice che a sistema non c'è: va chiarito con il Procurement se debba essere creato.

**Esistono però gli equivalenti legacy**, che l'agente non ha proposto:

- RCSM, consulenze: `CSMPre2201 Consulenze tecniche`, `CSMPre2203 Prestazioni di ricerca`
- APPO, indagini geognostiche: `PrENGadvice1207 Geological / Geotechnical studies and analysis`,
  `PrENGtechass1511 Onshore / Offshore geophysical services and Surveys`

Qui il difetto è nostro, ed è il punto 3.

---

## Punto 3 — Articoli dichiarati non disponibili dall'agente

**I tester hanno ragione: gli articoli ci sono.** Sono solo scritti in inglese.

**RSPA — formazione e donazioni.** L'agente dice che non sono disponibili, ma in RSPA
esistono dieci articoli di formazione e uno di donazioni:

`Npform111 Professional qualification training` · `Npform121 Language training` ·
`Npform131 Computer training` · `Npform141 Promotional training for customers` ·
`Npform151 Conventions and training events` · `Npform161 Management training` ·
`Npform181 Other training courses` · `Npform211 Fire-fighting and first aid training` ·
`Npform221 Survival training (offshore)` · `Npform231 Health and Safety training` ·
`Npprom521 Charitable contributions`

**APPO — ispettore di cantiere.** Stesso schema: `PrENGtechass1502 Construction supervision`,
`PrENGtechass1503 Operation & Maintenance site assistance`,
`PRT.9000.ISP.QAQC.03 ENERGY - QA/QC and Site Supervision Activities in Italy`, e altri.

**Unica eccezione: il Carbon Credit.** In RSPA non esiste nessun articolo che contenga
*carbon*, *CO2* o *emission* nella descrizione. Su questa segnalazione l'agente ha ragione e
la richiesta va girata al Procurement.

### Perché succede

L'agente costruisce le parole chiave in italiano (*"formazione"*, *"donazioni"*,
*"ispettore di cantiere"*) e le cerca su descrizioni che in quelle società sono in inglese.
La ricerca non trova nulla e l'agente conclude, in buona fede, che l'articolo non sia
disponibile.

**È lo stesso meccanismo del punto 2:** per "licenza FLUENT" ha proposto
`SE303001.0001 Aggiornamento e manutenzione software` invece di
`SE301004.0001 Servizi di Canoni Licenze Informatiche – Subscriptions`. Entrambi esistono e
sono rilasciati nelle stesse società; la parola *licenza* è nel secondo, ma la ricerca ha
pescato il primo.

---

## Cosa è difetto nostro e cosa no

| segnalazione | verdetto |
|---|---|
| punto 1 — articoli `SE…`/`PS…` non proposti in RCSM/RSPA/APPO | **non è un difetto**: non sono rilasciati lì |
| `SE707501.0002` | **dato mancante**: non esiste a sistema, serve il Procurement |
| punto 2 — codice proposto diverso da quello atteso | **difetto nostro**: ricerca per parole chiave |
| punto 3 — formazione, donazioni, ispettore di cantiere | **difetto nostro**: ricerca italiana su descrizioni inglesi |
| punto 3 — Carbon Credit in RSPA | **non è un difetto**: l'articolo non esiste |

---

## Cosa proporre di fare

1. **Ricerca indipendente dalla lingua.** L'agente deve cercare ogni termine anche nella
   traduzione inglese prima di dichiarare un articolo non disponibile. Non è una riscrittura
   del prompt: è una regola in più, generica, non una lista di parole.
2. **Mai dire "non disponibile" senza averlo verificato in entrambe le lingue.** È la
   risposta che ha fatto più danno in collaudo, perché induce l'utente a pensare che il
   catalogo sia incompleto.
3. **Verificare la registrazione dello strumento `RINA - Search Items`**, che risulta
   presente quattro volte con stati incoerenti: spenta verso l'agente che contiene le regole
   sulle parole chiave, accesa verso l'orchestratore padre, che quelle regole non le ha.
   Finché resta così, qualunque correzione alle regole di ricerca potrebbe non avere effetto.
4. **Chiedere al Procurement** se `SE707501.0002` e un articolo per il Carbon Credit vadano
   creati, e se le società a catalogo legacy riceveranno i codici nuovi.

## Sul punto 4 (Connection Manager, timeout, richieste di RDA)

Non è materia tecnica. Gli utenti continuano a chiedere la creazione di RDA perché nessuno
ha spiegato loro che la wave 2 non è attiva — scelta loro, peraltro. Prima della riunione
serve sapere da Emanuela che cosa è stato comunicato internamente sul perimetro delle due
wave e su come si usa l'agente, altrimenti in riunione si discute di un difetto che non
esiste.

L'unico elemento tecnico da guardare è il comportamento dopo `FlowActionTimedOut` quando
l'utente riscrive nella stessa chat dopo qualche minuto. È secondario rispetto ai punti 1-3.
