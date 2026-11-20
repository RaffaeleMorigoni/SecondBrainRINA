# DLP: cosa ho potuto verificare da solo, e cosa no — 20/11/2026

Entrato nel **Power Platform admin center** con l'account `C_110912@rina.org`,
sezione *Security > Data and privacy > Data policies*.

## Primo fatto: posso leggere, non posso correggere

Sulle policy esistenti la barra offre **View Policy**. *Delete Policy* e' disattivato e non
c'e' un comando di modifica: **ho accesso in sola lettura.** Non posso quindi risolvere io il
blocco, nemmeno volendo.

## Secondo fatto: le policy nel tenant sono dodici

Fra queste, due sono di interesse:

| policy | ambito | creata da | modificata |
|---|---|---|---|
| **Policy di Default** | **tutti gli ambienti tranne 62** | Massimiliano SCOPESI | 11/11/2026 |
| **RINA-Testpolicy02** | 46 ambienti | Admin MSC02 | 11/11/2026 |

Entrambe toccate il **11/11/2026**, nove giorni prima che l'errore comparisse.

## Terzo fatto, ed e' quello che conta: il connettore Fin & Ops e' classificato in due modi diversi

Il connettore che l'agente usa per leggere Dynamics e' **Fin & Ops Apps (Dynamics 365)**.

| policy | gruppo in cui si trova |
|---|---|
| **Policy di Default** | **Business** *(«connettori per dati sensibili: non possono scambiare dati con connettori di altri gruppi»)* |
| **RINA-Testpolicy02** | **Non-business** (gruppo predefinito) |

In *Policy di Default* anche **Microsoft Dataverse** e' in Business, quindi fra quei due non
c'e' conflitto. In *RINA-Testpolicy02* il gruppo Business contiene **un solo connettore**,
*Power Platform for Admins V2*.

Il connettore risulta **Blockable: Yes**, classe **Premium**, *Endpoint configurable: No*.

## Quello che non riesco a vedere, e che serve per chiudere la diagnosi

Aprendo il passo **Environments** di una policy compare:

> *Environment(s) not owned by the logged in user will not be shown in this experience due to
> security reasons.*

**Quindi non posso sapere quali policy si applichino a `rina-uat-clm`.** E' esattamente il
dato che manca per dire se il blocco nasce dalla classificazione *Business* del connettore,
da una combinazione fra gruppi diversi, o da una terza policy che non vedo.

## Cosa chiedere, e a chi

Le policy rilevanti sono intestate a **Massimiliano SCOPESI** e a **Admin MSC02** — e Scopesi
e' la persona che ha risposto a Emanuela sul tema utenza. **E' lui che puo' chiudere
questo punto.**

Tre domande precise, da fare cosi':

1. **Quali policy DLP si applicano all'ambiente `rina-uat-clm`?** Io vedo le policy ma non
   gli ambienti, perche' non ne sono proprietario.
2. **E' voluto che `Fin & Ops Apps (Dynamics 365)` sia in Business nella Policy di Default e
   in Non-business nella RINA-Testpolicy02?** Se all'ambiente si applicano entrambe, e
   l'agente combina quel connettore con uno di un gruppo diverso, il blocco e' la conseguenza
   attesa, non un malfunzionamento.
3. **Che cosa e' cambiato l'11/11?** Entrambe le policy risultano modificate quel giorno.
   Non dico che sia la causa — dico che e' una coincidenza che vale la pena guardare, visto
   che fino a poco prima i test giravano.

## La parte che possiamo fare noi

Una strada che toglie del tutto la connessione per utente — e quindi il blocco — e' passare
i flussi a **Maker-provided credentials**. **Oggi non si puo'**, perche' finche' la societa'
della sessione non arriva al flusso tutti leggerebbero la mia societa' predefinita: si
smetterebbe di dare errore e si comincerebbe a dare risposte sbagliate a tutti.

**Ma e' alla nostra portata, in quest'ordine:** prima si chiude il difetto della societa'
(un intervento a monte, che recupera anche una ventina di secondi per ricerca), poi il
passaggio a *Maker-provided* diventa praticabile come soluzione ponte, in attesa che la
policy venga sistemata.

Resta il fatto che le letture avverrebbero a nome del mio account — quindi e' un ponte, non
la destinazione, e va detto per quello che e'.
