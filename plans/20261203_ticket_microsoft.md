# Testo del ticket Microsoft — bozza, aggiornata il 04/12/2026

Scritto in inglese perche' il supporto Microsoft lavora in inglese. Lo apre
chi ha il contratto di supporto (RINA), non noi.

> **Cosa e' cambiato rispetto alla versione del 03/12.** La prima stesura
> diceva che **ogni** chiamata OData costa 26-49 secondi. Le misure del 4
> dicembre, fatte azione per azione su cinque flussi, dicono una cosa diversa
> e piu' precisa: **e' la prima chiamata di ogni esecuzione a pagare 20-26
> secondi**, qualunque entita' interroghi; le successive chiudono in meno di
> cinque. Ho riscritto il ticket intorno a questa misura, perche' cambia la
> domanda da porre. Le evidenze del 2 e 3 dicembre restano, come storia del
> degrado.

**Dati da mettere nel modulo, prima del testo**

| Campo | Valore |
|---|---|
| Product | Dynamics 365 Finance and Operations |
| Environment | `rina-uat-clm` (Sandbox / UAT) |
| Environment URL | `https://rina-uat-clm.sandbox.operations.eu.dynamics.com` |
| Environment ID | `a485debc-a3ef-e411-8613-fcec887d964f` |
| Tenant ID | `76e3e3ff-fce0-45ec-a946-bc44d69a9b7e` |
| Problem type | Integration / OData |
| Severity | C — l'ambiente risponde, ma ogni esecuzione paga un ritardo fisso. Il 3 dicembre era B, quando non rispondeva affatto |

---

## Title

The first OData call of every Power Automate run against this environment
takes 20-26 seconds, whatever entity it reads; subsequent calls in the same
run return in under 5 seconds, and the same queries answer in under 1 second
from an interactive browser session

## Description

**Summary**

Every Power Automate run against this finance and operations environment pays
a fixed penalty of **20 to 26 seconds on its first OData call**. The penalty
does not depend on the entity, the filter, the number of rows, or the flow:
it is paid once per run, by whichever call happens to go first. Every later
call in the same run returns in **under 5 seconds**, usually under one.

Issued directly from an interactive browser session against the same
environment and the same entities, those same queries return in **under one
second**.

Two days earlier the same flows completed end to end in **691 ms to 6
seconds**. The day in between, requests received **no response at all** and
hit the 2-minute synchronous HTTP limit. The environment has therefore passed
through three distinct states in three days, and we can date the transitions.

**The measurement, per action**

Taken on 12/4/2026 from the run history of five different flows, each a
single manual run. The first column is the first OData call the run makes;
the second column lists every later OData call in the same run, in order.

| Flow | First call | Later calls in the same run |
|---|---|---|
| Get Category Accounts | `PersonUsers` — **23 s** | 0.9 s, 4 s, 7 s, 0.5 s, 0.8 s, 3 s |
| Check Vendor | `PersonUsers` — **24 s** | 0.4 s, 5 s |
| Get Item Accounting Types | `ProductCategoryAssignments` — **20 s** | 0.7 s, 0.2 s |
| Item Purchase History | `PersonUsers` — **26 s** | 0.2 s, 6 s, 6 s, 29 s |

Three things follow from this table.

1. **It is not the entity.** In *Get Item Accounting Types* the first call is
   not `PersonUsers` at all, and it costs the same 20 seconds.
2. **It is not the query.** `PersonUsers` with `$top=1` is the cheapest read
   in the whole set. It costs 23-26 seconds when it goes first.
3. **It is paid once.** After the first call the same connection serves reads
   in a fraction of a second, including reads against much larger entities.

The one later call that does not fit the pattern is `VendorsV2` at 29 seconds
in *Item Purchase History*. That one is a genuinely heavier query —
`$top=100` with a long disjunction of `or` clauses — and we are not asking
about it here.

**The same queries from an interactive browser session**

Signed in as a user of the same environment, against the same entities:

| Request | Time | Result |
|---|---|---|
| `ProductsV2?$filter=ProductNumber eq 'MA101036.0001'&$top=40&$select=ProductNumber` | **274 ms** | 200, 1 row |
| `CompanyInfoCDREntities?$top=1` | **1,177 ms** | 200, 1 row |
| the same ProductsV2 query, **10 concurrent calls** | last one at 1,484 ms | **10 x 200**, no 429, no `Retry-After` on any of them |

