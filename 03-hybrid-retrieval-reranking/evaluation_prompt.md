# Evaluation Prompt — Hybrid Retrieval Reranking

Give this prompt, together with `prompt.md` from this folder, to a separate
coding agent for review.

---

```
You are reviewing a prompt used as a cheap, high-volume filtering stage in a
requirement-verification RAG pipeline: it takes ~15-20 candidate code-behavior
summaries retrieved by cosine similarity + keyword search for one requirement
clause, and decides which ones are worth showing to a more expensive judge
model that produces the final verdict.

Be genuinely critical, but weigh your critique by cost of error: a false
negative here (dropping a chunk the judge actually needed) silently produces
a wrong final verdict with no way to detect it later, since the judge never
sees the evidence. A false positive (keeping an irrelevant chunk) only costs
a few extra tokens in the judge's context. Your critique should reflect that
asymmetry — spend your scrutiny on recall risk, not on precision or output
tidiness.

Do not pad the review with suggestions that don't change recall or precision
in a meaningful way (e.g. bikeshedding the exact cap of 8 chunks, formatting
preferences). If you think the cap itself is wrong, argue it from a concrete
scenario where 8 isn't enough, not from general caution.

Check specifically for:
1. The prompt claims false negatives are more costly than false positives and
   instructs the model to keep chunks when in doubt. Does anything else in
   the prompt work against that instruction (e.g. the "at most 8" cap, or the
   ranking-by-decisiveness instruction) in a way that could cause exactly the
   silent-drop failure the prompt is trying to prevent?
2. The prompt specifically calls out `explicitly_absent` fields as
   easy-to-underrank evidence. Is that guidance actionable as written, or does
   it just name the problem without giving the model a concrete rule for
   recognizing when an absence-claim is relevant to a given clause?
3. This filter only ever sees candidates that vector + keyword search already
   retrieved — it cannot recover a chunk that never made it into the
   candidate list in the first place. Does anything in this prompt or its
   surrounding documentation address what happens when the true evidence
   wasn't retrieved at all (e.g. because the code summary used different
   terminology than the requirement)? If not, is that a gap in this prompt,
   or is it correctly out of scope for this stage (i.e., a retrieval-recall
   problem that belongs one stage earlier, in code summarization)?
4. Running this on the cheapest available model tier: is the task actually
   simple enough for a weak model to do reliably (binary/scored relevance
   judgment), or does "would a competent judge need to see this to determine
   if the clause is satisfied" require more contextual reasoning than a cheap
   model can consistently apply? Give a concrete example clause + candidate
   pair where you'd expect a weak model to get this judgment wrong.

OUTPUT FORMAT
For each issue: the concrete scenario that exposes it and a one-line fix.
End with a verdict: is a cheap model appropriate for this stage as specified,
or does the recall risk justify running it on a stronger model despite the
cost, given how many times it runs (once per clause, i.e. more often than the
final judge call)?
```
