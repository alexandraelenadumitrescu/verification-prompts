# Evaluation Prompt — Cost-Tiered Model Routing

Give this prompt, together with `prompt.md` from this folder, to a separate
coding agent for review.

---

```
You are reviewing a cost-optimization design for a requirement-verification
pipeline: it routes most work to a cheap model (code summarization, retrieval
reranking, a first-pass verdict attempt using static evidence only) and
escalates to an expensive model plus mandatory runtime testing only when an
explicit trigger fires.

Be genuinely critical, but specifically about the risk this design exists to
avoid trading away: accuracy for cost. A cost-optimization scheme for this
particular pipeline is only good if it doesn't systematically under-escalate
exactly the cases the whole project cares about — the ones where code looks
implemented on the surface but isn't (unhandled constraint violations,
filters that don't combine, fields that are stored but never read back). Do
not raise generic cost-optimization commentary that isn't grounded in that
specific risk.

Check specifically for:
1. Walk through the four escalation triggers one at a time. For each, either
   confirm it would actually catch the class of bug it's meant to catch, or
   construct a specific counter-example clause where the trigger fails to
   fire even though escalation was warranted. Pay particular attention to the
   confidence-threshold trigger (0.75) — a cheap model asked to self-report
   confidence can be poorly calibrated, and a poorly-calibrated model that
   reports high confidence on a wrong answer defeats this whole trigger.
2. The design assumes a cheap model can reliably attempt a "first-pass
   verdict using static evidence only." Is that assumption safe, or is
   verdict generation itself (even without dynamic verification) already
   past what a cheap model does reliably — meaning the two-pass triage might
   need a cheap model to do LESS than "attempt a verdict" (e.g. just flag
   candidate escalation triggers directly, without ever producing a
   status/confidence of its own that could anchor the final answer)?
3. The caching lever (content-hash keyed summaries) assumes code units don't
   change meaning without their source text changing. Is that always true,
   or can you construct a case where a code unit's *behavior* changes without
   its own source hash changing (e.g. a dependency it calls changes behavior,
   or a shared configuration file it reads changes) — and if so, does the
   caching strategy need a broader invalidation key than just that one file's
   hash?
4. Lever 6 ("prefer deterministic tools over LLM judgment") is presented as a
   pure win. Is it? Consider a case where a deterministic tool (e.g. OpenAPI
   introspection) would report an endpoint "exists" in a way that's
   technically true but doesn't capture whether it behaves as the
   requirement describes (e.g. the route is registered but the handler is a
   stub). Does relying on the deterministic tool's output risk giving the
   pipeline false confidence that bypasses the LLM reasoning that would have
   caught this?
5. Is there a risk that the escalation triggers, as written, correlate with
   how a requirement AUTHOR happened to phrase the requirement rather than
   with actual implementation risk — e.g. would two requirements describing
   the identical underlying gap sometimes get different escalation decisions
   just because one was phrased in a way that scores below the confidence
   threshold and the other wasn't?

OUTPUT FORMAT
For each issue: the concrete counter-example and a specific proposed fix to
either a trigger condition or the two-pass design itself. End with a verdict:
does this routing design save meaningful cost without measurably increasing
the pipeline's error rate on Partially Implemented requirements specifically
— and what's the minimum experiment (e.g. run both the cheap-first and
always-expensive paths on the same 30 requirements and diff the verdicts)
that would actually answer that, rather than assuming it?
```
