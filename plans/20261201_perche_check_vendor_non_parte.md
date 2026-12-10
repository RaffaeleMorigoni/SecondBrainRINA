# Perche' Check Vendor non veniva invocato — 01/12/2026

Seguito della batteria di test con utenza non amministrativa. Nel test delle
18:30 l'agente aveva risposto *"Non e' stato possibile verificare se il
fornitore Enel e' gia' censito nell'anagrafica fornitori"* senza che la
cronologia registrasse alcuna esecuzione del flusso `RINA - Check Vendor`.

## La causa: il tool accetta un codice, non un nome

Ho letto la definizione del tool nel backup della soluzione del 29/11
(`botcomponents/msdyn_fnocopilot.action.RINA-CheckVendor/data`). La descrizione
dell'input e':

> F&O vendor account code the user gave for the RDA or for one line,
> e.g. SUP000000014. **Never invent it.**

E la descrizione del tool:

> Checks one **vendor account** in Dynamics 365 F&O, in the signed-in user's
> company, **before creating the RDA**. [...] Call it for every vendor account
> the user provides, **before showing the RDA summary**.

Due cose, quindi:

1. L'input e' il **codice conto fornitore**, e c'e' l'istruzione esplicita di
   non inventarlo. "Enel" e' un nome commerciale, non un codice: il modello non
   aveva niente da passare al tool e non l'ha chiamato. **Ha rispettato la
   descrizione.**
2. Il tool e' descritto come un passo **interno alla creazione della RdA**, non
   come una funzione a se' stante del tipo "dimmi se il fornitore X e' in
   anagrafica". La domanda che ho fatto non e' il caso d'uso descritto.

Il flusso conferma: l'azione `Lista_fornitore` filtra

```
dataAreaId eq '<societa'>' and VendorAccountNumber eq '<testo in maiuscolo>'
```

Solo `VendorAccountNumber`, corrispondenza esatta. Il nome
(`VendorOrganizationName`) e' tra i campi **restituiti**, non tra quelli
cercati. Anche se il modello avesse invocato il tool con "ENEL", avrebbe avuto
`VendorFound = false`: un falso negativo.

## La controprova

Stessa utenza (C_110910, ruoli di Mantese, societa' RSPA), stesso pannello
Copilot, ma con un codice al posto del nome:

> **Verifica il fornitore SUP000000014**

Il tool **e' partito subito**. La cronologia di `RINA - Check Vendor` registra
una nuova esecuzione del 1 dicembre alle 21:39, durata 21 secondi, Failed:

> Flow run failed. Action 'Lista_utente' failed: An error has occurred.
> User is not authorized to read view DirPersonUserEntity. Request denied.

Quindi il routing dell'agente funziona. Non era un problema di invocazione.

## Cosa resta da sistemare, e cosa no

**Non e' un difetto**: il fatto che il tool non venga chiamato quando l'utente
da' un nome invece di un codice. E' il comportamento prescritto.

**E' un difetto**: come l'agente lo comunica. Ha detto *"non e' stato possibile
verificare"*, che l'utente legge come "ho provato e non ci sono riuscito".
Avrebbe dovuto **chiedere il codice conto fornitore**, come fa in altri casi
(alla domanda generica sui tipi di contabilizzazione, infatti, chiede il codice
articolo). La correzione sta nella descrizione del tool o nelle istruzioni
dell'agente, non nel flusso.

**Da valutare con RINA**: se la ricerca del fornitore per nome serve davvero.
Un addetto acquisti ragiona per nome ("Enel"), non per `SUP000000014`. Se si
vuole supportarla, il flusso va esteso con un filtro su
`VendorOrganizationName` (contains), ed e' uno sviluppo, non una
configurazione. Da chiedere a Chiara prima di farlo.

## Effetto collaterale utile di questa prova

`Check Vendor` e' il **terzo** flusso dimostrato bloccato dal privilegio
mancante su `DirPersonUserEntity` / `PersonUsers`, dopo `Get Category Accounts`
e (su `EcoResProductV2Entity`) `Search Items`. Conferma sul campo quello che il
censimento diceva sulla carta: cinque flussi su sei cominciano risolvendo la
societa' dell'utente e cadono tutti nello stesso punto.
