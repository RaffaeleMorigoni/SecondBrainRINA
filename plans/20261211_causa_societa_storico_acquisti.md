# Perche' lo storico acquisti non legge mai: causa trovata — 11/12/2026

Trovata in ambiente, con la prova in mano. Nessuna modifica fatta.

## La causa

Il flusso `RINA - Item Purchase History` dichiara **tre** parametri nel trigger:

| parametro | descrizione nello schema | obbligatorio |
|---|---|---|
| `ItemNumber` | F&O released product number | si' |
| `UserEmail` | Email (UPN) of the user who is chatting | si' |
| **`CompanyId`** | **Legal entity (dataAreaId) of the F&O session the user is currently in** | **no** |

La registrazione dello strumento in Copilot Studio, sull'orchestratore
`679d8694`, ne dichiara **due**:

- `ItemNumber` → *Dynamically fill with AI*
- `UserEmail` → *Custom value* `User.PrincipalName`

**`CompanyId` non e' mai stato aggiunto alla registrazione.** Siccome nel
trigger non e' obbligatorio, il flusso parte lo stesso, non trova la societa' e
restituisce la sentinella.

## La prova

Run del 10/12 alle 22:32:53, **Succeeded**, 31 secondi. Input ricevuti:

```
ItemNumber  MA101001.0001
UserEmail   C_110910@rina.org
```

Nessun `CompanyId`. Le altre due run della serata sono identiche.

Combacia con quello che l'agente scrive all'utente — *"the legal entity was not
passed to the purchase-history lookup"* — e con il fatto che **nomina RSSE nel
testo** della risposta: la societa' la conosce, semplicemente non ha un campo in
cui metterla.

## Perche' non era saltato fuori prima

Il flusso **riesce**. Nelle liste di run appare sempre `Succeeded`, quindi tutte
le verifiche fatte guardando lo stato delle run hanno sempre dato esito buono.
Il difetto e' visibile solo aprendo gli input di una singola run, oppure
leggendo la risposta all'utente.

## Le tre strade per correggerlo

1. **`CompanyId` riempito da una variabile di sessione.** E' la soluzione
   giusta nel merito: la societa' sarebbe quella in cui l'utente sta davvero
   lavorando. Resta da confermare che Copilot Studio esponga la societa' della
   sessione F&O come variabile: i topic `AppCopilot.PageContext` e
   `AppCopilot.FeatureContext` portano contesto, ma non ho verificato che fra
   quel contesto ci sia la societa'.
2. **`CompanyId` riempito dall'AI.** Sconsigliata: rimette una decisione in
   mano al modello, cioe' esattamente la fonte di varianza che il piano
   `20261210_piano_determinismo.md` vuole togliere.
3. **La societa' ricavata dentro il flusso** a partire da `UserEmail`, come
   gia' documentato in `20261129_flusso_puo_ricavare_societa.md`. E'
   deterministica e non dipende dall'agente, ma da' la societa' **predefinita
   dell'utente**, non quella della sessione: sbagliata per chi lavora su piu'
   societa'.

La 1 e' corretta e forse non disponibile; la 3 e' disponibile e corretta solo
per utenti monosocieta'. Si possono combinare: societa' di sessione se c'e',
altrimenti quella predefinita, e la sentinella solo se mancano entrambe.

## Il censimento aggiornato degli strumenti

Letto nella stessa sessione (era una voce aperta della lista della spesa).
15 registrazioni: 13 flussi e 2 MCP.

| strumento | assegnato a | stato |
|---|---|---|
| MCP Dynamics 365 ERP RDA | RDA Creation Assistant | On |
| MCP Dynamics 365 ERP Procurement & MMD | RINA Procurement & MMD | **Off** |
| RINA - Check Vendor | RDA Creation Assistant | On |
| RINA - Check Vendor | orchestratore | On |
| RINA - Create RDA Draft | RDA Creation Assistant | Off |
| RINA - Get Category Accounts | orchestratore | On |
| RINA - Category Ledger Accounts | RINA Procurement & MMD | On |
| RINA - Get Item Accounting Types | orchestratore | On |
| RINA - Get Item Accounting Types | RDA Creation Assistant | On |
| RINA - Get Item Accounting Types | RINA Procurement & MMD | On |
| RINA - Item Purchase History | orchestratore | On |
| RINA - Search Items | orchestratore | On |
| RINA - Search Items | RDA Creation Assistant | On |
| RINA - Search Items | orchestratore | **Off** |
| RINA - Search Items | RINA Procurement & MMD | On |

Due cose da registrare:

- **`Search Items` e' attivo su tre agenti** piu' una quarta registrazione
  spenta, e **`Get Item Accounting Types` su tre**. E' la duplicazione del punto
  C2 del piano: quale registrazione venga scelta e' una variabile in piu'.
- **L'MCP Procurement & MMD e' Off.** La mia nota del 10/12 lo dava ancora
  acceso sul figlio: era sbagliata, va corretta. Il punto 1.6 della guida di
  rilascio si chiude cosi'.
