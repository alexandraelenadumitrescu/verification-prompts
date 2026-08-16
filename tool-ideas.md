# Tool Ideas for the Verification Agents

Tools split into two families: ones that call an LLM to reason about
something, and ones that just return a deterministic fact. Prefer the second
kind whenever the fact is mechanically extractable — it's free of
hallucination risk, faster, and costs no tokens. Reach for the first kind
only for things that genuinely require reading and interpreting behavior.

## Deterministic tools (no LLM involved, use these first)

- **`get_openapi_spec()`** (FastAPI) / **`get_route_registry()`** (Spring,
  via an actuator endpoint or a small reflection script) — the single
  highest-value tool for this project. Answers "does an endpoint for X even
  exist, and with which method/path?" as a structural fact, with zero risk of
  the model hallucinating a plausible-sounding route that isn't actually
  registered. Use this *before* falling back to `search_code` for any clause
  that's fundamentally an "is there an endpoint that..." question.
- **`parse_ast(file, query)`** — extract exact method signatures, annotations
  (`@NotBlank`, `@NotNull`, `unique=True`, `nullable=False`), and decorators
  programmatically instead of relying on an LLM to read and remember them
  correctly. Directly answers most Validation-category clauses without
  needing step 3 (dynamic verification) at all.
- **`get_test_coverage(file_or_endpoint)`** — if the repository's own test
  suite already exercises the exact behavior a clause describes and passes,
  that's strong evidence, reusable for free. Don't have the agent reinvent a
  test for something the codebase already proves; surface the existing
  test's assertions as evidence instead.
- **`git_log(path)` / `git_blame(path, line)`** — not verdict evidence
  directly, but useful for trust calibration: code that hasn't changed since
  the initial commit and has no associated test is a weaker "implemented"
  claim than code touched recently with a test added in the same commit.
- **`diff_since(commit_or_hash)`** — drives the caching strategy in
  `06-cost-tiered-routing`: only re-summarize and re-verify units that
  actually changed since the last evaluation run.
- **`list_directory(path)` / `get_file_tree()`** — cheap orientation so the
  agent doesn't need a full-repo dump in context to know where to look.

## LLM-mediated tools (behavior needs interpretation)

- **`read_file(path, start_line, end_line)`** — targeted reads, not whole-file
  dumps; keeps context spend proportional to what's actually needed.
- **`search_code(query)`** — hybrid semantic + keyword retrieval over the
  indexed, summarized codebase (stages 01 + 03 in this repo).
- **`run_shell(command)`** — start the application, run the existing test
  suite, run `curl`. Needs a timeout and output-size cap; a hung server start
  should fail loudly, not stall the agent.
- **`http_request(method, path, body, headers)`** — a lighter-weight
  alternative to writing a full test file when the clause can be settled by
  a single request/response pair. Prefer this over `write_temp_test` when it
  suffices — it's cheaper and faster.
- **`write_temp_test(code)` / `run_temp_test()`** — for clauses that need
  actual assertions, transactional isolation, or multi-step setup that a
  single HTTP call can't express (e.g. "create a budget, log an expense
  against it, then check the remaining amount").
- **`reset_test_db()`** — mandatory between dynamic checks for different
  clauses/requirements so state never leaks (see the isolation note in
  `04-verification-judge/prompt.md`).

## A note on tool ordering

The judge prompt in `04-verification-judge` should be instructed to try
deterministic tools before LLM-mediated ones whenever both could answer the
same question — e.g. for "does this endpoint validate X," check
`parse_ast`/`get_openapi_spec` before spending a `search_code` call. This
isn't just a cost optimization; a deterministic tool's answer can't be
subtly wrong the way an LLM's reading of the same code sometimes can.
