# Backup — registrazione strumento "RINA - Item Purchase History"

Stato rilevato **prima** della modifica del 11/12/2026, per poterlo ripristinare.

- Ambiente: `rina-uat-clm` (`a485debc-a3ef-e411-8613-fcec887d964f`)
- Agente: **Copilot for finance and operations apps** (orchestratore), `679d8694-1250-4780-946e-6db1c2109ae1`
- Strumento: `actions-adaptive/2bc3b123-64a9-4384-983e-6bfd809470d3/details`
- Flusso collegato: `RINA - Item Purchase History` (`25dfc123-bac1-f111-aaaf-7ced8d12eeda`)
- Ultima modifica prima di oggi: Raffaele MORIGONI, 12 giorni fa
- Agente pubblicato il 12/2/2026

## Details
- Name: `RINA - Item Purchase History` (28/64)
- Description: 706/1024 caratteri, inizia con
  "Returns the past purchase history of one item in the legal entity of the user who is
  chatting: the purchase order lines with quantity, price, amount, status and procurement
  category; the order headers with their vendor..."
- Available to: Copilot for finance and operations apps
- Enabled: **On**

## Inputs (lo stato da ripristinare)

| Input name | Fill using | Value |
|---|---|---|
| `ItemNumber` * | Dynamically fill with AI | — (Customize) |
| `UserEmail` * | Custom value | `User.PrincipalName` (string) |

Il terzo parametro del flusso, `CompanyId` (non obbligatorio), **non era mappato**.

## Completion
- After running: `Don't respond (default)`

## Per ripristinare
Rimuovere l'input `CompanyId` dalla registrazione, lasciando i due input sopra con esattamente
quelle modalita' di riempimento, e ripubblicare l'agente.

## Nota operativa sulla pagina
La pagina dello strumento si carica correttamente **solo con il pannello Test chiuso**.
Con il pannello Test aperto si ottiene una delle due mezze pagine:
- aprendo l'URL diretto: Details corretti ma sezione Inputs vuota;
- arrivando dall'elenco Tools: Inputs corretti ma campo **Name vuoto** con errore
  "Add a display name".
Salvare in quel secondo stato azzererebbe il nome dello strumento. Chiudere sempre il
pannello Test prima di aprire la pagina di uno strumento.
