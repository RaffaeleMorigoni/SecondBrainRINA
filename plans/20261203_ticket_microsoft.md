# Testo del ticket Microsoft — bozza, aggiornata il 04/12/2026 pomeriggio

Scritto in inglese perche' il supporto Microsoft lavora in inglese. Lo apre
chi ha il contratto di supporto (RINA), non noi.

> **Cosa e' cambiato, due volte in un giorno.** La prima stesura (03/12)
> diceva che **ogni** chiamata OData costa 26-49 secondi. La seconda (04/12
> mattina) correggeva: **solo la prima chiamata** di ogni esecuzione paga
> 20-26 secondi, le successive chiudono sotto i cinque. Le misure delle
> **12:46 del 4 dicembre** smentiscono anche questa: nella stessa corsa, le
> chiamate intermedie sono costate **33 e 40 secondi**, e l'esecuzione e'
> **fallita** in 504 Gateway Timeout.
>
> Non riscrivo piu' il ticket intorno a una regola: **la regola non c'e'**.
> Il ticket ora chiede conto della cosa che resta vera in tutte e tre le
> misure — ogni chiamata OData puo' costare decine di secondi, in modo
> variabile nell'arco della giornata, mentre la stessa query dal browser
> risponde in meno di un secondo. La variabilita' **e' essa stessa il
> sintomo**, e vale la pena presentarla cosi'.
>
> **Aggiunta delle 13:26.** Un'ora dopo cade anche il flusso piu' leggero
> dell'insieme, che stamattina rispondeva in 52 secondi, e per la prima
> volta l'errore arriva all'utente finale con un codice citabile:
> `FlowActionTimedOut`. Prima il client restava in attesa a tempo
> indefinito, senza dire niente.
>
> **Aggiunta delle 18:30, e correzione.** Nel pomeriggio l'ambiente **si era
> ripreso**: fra le 18:09 e le 18:23 nove domande di fila hanno risposto in
> 50-90 secondi. Alla decima il client e' rimasto appeso 17 minuti. Avevo
> scritto che era caduto il flusso `Item Purchase History`: **non e' vero**.
> La cronologia delle esecuzioni mostra che per quella domanda **il flusso non
> e' mai partito** — l'ultima esecuzione e' delle 18:23, con l'articolo della
> domanda precedente, riuscita in 2 secondi. Il blocco sta nello strato
> dell'agente, non nelle chiamate OData, e **in questo ticket non ci va**.
> Qui resta solo il recupero del pomeriggio, che e' un dato vero e utile.

**Dati da mettere nel modulo, prima del testo**

| Campo | Valore |
|---|---|
| Product | Dynamics 365 Finance and Operations |
| Environment | `rina-uat-clm` (Sandbox / UAT) |
| Environment URL | `https://rina-uat-clm.sandbox.operations.eu.dynamics.com` |
| Environment ID | `a485debc-a3ef-e411-8613-fcec887d964f` |
| Tenant ID | `76e3e3ff-fce0-45ec-a946-bc44d69a9b7e` |
| Problem type | Integration / OData |
| Severity | **B** — le esecuzioni falliscono o restano appese, in finestre che si aprono e si chiudono nell'arco della stessa giornata. Era C la mattina del 04/12, quando rispondevano con un ritardo fisso |

---

## Title

OData calls from Power Automate against this environment take tens of
seconds each, with latency that shifts from hour to hour and now causes runs
to fail with 504 Gateway Timeout, while the same queries answer in under one
second from an interactive browser session

## Description

**Summary**

Power Automate flows calling this finance and operations environment over
OData pay tens of seconds per call. **How that cost is distributed changes
through the day**, and we can measure the changes:

- on 12/2 before 12:49 PM, whole runs completed in **691 ms to 6 seconds**;
- on 12/3, calls received **no response at all** and hit the 2-minute limit;
- on 12/4 at 10:14-10:34 AM, the cost was concentrated on the **first call
  of each run** — 20 to 26 seconds — and later calls returned in under 5;
- on 12/4 at **12:46 PM**, that no longer held: in one run the first call
  cost 21 seconds and two **later** calls cost 33 and 40 seconds. The run
  **failed** at 1m58s with 504 Gateway Timeout;
