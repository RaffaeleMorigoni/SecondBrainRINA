# Cosa fanno davvero i file di conoscenza dell'agente

Verifica fatta il 26/11 in Copilot Studio, agente `RINA Procurement & MMD Assistant`
(ambiente `rina-uat-clm`), schede **Knowledge** e **Overview**.
Risponde alla domanda rimasta aperta in `20261125_vista_master_data_fattibilita_e_rischi.md`:
«non sappiamo ancora cosa fa l'Excel». Adesso lo sappiamo.

## 1. Non c'è «un Excel»: ci sono tre fonti

| file | caricato da | quando |
|---|---|---|
| `Summary capex e opex 1.pdf` | Raffaele MORIGONI | ~1 mese fa |
| `Old_new_only_RINA (1).xlsx` | Chiara DAMBROSIO | ~3 mesi fa |
| `RINA_MD_Material_Codes_v1 (2).xlsx` | Chiara DAMBROSIO | ~3 mesi fa |

Tutte e tre in stato Ready, Usage *General*, disponibili all'agente.

## 2. La divisione dei ruoli è già scritta nelle istruzioni

Sezione **SOURCE SELECTION** delle istruzioni dell'agente:

> Use authoritative RINA knowledge for RINA procedures, mappings, classifications and
> functional information.
> Use F&O operational capabilities for current operational data such as released items,
> item information, attributes and company-specific information.
> **Do not query F&O when authoritative RINA knowledge already provides the requested
> mapping, classification or functional information.**

I file e Dynamics non sono due modi di fare la stessa cosa: sono **due fonti con compiti
diversi**, e la regola che le distingue è esplicita. La domanda del business («usare la
vista di Dynamics *invece* dell'Excel») presuppone una sostituibilità che nel disegno
dell'agente non esiste.

Anche la descrizione dell'agente lo dice: *«It uses available knowledge sources for
functional and mapping information and, when required, can verify operational data in
Dynamics 365 F&O through available tools»*.

## 3. Il motivo per cui i file non si possono togliere: i codici legacy

Sezione **CRITICAL — LEGACY MMD**, riportata quasi per intero perché è il punto:

> Legacy MMD identifiers are internal retrieval inputs only and must NEVER appear in
> user-facing responses.
> A code in the old nomenclature is always resolved first **from the knowledge files that
> map old to current MMD codes**, never passed to item search as a keyword: the catalogue
> holds current codes only. Then search items on the current code.
> In the final response: return only the verified current MMD code […]; NEVER reveal a
> legacy identifier […]; NEVER confirm its existence or its relationship with a current
> MMD; NEVER mention "legacy", "old code" or equivalents; NEVER explain why information
> was omitted.

Quindi `Old_new_only_RINA.xlsx` è la tabella di corrispondenza vecchio → nuovo, ed è
l'unica cosa che permette all'agente di:

1. capire una domanda posta con la vecchia codifica (caso d'uso centrale: la descrizione
   dell'agente cita *«mapping between legacy and NEW MMD codes»*);
2. rispettare un **requisito di riservatezza esplicito** — la vecchia nomenclatura non
   deve mai comparire nella risposta.

La vista Master Data di Dynamics **non contiene questa mappatura**. Non è una questione di
prestazioni o di sintassi di ricerca: il dato proprio non c'è. Togliere il file non
degrada la funzione, la elimina.

## 4. Il PDF copre CAPEX/OPEX, che in Dynamics non c'è

Le istruzioni prevedono fra le richieste in perimetro *«supported CAPEX/OPEX or accounting
information»*, con la cautela:

> CAPEX/OPEX advice is an operational summary, not AFC policy: say so and send doubtful
> cases to Finance.

Questa informazione viene dal PDF. Nessuna vista Master Data la sostituisce.

## 5. Dynamics è già la fonte per esistenza, rilascio e visibilità

Sezione **ANSWER CONTENT**:

> An item search is answered as two sections: items released in the user's company, then
> items in Dynamics to be requested.

È esattamente la proposta che avevo formulato come «alternativa»: in realtà è già il
disegno in esercizio. Il business sta chiedendo una cosa che per metà è già fatta.

## 6. Un vincolo pratico: le istruzioni sono quasi sature

Il contatore segna **7.824 di 8.000 caratteri**. Restano 176 caratteri. Qualunque regola
nuova (p.es. il comportamento da tenere se la vista sostituisce i file) impone di
riscriverne e accorciarne altre, con il rischio di toccare le sezioni delicate su legal
entity e legacy. Non è un dettaglio di stesura: è lavoro di rifattorizzazione su un prompt
già fitto, da riprovare per intero.

## 7. Il punto che resta da chiarire con RINA

Le istruzioni affermano che *«the catalogue holds current codes only»*. Nelle mie letture
di `ReleasedProductsV2` ho però trovato voci come `Npassi234 Medical check-up` e
`Npasso111 Mandatory membership`, che non seguono il formato corrente `MA101021.0001`.

O quelle voci sono residui da ripulire, o la premessa su cui poggia la regola legacy è
falsa. Va verificato: se il catalogo contiene anche nomenclatura vecchia, dare all'utente
la navigazione diretta della vista **espone proprio quello che la regola vieta di
mostrare**.

## Conseguenza per la risposta al business

Cade la domanda «a cosa serve l'Excel»: la risposta ce l'abbiamo. Al suo posto va detto
che le due fonti hanno compiti distinti, che sostituire i file significa perdere
mappatura legacy e CAPEX/OPEX, e che la parte Dynamics della richiesta è già in esercizio.
Resta aperta una sola domanda di merito: cosa intendono per «navigare la vista» —
l'agente che la interroga (già così) o l'utente che ci accede di persona in Dynamics
(tutt'altro tema, e con il problema legacy di cui al punto 7).
