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

---

## 3. Rettifica a Chiara — l'attribuzione era sbagliata

**Errore mio, da correggere subito.** Avevo letto la colonna `Last modified` della pagina
`Tools` come se registrasse *quando l'interruttore è stato spostato*, e il nome accanto
all'MCP era quello di Chiara. Da lì ho concluso che l'MCP fosse stato riacceso di recente.

**Non regge.** Dopo i miei interventi di oggi la stessa colonna mostra, per le righe che ho
toccato, `Raffaele MORIGONI 50...` e `Raffaele MORIGONI 1 h...` — minuti e ore. Le altre
righe, mai toccate oggi, mostrano `1 ...` e prima `2 ...`: un formato diverso, cioè settimane
o mesi. **Le modifiche di Chiara e le mie precedenti erano vecchie di settimane.**

Conclusione: **nessuno ha cambiato nulla ieri notte.** L'MCP era acceso da tempo, e quello
che è saltato è semmai il mio intervento del 17/11, che evidentemente non è stato salvato o
pubblicato su questo agente come credevo. La causa dell'errore di Emanuela resta esattamente
la stessa, ma **l'attribuzione no**.

### Testo da mandare

Ciao Chiara,

hai ragione tu, e la correzione è mia: **non avevi toccato niente.**

Avevo letto la colonna "Last modified" della pagina degli strumenti come se registrasse
quando l'interruttore viene spostato. Non è così — o meglio, lo fa, ma quella voce era
vecchia di settimane e io l'ho letta come recente. Me ne sono accorto adesso: dopo le mie
modifiche di oggi la stessa colonna mostra "50 minuti" e "1 ora", mentre le righe non toccate
mostrano un formato diverso, a settimane. Quindi l'MCP era acceso da tempo, non da ieri.

**Quello che è saltato semmai è il mio intervento del 17/11**: credevo di aver disattivato
l'MCP e invece evidentemente non è stato salvato o pubblicato. È un mio errore di verifica,
non una tua modifica.

Resta vero tutto il resto: l'MCP acceso e non connesso era la causa dell'errore di Emanuela,
l'ho disattivato, ho riacceso `Search Items` e ho ripubblicato. Ora funziona.

Scusa per il falso allarme — e la domanda di fondo resta, ma senza il sottinteso: MCP o
flussi? Tenerli entrambi mezzi attivi è quello che ci ha portato qui.

Raffaele
