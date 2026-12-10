# Verifica del profilo RM018 (Mantese) — 02/12/2026

Fatta con utenza amministrativa su `rina-uat-clm`, **in sola lettura**: pagine
Utenti e Lavoratori, piu' tre interrogazioni OData. Nessuna modifica.

## Esito

| Cosa | Esito |
|---|---|
| Utenza attiva | Si (`Attivato: Si`, `SystemUsers.Enabled = true`) |
| Posta elettronica utenza | `RM018@RINA.ORG` |
| Societa' predefinita | `RSPA` |
| Record persona collegato | **Si** — `ROBERTO GIUSTO MANTESE` |
| Lavoratore collegato | **Si** — matricola `99506`, tipo Dipendente |
| Ruoli | **7**, nessuno amministrativo |

## La prova del collegamento persona-lavoratore

Il nome che coincide non basta, perche' potrebbero essere due record distinti.
La verifica e' stata fatta sul `PartyNumber`, interrogando le stesse entita'
che i flussi usano:

```
/data/PersonUsers?$filter=UserEmail eq 'RM018@RINA.ORG'
  -> UserId RM018, PartyNumber 000901877,
     PersonName ROBERTO GIUSTO MANTESE, ValidFrom 2026-09-24T14:22:19Z

/data/Workers?$filter=PersonnelNumber eq '99506'
  -> PartyNumber 000901877

/data/SystemUsers?$filter=UserID eq 'RM018'
  -> Company RSPA, Enabled true
```

Stesso `PartyNumber` su entrambi i lati: persona dell'utenza e lavoratore sono
lo stesso soggetto. Il `ValidFrom` del 24 settembre dice anche quando e' stato
creato il collegamento — **due giorni dopo** il controllo del 22/09 che lo
segnalava mancante. La segnalazione di allora e' quindi stata lavorata.

## I sette ruoli, riletti per intero

1. [RINew] IT Project Controller
2. [RInew] Gestione Pagamento Anticipato
3. [RINEW] Procurement
4. [RINew] Approvatore RdA
5. [RINew] Requestor e receiver base FO
6. [RINew] Requestor e receiver base WEB
7. Utente di sistema

Letti scorrendo la lista fino in fondo, per escludere che la prima lettura del
1/12 ne avesse mostrati solo una parte: sono esattamente questi, e nessuno e'
*Amministratore di sistema*. Resta quindi valido il confronto fatto allineando
l'utenza di test a questo profilo.

## Conseguenza

Al profilo di Mantese **manca soltanto il privilegio di lettura sulle entita'
dati**. Tutto il resto dei prerequisiti elencati il 22/09 (utenza attiva, email
uguale all'UPN, record persona con lavoratore, societa' predefinita) risulta
soddisfatto. Nel messaggio ai colleghi non va quindi aggiunto nessun allarme
sul record persona.
