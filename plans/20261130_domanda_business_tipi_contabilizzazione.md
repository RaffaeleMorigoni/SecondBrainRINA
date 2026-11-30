# Domanda al business — tipi di contabilizzazione e societa'

**Data:** 30/11/2026 · **Ambiente dei dati citati:** UAT · **Stato:** bozza da rivedere prima dell'invio

Riguarda la risposta che l'assistente Procurement & MMD da' quando gli si chiede
*"che tipi di contabilizzazione posso usare per questo articolo?"*.

---

## Testo pronto da inviare

> Ciao,
>
> lavorando sull'assistente Procurement & MMD e' emerso un punto sulla matrice delle
> contabilizzazioni per categoria merciologica, e prima di toccare qualcosa preferisco
> una conferma vostra.
>
> La matrice ha due tipi di righe: righe valide **per tutte le societa'** e righe
> **specifiche di una societa'**. Oggi l'assistente, quando risponde sui tipi di
> contabilizzazione ammessi per un articolo, legge **solo le righe valide per tutte le
> societa'** e ignora quelle specifiche.
>
> Nella maggioranza dei casi le due dicono la stessa cosa, quindi la risposta e' corretta
> comunque. Ma non sempre. Qualche esempio concreto, preso dai dati di UAT:
>
> - **MA101001** — per tutte le societa' e' previsto il solo tipo **I (Costo OPEX
>   indiretto)**; per **APPO** ne sono previsti tre: I, **D (Costo OPEX diretto)** e un
>   secondo I su un conto diverso. Oggi chi lavora in APPO si vede proporre solo il primo.
> - **SE354005** — per tutte le societa' sono previsti **I** e **R (Costo di
>   rappresentanza)**; per **PATR** solo **I**. Oggi chi lavora in PATR si vede proporre
>   anche R.
> - **PS651010** — per tutte le societa' e' previsto **D (diretto)**; per **PATR** lo
>   stesso conto e' classificato **I (indiretto)**. Oggi chi lavora in PATR si vede
>   proporre "diretto".
> - **EX201001** — i due conti intercompany sono invertiti fra la riga generale e quella
>   di PATR.
>
> C'e' poi un secondo caso. **Cinque categorie hanno solo la riga di una societa' e nessuna
> riga generale**: SE256001, SE354001, SE354002, SE354004, Npform110 — tutte e cinque solo
> per PATR. Per queste l'assistente oggi **non trova nulla** e risponde come se la
> categoria non fosse configurata, anche a un utente PATR per cui invece la
> configurazione esiste.
>
> Le domande sono tre:
>
> 1. Quando per una categoria esistono **sia** la riga generale **sia** quella della
>    societa' dell'utente, quale delle due deve valere? La nostra lettura e' che debba
>    vincere quella della societa', ma vogliamo la conferma.
> 2. Quando esiste **solo** la riga di un'altra societa' (i cinque casi sopra), cosa deve
>    rispondere l'assistente a chi lavora in una societa' diversa? "Nessuna
>    contabilizzazione prevista per la tua societa'" ci sembra piu' onesto del silenzio
>    attuale, ma anche qui decidete voi.
> 3. Le divergenze elencate sopra sono **volute** o sono disallineamenti della matrice da
>    sistemare? Lo chiediamo perche' se sono disallineamenti la priorita' cambia: si
>    correggono i dati, non l'assistente.
>
> Grazie,
> Raffaele

---

## Materiale di supporto (non da inviare, serve a noi)

### I numeri, su UAT

Matrice letta per intero: **633 righe su 333 categorie**.

| | |
|---|---|
| righe valide per tutte le societa' | 328 |
| righe specifiche PATR | 304 |
| righe specifiche APPO | 1 |
| categorie con la sola riga generale | 29 |
| categorie con riga generale + riga di societa' | 299 |
| categorie con la sola riga di societa' | 5 |

Confronto delle **300 coppie** riga generale ↔ riga di societa' sui campi che contano:
**292 identiche, 8 divergenti**, di cui 2 differiscono solo per maiuscole
(`Accrfees` / `AccrFees`) e sono quindi irrilevanti. **Le divergenze reali sono 4**, quelle
citate nel testo.

In UAT **non esistono righe per RSSE**: il caso morde oggi solo per PATR e APPO. E' un dato
di UAT, non di produzione.

### Decodifica dei tipi

| | |
|---|---|
| 1 | I - Costo OPEX indiretto |
| 2 | D - Costo OPEX diretto |
| 3 | I - Investimento CAPEX |
| 4 | L - Leasing |
| 5 | P - Costo Promozionale |
| 6 | R - Costo di rappresentanza |
| 7 | V - Beni destinati alla vendita |
| 8 | M - Nuovo Costo Ext |

### I quattro casi divergenti, per esteso

| Categoria | Riga generale | Riga di societa' |
|---|---|---|
| MA101001 | 1: 410002/Goods | **APPO** — 1: 410002/Goods · 2: 411305/LegalFees · 3: 110301/Goods |
| SE354005 | 1: 411405/OthPers · 6: 411543/Marketing | **PATR** — 1: 411405/OthPers |
| PS651010 | 2: 411519/External | **PATR** — 1: 411519/External |
| EX201001 | 1: 411600/IntcoGa · 2: 411601/IntcoProd | **PATR** — 1: 411601/IntcoGa · 2: 411600/IntcoProd |

### Le cinque categorie senza riga generale

| Categoria | Unica riga presente |
|---|---|
| SE256001 | PATR — 1: 411541/Meeting |
| SE354001 | PATR — 1: 411402/Travel · 2: 411103/External |
| SE354002 | PATR — 1: 411402/Travel · 2: 411103/External |
| SE354004 | PATR — 1: 411402/Travel · 2: 411103/External |
| Npform110 | PATR — 1: 411404/Training · 7: 411400/Training |

### Cosa comporta tecnicamente ciascuna risposta

- **Risposta 1 = "vince la societa'"** → va aggiunto `CompanyId` al trigger del flusso
  `RINA - Get Item Accounting Types` (oggi riceve il solo `ItemNumber`) e va riscritta la
  lettura della matrice con la **precedenza**: prima la riga di societa', poi la generale.
  Non basta un `or`, perche' l'azione chiede una riga sola e non e' garantito quale torni.
- **Risposta 1 = "vince la generale"** → nessuna modifica, si documenta il comportamento.
- **Risposta 2 = "dirlo esplicitamente"** → serve un messaggio dedicato, distinto da
  "categoria non configurata".
- **Risposta 3 = "sono disallineamenti"** → si correggono i dati e il punto 1 diventa meno
  urgente, ma resta da fare in vista del popolamento della matrice per le altre societa'.

Il dettaglio tecnico e' nell'Addendum 12 di `20261129_flusso_puo_ricavare_societa.md`.
