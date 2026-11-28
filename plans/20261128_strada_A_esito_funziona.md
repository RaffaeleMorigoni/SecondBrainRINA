# Strada A — provata, **funziona**: da F&O l'agente chiede le credenziali dell'utente

28/11/2026, pomeriggio. Seguito di `20261128_piano_farlo_funzionare_da_fo.md`.

## Backup fatto prima di toccare

`backup/20261128_pre_tool_sidecar/dynamics365foprocurementexpert_1_0_0_5.zip` — export
Unmanaged della soluzione, 1,4 MB.

Stato dei tool dell'agente **`Copilot for finance and operations apps`**
(bot `679d8694-1250-4780-946e-6db1c2109ae1`) **prima** della modifica, per poter tornare
indietro:

| Tool | Tipo | Available to | Enabled |
|---|---|---|---|
| MCP Dynamic… | MCP | RDA Creation | On |
| MCP Dynamic… | MCP | RINA Procurement | Off |
| RINA - Check … | Flow | RDA Creation | On |
| RINA - Create… | Flow | RDA Creation | Off |
| RINA - Categ… | Flow | RINA Procurement | On |
| RINA - Get Ite… | Flow | RDA Creation | On |
| RINA - Get Ite… | Flow | RINA Procurement | On |
| **RINA - Search Items** | Flow | **Copilot for f&o apps** | **Off** |

L'agente è parte di una soluzione managed: *"You can add new tools, but you can't modify
existing tools (unless it's allowed by the publisher)."* Aggiungere e accendere è permesso.

## La scoperta

Il tool **`RINA - Search Items` collegato a `Copilot for finance and operations apps`
esisteva già**, configurato in modo corretto e **spento**. Modificato da me un mese fa:
evidentemente un tentativo lasciato a metà e poi dimenticato.

Com'era già configurato:

| Campo | Valore |
|---|---|
| Credentials to use | **End user credentials** |
| `Keywords` | Dynamically fill with AI |
| `UserEmail` | Custom value → `User.PrincipalName` |
| `CompanyId` | Custom value → `Global.PA_Copilot_ServerFo…` |

Cioè: **`CompanyId` preso dal contesto della sessione F&O**, non indovinato dal modello.
È la variabile documentata che nel nostro agente custom non esiste.

## Cosa ho fatto

1. Acceso il toggle del tool: **Disabled → Enabled**. Salvato.
2. Pubblicato l'agente `Copilot for finance and operations apps`.
   *"Your agent was published at 3:56 PM on 11/28/2026."*
3. Ricaricato F&O (società RSPA) e posta la solita domanda.

## L'esito

L'agente **non ha letto i dati**. Ha risposto così:

> **Prima devi connetterti.** A quel punto potrò trovare le informazioni per te.
> **Apri gestione connessione** per verificare **le tue credenziali**.
> Non appena la connessione è pronta, riprova la richiesta. [Riprova] [Annulla]

**Questa è la risposta che cercavamo da stamattina.** Fino a venti minuti fa, da F&O, il
flusso partiva in silenzio sulla mia connessione. Adesso si ferma e chiede le credenziali
**di chi sta parlando**. L'identità dell'utente finale entra in gioco dal pannello Copilot
di F&O.

Quindi la diagnosi era giusta e la cura è quella: **il tool deve stare dentro l'agente del
sidecar**, non in un agente custom invocato da fuori.

## Dove siamo e cosa manca

- Fatto per **un solo flusso** (`RINA - Search Items`), come concordato.
- **Non ho completato la connessione**: aprire *gestione connessione* e autorizzare è una
  concessione di permessi sul connettore, e la decide Raffaele.
- Gli altri quattro flussi sono ancora agganciati al vecchio percorso. Vanno portati qui
  allo stesso modo, ognuno con `UserEmail` e `CompanyId` presi dal contesto.
- Da verificare dopo il consenso: che i dati tornino davvero, e che la società usata sia
  quella della sessione.
- Resta da decidere cosa fare dell'agente custom `RINA Procurement & MMD Assistant`: se i
  tool stanno nel sidecar, il suo ruolo cambia. Finché entrambi sono attivi il sidecar ha
  due strade per la stessa domanda e può scegliere quella vecchia.
