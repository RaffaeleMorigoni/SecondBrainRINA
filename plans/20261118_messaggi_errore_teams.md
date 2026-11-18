# Messaggi del 18/11 — errore Teams di Emanuela

Due testi distinti. A Emanuela serve sapere che può riprovare; a Chiara serve sapere che ho
cambiato una configurazione che aveva toccato lei.

---

## 1. A Emanuela (e per conoscenza a chi stava provando)

Ciao Emanuela,

ho guardato subito l'errore che hai ricevuto: **era di configurazione, non dell'agente**, e
l'ho corretto.

In breve: uno dei componenti collegati all'agente risultava attivo ma senza connessione
valida. Si metteva davanti a ogni domanda e cercava di aprire una connessione che le policy
di sicurezza dell'ambiente non consentono — da qui il messaggio che hai visto, che arrivava
prima ancora che l'agente provasse a cercare qualcosa. Per lo stesso motivo era inutile
riprovare: sarebbe successo di nuovo.

Ho disattivato quel componente, riattivato la ricerca articoli e ripubblicato l'agente. Ho
verificato prima di scriverti: alla stessa domanda l'agente ora risponde normalmente.

**Puoi riprovare quando vuoi.** Se ti ricapita un messaggio di errore, mandami pure il codice
e l'orario come hai fatto stavolta: con quelli si risale subito.

Una nota di contesto: questa è una cosa diversa dai punti che stiamo discutendo sul criterio
PS/SE e sul catalogo. Quelli restano come li abbiamo lasciati.

Grazie della segnalazione — è arrivata al momento giusto.

Raffaele

---

## 2. A Chiara

Ciao Chiara,

ti avviso subito perché **ho cambiato due impostazioni sull'agente Procurement & MMD**, e una
delle due l'avevi toccata tu.

Emanuela ha ricevuto in Teams un `DataLossPreventionViolation`. Sono andato a guardare e ho
trovato lo stato cambiato rispetto a ieri sera:

- **`MCP Dynamics 365 ERP`: On**, connessione *Not connected* — ultima modifica a tuo nome;
- **`RINA - Search Items`: Off**.

Ho riprodotto l'errore nel pannello di test: l'agente, prima di qualunque ricerca, apre la
richiesta *"Connettiti per continuare — Fin & Ops Apps (Dynamics 365) · Dynamics 365 ERP
MCP"*. Rifiutando, risponde `ConsentNotProvidedByUser`. Stessa forma dell'errore di Emanuela,
codice diverso: a me l'ambiente la connessione la propone, a lei il DLP non la consente
affatto.

Ho provato prima solo a riaccendere `Search Items`: **non è bastato**, la richiesta di
connessione usciva comunque. Il blocco è l'MCP acceso, che si mette davanti a tutto.

Quindi ho disattivato l'MCP, lasciato i cinque flussi attivi e ripubblicato, con *Force
newest version* per sbloccare chi era già in conversazione. Alla stessa domanda l'agente ora
risponde: `SE356004.0001 – Corsi formazione professionale`.

**Due domande, senza polemica — se c'era una ragione dietro, l'ho sovrascritta e preferisco
saperlo:**

1. la riaccensione dell'MCP era voluta? Se sì va risolto il DLP prima, perché per l'utente
   oggi l'unico effetto è il messaggio d'errore;
2. `Search Items` spento: idem, o è successo durante qualche altra operazione?

Si lega alla domanda che ti avevo già fatto sui quattro flussi scollegati del 07/10: a questo
punto credo abbia la stessa radice, cioè l'MCP introdotto come sostituto dei flussi. Se è
così, chiariamo quale delle due strade teniamo, perché averle entrambe attive mezze
funzionanti è il peggiore dei casi.

Il dettaglio con le prove è nel registro, se ti serve.

Raffaele