- on 12/4 at **1:26 PM**, the shortest flow in the set failed too. The same
  flow had answered in 52 seconds that morning. The agent that calls it now
  surfaces `FlowActionTimedOut` to the end user;
- on 12/4 between **6:09 and 6:23 PM**, the environment was healthy again on
  its own: nine consecutive agent questions in one session, each answered in
  50 to 90 seconds, with no change on our side.

Issued from an interactive browser session against the same environment and
the same entities, those same queries return in **under one second**.

Nothing was changed by us — in the flows, the connections or the environment
configuration — in any of these windows. The flows that ran at 12:46 PM are
byte-for-byte the ones that ran at 10:34 AM.

**The measurement that matters: the same flow, two hours apart**

`Item Purchase History`, one manual run each time, same input, same company,
same connection. The run at 10:34 AM succeeded; the one at 12:46 PM failed.

| Action (OData read) | 10:34 AM | 12:46 PM |
|---|---|---|
| `Lista utente` — first call of the run, `PersonUsers $top=1` | 26 s | 21 s |
| `Lista societa` | 0.2 s | 0.4 s |
| `Lista righe ordine` | 6 s | **33 s** |
| `Lista testate` | 6 s | **40 s** |
| `Lista fornitori` — `VendorsV2 $top=100` | 29 s | 23 s |
| **Whole run** | **68 s, Succeeded** | **1m58s, Failed** |

The non-OData actions in between (`Componi ordini`, `Componi fornitori`,
`Testo righe`) each took 0 seconds in both runs. All the time is in the
calls.

**Exact error on the 12:46 PM run**

> Flow run failed. Action 'Rispondi_all_agente' failed: The execution of
> template action 'Rispondi_all_agente' is failed: the client application
> timed out waiting for a response from service. This means that workflow
> took longer to respond than the alloted timeout value. The connection
> maintained between the client application and service will be closed and
> client application will get an HTTP status code 504 Gateway Timeout.

Run ID `08584052221195228080106781313CU31`.

**Exact error surfaced to the end user at 1:26 PM, from the shortest flow**

An hour later the degradation reached the cheapest flow in the set, which had
answered in 52 seconds that same morning. The agent calling it returned this
to the user in the client:

> Sorry, the bot can't talk for a while. Please try again later.
> Error code: FlowActionTimedOut.
> Conversation ID: E1tYwKfqA9dGXeJCLMIUn5-eu.
> Time (UTC): 12/4/2026 12:26:06 PM.

All other times in this ticket are local (CET, UTC+1), so the 12:26:06 PM UTC
stamp above is 1:26 PM in the tables.

This is the first time the failure reached the end user with an error code at
all: on 12/3 and at 12:46 PM the client simply waited indefinitely.

**The environment recovered by itself the same afternoon**

By the late afternoon the degradation had cleared with no action on our side.
Between **6:09 and 6:23 PM** we put nine questions to the agent in a single
session, one after another; every one was answered, in **50 to 90 seconds**
each — still slow, but well inside the limit.

One detail from that window is worth recording. At 6:21 PM a call to
`Item Purchase History` took **33 seconds**; the orchestrator called the same
flow again at 6:23 PM with the **same item number and the same user**, and
that second call returned in **2 seconds**. Same flow, same input, same
connection, two minutes apart, a 16x difference. That is the variability of
this environment in its clearest form, and it is visible inside a single
conversation.

So the environment is not only degrading: it also recovers unprompted, within
hours. Any explanation has to account for both directions.

**The morning measurement, for completeness**

Taken on 12/4/2026 between 10:14 and 10:34 AM, from the run history of five
different flows, one manual run each. At that hour the cost really was paid
once per run, by whichever call went first.

| Flow | First call | Later calls in the same run |
|---|---|---|
| Get Category Accounts | `PersonUsers` — **23 s** | 0.9 s, 4 s, 7 s, 0.5 s, 0.8 s, 3 s |
| Check Vendor | `PersonUsers` — **24 s** | 0.4 s, 5 s |
| Get Item Accounting Types | `ProductCategoryAssignments` — **20 s** | 0.7 s, 0.2 s |
| Item Purchase History | `PersonUsers` — **26 s** | 0.2 s, 6 s, 6 s, 29 s |

Two things follow, and both still hold after 12:46 PM:

