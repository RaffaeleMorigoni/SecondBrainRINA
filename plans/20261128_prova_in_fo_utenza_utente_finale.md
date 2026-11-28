# Prova dell'agente dentro F&O — 28/11/2026

Seguito di `20261128_test_connessione_utente_finale.md`. Quel test girava nel riquadro
*Test your agent* di Copilot Studio; questo gira dove l'agente viene davvero usato.

## Come l'ho fatta

- Ambiente: `https://rina-uat-clm.sandbox.operations.eu.dynamics.com`
  (la URL l'ho ricavata dal backup della soluzione, non l'ho indovinata).
- Utenza: `C_110912@rina.org`. Il login l'ha completato Raffaele, io non inserisco password.
- Società della sessione: **RSPA**, come indicato nella barra in alto.
- Pannello **Copilot** di F&O, già aperto a destra.
- Domanda: *"Cerca gli articoli disponibili per Corsi di formazione"* — la stessa del test precedente.

## Esito

L'agente **risponde, con dati reali**, e la risposta è prefissata `MMD |`, quindi è il nostro:

> **MMD | Articoli disponibili nella tua società**
> Per "Corsi di formazione" non è emerso alcun articolo rilasciato nella tua società.
> **Articoli presenti in Dynamics ma da richiedere**
> 1. **SE356004.0001** — Corsi formazione professionale — Servizio — non rilasciato nella tua società, da richiedere.
> 2. **SE702502.0001** — Consulenze per formazione e sviluppo del personale — Servizio — non rilasciato nella tua società, da richiedere.
> 3. **PS101003.0011** — CENTRI ESAMI E FORMAZIONE CND — Servizio — non rilasciato nella tua società, da richiedere.
> 4. **PS101003.0018** — TRAINING — Servizio — non rilasciato nella tua società, da richiedere.
> 5. **PS201019.0001** — Training su Ingegneria, Operazione, Manutenzione, Sicurezza — Servizio — non rilasciato…

Tre cose, in ordine di importanza.

**1. La modifica non ha rotto l'esercizio.** Era il rischio vero: portare i cinque flussi su
*Provided by run-only user* poteva far fallire le chiamate. Non è successo. Quattro run del
flusso `RINA - Search Items` registrate alle 14:49–14:50, **tutte Succeeded**.

**2. In F&O l'agente NON chiede la società.** Nel riquadro di test di Copilot Studio aveva
chiesto *"Qual è il codice della società (dataAreaId)?"*. Qui no: ha risposto direttamente, e
in modo coerente con RSPA, la società della sessione. Quindi il difetto `CompanyId` si vede
nel banco di prova, non nel posto dove l'agente viene usato. Resta da sistemare, ma non è
un problema di esercizio.

**3. In F&O non è comparsa la scheda di consenso.** Nel riquadro di test era apparsa
*"Userò le tue credenziali per stabilire una connessione"*, e non l'avevo accettata. In F&O
la richiesta non è comparsa affatto e il flusso è partito lo stesso.

## Cosa questa prova NON dimostra

Resta il limite di prima, e va detto chiaro: **gira con la mia utenza**. Che l'agente risponda
con `C_110912@rina.org` non dimostra che un'altra persona veda un perimetro diverso dal mio.

E sul punto 3 non ho una spiegazione verificata. Due letture possibili, non le confondo:
- il canale F&O/M365 passa l'identità dell'utente senza bisogno di una scheda di consenso
  separata, perché l'utente è già autenticato lì;
- oppure la chiamata è ricaduta su una connessione già esistente — che, essendo io l'autore
  e insieme l'utente del test, è comunque la mia.

Con una sola utenza le due letture danno lo stesso risultato a schermo. **Non le posso
distinguere da solo.**

## Come chiudere la verifica

