# Difetto società — causa trovata

Requisito (dall'utente, 27/11): *«la società che andiamo a interrogare è sempre quella
dell'URL di F&O, cioè dove ho posto la domanda»*. È anche la motivazione con cui RINA ci
nega l'utenza tecnica: coni di visibilità.

Verifica del 27/11 sull'agente in UAT. **Nessuna modifica fatta**, solo lettura.

## La causa, in una riga

Nello strumento `RINA - Search Items`, scheda **Inputs**:

| Input | Fill using | Value |
|---|---|---|
| `Keywords` * | Dynamically fill with AI | — |
| `UserEmail` * | **Custom value** | `User.PrincipalName` |
| `CompanyId` | **Dynamically fill with AI** | *(nessuno)* |

`UserEmail` è legato a una variabile di sistema e funziona. `CompanyId` è lasciato al
modello, che deve dedurlo dalla conversazione. Non è nemmeno obbligatorio (manca
l'asterisco).

La descrizione del campo, scritta a mano, chiude il cerchio:

> Legal entity (dataAreaId) of the F&O session the user is currently signed in to. Filled
> automatically by the agent, never ask the user. **Leave empty to fall back to the user
> default company.**

Il modello non ha modo di conoscere la legal entity della sessione F&O: non è una
variabile, non è nel testo della domanda. Quindi applica **sempre** il fallback, e ogni
lettura finisce sulla società predefinita dell'utenza. È esattamente ciò che avevo
riprodotto: sessione su RSSE, interrogazione senza filtro società → 256 righe di RSPA.

Non è un difetto intermittente: **non può funzionare per costruzione**.

## Cose escluse lungo la strada

- Il topic `Agent Inputs` (trigger *Activity*) è **Off**, ma soprattutto è **vuoto**: solo
  il trigger, nessuna azione. Non popola nulla, acceso o spento che sia.
- Le variabili globali dell'agente sono **zero**. `GlobalLegalEntity`, citata nelle
  istruzioni come input ricevuto, **non esiste** da nessuna parte nell'agente.

## La correzione

La documentazione Microsoft («Use application context with Copilot», fin-ops-core) dice
che F&O popola da solo, per ogni sessione Copilot, una variabile globale:

**`Global.PA_Copilot_ServerForm_UserContext`** (tipo Record)

| proprietà | descrizione |
|---|---|
| `dataAreaId` | *«The legal entity that the user is currently signed in to»* |
| `userLanguageId` | la lingua scelta dall'utente in User options |

> *«The global variables are automatically set for the user's Copilot session. Therefore,
> the values are available when plugins are created and extended in Microsoft Copilot
> Studio.»*

Quindi la correzione è una riga, con la stessa forma che `UserEmail` ha già:

- `CompanyId`: da *Dynamically fill with AI* a **Custom value** =
  `Global.PA_Copilot_ServerForm_UserContext.dataAreaId`

Da valutare nello stesso intervento: `userLanguageId` copre anche la `UserLanguage` che le
istruzioni dicono di ricevere e che oggi, come `GlobalLegalEntity`, non esiste.

## La conseguenza che va detta a RINA

Quella variabile è popolata **dal Copilot di F&O**. In **Teams non esiste**: non c'è una
sessione F&O, quindi non c'è un `dataAreaId` da leggere.

Ne segue che il requisito posto dal business — la società dell'URL di F&O da cui si fa la
domanda — è soddisfacibile **solo per l'agente usato dentro F&O**. In Teams il cono di
visibilità per società non è ottenibile con questo meccanismo: o lo si chiede all'utente,
o si accetta che in Teams la visibilità sia diversa.

Questo spiega anche perché Mantese (che prova da F&O) e Emanuela (che prova da Teams)
possono vedere comportamenti diversi.

## Sequenza proposta

1. Export della soluzione come backup.
2. Cambiare `CompanyId` sul solo `Search Items`, verificare, poi estendere agli altri
   strumenti che accettano la società.
3. Provare da F&O, dove la variabile esiste.
4. Portare a RINA il punto su Teams: è una decisione loro, non nostra.