1. **It is not the entity.** In *Get Item Accounting Types* the first call is
   not `PersonUsers` at all, and it cost the same 20 seconds.
2. **It is not the query.** `PersonUsers` with `$top=1` is the cheapest read
   in the whole set, and it cost 21-26 seconds in every run of the day.

What does **not** hold is the inference we drew from it this morning — that
the penalty is paid once, at first contact. At 12:46 PM it was paid three
times in one run.

**The same queries from an interactive browser session**

Signed in as a user of the same environment, against the same entities:

| Request | Time | Result |
|---|---|---|
| `ProductsV2?$filter=ProductNumber eq 'MA101036.0001'&$top=40&$select=ProductNumber` | **274 ms** | 200, 1 row |
| `CompanyInfoCDREntities?$top=1` | **1,177 ms** | 200, 1 row |
| the same ProductsV2 query, **10 concurrent calls** | last one at 1,484 ms | **10 x 200**, no 429, no `Retry-After` on any of them |

**How the environment got here**

Five distinct states in three days, all datable.

| When | What was measured | Result |
|---|---|---|
| **12/2/2026, 12:46-12:49 PM** | one flow, **30 consecutive runs**, all Succeeded | **691 ms to 6 s** per whole run |
| **12/2/2026, 3:05-3:25 PM** | full read-only test battery, 10 correct answers out of 10 | whole runs **21 s to 1m 22s** |
| **12/3/2026, morning** | single OData reads inside the flows | **~21 s each**; flows exceed the 2-minute limit |
| **12/3/2026, 5:12 PM** | direct HTTP test, real query | succeeded **after 7m 0s and 3 retries** |
| **12/3/2026, 5:19 PM** | direct HTTP test, **single row** | still pending at **11m 46s** |
| **12/3/2026, 6:0x PM** | the same queries **from a browser** | **274 ms** and **1,177 ms** |
| **12/4/2026, 10:14-10:34 AM** | five flows, one run each | all Succeeded; **first call 20-26 s**, later calls under 5 s |
| **12/4/2026, 11:51 and 11:56 AM** | the same flow, two runs | Succeeded in **48 s** and **25 s** |
| **12/4/2026, 12:46 PM** | the same flow again | **Failed at 1m58s**, 504; later calls at **33 s** and **40 s** |
| **12/4/2026, 1:26 PM** | the **shortest** flow of the set, 52 s that morning | **Failed**; `FlowActionTimedOut` surfaced to the end user |
| **12/4/2026, 6:09-6:23 PM** | nine consecutive agent questions, one session | all **answered**, 50-90 s each — the environment had recovered on its own |
| **12/4/2026, 6:21 and 6:23 PM** | the same flow, same input, two minutes apart | **33 s**, then **2 s** |

So: a first degradation between **12:49 PM and 3:05 PM on 12/2**, a partial
recovery overnight into 12/4, a **second degradation between 11:56 AM and
12:46 PM on 12/4** — a window of fifty minutes in which the same flow went
from 25 seconds to failing — a **third within the next forty minutes**, after
which even the cheapest flow of the set no longer completed, a **recovery by
6:09 PM**, again with nothing changed by us.

Six distinct states in three days, and the transitions run in **both**
directions. Within the healthy 6:09-6:23 PM window the same flow still varied
by a factor of 16 between two calls two minutes apart, so the instability is
present even when runs succeed.

**Exact error returned on 12/3, when requests went unanswered**

> BadRequest — Http request failed: the server did not respond within the
> timeout limit. Please see logic app limits at
> https://aka.ms/logic-apps-limits-and-config#http-limits

Retry entry: Duration **2 minutes** — Start 12/3/2026 5:12:31 PM — End
12/3/2026 5:14:31 PM — Status BadRequest — Client request ID
`b0d53109-648a-4ba3-81f2-9b2a6194939d`.

**The time is not spent retrieving data**

On 12/2/2026, before the required read privileges were granted, four OData
calls were rejected with **403 Forbidden**. A 403 executes no query and reads
no data, so it should return in milliseconds.

| Run | Outcome | Duration |
|---|---|---|
| 11:57 AM, four parallel calls | all **403 Forbidden** | **28 to 38 s each** |
| 11:57 AM, one of them | **403 Forbidden** | **1 minute 28 seconds** |

