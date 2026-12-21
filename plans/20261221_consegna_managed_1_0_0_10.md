# Consegna soluzione managed 1.0.0.10 — istruzioni di import in PROD

Data: 21/12/2026
Pacchetto: `dynamics365foprocurementexpert_1_0_0_10_managed.zip` (819.496 byte)
Origine: ambiente UAT `rina-uat-clm`, soluzione unmanaged 1.0.0.10
Destinazione: ambiente PROD `rinafo`, dove è già installata la managed 1.0.0.8

## Cosa cambia rispetto alla 1.0.0.8

La 1.0.0.8 aveva l'URL dell'istanza F&O **scritto a mano** dentro ogni azione
"Fin & Ops Apps (Dynamics 365)" dei sei flussi, con il valore di UAT. Importata
in PROD leggeva quindi dati di UAT, e il flusso di creazione RDA avrebbe scritto
in UAT.

Nella 1.0.0.10 tutte e 44 le azioni F&O leggono l'istanza da una variabile
d'ambiente:

- nome visualizzato: `FnO Instance URL`
- nome schema: `hd_FnOInstanceURL`
- tipo: testo
- default value nel pacchetto: `rinafo.operations.dynamics.com`
- il valore di UAT **non** è nel pacchetto (export value disattivato)

Ripartizione delle azioni convertite:

| Flusso | Azioni F&O |
|---|---|
| RINA - Check Vendor | 3 |
| RINA - Create RDA Draft | 12 |
| RINA - Get Category Accounts | 7 |
| RINA - Get Item Accounting Types | 3 |
| RINA - Item Purchase History | 6 |
| RINA - Search Items | 13 |

## Prerequisito

La soluzione dipende dalla managed `msdyn_FnoCopilot` versione 1.0.03623.1 o
superiore. In PROD è già presente, l'import della 1.0.0.8 non sarebbe riuscito
altrimenti.

## Passi dell'import

1. Power Platform → ambiente `rinafo` → Soluzioni → Importa soluzione →
   carica lo zip. Viene riconosciuta come **aggiornamento** della 1.0.0.8.
2. Alla pagina delle connection reference, mappare
   *Fin & Ops Apps (Dynamics 365)* alla connessione già in uso in PROD.
3. Alla pagina delle variabili d'ambiente, il campo `FnO Instance URL` si
   presenta precompilato con `rinafo.operations.dynamics.com`.
   **Lasciare questo valore.** Se il campo risulta vuoto, scriverlo a mano,
   senza `https://` e senza barra finale.
4. Scegliere *Aggiorna* (non *Mantieni come versione di staging*).
5. Al termine, Soluzioni → la riga deve mostrare versione 1.0.0.10, Managed.

## Dopo l'import — obbligatorio

L'aggiornamento di una soluzione managed **riattiva i flussi**. Il flusso
`RINA - Create RDA Draft` appartiene alla Wave 2 e non deve essere operativo:
va rimesso su **Off** subito dopo l'import, dalla lista Cloud flows della
soluzione.

Gli altri cinque flussi restano accesi.

## Verifiche consigliate dopo l'import

- Aprire un flusso qualsiasi in sola lettura e controllare che il campo
  *Instance* delle azioni F&O mostri la variabile e non un URL.
- Lanciare `RINA - Item Purchase History` e verificare che i dati restituiti
  siano di PROD.
- Controllare che `RINA - Create RDA Draft` risulti Off.

## Validazione già eseguita in UAT

Il flusso `RINA - Item Purchase History` convertito è stato eseguito in UAT con
esito positivo: 12 azioni completate, durata 48 secondi, risposta all'agente
con status 200. Questo dimostra che la variabile si risolve a runtime e non
solo in fase di progettazione.
