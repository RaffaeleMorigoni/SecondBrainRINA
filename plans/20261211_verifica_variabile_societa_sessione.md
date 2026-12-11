# Verifica: la societa' di sessione e' disponibile come variabile

Data: 11/12/2026 — verifica in sola lettura su rina-uat-clm, utenza Raffaele MORIGONI.
Nessuna modifica salvata (vedi "Cosa ho toccato" in fondo).

## Esito: SI'

La societa' in cui l'utente sta lavorando in F&O e' disponibile come variabile globale
dell'agente, popolata automaticamente dal client F&O a ogni sessione Copilot:

    Global.PA_Copilot_ServerForm_UserContext.dataAreaId   (string)

Non va costruita, non va chiesta all'utente, non la deve dedurre il modello.

## Due prove indipendenti

### 1. Documentazione Microsoft
"Use application context with Copilot" (learn.microsoft.com, fin-ops-core/dev-itpro/copilot/
copilot-application-context) documenta tre variabili contestuali impostate automaticamente
per la sessione Copilot dell'utente:

- `Global.PA_Copilot_ServerForm_NavigationContext` (table) — voci di menu disponibili
- `Global.PA_Copilot_ServerForm_PageContext` (record) — pagina e record aperti
- `Global.PA_Copilot_ServerForm_UserContext` (record) — con `dataAreaId`, descritto come
  "The legal entity that the user is currently signed in to", e `userLanguageId`

Testuale: i valori "sono disponibili quando i plugin vengono creati ed estesi in
Microsoft Copilot Studio".

### 2. Selettore variabili dell'ambiente
Nel selettore "Choose a variable" dell'input dello strumento, scheda **Custom**, cercando
"UserContext" compaiono quattro proprieta' — una in piu' di quelle documentate:

| Variabile | Tipo |
|---|---|
| `Global.PA_Copilot_ServerForm_UserContext.dataAreaId` | string |
| `Global.PA_Copilot_ServerForm_UserContext.isSystemAdministrator` | boolean |
| `Global.PA_Copilot_ServerForm_UserContext.securityRoles` | table |
| `Global.PA_Copilot_ServerForm_UserContext.userLanguageId` | string |

Quindi non e' solo documentata: e' presente e selezionabile in questo ambiente, su questo
agente, per questo strumento.

## Conseguenze sul piano

**Sull'opzione 1 (societa' di sessione).** Era "corretta ma forse non disponibile".
Ora e' corretta e disponibile. Si passa `CompanyId` come *Custom value* legato a
`Global.PA_Copilot_ServerForm_UserContext.dataAreaId`, esattamente come `UserEmail` e' gia'
legato a `User.PrincipalName`. Nessuna decisione resta al modello.

Resta un limite noto: queste variabili sono popolate dal client F&O. Nello stesso agente
usato fuori da F&O (app Microsoft 365 Copilot) non ci sono. Per il nostro perimetro —
l'agente risponde nel pannello Copilot di F&O — non e' un problema, ma e' il motivo per cui
una ricaduta sulla societa' predefinita ricavata dal flusso (opzione 3) resta sensata come
rete di sicurezza, con la sentinella solo se mancano entrambe.

**Sull'opzione 2 (riempimento con l'AI).** Resta da scartare: non serve piu' a niente, visto
che il valore esatto e' disponibile come variabile.

**Sul difetto lingua.** `userLanguageId` e' disponibile con lo stesso meccanismo. E' la
lingua impostata nelle opzioni utente di F&O, non la lingua della domanda, quindi non e' la
soluzione completa; ma e' un ancoraggio deterministico che oggi non stiamo usando, mentre il
9 su 23 della baseline mostra che il modello la lingua se la sceglie da solo. Da valutare
nel punto B del piano determinismo.

**Sul test con utente non amministrativo.** `isSystemAdministrator` e `securityRoles` sono
disponibili come variabili: si puo' far dipendere il comportamento dal profilo senza
chiederlo, e soprattutto si puo' verificare cosa vede davvero un utente normale.

## Altre due cose viste stasera

**L'orchestratore e' una soluzione gestita.** Banner sulla scheda Tools:
"This agent is part of a managed solution. You can add new tools, but you can't modify
existing tools (unless it's allowed by the publisher)."
Nonostante questo, sullo strumento Item Purchase History il pulsante "+ Add input" e'
attivo, l'input `CompanyId` compare nell'elenco di quelli aggiungibili, e il pulsante Save
si e' abilitato dopo averlo aggiunto. Quindi l'editor consente l'operazione. Che il salvataggio
vada poi a buon fine su un oggetto gestito e' da verificare al momento della modifica vera:
e' il primo rischio da tenere d'occhio.

Nel selettore "Add input", `CompanyId` e' descritto cosi' (descrizione che arriva dal flusso):
"String; Legal entity (dataAreaId) of the F&O session the user is currently in. Filled
automatically by the agent, never ask the user."
La descrizione dice gia' cosa fare. Semplicemente non e' mai stato mappato.

**La pagina dello strumento si carica male.** Piu' volte stasera la sezione Inputs e'
rimasta vuota, e in un caso il campo Name si e' presentato vuoto con l'errore
"Add a display name" su uno strumento che un nome ce l'ha. La sezione si popola solo
arrivandoci navigando dall'elenco Tools, non aprendo l'URL diretto. Due implicazioni:
non fidarsi di una lettura fatta su URL diretto, e non salvare mai una pagina caricata a
meta' — si rischia di azzerare il nome dello strumento.

## Cosa ho toccato

Per leggere il selettore variabili ho aggiunto in pagina l'input `CompanyId` e l'ho messo su
"Custom value", senza scegliere alcuna variabile. **Non ho salvato.** Ho chiuso il selettore e
lasciato la pagina scartando le modifiche non salvate (il browser ha chiesto conferma e le ha
scartate). La registrazione dello strumento resta quella di prima: due input,
`ItemNumber` = Dynamically fill with AI, `UserEmail` = Custom value `User.PrincipalName`.
Questo e' anche il backup dello stato da ripristinare in caso di problemi.

Correlati: [20261211_causa_societa_storico_acquisti.md](20261211_causa_societa_storico_acquisti.md),
[20261210_piano_determinismo.md](20261210_piano_determinismo.md).