An authorization refusal taking 88 seconds to come back establishes that the
latency is not in query execution or data volume. It is in reaching the
service at all.

**What we have already ruled out, with evidence**

1. **Permissions** — the delay is identical when the flow runs under a system
   administrator account.
2. **The query** — every variant answers in under 2.4 seconds when sent
   directly; and within Power Automate the *cheapest* query in the set pays
   tens of seconds.
3. **The connector** — on 12/3 the failure was byte-for-byte the same over
   plain HTTP (`HTTP with Microsoft Entra ID (preauthorized)`), so it is not
   specific to the Dynamics 365 connector.
4. **Response size** — a single-row request performs no better than a
   forty-row one, so volume is not the factor.
5. **Flow design** — we removed every unnecessary dependency between actions,
   so the flows now issue in parallel everything that can go in parallel.
   This cut total run times by up to 90%. It does not touch the per-call
   cost, and at 12:46 PM it was no longer enough to keep the run inside the
   2-minute limit.
6. **Our own changes** — the flow definitions, connections and environment
   configuration were untouched between the 11:56 AM success and the
   12:46 PM failure.
7. **Service health** — no incident reported for the tenant during the tests.
8. **Priority-based throttling** — a throttled request would return 429 with
   a `Retry-After` header, immediately; we observed silence on 12/3, a fixed
   delay on 12/4 morning, and variable multi-second delays at midday, and 10
   concurrent interactive calls produced no 429 at all. See the question
   below, though.

**Question about an environment setting**

*System administration > Setup > Throttling priority mapping* in this
environment contains exactly one record: Authentication type **Microsoft
Entra application**, **Client ID empty**, **User ID empty**, Priority
**Low**. We have not modified it.

Can you confirm what a record with an empty client ID does? Specifically:
is it inert, or does it match every Microsoft Entra application, which would
place every application-token integration in this environment at Low
priority?

**What we are asking**

1. **Why does an OData call from Power Automate against this environment
   cost tens of seconds**, when the same query from an interactive session
   costs under one? What happens on the service side that an interactive
   session does not pay — token acquisition, connection establishment,
   instance warm-up, admission control?
2. **Why does the cost move?** This morning it fell entirely on the first
   call of each run; at midday it fell on three calls out of five in the
   same run. A fixed warm-up cost does not behave that way. What varies?
3. What changed for this environment between **12:49 PM and 3:05 PM on
   12/2/2026**, between **11:56 AM and 12:46 PM on 12/4/2026**, between
   **12:46 PM and 1:26 PM on 12/4/2026**? Platform update, node reallocation,
   capacity change, anything service-side. The environment then **recovered
   on its own** between 1:26 PM and 6:09 PM, so we are asking about the
   recovery as much as about the degradations: whatever moves, moves in both
   directions without us.
4. **Why do two identical calls, two minutes apart, cost 33 seconds and 2
   seconds?** Same flow, same input, same connection, same user, at 6:21 and
   6:23 PM on 12/4. This is the variability in its smallest reproducible
   form.
5. Is this environment's capacity or configuration limiting
   application-token traffic in a way that is not visible to us?
6. Confirmation on the throttling priority mapping record described above.

**Update, 12/5/2026 morning: a seventh state, and the cleanest evidence yet**

At **7:56:13 AM UTC on 12/5/2026** the agent returned
`FlowActionTimedOut` (conversation ID `IVEZDW8li0RFRNPWcTCBqM-eu`) on a call
to the `RINA - Item Purchase History` flow. A second call, a few minutes
later, hung the same way.

What makes this episode worth more than the others: **the flow's run history
shows no run at all on 12/5**. The last run is 8:23 PM on 12/4. So the two
calls of this morning **never started the flow**. The timeout happened
upstream of it, in the layer that connects the agent to Power Automate.

The same agent, in the same session, **answers normally** when the answer
does not need a flow: a knowledge-only question returned a correct, complete
answer in a few seconds, between the two timed-out calls. So the agent is
alive, the session is healthy, the connection is configured: what fails is
the invocation of a flow, and it fails without leaving a run behind.

This is the distinction we could not make cleanly before. Earlier episodes
were measured as *slow runs*; this one has **no run to measure**, which
places the problem outside flow execution.

