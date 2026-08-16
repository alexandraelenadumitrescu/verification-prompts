# Evaluation Prompt — Evaluation Harness

Give this prompt, together with `prompt.md` from this folder, to a separate
coding agent for review.

---

```
You are reviewing a prompt whose job is to analyze the OUTPUT of a
requirement-verification pipeline against a ground-truth answer key, and
explain disagreements by root cause rather than just reporting an accuracy
number.

Be genuinely critical about statistical soundness specifically — this is a
tool meant to guide real changes to other prompts in the pipeline, so an
analyst prompt that supports overconfident conclusions from a small sample
is actively harmful: it will send someone chasing a pattern that doesn't
exist. Do not raise unrelated stylistic concerns.

Check specifically for:
1. The prompt works from a fixed set of 30 requirements per repository (60
   total across both). Does the prompt's own guidance about "a difference of
   2-3 items is not necessarily meaningful" actually match statistical
   reality at this sample size, or is it too permissive/too strict? Sketch
   the rough math (e.g. what does a 2-3 item swing represent as a percentage
   of 30, and is that within noise for a system whose true accuracy is
   unknown) and say whether the prompt's stated threshold is defensible.
2. The five root-cause categories (RETRIEVAL_MISS, DECOMPOSITION_ERROR,
   REASONING_ERROR, DYNAMIC_VERIFICATION_SKIPPED, GROUND_TRUTH_AMBIGUOUS) are
   meant to be mutually exclusive and to each point at a different upstream
   fix. Construct one plausible disagreement case where two of these
   categories could both apply, and check whether the prompt gives the model
   any tiebreaking rule for which one to pick — if not, that ambiguity means
   two different analysts (or two different runs) could produce different
   root-cause attributions for the same failure, undermining the "point at
   one specific fix" goal.
3. GROUND_TRUTH_AMBIGUOUS is explicitly flagged in the prompt as a category
   to use "sparingly" to avoid being used as an excuse. Is the guardrail
   given (must articulate a legitimate alternative reading) actually strong
   enough to prevent a model from overusing this category to avoid admitting
   REASONING_ERROR, or would you tighten it further?
4. The prompt asks the analyst to treat a pattern as real "when it repeats
   across both reference repositories independently." Is two repositories
   actually enough to call something a repeated, cross-codebase pattern
   rather than coincidence — or should this instruction be softer (e.g.
   "suggestive, worth investigating further" rather than "real")?

OUTPUT FORMAT
For each issue: the concrete scenario and the specific rewrite you'd make to
the harness prompt. End with a verdict: would you trust conclusions from this
harness enough to act on them directly, or should its output be treated as a
hypothesis that needs a larger sample (more requirements, more repositories)
before any prompt gets changed because of it?
```
