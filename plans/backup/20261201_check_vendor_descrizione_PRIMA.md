# Backup — descrizione del tool RINA - Check Vendor PRIMA della modifica

Data: 01/12/2026
Ambiente: rina-uat-clm (a485debc-a3ef-e411-8613-fcec887d964f)
Agente: Copilot for finance and operations apps (sidecar F&O)
Bot id: 679d8694-1250-4780-946e-6db1c2109ae1
Tool id: 343aa6d6-6f06-42fd-bdae-bafc27578540
Stato: Enabled, Available to "Copilot for finance and operations apps"

## Descrizione attuale (365 caratteri)

```
Given a vendor account number, checks that vendor in Dynamics 365 F&O for the legal entity of the user who is chatting and returns its registration data, such as the organization name and whether it is active and usable. Use it when the user asks whether a vendor exists, is registered or can be used for a purchase. Read only: it never creates or changes anything.
```

## Nota

Questa e' diversa dalla versione presente nel backup della soluzione del 29/11
(`botcomponents/msdyn_fnocopilot.action.RINA-CheckVendor/data`), che recitava
"F&O vendor account code the user gave for the RDA or for one line, e.g.
SUP000000014. Never invent it." come descrizione dell'input e inquadrava il
tool come passo interno alla creazione della RdA. La versione live e' piu'
recente (tool modificato il 28/11) e apre il tool anche alla domanda diretta
"questo fornitore esiste / e' registrato".

## Per tornare indietro

Copilot Studio -> agente Copilot for finance and operations apps -> Tools ->
RINA - Check Vendor (Available to: Copilot for finance and operations apps) ->
Details -> Description: reincollare il blocco qui sopra -> Save -> Publish.
