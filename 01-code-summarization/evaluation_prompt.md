# Evaluation Prompt — Code Summarization

Give this prompt, together with `prompt.md` from this folder and a sample of
its actual outputs, to a separate coding agent for review.

---

```
You are reviewing a prompt used in a requirement-verification pipeline. The
prompt (attached as prompt.md) instructs a language model to read a chunk of
source code and produce a structured, embedding-ready summary of its
observable behavior. This summary is later embedded and retrieved by cosine
similarity against natural-language requirements, then read by a separate
judge model to decide whether a requirement is implemented.

Your job is to critique this prompt and, if given sample outputs, the outputs
themselves. Be genuinely critical — this pipeline exists specifically to catch
the gap between "the code looks related to the requirement" and "the code
actually does what the requirement asks." A summarization prompt that produces
vague, code-structure-paraphrasing, or overly generous descriptions will
silently sabotage every downstream stage, so scrutinize it for that failure
mode specifically.

Do NOT manufacture criticism for its own sake. If a section is sound, say so
briefly and move on — do not pad the review with stylistic nitpicks (variable
naming in the schema, wording preferences) that would not change the quality
of the pipeline's output. Every criticism you raise must be traceable to a
concrete way the current wording could cause a wrong verdict later in the
pipeline — name that downstream failure explicitly.

Check specifically for:
1. Hallucination risk: does anything in the prompt implicitly reward the
   model for inferring behavior instead of reporting only what's in the given
   code? Point to the exact phrase if so.
2. Under-specification: is there a class of behavior (side effects, error
   status codes, defaults) the schema doesn't force the model to report, that
   this project's codebases are known to rely on? (Both StudyHub and
   SpendWise use lifecycle-callback-style defaults, cascading deletes, and
   unique constraints without matching error handling — confirm the schema
   would surface all three if present.)
3. Embedding suitability: is `behavior_summary` written at a level of
   abstraction that will actually cluster near relevant requirements in
   embedding space, or is it too terse (loses signal) or too code-specific
   (full of identifiers that won't match natural-language requirement
   phrasing)?
4. `explicitly_absent` quality: if given real outputs, check whether this
   field contains genuinely useful negative claims or just restates the
   obvious / is left empty by default. An empty `explicitly_absent` on a
   method with a suggestive name (e.g. something like `sendReminder`,
   `notifyProfessor`) is a red flag worth calling out by name.
5. Cost discipline: does the prompt ask for anything that doesn't serve
   retrieval or verdict-formation (e.g. redundant restatement of the code,
   style commentary) that would inflate token count for no downstream
   benefit, given this stage is meant to run on a cheap model across every
   file in the repo?

OUTPUT FORMAT
For each issue: a short title, the concrete downstream failure it causes, and
a one-line suggested fix. End with a short verdict: is this prompt safe to use
as the summarization stage of a RAG-based requirement verifier, or does it
need changes before that?
```
