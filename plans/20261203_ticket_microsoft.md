# Testo del ticket Microsoft — bozza, 03/12/2026

Scritto in inglese perche' il supporto Microsoft lavora in inglese. Lo apre
chi ha il contratto di supporto (RINA), non noi.

**Dati da mettere nel modulo, prima del testo**

| Campo | Valore |
|---|---|
| Product | Dynamics 365 Finance and Operations |
| Environment | `rina-uat-clm` (Sandbox / UAT) |
| Environment URL | `https://rina-uat-clm.sandbox.operations.eu.dynamics.com` |
| Environment ID | `a485debc-a3ef-e411-8613-fcec887d964f` |
| Tenant ID | `76e3e3ff-fce0-45ec-a946-bc44d69a9b7e` |
| Problem type | Integration / OData |
| Severity | B — la UAT e' bloccata, la produzione no |

---

## Title

OData requests from Power Automate time out after 2 minutes while the same
query answers in 274 ms from an interactive browser session

## Description

**Summary**

Any HTTP request issued from Power Automate towards this finance and
operations environment frequently receives no response at all. The request
leaves Power Automate, the 2-minute synchronous HTTP limit expires, and the
action fails. The very same OData query, issued from an interactive browser
session against the same environment and the same entity, returns in well
under one second.

The behaviour is intermittent: retries eventually succeed. One test call
succeeded after **7 minutes and 3 retries**; another, asking for a single
row, was still pending after **11 minutes 46 seconds**.

**Exact error returned to Power Automate**

> BadRequest — Http request failed: the server did not respond within the
> timeout limit. Please see logic app limits at
> https://aka.ms/logic-apps-limits-and-config#http-limits

Retry entry: Duration **2 minutes** — Start 12/3/2026 5:12:31 PM — End
12/3/2026 5:14:31 PM — Status BadRequest — Client request ID
`b0d53109-648a-4ba3-81f2-9b2a6194939d`.

**Measurements**

Issued from an interactive browser session, signed in as a user of the same
environment:

| Request | Time | Result |
|---|---|---|
| `ProductsV2?$filter=ProductNumber eq 'MA101036.0001'&$top=40&$select=ProductNumber` | **274 ms** | 200, 1 row |
| `CompanyInfoCDREntities?$top=1` | **1,177 ms** | 200, 1 row |
| the same ProductsV2 query, **10 concurrent calls** | last one at 1,484 ms | **10 x 200**, no 429, no `Retry-After` on any of them |

Issued from Power Automate, same environment, same query:

| Route | Outcome |
|---|---|
| Dynamics 365 connector (`shared_dynamicsax`, GetItems) | no response, action times out at 2 minutes |
| Plain HTTP (`HTTP with Microsoft Entra ID (preauthorized)`, GET) | identical: no response, 2-minute timeout; one run succeeded after 7m 0s and 3 retries |

**This environment was healthy 28 hours earlier**

This is not a slow integration that we only now noticed. It degraded, and we
can date the degradation to a window of about two hours.

| When | What was measured | Time |
|---|---|---|
| **12/2/2026, 12:46-12:49 PM** | one flow, **30 consecutive runs**, all Succeeded | **691 ms to 6 s** per whole run |
| **12/2/2026, 3:05-3:25 PM** | full read-only test battery, 10 correct answers out of 10 | whole runs **21 s to 1m22s** |
| **12/3/2026, morning** | single OData reads inside the flows | **~21 s each**; flows now exceed the 2-minute limit |
| **12/3/2026, 5:12 PM** | direct HTTP test, real query | succeeded **after 7m 0s and 3 retries** |
| **12/3/2026, 5:19 PM** | direct HTTP test, **single row** | still pending at **11m 46s** |
| **12/3/2026, 6:0x PM** | the same queries **from a browser** | **274 ms** and **1,177 ms** |

So the degradation happened between **12:49 PM and 3:05 PM on 12/2/2026**.
Before that window, whole flow runs completed in under a second. Nothing was
changed in the flows, the connections or the environment configuration by us
in that window.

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

1. **Permissions** — fails identically when the flow runs under a system
   administrator account.
2. **The query** — every variant of it answers in under 2.4 seconds when sent
   directly; removing `$orderby`, `$top` and `cross-company` changes nothing
   in Power Automate.
3. **The connector** — the failure is byte-for-byte the same over plain HTTP,
   so it is not specific to the Dynamics 365 connector.
4. **Response size** — the single-row request performed *worse* than the
   forty-row one, so volume is not the factor.
5. **Flow design** — the flow does not reach the point where its own logic
   could matter; the first data read never returns.
6. **Service health** — no incident reported for the tenant during the tests.
7. **Priority-based throttling** — a throttled request would return 429 with
   a `Retry-After` header, immediately; we observe silence instead, and 10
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

1. Why do requests from Power Automate towards this environment go
   unanswered, while the identical request from an interactive session
   returns in 274 ms?
2. What changed for this environment between 12:49 PM and 3:05 PM on
   12/2/2026? Platform update, node reallocation, capacity change, anything
   on the service side.
3. Is this environment's capacity or configuration limiting
   application-token traffic in a way that is not visible to us?
4. Confirmation on the throttling priority mapping record described above.

**Note on logs**

We do not have access to the LCS project for this environment, so we could
not consult *Environment monitoring > Activity > Raw logs > Requests
throttled*. RINA can provide it on request.
