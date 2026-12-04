# Perche' `Check Vendor` e `Item Purchase History` non vengono mai chiamati

04/12/2026, agente `RINA Procurement & MMD Assistant` in Copilot Studio,
ambiente `rina-uat-clm`. Seguito di `20261204_batteria_wave1_con_chiara.md`,
dove i due strumenti non sono partiti nemmeno una volta in dieci domande.

**Non ho modificato niente.** Questa e' solo una diagnosi.

## Quello che ho escluso guardando la configurazione

| Cosa | Esito |
|---|---|
| Strumento disabilitato | no: tutti e cinque i flussi sono **Enabled = On** |
| Errori o blocchi | no: colonne *Errors* e *Blocked* vuote per tutti |
| Trigger sbagliato | no: tutti **By agent** |
| Disponibilita' | no: tutti *Available to: RINA Procurement & MMD Assistant* |
| Input mal configurati | no: `Check Vendor` ha `VendorAccount` = *Dynamically fill with AI* e `UserEmail` = *Custom value* `User.PrincipalName`, come gli altri |
| Descrizione mancante o vaga | no: 365 caratteri, e dice esattamente *"Use it when the user asks whether a vendor exists, is registered or can be used for a purchase"* |
| Modifiche non pubblicate | no: l'agente e' pubblicato il 29/11 e `Search Items`, modificato **dopo** (30/11), funziona |

Lo strumento, insomma, e' a posto. Il problema e' a monte: l'orchestratore non
lo prende in considerazione.

## La causa: lo scope dell'agente non nomina mai questi due ambiti

Ho letto le istruzioni dell'agente per intero. Sono **7.824 caratteri su
8.000** disponibili.

Nelle sezioni che governano la scelta — `SCOPE`, `SOURCE SELECTION`, `F&O
OPERATIONAL DATA`, `ANSWER CONTENT` — le parole **fornitore / vendor** e
**storico acquisti / purchase history / ordine d'acquisto** non compaiono mai.

Quello che `IN_SCOPE` elenca:

> MMD codes, descriptions, classifications and mappings; Procurement
> categories; PR/RDA fields and MMD impacts on Purchase Requisitions;
> supported CAPEX/OPEX or accounting information; Procurement/MMD functional
> guidance; supported F&O information; item/product existence, release
> status, attributes or information; purchasing/material data; Legal
> Entity-specific verification; supported F&O data/status validation.

E quello che `SOURCE SELECTION` dice di usare le capability F&O per:

> current operational data such as **released items, item information,
> attributes and company-specific information**.

Gli esempi sono tutti articoli. Il fornitore come oggetto a se' non c'e'; lo
storico ordini nemmeno. Restano due formule generiche — "supported F&O
information" e "purchasing/material data" — su cui l'orchestratore
evidentemente non aggancia i due strumenti.

E c'e' la regola che chiude il cerchio:

> If verification cannot be completed, state that the requested information
> could not be verified.

E' **testualmente** la risposta che ho ricevuto alle domande 7 e 9: *"Non e'
possibile confermare dai dati disponibili…"*. L'agente non sta fallendo: sta
applicando la regola prevista per quando non ha una capability da usare.

Si spiega anche perche' riformulare la domanda non e' servito: non e' una
questione di parole della domanda, e' che l'ambito non e' dichiarato.

## Correzione: la domanda 10 non era un'allucinazione

Nel resoconto della batteria ho scritto che alla domanda su `Npinfo311`
l'agente aveva **inventato** il codice `MA101034.0001`. **E' sbagliato**, e me
ne sono accorto leggendo le istruzioni.

C'e' una sezione dedicata:

> **CRITICAL — LEGACY MMD.** A code in the old nomenclature is always resolved
> first from the knowledge files that map old to current MMD codes, never
> passed to item search as a keyword: the catalogue holds current codes only.
> Then search items on the current code.
>
> NEVER reveal a legacy identifier […] NEVER mention "legacy", "old code" or
> equivalents; NEVER explain why information was omitted.

Fra i tre file di knowledge c'e' infatti **`Old_new_only_RINA (1).xlsx`**, che
e' proprio la tabella vecchio -> nuovo.

Quindi l'agente ha fatto **esattamente quello che gli e' stato chiesto**:
tradotto `Npinfo311` nel codice corrente trovato nella knowledge, e risposto
su quello senza nominare il legacy. Il comportamento e' voluto.

Resta una cosa da verificare, ma e' un'altra domanda: **se la mappatura
`Npinfo311` -> `MA101034.0001` nel file sia corretta.** Il mio metro diceva
che `Npinfo311` e' "Ricambi IT". Va controllato nel foglio, non a memoria.

Mi correggo volentieri: la batteria ha quindi **zero allucinazioni**, non una.

## Cosa si puo' fare, e il vincolo che c'e'

La correzione naturale e' dichiarare i due ambiti nelle istruzioni: nominare
il fornitore e lo storico acquisti in `IN_SCOPE`, e citarli fra gli esempi di
`SOURCE SELECTION` accanto agli articoli.

Il vincolo e' lo spazio: **7.824 su 8.000 caratteri**, restano 176. Non bastano
per due ambiti scritti bene. Quindi o si taglia, o si riscrive piu' stretto.

Leggendo il testo, lo spazio c'e': alcune sezioni ripetono la stessa regola in
forme diverse — l'obbligo di rispondere sempre all'utente compare in `ROLE`,
in `MISSING INFORMATION` e di nuovo in `FINAL CHECK`; la lingua e' trattata in
`LANGUAGE` e ripresa in `FINAL CHECK`. Una ripulitura libererebbe
comodamente lo spazio necessario senza togliere nessuna regola.

Prima di toccare il prompt pero' serve la tua parola: e' il cuore del
comportamento dell'agente, e un backup del testo attuale va fatto comunque.

## Da segnalare, trovato per strada

- Il modello dell'agente e' **GPT Chat Latest (Oct 2026)**, e Copilot Studio
  avvisa che **si ritira il 23/12/2026**. Va cambiato entro quella data, ed e'
  una modifica che cambia il comportamento: meglio pianificarla, non subirla.
- Lo strumento **MCP Dynamics 365 ERP** e' presente ma **Off**. Non
  interferisce, ma e' bene sapere che c'e'.