**Note on logs**

We do not have access to the LCS project for this environment, so we could
not consult *Environment monitoring > Activity > Raw logs > Requests
throttled*. RINA can provide it on request. The windows worth looking at are
12/2 12:49 PM - 3:05 PM, 12/4 11:56 AM - 12:46 PM, 12/4 12:46 PM - 1:26 PM
and 12/4 1:26 PM - 6:09 PM (all times CET), plus **12/5 8:56 - 9:10 AM CET**
for the episode with no runs. The 12/4 1:26 PM - 6:09 PM window is the one in
which the environment recovered by itself, and may be the most informative of
the five.

## Update, 12/5/2026 2:27 PM CET: the flow is healthy — a manual run proves it

The cleanest control experiment of the whole investigation, and it narrows
the fault to a single layer.

Today the agent invoked `RINA - Item Purchase History` four times (around
8:56 AM, 9:10 AM, 1:25 PM and 1:40 PM CET). Each call hung and ended in
`FlowActionTimedOut`, and **none of them left a run in the flow's history**.

At 2:27 PM CET we started the *same flow*, in the *same environment*, with
the *same inputs* (`ItemNumber = MA101036.0001`,
`UserEmail = C_110912@rina.org`), but **manually from the Power Automate
portal** instead of through the agent:

```
Dec 5, 02:27 PM   00:00:33   Succeeded
```

So, at the same moment in which the agent could not get the flow to start:

- the flow is **On** and enabled (last modified 12/4 6:52 PM, with two
  successful runs after that change, at 7:01 PM and 8:23 PM);
- its **connection reference** to Fin & Ops Apps (Dynamics 365) works;
- **F&O answers** — the flow queries it and returns in 33 seconds;
- the **environment is not refusing to run flows**: this run was created,
  executed and recorded normally.

The only variable that separates a run that happens from one that does not
is **who invokes it**. Invoked from the portal: it runs. Invoked by the
agent: no run is created at all, and the agent receives
`FlowActionTimedOut`.

This rules out the flow, its connection, F&O and flow execution in general,
and places the fault squarely in the **dispatch layer between Copilot Studio
and Power Automate**.

One secondary observation worth recording: the flow's normal duration
(28-33 seconds) sits close to the synchronous budget an agent action is
given. That is not the cause of the episodes above — a timeout at the end of
a run would still leave the run behind, and here there is none — but it
leaves no margin, and is the reason we are evaluating Express mode for the
agent flows.

## Update, 12/6/2026 9:44 AM CET: republishing the agent does not fix it, and the fault survived the night

Two new facts, both of which narrow the picture further.

**Republishing the agent changes nothing.** On the hypothesis that the
agent's binding to the flow action had gone stale after the instruction
updates of 12/4, the agent was published again. Then F&O was reloaded as a
full page (the only way a new published version is picked up and the only
way a conversation starts with a genuinely empty context), the Copilot panel
was opened, and the usual probe was sent:

```
Lo storico acquisti dell'articolo MA101036.0001
```

The panel showed "Operazione in corso..." for about ninety seconds and then
returned:

```
Il bot non puo' parlare per al momento. Il problema deve essere risolto dal
proprietario del bot. Codice errore: FlowActionTimedOut.
ID conversazione: 1IUU5qa29kY5bMQNTazIR-eu. Ora (UTC): 12/6/2026 8:44:14 AM.
```

The flow's run history was checked immediately afterwards and was unchanged:

```
Dec 5, 02:27 PM   00:00:35   (the manual control run)
Dec 4, 08:23 PM   00:00:28   (the last run the agent ever triggered)
```

Again **no run was created**. This is the fifth agent invocation in a row
that leaves no trace in Power Automate.

**The fault is no longer episodic.** Every previous occurrence resolved on
its own within hours - the 12/4 window between 1:26 PM and 6:09 PM is the
clearest example. This one started around 7:56 AM UTC on 12/5 and is still
present at 8:44 AM UTC on 12/6: it has now survived more than 24 hours and a
full night of no activity. Whatever recovered the environment on the
previous occasions has not happened this time.

Taken together with the manual control run of 12/5, the picture is:

