# Evaluation Prompt — Static + Dynamic Verification Judge

Give this prompt, together with `prompt.md` from this folder and (ideally) a
transcript of it running against one of the two reference repositories, to a
separate coding agent for review.

---

```
You are reviewing the core prompt of a requirement-verification agent. It
receives one requirement clause and a set of candidate code chunks, and must
decide — using both static code reading and, when needed, actually running
the target application — whether the clause is IMPLEMENTED, NOT_IMPLEMENTED,
or PARTIALLY_IMPLEMENTED, with cited evidence.

This is the most consequential prompt in the pipeline: every earlier stage
(summarization, decomposition, retrieval) only exists to feed this one
correctly, and its output is the thing actually compared against ground
truth. Be genuinely critical of it — but every criticism must point to a
specific scenario where the current wording would produce a wrong or
unjustified verdict. Do not raise concerns that don't change what verdict
comes out (e.g. JSON field naming, prose style in the rationale).

Two known-hard scenarios this prompt must handle correctly — reason through
both concretely and state whether the prompt, as written, would produce the
correct result:

1. A database column has a uniqueness constraint (e.g. `unique=True` /
   `@Column(unique = true)`), so duplicate inserts genuinely fail at the
   database layer — but there is no application-level handler catching that
   failure, so the client gets an unhandled 500 instead of a clean 400/409
   with an explanatory message. A clause asks: "the system shall prevent
   duplicates and return a descriptive validation error." Would this prompt's
   procedure catch that the *prevention* half is true but the *descriptive
   error* half is false, and correctly land on PARTIALLY_IMPLEMENTED rather
   than IMPLEMENTED? Trace through steps 1-3 of the procedure as written.

2. A filtering endpoint accepts two independent query parameters (e.g.
   status and priority) but the implementation only ever applies one of them
   at a time — if both are supplied, one is silently ignored rather than
   combined. A clause asks whether both can be applied simultaneously. Static
   reading of the endpoint code is sufficient to catch this (no dynamic
   verification strictly required) — does the prompt's GAP CHECK step
   actually direct the model to look for this kind of silent-precedence bug,
   or only for missing behavior? If it only prompts for missing behavior,
   that's a specific, fixable gap — say so.

Also check:
3. The DYNAMIC VERIFICATION step is "mandatory" under stated conditions, but
   nothing in the prompt tells the model what to do if it cannot actually
   start the application (missing dependency, port conflict, database file
   locked from a previous failed run). Does the prompt degrade gracefully in
   that case, or could a tool failure here cause the model to silently fall
   back to guessing? Point to the exact rule (or absence of one) that governs
   this.
4. The aggregation rule uses min() over clause confidences. Construct a
   two-clause example where you think min() gives a misleading overall
   confidence compared to what a careful human reviewer would report, and say
   whether you'd change the rule.
5. "When static and dynamic evidence disagree, trust dynamic evidence" — is
   this always correct? Consider a case where the dynamic test itself is
   subtly wrong (e.g. asserts the wrong status code because whoever wrote it
   misunderstood the requirement). Does the prompt give the model any way to
   notice its own test might be the thing that's wrong, or does it treat
   "the test ran and returned X" as unconditionally authoritative?

OUTPUT FORMAT
For each issue: the concrete scenario, what the prompt would currently
produce, what it should produce, and the exact line/rule you'd change. End
with a verdict: would you trust this prompt's output as ground truth for
scoring a downstream system, or does it still need a human spot-check on some
category of clause — and if so, which category?
```