Serve una seconda persona: qualcuno che non sia io apre il Copilot di F&O su una società
diversa da RSPA e pone la stessa domanda. Due esiti possibili, entrambi informativi:
- vede la scheda di consenso e poi dati della **sua** società → la cosa funziona;
- vede dati di RSPA → la connessione usata è ancora la mia, e la modifica non basta.

Finché quella prova non è fatta, il risultato onesto è: **l'impianto è corretto e non ha
rotto nulla, ma l'identità dell'utente finale non è ancora dimostrata sul campo.**

---

# Aggiornamento — ho guardato dentro le run. La risposta è no.

Alla domanda "siamo sicuri?" la risposta, adesso che ho aperto il dettaglio delle
esecuzioni in Power Automate, è **no, e abbiamo la prova del contrario**.

Il trigger *When an agent calls the flow* di ogni run di oggi riporta questo errore:

> **InvokerConnectionOverrideFailed**
> Failed to parse invoker connections from trigger 'manual' outputs. Exception: Could not
> find property `headers.X-MS-APIM-Token…` in the trigger outputs. Workflow connection
> references `["shared_dynamicsax"]` will use invoker runtime source.

Letto in italiano: il runtime **sa** che la connessione Fin & Ops deve venire dall'invoker
— la nostra modifica di ieri c'è, è registrata — ma **il token dell'utente non è arrivato
nel trigger**, quindi l'override non è stato applicato.

Non è un caso isolato: stesso errore su più run della stessa sessione (es.
`08584057330448494629914698343CU24` e `08584057331341577314424576164CU24`), tutte di oggi.

## Cosa spiega

Tutto quello che mi era sembrato positivo stamattina si spiega con questo, e non depone
a favore:

| Osservazione | Lettura corretta |
|---|---|
| Nessuna scheda di consenso in F&O | Non serviva: l'identità dell'utente non è mai entrata in gioco |
| Non ha chiesto la società | Il fallback è scattato sulla società predefinita della **mia** connessione |
| Run tutte *Succeeded* | Sono riuscite perché hanno usato la mia connessione |
| Dati di RSPA | È la **mia** società |

E spiega anche la differenza con ieri: nel riquadro di test di Copilot Studio la scheda
*"Userò le tue credenziali"* **compariva**, perché lì il canale il token lo passa. Dal
Copilot di F&O no.

## La causa, e perché era prevedibile

Nei canali dell'agente **non c'è Dynamics 365 F&O**: ci sono solo Microsoft 365 e Teams.
La documentazione Microsoft dice che i flussi girano con le credenziali dell'utente
*"in a supported authenticated agent"* e *"in a supported channel"*. Il pannello Copilot
di F&O, per come l'agente è oggi configurato, **non è uno di quei canali**: invoca il
flusso senza passare il token dell'utente.

Quindi la modifica di ieri è corretta ma **non sufficiente**: è a posto il lato Power
Automate, manca il lato canale.

## E togliere la mia connessione?

Non risolve, e non conviene. Il problema non è che la mia connessione venga "preferita":
è che **l'identità dell'utente non arriva proprio**. Togliendola, le run non comincerebbero
a usare quella dell'utente — fallirebbero e basta, e con loro l'agente in UAT. Sarebbe un
modo per rendere visibile il problema, ma il problema è già visibile, scritto nero su
bianco nel log della run. Serve a nulla rompere l'ambiente per confermarlo.

## Cosa resta da fare

1. **Capire come l'agente viene invocato dal Copilot di F&O** e se quel percorso può
   passare il token dell'utente. È la domanda da portare a Microsoft o al partner.
2. Finché non è risolto, **le letture in F&O continuano a girare con la mia utenza**, e
   va detto a RINA: il requisito sui coni di visibilità non è soddisfatto.
3. La prova con la seconda utenza (`20261128_richiesta_prova_seconda_utenza.md`) adesso
   serve a confermare questa diagnosi, non più a validare la modifica: se quella persona
   vede articoli di **RSPA**, è la conferma definitiva.
