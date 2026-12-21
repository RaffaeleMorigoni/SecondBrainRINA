# Bozza mail all'IT RINA — import soluzione 1.0.0.10 in PROD

Data: 21/12/2026
Destinatario: da definire (IT RINA / chi gestisce gli import su `rinafo`)
Allegato: `dynamics365foprocurementexpert_1_0_0_10_managed.zip`

---

**Oggetto:** Procurement & MMD Assistant — nuova soluzione managed 1.0.0.10 da importare in produzione

Ciao,

vi allego il pacchetto `dynamics365foprocurementexpert_1_0_0_10_managed.zip`.
Sostituisce la versione 1.0.0.8 che avete già importato in produzione questa
mattina e che va aggiornata: nella 1.0.0.8 i sei flussi puntavano ancora
all'istanza F&O di collaudo, quindi in produzione leggevano dati di UAT.

Nella 1.0.0.10 ho sostituito l'indirizzo dell'istanza, che prima era scritto a
mano dentro ognuna delle 44 azioni "Fin & Ops Apps", con una variabile
d'ambiente chiamata `FnO Instance URL`. Il pacchetto la porta con sé già
valorizzata sull'istanza di produzione, e il valore di collaudo non è incluso.
È l'unica modifica funzionale rispetto alla 1.0.0.8: non ho toccato né la
logica dei flussi né la configurazione dell'agente.

Per l'import, tre cose a cui fare attenzione.

La prima: alla pagina delle variabili d'ambiente il campo `FnO Instance URL`
arriva già compilato con `rinafo.operations.dynamics.com` e va lasciato così.
Se invece lo trovate vuoto, scrivetelo a mano senza `https://` davanti e senza
barra finale.

La seconda: alla pagina delle connection reference, "Fin & Ops Apps
(Dynamics 365)" va mappata sulla connessione che state già usando in
produzione, la stessa della 1.0.0.8.

La terza, ed è quella che chiedo di non saltare: subito dopo l'import va
rimesso su Off il flusso `RINA - Create RDA Draft`. Quel flusso è della Wave 2
e non deve essere operativo. L'avevo già spento stamattina, ma l'aggiornamento
di una soluzione managed riaccende tutti i flussi, quindi va rifatto. Gli altri
cinque restano accesi.

La soluzione dipende dalla managed `msdyn_FnoCopilot` versione 1.0.03623.1 o
superiore, che in produzione è già presente.

Ho provato la modifica in collaudo prima di esportare: il flusso
`RINA - Item Purchase History` gira correttamente leggendo l'istanza dalla
variabile.

Finché l'import non viene fatto, i cinque flussi di lettura attivi in
produzione continuano a rispondere con dati di collaudo. Se preferite, posso
spegnerli nel frattempo: fatemi sapere.

Grazie,
Raffaele