**How the environment got here**

This is not a slow integration we only now noticed. It degraded, recovered
partially, and we can date both transitions.

| When | What was measured | Result |
|---|---|---|
| **12/2/2026, 12:46-12:49 PM** | one flow, **30 consecutive runs**, all Succeeded | **691 ms to 6 s** per whole run |
| **12/2/2026, 3:05-3:25 PM** | full read-only test battery, 10 correct answers out of 10 | whole runs **21 s to 1m 22s** |
| **12/3/2026, morning** | single OData reads inside the flows | **~21 s each**; flows exceed the 2-minute limit |
| **12/3/2026, 5:12 PM** | direct HTTP test, real query | succeeded **after 7m 0s and 3 retries** |
| **12/3/2026, 5:19 PM** | direct HTTP test, **single row** | still pending at **11m 46s** |
| **12/3/2026, 6:0x PM** | the same queries **from a browser** | **274 ms** and **1,177 ms** |
| **12/4/2026, 10:14-10:34 AM** | five flows, one run each | all Succeeded; **first call 20-26 s**, later calls under 5 s |

So the first degradation happened between **12:49 PM and 3:05 PM on
12/2/2026**, and the environment partially recovered overnight into 12/4.
Nothing was changed by us in the flows, the connections or the environment
configuration in either window.

**Exact error returned on 12/3, when requests went unanswered**

> BadRequest — Http request failed: the server did not respond within the
> timeout limit. Please see logic app limits at
> https://aka.ms/logic-apps-limits-and-config#http-limits

Retry entry: Duration **2 minutes** — Start 12/3/2026 5:12:31 PM — End
12/3/2026 5:14:31 PM — Status BadRequest — Client request ID
`b0d53109-648a-4ba3-81f2-9b2a6194939d`.

This error no longer occurs as of 12/4. We include it because it is the same
environment and, we believe, the same underlying cause in a more severe form.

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
service at all — which is consistent with a cost paid once per run, at first
contact, rather than per query.

**What we have already ruled out, with evidence**

1. **Permissions** — the delay is identical when the flow runs under a system
   administrator account.
2. **The query** — every variant answers in under 2.4 seconds when sent
   directly; and within Power Automate the *cheapest* query in the set pays
   the penalty whenever it goes first.
3. **The connector** — on 12/3 the failure was byte-for-byte the same over
   plain HTTP (`HTTP with Microsoft Entra ID (preauthorized)`), so it is not
   specific to the Dynamics 365 connector.
4. **Response size** — a single-row request performs no better than a
   forty-row one, so volume is not the factor.
5. **Flow design** — we have since removed every unnecessary dependency
   between actions, so the flows now issue in parallel everything that can go
   in parallel. This cut total run times by up to 90%, which is exactly what
   you would expect if the cost is per call rather than per row — but it does
   not touch the 20-26 seconds on the first call.
6. **Service health** — no incident reported for the tenant during the tests.
7. **Priority-based throttling** — a throttled request would return 429 with
   a `Retry-After` header, immediately; we observed silence on 12/3 and a
   fixed delay on 12/4, and 10 concurrent interactive calls produced no 429
   at all. See the question below, though.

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

1. **Why does the first OData call of every Power Automate run against this
   environment cost 20-26 seconds**, when later calls on the same connection
   cost under 5 and the same query from an interactive session costs under 1?
   What happens at first contact — token acquisition, connection
   establishment, instance warm-up, admission control?
2. What changed for this environment between **12:49 PM and 3:05 PM on
   12/2/2026**, when runs went from under a second to tens of seconds?
   Platform update, node reallocation, capacity change, anything service-side.
3. What changed again overnight into **12/4/2026**, when requests went from
   unanswered to answered-but-delayed? We would like to know whether this is
   stable or whether we should expect it to degrade again.
4. Is this environment's capacity or configuration limiting
   application-token traffic in a way that is not visible to us?
5. Confirmation on the throttling priority mapping record described above.

**Note on logs**

We do not have access to the LCS project for this environment, so we could
not consult *Environment monitoring > Activity > Raw logs > Requests
throttled*. RINA can provide it on request.
