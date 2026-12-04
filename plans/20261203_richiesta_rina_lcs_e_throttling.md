# Richiesta a RINA — accesso LCS e record di throttling

Da mandare a mio nome. L'ho indirizzata a Emanuela perche' e' il contatto che
abbiamo gia' per l'ambiente, ma se LCS e' in mano a un'altra persona basta
cambiare il destinatario: il contenuto non cambia.

---

Ciao Emanuela,

ti scrivo per l'assistente Procurement & MMD in **UAT (rina-uat-clm)**. Siamo
fermi su un problema che non e' nostro e che non riesco a chiudere da solo.

**Il problema in due righe.** Ogni chiamata a F&O fatta da un flusso costa
decine di secondi, e **quanto costa cambia nell'arco della giornata**:
stamattina alle 10 il ritardo era tutto sulla prima chiamata di ogni
esecuzione, a mezzogiorno e mezzo era sparso su tre chiamate su cinque e il
flusso **e' fallito** in timeout. La stessa identica query, fatta a mano dal
browser sullo stesso ambiente, risponde in **274 millisecondi**. Non e' il
flusso, non sono i permessi, non e' la query: le ho escluse tutte una per
una, con le misure davanti, e fra l'esecuzione riuscita delle 11:56 e quella
fallita delle 12:46 **non abbiamo toccato niente**.

Mercoledi' 3 era peggio ancora: le chiamate non rispondevano affatto e
scadevano dopo due minuti. L'ambiente ha cambiato stato quattro volte in tre
giorni e so dire quando: e' la cosa che voglio chiedere a Microsoft.

Ho bisogno di due cose da voi.

**1. Accesso al progetto LCS dell'ambiente UAT.**

La prova che manca e' nel monitoraggio di LCS, sotto *Environment monitoring >
Activity > Raw logs > Requests throttled*: elenca le richieste che il sistema
ha effettivamente limitato, con data e ora, e le confronterei con le nostre
run. Sono entrato in LCS con l'utenza amministrativa che uso in F&O
(`C_110912`) e l'accesso funziona, ma non vedo nessun progetto: quell'utenza
non e' membro del vostro.

Mi basta la visibilita' in lettura sul progetto dell'UAT. Se preferite non
darmela, va benissimo anche che quel log lo guardiate voi: vi dico io la
finestra oraria esatta da cercare.

**2. Una conferma su un'impostazione che ho trovato in ambiente.**

In *Amministrazione sistema > Impostazioni > Mapping priorita' limitazione*
c'e' **un solo record**, ed e' incompleto: tipo di autenticazione
*Applicazione Microsoft Entra ID*, **ID client vuoto**, ID utente vuoto,
priorita' **Bassa** — che e' la soglia di limitazione piu' aggressiva delle
tre disponibili.

Non l'ho toccato: sono entrato in modifica solo per leggere i campi e sono
uscito senza salvare.

Le domande sono: quel record e' voluto? Sapete da quando c'e' e a cosa doveva
servire? Se non serve a niente, secondo me va tolto; se serve, andrebbe
completato con l'ID client a cui si riferisce. Non so dire se un ID client
vuoto sia inerte o valga come jolly su tutte le applicazioni — e nel secondo
caso ogni integrazione a token applicativo di quell'ambiente girerebbe a
priorita' Bassa.

**Se il log non spiega niente**, la strada successiva e' un ticket a
Microsoft, che pero' deve aprire chi ha il contratto di supporto. Il testo
l'ho gia' preparato, con tutte le misure dentro: te lo giro appena mi dici
che procediamo.

Una nota per chiarezza: **in produzione non chiedo e non tocco niente**,
finche' l'UAT non e' a posto.

Grazie,
Raffaele
