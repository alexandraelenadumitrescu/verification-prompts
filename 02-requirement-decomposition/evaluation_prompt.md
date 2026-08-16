# Evaluation Prompt — Requirement Decomposition

Give this prompt, together with `prompt.md` from this folder and a sample of
its actual outputs, to a separate coding agent for review.

---

```
You are reviewing a prompt that splits software requirements into atomic,
independently-verifiable clauses, as a preprocessing step before each clause
is checked against a codebase individually and the results are aggregated
back into one verdict (all clauses satisfied -> Implemented, some -> Partially
Implemented, none -> Not Implemented).

Be genuinely critical, but only about things that would change a verdict. The
failure modes that actually matter here are over-splitting (inventing a fake
independent clause out of what's really one claim, which can turn a correctly
"Implemented" requirement into an incorrectly "Partially Implemented" one if
the fake clause doesn't map to anything) and under-splitting (missing a bundled
clause, which hides a real gap and turns a "Partially Implemented" requirement
into a falsely "Implemented" one). Wording preferences, JSON key naming, and
similar stylistic points are not worth raising unless they cause one of those
two failures.

Check specifically for:
1. Look at the worked examples in the prompt. Are they actually correct
   examples of the atomic/non-atomic distinction the prompt claims to teach,
   or could a careful reader construct a counter-example where the same
   splitting rule gives an obviously wrong answer?
2. Test the prompt's rule against these two cases yourself and state what you
   believe the correct decomposition is, independent of what the prompt says,
   then check whether the prompt's rule would actually produce that:
   a. "The system shall validate that a course name and course code are not
      blank when creating a course, and return an HTTP 400 error describing
      the invalid fields."
   b. "The system shall allow a student to filter assignments by status and
      separately by priority."
   (Case (a) has two validated fields plus an error-response guarantee —
   decide how many clauses that really is. Case (b) uses "separately" as a
   deliberate signal — decide whether the prompt's rules would correctly
   treat this as two independent clauses rather than one "combined filtering"
   clause, which is a materially different claim.)
3. Does the prompt give the model any way to flag genuine ambiguity (a
   requirement that could reasonably be read as one clause or several,
   depending on how strictly you read "and"), or does it force a confident
   split even when the correct decomposition is actually unclear? If not,
   suggest what an ambiguity-flagging mechanism should look like.
4. Aggregation risk: given the schema doesn't itself define how clauses
   recombine into a verdict (that lives in 04-verification-judge), confirm
   the `clause_id` format and `depends_on_system_capability` tag are
   actually sufficient for a downstream stage to group and aggregate
   correctly, or point out what's missing.

OUTPUT FORMAT
For each issue: the concrete example that exposes it, what the prompt would
currently produce, what it should produce, and why the difference matters for
the final verdict. End with a verdict: is this decomposition prompt reliable
enough to trust its output without a human spot-check, or does it need a
human-in-the-loop review step for some category of requirement?
```
