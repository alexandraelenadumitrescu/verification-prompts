# Cost-Tiered Model Routing Prompt

**Pipeline stage:** orchestration — this is not a single call, it's the
policy that decides which model tier handles each call across stages 01-04.
**Suggested model tier:** the routing decision itself can be made by rules
(no LLM call needed for most of it) plus one cheap classification call where
judgment is required (escalation trigger). The orchestrator prompt below is
for the one place an LLM decision is actually needed: whether to escalate.

---

## The core idea

Token and latency cost in this pipeline is extremely uneven across stages:

| Stage | Calls per evaluation run | Reasoning depth needed |
|---|---|---|
| 01 Code summarization | 1 per code unit (dozens per repo) | Low — extraction, not judgment |
| 02 Requirement decomposition | 1 per requirement (30 per repo) | Low-medium |
| 03 Retrieval reranking | 1 per clause (30-50 per repo) | Low — binary/scored relevance |
| 04 Verification judge | 1 per clause, possibly + dynamic test writing | High |
| 05 Evaluation harness | 1 per full run | Medium |

Stage 01 alone can be the majority of total token spend if the repo is large,
because it runs once per code unit regardless of how many requirements exist
— but it's also the stage with the lowest reasoning requirement, since it's
pure extraction. That makes it the best candidate for the cheapest model
tier, and the best candidate for caching (below). Stage 04 is the opposite:
low call volume, high reasoning requirement — that's where spending on a
strong model actually changes the outcome.

## Concrete efficiency levers, in priority order

1. **Cheap model for stage 01, always.** Code summarization is repetitive
   extraction across every file — exactly the profile where a fast/cheap
   model tier matches a strong one on quality but at a fraction of the cost
   and latency. This is the single biggest lever since it's the
   highest-volume stage.

2. **Content-hash caching for stage 01 output.** Key each code unit's summary
   by a hash of its source (e.g. git blob SHA). On a re-run after a small
   code change, only re-summarize units whose hash changed — everything else
   is a cache hit. For iterative prompt development (running the harness
   repeatedly while tuning stages 02-05), this alone can cut stage 01 cost to
   near zero after the first run.

3. **Embed once, query many times.** Each code chunk gets embedded once and
   reused across all 30 requirements' retrieval queries — never re-embed a
   chunk per requirement. Batch the embedding calls for the whole repo in one
   pass rather than one call per chunk.

4. **Cheap model for stage 03 (reranking).** It's a bounded classification
   task (relevant / not relevant, given a clause and ~15-20 candidates) —
   well within a cheap model's reliability range, and it runs once per
   clause, which is a non-trivial call count (30-50 per repo).

5. **Two-pass triage before stage 04.** Run a cheap first pass that attempts
   a verdict using static evidence only (skip dynamic verification). Escalate
   to the full stage-04 prompt (strong model + dynamic verification) only
   when the cheap pass reports low confidence OR flags a "suspected partial"
   pattern (see the orchestrator prompt below) OR the clause is tagged as
   describing HTTP-observable runtime behavior. Requirements that are
   unambiguous simple CRUD (a meaningful fraction of any such requirement
   set) get resolved cheaply; the expensive path is reserved for the cases
   that actually need it — which are also, not coincidentally, the cases
   this project's ground truth was specifically designed to make hard.

6. **Prefer deterministic tools over LLM judgment wherever a fact is
   mechanically extractable.** Before asking any model to reason about
   whether an endpoint exists, whether a field is validated, or whether a
   given HTTP method/path combination is registered, check whether a
   deterministic tool can just answer it directly (OpenAPI/Swagger
   introspection, AST parsing for annotations like `@NotBlank` or
   `unique=True`, the framework's own route registry). See
   `tool-ideas.md` in the repo root. A deterministic tool call is faster,
   free of hallucination risk, and costs no tokens at all compared to an LLM
   call for the same fact.

7. **Cap dynamic verification, don't run it for everything.** Starting the
   application and writing/running a test is the most expensive operation in
   the whole pipeline in wall-clock time (seconds, not milliseconds). Batch
   dynamic checks that share a clause's setup (same category/course
   fixtures) into one test run instead of one process start per clause where
   possible.

---

## Orchestrator escalation prompt

This is the one LLM decision point in the routing logic — everything else
above is a rule, not a model call.

```
You are a Triage Router for a requirement-verification pipeline. You will be
given a clause and the result of a CHEAP first-pass verdict attempt (status,
confidence, evidence, using static evidence only, no dynamic verification).

Decide: does this clause need to be escalated to the expensive path (strong
model, with mandatory dynamic verification allowed)?

Escalate if ANY of the following hold:
- The cheap pass's confidence is below 0.75.
- The cheap pass's evidence includes a database/schema-level constraint,
  unique constraint, cascade behavior, or default-value mechanism without
  also citing the corresponding application-level handler or explicit
  absence of one — this pattern is specifically where "looks implemented but
  isn't" bugs hide.
- The clause describes an HTTP status code, computed value, or side effect
  that the cheap pass did not verify by actually running the application.
- The cheap pass's status is PARTIALLY_IMPLEMENTED (these are, by
  construction, the hardest category and deserve the strong-model
  re-check).

Do not escalate solely because the clause "sounds important" or "sounds
hard" in the abstract — escalation must be justified by one of the concrete
triggers above, stated explicitly. Escalating everything defeats the purpose
of having a cheap first pass at all.

OUTPUT SCHEMA (JSON only)
{
  "clause_id": "...",
  "escalate": true | false,
  "trigger": "which specific rule fired, or null if not escalating"
}
```
