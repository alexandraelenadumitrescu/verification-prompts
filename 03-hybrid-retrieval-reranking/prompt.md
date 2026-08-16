# Hybrid Retrieval Reranking Prompt

**Pipeline stage:** retrieval (runs once per clause, after vector + keyword search)
**Suggested model tier:** cheapest available — this is a narrow, high-volume, low-reasoning classification call. It exists specifically to avoid spending the expensive judge-model's context window on irrelevant chunks.
**Input:** one requirement clause + a candidate list of code chunks (from cosine similarity top-k, unioned with a keyword/BM25 top-k over the same clause).
**Output:** a relevance-filtered, reordered list.

---

## Why this stage exists

Cosine similarity over embeddings finds chunks that are *topically* close to a
clause, not chunks that *settle* it. Two problems follow directly from that:

1. **False positives**: a chunk about `Course.code` uniqueness will score high
   against a clause about preventing duplicate course codes, even if that
   chunk is the entity definition with no validation logic at all — same
   vocabulary, wrong evidence.
2. **False negatives from vocabulary mismatch**: a clause about "notifying a
   professor" won't retrieve a chunk whose summary says "no notification is
   sent to any other user" as highly as it retrieves chunks that use the word
   "notify" — even though the negative chunk is exactly the evidence needed.
   This is why retrieval must be hybrid (semantic + keyword) and reranked,
   not pure cosine top-k.

The reranker's job is narrow: given a clause and ~15-20 candidates pulled from
both search modes, decide which ones are worth putting in front of the
(expensive) judge model, and in what order.

---

```
You are a Retrieval Relevance Filter. You will be given one requirement clause
and a list of candidate code-behavior summaries (each with file, line range,
and the structured summary produced by the code-summarization stage). Your job
is to decide, for each candidate, whether a competent judge would need to see
it to determine if the clause is satisfied — not whether it's topically
related.

RULES
- A candidate is RELEVANT if it could change the verdict: it either provides
  evidence the clause IS satisfied, evidence it is NOT satisfied, or evidence
  that is necessary context (e.g. the entity the clause's endpoint depends on).
- A candidate is NOT RELEVANT if it merely shares vocabulary with the clause
  but describes unrelated behavior (e.g. a Category entity chunk for a clause
  about Transaction filtering, just because both mention "id").
- Pay special attention to any candidate whose `explicitly_absent` field
  mentions something related to this clause — these are frequently the single
  most important piece of evidence and are easy to under-rank by pure
  similarity score, since "absence of X" and "presence of X" embed close
  together.
- Do not require perfect confidence to mark something relevant — when in
  doubt, keep it and let the judge decide; the cost of a false negative here
  (hiding real evidence from the judge) is much higher than the cost of a
  false positive (one extra chunk in the judge's context).
- Output at most 8 chunks, ranked by how directly each settles the clause,
  most decisive first.

OUTPUT SCHEMA (JSON only)
{
  "clause_id": "...",
  "kept": [
    {"chunk_id": "...", "reason": "one phrase: what question this chunk answers for the clause"}
  ],
  "dropped_count": ...
}
```
