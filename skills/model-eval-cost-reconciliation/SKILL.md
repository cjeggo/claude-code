---
name: model-eval-cost-reconciliation
description: Use when running a real-money, multi-arm evaluation or ablation campaign for a model-driven agent against disposable targets (benchmark runs, A/B comparisons, judged-correctness sweeps) and reporting what it cost.
metadata:
  type: skill
  domain: llm-ops
  triggers: ablation campaign, benchmark run, real spend, provider dashboard, cost reconciliation, budgeted hunt, judge claims
---

# Running and costing a real-money model-eval campaign

Symptom this prevents: a multi-arm benchmark against a live API provider burns real money and
produces numbers that are wrong in a specific, predictable direction — because the agent's own
internal cost ledger, the join between its "call" table and its "run" table, and the account
balance are three different things that quietly drift apart. This skill is the runbook for doing
the campaign once, cleanly, instead of rediscovering each pitfall mid-run.

## Before spending anything

1. **Confirm the account has credit.** A near-empty balance doesn't always fail loudly — some
   providers degrade to errors that look like network flakiness (see Retry below) rather than a
   clean "insufficient funds" response. Check the dashboard first, not the agent's own budget
   field.
2. **Budget per unit of work, not per campaign.** `$X/hunt` (or `/run`, `/episode`) is a tighter
   and more legible control than one lump sum across N arms — it also makes a single flaky arm's
   failure cheap and visible instead of silently eating the whole campaign's budget.
3. **Point the harness at the code you actually want tested.** If there's a separate "live" /
   production checkout and a disposable test checkout, use the test one — running a benchmark
   against the live deployment's code path when you meant to test a fix is an easy, expensive
   mistake, especially on a system with more than one checkout lying around.

## The schema trap: your cost table probably doesn't join to your run table directly

Systems that log model calls for audit/replay reasons often normalize: a `call` table that joins
to a `step`/`turn` table, which joins to a `run`/`episode` table, which joins to a `campaign`
table — never a direct `call.run_id`. Querying cost "per run" by assuming a direct foreign key
gives a column-does-not-exist error, or worse, silently returns nothing. Before writing a cost
query:

```sql
\d <call_log_table>    -- or your DB's equivalent describe command
```

and read the actual foreign keys before assuming the join path. Expect at least two hops.

## The two-ledger trap: reservation vs settlement vs reality

A system that reserves a worst-case cost before a call completes (so a budget check can't be
gamed by an unsettled call) typically has at least two numbers per call:

- a **reservation** — the worst-case upper bound, held whether or not the call ever succeeds;
- a **settlement** — the real cost, recorded only once the provider's response actually confirms
  it.

Neither of these is guaranteed to equal what the provider's own billing dashboard shows. In
practice: a call that raised an exception (timeout, malformed response, rate limit) usually isn't
billed by the provider at all, so **settlement is a closer estimate of real spend than
reservation**, but it can still undercount — some providers bill partial-token costs the
settlement path never captures. **Before reporting a real-dollar figure anywhere, check the
provider's own dashboard.** If you only have one chance to verify, verify that.

## Retry before you halt

A fail-safe that treats any unconfirmed call as "assume the worst, stop the run" is the right
default (never treat uncertain cost as free) — but if the underlying exception is bubbled up
raw from a single provider call with no retry, one transient network blip kills the whole run,
not just that call. If several arms of a campaign die in the first few calls with the same
"provider didn't respond" error, that's very likely this, not a real budget exhaustion:

- Add a small bounded retry (2–3 attempts, short backoff) **around the provider call only**,
  before converting an exception into the "unconfirmed, halt" outcome. Don't retry a real
  refusal or a validated-but-wrong response — only a raw exception from the transport/provider
  call itself.
- Test with a fake provider that raises N times then succeeds, and a second fake that always
  raises — assert the first recovers, the second still halts after exhausting retries. Needs no
  real spend to build or verify.
- If several arms still die after this fix, add inter-arm spacing (tens of seconds) before
  re-running — a provider rate-limiting after a burst of calls looks identical to a one-off
  network failure from the call site.

## Judging and exporting results

- Scope any "judge the output" or "export the results" pass to **this campaign's own ids**, not
  a global sweep — an unscoped query over everything the system has ever produced will pull in
  unrelated historical data and silently inflate or skew the numbers.
- If you export results and the export includes its own "exported at" or "as of" field, don't
  assert exact byte-for-byte equality on a re-export as a determinism check — that field is
  supposed to change every time (each export is itself a new audited event). Compare everything
  except that field.
- Check the export's object types before diffing them: a schema-validated export model is often
  a different kind of object (e.g. pydantic) than the plain data model it wraps (e.g. a
  dataclass) — the "dump to a dict" call is not the same method on each, and using the wrong one
  either throws or silently produces the wrong comparison.

## Writing up the cost

Record, per arm/run: date, target, budget, confirmed real spend (dashboard-checked, not just the
internal ledger), call count, how many completed vs failed and why, and what was actually
produced (claims/findings/episodes, and how many were judged). Note explicitly which number came
from the dashboard and which came from the system's own ledger — the gap between them is itself
useful information for the next campaign, not noise to discard.

`→ skipped: an automated balance-check-before-launch guard; add it if a campaign gets launched on
empty credit again.`
