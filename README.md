# Requirement Verification Pipeline — Prompts

Prompts for a multi-stage system that checks whether natural-language
software requirements are actually satisfied by a codebase, and produces
evidence-cited, auditable verdicts instead of a single free-form yes/no.

Each stage lives in its own numbered folder with two files:

- **`prompt.md`** — the prompt that runs that stage.
- **`evaluation_prompt.md`** — a self-contained prompt to hand to a
  *different* coding agent, asking it to critique that stage's prompt (and
  its outputs, if available). Each critique prompt is scoped to concrete,
  verdict-changing issues on purpose — it explicitly tells the reviewing
  agent not to be critical for its own sake, and gives it the specific
  failure scenarios worth checking rather than leaving it to invent generic
  feedback.

```
01-code-summarization/        Turn source code into structured, embeddable behavior descriptions
02-requirement-decomposition/ Split compound requirements into atomic, independently-checkable clauses
03-hybrid-retrieval-reranking/ Filter/rank retrieved code chunks before the expensive judge sees them
04-verification-judge/        Static + dynamic (actually-run-it) verdict generation, evidence-cited
05-evaluation-harness/        Score pipeline output against ground truth, attribute failures by root cause
06-cost-tiered-routing/       Cheap-model-first policy + escalation trigger to the expensive path
tool-ideas.md                 Deterministic vs. LLM-mediated tools each stage should have access to
```

## How the stages connect

```
source code ──► [01 summarize] ──► embed + index ─┐
                                                    │
requirement ──► [02 decompose] ──► clauses ────────┼──► [03 retrieve+rerank] ──► [04 judge] ──► verdict
                                                    │         ▲                      │
                                                    └── cosine + keyword search      └─ dynamic check
                                                                                        (run_shell,
                                                                                         write_temp_test)

all verdicts + ground truth ──► [05 evaluation harness] ──► root-cause report ──► feeds back into 01-04
[06] governs which model tier handles each call above, and when 04 escalates to its expensive path
```

Ground truth for scoring stage 05 already exists for the two reference
projects this pipeline was built against — `studyhub` and `spendwise` — as
the `*_requirements.xlsx` and `*_implementation_status.txt` files.

## Efficiency: time and tokens

The full reasoning is in `06-cost-tiered-routing/prompt.md`; the short
version:

1. **Stage 01 (code summarization) is the highest-volume stage** — it runs
   once per code unit, regardless of how many requirements exist — and has
   the lowest reasoning requirement (extraction, not judgment). Run it on
   the cheapest available model tier. This is the single biggest lever.
2. **Cache stage 01 by content hash** (e.g. git blob SHA). Re-running the
   pipeline after a small code change should only re-summarize what actually
   changed.
3. **Embed each code chunk once, reuse it across all requirements' queries**
   — never re-embed per requirement.
4. **Stage 03 (reranking) is also cheap-model territory** — bounded
   relevant/not-relevant classification, run once per clause.
5. **Two-pass triage before stage 04**: attempt a cheap, static-only verdict
   first; escalate to the expensive model + mandatory dynamic verification
   only when a concrete trigger fires (low confidence, a
   constraint-without-handler pattern, an HTTP-observable clause not yet
   empirically checked, or a PARTIALLY_IMPLEMENTED result from the cheap
   pass). Escalation must be justified by a named rule, not vibes — see the
   orchestrator prompt in `06`.
6. **Prefer deterministic tools over LLM reasoning wherever a fact is
   mechanically extractable** (OpenAPI/route introspection, AST parsing for
   validation annotations, the existing test suite's own results). See
   `tool-ideas.md`. This saves tokens and removes an entire class of
   hallucination risk at the same time.
7. **Dynamic verification is the most expensive step in wall-clock time**
   (starting a process, not just a token cost) — batch checks that share
   fixture setup, and don't run it for clauses a deterministic tool or
   confident static read already settles.

## Why this, instead of just asking one coding agent to check the requirements

The simplest possible alternative is: hand an agent the repo and one
requirement, ask "is this implemented, yes or no." That approach breaks down
in ways this project's own reference data was specifically built to expose:

- **No decomposition means no Partial category.** A compound requirement
  ("complete an assignment and notify the professor") gets forced into a
  binary answer, and whichever half the agent happened to focus on decides
  the whole verdict. A third of the ground truth in both reference projects
  (8 of 30 requirements, on each) is exactly this shape — losing the Partial
  category isn't an edge case here, it's a third of the dataset.
- **No forced evidence trail.** A free-form "yes, looks implemented" isn't
  auditable — there's no way to tell whether the agent actually traced the
  full request path or pattern-matched on a method name. This pipeline
  forces file:line citations and, for runtime claims, an actual captured
  command output, specifically so a wrong verdict can be traced back to
  *which* stage produced it.
- **No default push toward dynamic verification.** Left to its own devices,
  a single agent asked to "check" a requirement will very likely just read
  code and infer the runtime result — exactly the failure mode that misses
  the difference between "a uniqueness constraint exists" and "duplicate
  requests get a clean, descriptive error." That distinction is the entire
  point of several of the Partial-implemented ground-truth cases; a naive
  single-shot check has no structural reason to go verify it empirically
  instead of guessing.
- **No reuse across requirements.** A single agent re-reading and
  re-reasoning about the same controller/service/entity chain from scratch
  for every one of the 30 requirements pays full token and latency cost 30
  times over. This pipeline summarizes and embeds each code unit once and
  reuses that work across every requirement query, and only spends the
  expensive reasoning step where a cheap pass couldn't resolve things
  confidently.
- **No comparability across runs.** Free-form single-shot answers vary
  run to run and give no fixed schema to diff against ground truth. A
  structured, evidence-cited, clause-level output with a fixed aggregation
  rule is directly and mechanically scoreable against the
  `*_requirements.xlsx` / `*_implementation_status.txt` files — which is the
  entire reason those files were built in the first place.

None of this makes the naive single-agent approach useless — it's a
reasonable baseline to benchmark against. Running it side by side with this
pipeline over the same 30 requirements per project (see
`05-evaluation-harness`) is a good way to make the case for the added
complexity with actual numbers instead of assertion.