- the flow, its connection, F&O and flow execution all work (proven);
- the agent itself works for anything that does not need a flow (proven);
- republishing the agent does not restore the link (new);
- the failure has stopped self-healing (new).

The remaining layer is the dispatch between Copilot Studio and Power
Automate, and it now needs intervention from Microsoft rather than waiting.

## Update, 12/6/2026 3:00 PM CET: manual runs are now affected too

The control experiment of 12/5 no longer reproduces.

At 1:11 PM CET the flow was started manually from the Power Automate portal,
exactly as on 12/5, with `ItemNumber = MA101021.0001` and
`UserEmail = C_110912@rina.org`. Yesterday the equivalent run completed in
35 seconds. Today, **after more than four minutes the run was still in
progress**, stalled inside the parallel branch of the `Leggi storico
acquisti` scope, with `Verifica natura` not yet returned.

This widens the fault. Until this morning the distinction was clean:

- invoked by the agent: no run created, `FlowActionTimedOut`;
- invoked manually: runs normally in about 35 seconds.

The second half of that no longer holds. Manual execution now hangs as well,
on an F&O connector action. The problem is therefore not confined to the
Copilot Studio dispatch layer: the connector calls into F&O themselves are
now degrading.

Relevant per-action timings from the last healthy run (12/5, 35 seconds in
total) for comparison:

```
Verifica natura        27 s
Lista utente            3.1 s
Lista societa           0.5 s
Lista righe ordine      0.8 s
Lista testate           0.5 s
```

Even when healthy, `Verifica natura` — an F&O connector call — accounts for
most of the elapsed time. That is the action that is now hanging.

## Update, 12/7/2026 10:15 AM CET: the 12/6 manual run ended in 504, and today is no better

**How the 12/6 manual run ended.** The run left in progress in the previous
update (started 1:11 PM CET, `08584050478042572485593620490CU27`) **failed
after 7 minutes 21 seconds**, with the same error the 12/4 run gave:

> Flow run failed. Action 'Rispondi_all_agente' failed: The execution of
> template action 'Rispondi_all_agente' is failed: the client application
> timed out waiting for a response from service. [...] HTTP status code 504
> Gateway Timeout.

Every OData action in that run **eventually succeeded**. The run failed only
because the total exceeded the synchronous budget. The per-action timings,
against the healthy run of 12/5 with the same flow and comparable input:

| Action (OData read) | 12/5, healthy | 12/6, 1:11 PM |
|---|---|---|
| `Verifica natura` | 27 s | **7 m 10 s** |
| `Lista utente` | 3.1 s | 20 s |
| `Lista societa` | 0.5 s | **1 m 24 s** |
| `Lista righe ordine` | 0.8 s | 4 s |
| `Lista testate` | 0.5 s | 3 s |
| `Lista fornitori` | — | 4 s |
| **Whole run** | **35 s, Succeeded** | **7 m 21 s, Failed (504)** |

Two single calls account for almost all of it: one at **7 minutes** and one
at **84 seconds**, for queries that cost 27 seconds and half a second the day
before. The three reads that follow them, in the same run and over the same
connection, returned in 3 to 4 seconds. So the latency is not uniform even
**within one run**: it attaches to individual calls.

**State on 12/7.** A manual run was started at **10:10 AM CET** with
`ItemNumber = MA101036.0001` and `UserEmail = C_110912@rina.org` — the same
input as the healthy control run of 12/5, which took 35 seconds. After
**4 minutes 50 seconds** the run was still in progress and **not one action
had returned**: both `Lista utente` and `Verifica natura`, the two parallel
first calls, were still pending. It eventually **failed after 15 minutes 41
seconds**, again on the synchronous response.

The three runs of the same flow, same input, on three consecutive days:

```
Dec 5, 02:27 PM    00:00:35    Succeeded
Dec 6, 01:11 PM    00:07:21    Failed
Dec 7, 10:10 AM    00:15:41    Failed
```

At **10:26 AM** a question was also put to the agent in a fresh F&O session
with an empty conversation. **Eight minutes later the client was still
waiting**, with no answer and no error at all — not even the
`FlowActionTimedOut` of the previous days. The client now hangs
indefinitely, as it did on 12/3.

The degradation is therefore in its **third consecutive day**, and this is
the longest unbroken episode observed since the investigation began on 12/2.
