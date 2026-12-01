# Check Vendor — nuova descrizione del tool: ora chiede il codice conto

Data: 01/12/2026, 21:45-21:55
Ambiente: rina-uat-clm (UAT)
Agente: Copilot for finance and operations apps (sidecar F&O)
Bot id: 679d8694-1250-4780-946e-6db1c2109ae1
Tool id: 343aa6d6-6f06-42fd-bdae-bafc27578540

Backup della descrizione precedente:
`backup/20261201_check_vendor_descrizione_PRIMA.md`

## Cosa ho cambiato

Solo la **descrizione** del tool. Nessuna modifica al flusso, agli input,
all'abilitazione o alla destinazione (Available to resta
*Copilot for finance and operations apps*).

Prima (365 caratteri) diceva che il tool parte da un numero di conto fornitore
e che va usato quando l'utente chiede se un fornitore esiste o e' registrato.
Mancava la regola su cosa fare quando l'utente nomina il fornitore senza dare
il codice — ed e' li' che l'agente, invece di chiedere il codice, rispondeva
"non e' stato possibile verificare".

Dopo (753 caratteri), aggiunte tre frasi:

> The lookup works by vendor account number only and cannot search by vendor
> name. If the user names a vendor without giving its account number (for
> example Enel), do not run the tool and do not say the vendor could not be
> verified: ask the user for the vendor account number, in the F&O format such
> as SUP000000014, and run the tool as soon as you have it. Never invent an
> account number.

Salvato ("The tool was saved") e agente pubblicato: *"Your agent was published
at 9:51 PM on 12/1/2026"*. Pubblicato **senza** *Force newest version*, per non
interrompere eventuali conversazioni in corso.

## La prova, con l'utenza di Chiara (non amministratore, RSPA)

**1. Nome senza codice** — *"Verifica se il fornitore Enel e' gia' censito
nell'anagrafica fornitori"*, la stessa domanda che prima otteneva "non e' stato
possibile verificare":

> MMD | I need the F&O vendor account number for Enel (for example,
> SUP000000014) to verify whether it is registered in the vendor master.

**Il comportamento e' corretto**: chiede il codice invece di dichiarare un
esito negativo. Obiettivo raggiunto.

**2. Codice nella frase** — *"Verifica il fornitore con conto SUP000000014"*:
il tool parte, e fallisce con `FlowActionBadGateway`, cioe' il privilegio
mancante su `DirPersonUserEntity`. Previsto: finche' quel privilegio non c'e',
questo flusso non puo' concludere con un'utenza non amministrativa.

## Due cose che restano aperte, e non sono questa modifica

**La richiesta del codice e' arrivata in inglese**, su domanda italiana. E' il
difetto della lingua incostante gia' tracciato: la regola della lingua sta
nelle istruzioni dell'agente, non nella descrizione del tool, quindi non si
corregge qui. Da tenere presente che tutte le descrizioni dei tool sono in
inglese e questo puo' favorire la deriva.

**Il codice da solo, come risposta, non fa partire il tool.** Dopo la richiesta
del codice ho risposto `SUP000000014` e basta: nessuna esecuzione registrata
nella cronologia, e la risposta e' stata *"Con le verifiche operative
disponibili non e' stato possibile controllare..."*. Con la frase completa
("Verifica il fornitore con conto SUP000000014") invece parte. E' la mancata
invocazione al secondo turno gia' vista in passato
(`20261028_fix_mancata_invocazione.md`): l'agente chiede un dato e poi non
riusa la risposta per chiamare lo strumento. Va affrontata a parte, perche'
riguarda il comportamento dell'orchestratore e non il singolo tool — ma e'
fastidiosa proprio qui, visto che ora l'agente il codice lo chiede.

## Non fatto, di proposito

La ricerca del fornitore **per nome** non e' stata introdotta: richiede di
estendere il flusso con un filtro su `VendorOrganizationName`, cioe' sviluppo.
Da chiedere prima a Chiara se serve davvero.
