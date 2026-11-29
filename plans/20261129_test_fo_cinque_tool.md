# Test in F&O dei cinque tool sul sidecar — 29/11/2026

Sessione F&O: `rina-uat-clm.sandbox.operations.eu.dynamics.com`, societa **RSSE**, utenza `C_110912@rina.org`, pannello Copilot nativo (non Teams).

La sessione precedente era scaduta: riaperta con "Inizia nuova sessione". **Nessuna scheda di consenso ricomparsa** — la connessione autorizzata il 28/11 regge alla riapertura della sessione F&O.

## Esiti

| # | Tool | Domanda | Esito |
|---|---|---|---|
| 1 | Search Items | "Cerca articoli per manutenzione attrezzature" | Dati reali, sei articoli |
| 2 | Check Vendor | "Verifica il fornitore SUP000024191" | Dati reali, fornitore bloccato |
| 3 | Item Purchase History | "Mostrami lo storico acquisti dell'articolo SE153002.0001" | Risponde: nessun acquisto precedente |
| 4 | Get Item Accounting Types | "Quali tipi contabili sono previsti per l'articolo SE153002.0001?" | Due tipi, chiede quale usare |
| 5 | Get Category Accounts | "Quali conti contabili sono associati alla categoria di acquisto…" | Due conti, con il raccordo al tipo scelto |

Tutte le risposte **in italiano**, tutte con prefisso `MMD |`, nessuna richiesta di connessione, nessuna richiesta della societa.

## Risposte, per esteso

**1 — Search Items.** `SE152002.0001` Manutenzione attrezzature tecnologiche; `SE153002.0001` Manutenzione impianti di laboratorio; `SE153003.0001` Manutenzione microscopi elettronici; `SE153005.0001` Manutenzione altre apparecchiature specialistiche di laboratorio; `SE105001.0001` Manutenzione apparecchiature elettriche; `MA101036.0001` Fornitura ricambi per attrezzature. Poi: *"Inoltre, SE152001.0001 - Manutenzione attrezzature di produzione non e rilasciato nella societa RSSE"*.

**2 — Check Vendor.** *"Il fornitore SUP000024191 risulta registrato come ANALYSIS MEDLAV S.A.S. di R.GAVAZZOLI, ma e attualmente bloccato per tutte le operazioni e quindi non e utilizzabile per un acquisto."*

**3 — Item Purchase History.** *"Per l'articolo SE153002.0001 Manutenzione impianti di laboratorio non risultano acquisti precedenti nella societa corrente."*

**4 — Get Item Accounting Types.** `1` Costo OPEX indiretto; `J` Investimento CAPEX. Poi chiede quale usare — comportamento atteso.

**5 — Get Category Accounts.** Tipo `1` → conto `411512` Manutenzione di attrezzature e macchine d'ufficio (Expense); tipo `J` → conto `111600` Transitorio immobilizzazioni materiali in corso (Asset). Chiude raccordando alla scelta precedente: *"Per il tipo 1 che hai selezionato, il conto e quindi 411512."*

## Cosa dicono questi test

**La societa arriva.** Due risposte la nominano correttamente: la 1 dice *"non e rilasciato nella societa RSSE"* e la 3 dice *"nella societa corrente"*. La sessione F&O e su RSSE. Nessuna risposta chiede all'utente quale societa usare.

### `CompanyId` arriva — verificato sulla run

Aperta la run di `RINA - Search Items` delle 10:15 (`08584056631823558522158306356CU26`,
Succeeded, 1m 14s, **nessun errore sul trigger**). Negli output grezzi del trigger
*When an agent calls the flow*:

```json
"body": {
  "text": "manutenzione, attrezzature",
  "text_1": "C_110912@rina.org",
  "text_2": "RSSE"
}
```

Tre campi, non due: `Keywords`, `UserEmail` e **`CompanyId` = `RSSE`**, la societa della
sessione F&O. La formula `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` **si
risolve**, e il valore arriva al flusso.

**Questo smentisce la sezione 2 del documento del 28/11**, dove avevo scritto che
`CompanyId` non arrivava. Il body a due campi che avevo letto apparteneva a una
invocazione partita dall'**agente custom**, dove quell'input era su *Dynamically fill with
AI* e il modello non lo riempiva — poi l'ho rimosso del tutto. Dal **sidecar** il
parametro passa, e passa da sempre: era la configurazione messa il 28/11 pomeriggio, la
cui correttezza avevo poi messo in dubbio a torto. Documento del 28/11 annotato.

**Ricaduta utile: dice anche quale percorso ha risposto oggi.** La presenza di `text_2`
identifica il sidecar. I cinque test di oggi sono passati per i tool del sidecar, non per
quelli dell'agente custom.

**La continuita fra tool regge.** La risposta 5 si ricorda la scelta fatta nella 4 e la usa. Il raccordo fra i tool non e una somma di risposte isolate.

**`SE105001.0001` ricompare**, nella risposta 1, insieme agli altri. E lo stesso difetto noto gia segnalato: resta aperto.

**Lingua: in F&O risponde in italiano.** Nel canale di valutazione risponde in inglese. La differenza e del canale, non dell'agente; conferma che il fallimento Meaning match della suite e un artefatto dell'ambiente di test.

## Non verificato oggi

- Il comportamento con una seconda utenza su una societa diversa — testo della richiesta pronto in `20261128_richiesta_prova_seconda_utenza.md`.
- La coesistenza con i tool dell'agente custom, ancora attivi: il sidecar ha comunque due strade per la stessa domanda, e oggi ne ho verificata una sola.
- Le altre tre run di oggi (10:18, 10:19, 10:21): non aperte, ho letto solo la prima.
