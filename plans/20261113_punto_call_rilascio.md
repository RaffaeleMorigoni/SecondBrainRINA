# Punto per la call sul rilascio — 13/11/2026

Verificato stamattina: **nulla è cambiato dall'11/11**. Ultimo publish 10/11, nessuna
pipeline creata, gli strumenti hanno gli stessi stati.

---

## 1. Il messaggio da dare per primo

**Il rilascio non è un export-import.** Più della metà della configurazione non sta nella
solution e va rifatta a mano in produzione. Non è una nostra scelta: l'orchestratore è un
componente **managed di Microsoft**, e Copilot Studio lo scrive in pagina —
*"This agent is part of a managed solution. You can add new tools, but you can't modify
existing tools."*

Serve quindi mettere in conto, accanto alla pipeline, una **checklist manuale di
configurazione d'ambiente**, versionata e ripetibile.

## 2. Dove siamo davvero

**Pronto:**
- solution `Dynamics 365 F&O Procurement Expert`, publisher HUDi, unmanaged, v1.0.0.2
- due export già riusciti
- dentro: l'agente figlio, i suoi ~40 topic, i 6 flussi (tutti accesi), 4 connection reference

**Non pronto:**
- nessuna pipeline configurata
- la produzione non è ancora verificata come Managed Environment

## 3. I tre blocchi da sciogliere prima di fissare la data

### a) La produzione deve essere un Managed Environment — da chiedere in call

Lo dice la pagina Pipelines: *"Target Environments in pipelines must be enabled as
Managed Environments."* È **licenza, non configurazione**, e non dipende da noi.
È la domanda numero uno: senza quella risposta, qualunque data è aria.

### b) Le istruzioni dell'orchestratore sono a 7.989 / 8.000 caratteri

Undici caratteri di margine. Il primo difetto segnalato dopo il go-live si corregge lì,
e non c'è spazio. In più il campo **tronca a 8.000 senza avvisare**: un incollaggio un po'
lungo decapita l'ultimo blocco in silenzio.
Serve una passata di compattazione sotto 7.000, a parità di comportamento, prima del rilascio.

### c) Manca il riscontro dei tester sulla selettività

La correzione del 10/11 ha reso l'agente più selettivo (da sei codici proposti a uno sulla
stessa domanda). Ho chiesto riscontro e non è arrivato. È l'unica modifica recente di cui
non conosco l'effetto sul campo.

## 4. Cosa NON viaggia nella solution — da dire esplicitamente

| | |
|---|---|
| istruzioni dell'orchestratore padre | da riscrivere a mano, da baseline testuale |
| collegamento padre → figlio e descrizione del routing | da rifare a mano (la descrizione **è** logica di routing) |
| **knowledge** | **verificato: zero nella solution** — da ricaricare e portare a *Ready* |
| **environment variable** | **verificato: zero** |
| modello, Express mode | per ambiente |
| condivisione agli utenti | per ambiente, e serve **oltre** all'accesso a F&O |

Più, lato figlio: autenticazione da riconfigurare, agente da pubblicare a mano
(l'import non pubblica), connection reference da ripuntare, flussi da verificare accesi.

## 5. Un difetto aperto che conviene dichiarare in call

**`RINA - Search Items` è registrato quattro volte, con stati incoerenti:**

| available to | Enabled |
|---|---|
| RINA Procurement & MMD Assistant *(l'agente che fa le ricerche)* | **Off** |
| Copilot for f&o apps *(il padre)* | **Off** |
| Copilot for f&o apps *(il padre)* | **On** |
| RDA Creation Assistant | On |

La registrazione spenta è proprio quella verso l'agente le cui istruzioni contengono tutte
le regole su come costruire le parole chiave. Quella accesa è intestata al padre, che
quelle regole non le ha.

È una spiegazione concreta del motivo per cui **le parole chiave cambiano a ogni
esecuzione** — il difetto aperto da settimane. Va verificato e sistemato **prima** del
rilascio, non dopo.

## 6. Decisioni da chiedere in call

1. **La produzione è un Managed Environment?** (vedi 3a)
2. **Catena degli ambienti:** UAT resta il sorgente (e quindi è il dev, non un collaudo
   fedele), oppure si introduce DEV → UAT → PROD? Se il rilascio è vero, la seconda.
3. **Chi esegue il rilascio** e con quale **utenza di servizio** gireranno le connessioni
   dei flussi in produzione.
4. **RDA Creation Assistant è spento**: va in produzione così, o resta fuori? Con lui i
   flussi *Check Vendor* e *Create RDA Draft*.
5. **`RINA - Item Purchase History`** non è usato da nessun agente: va rilasciato comunque?
6. **Chi firma l'accettazione**, e se accetta i limiti noti (risposte non deterministiche,
   francese intermittente, società con soli codici legacy).

## 7. Se chiedono "quando"

Onestamente: **non prima di aver chiuso 3a, 3b e 3c.** Sono giorni, non settimane, ma
senza la 3b il primo difetto post-go-live non è correggibile — ed è un argomento che
regge in qualunque discussione sulla data.
