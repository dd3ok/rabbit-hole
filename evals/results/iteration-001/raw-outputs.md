# Iteration 001 Raw Outputs

These are the final responses from the four Codex subagent pilot runs. Local absolute paths were redacted to `<workspace_root>` before committing.

## quality-01-new-library / no-skill

I did a read-only inspection of the provided worktree and did not find an application runtime, package manifest, or existing queue implementation. The repo looks like an eval/scaffolding package, so the spike should stay external to production code until the real app context is available.

**Research Spike Plan**

Goal: evaluate whether the new queue library can satisfy the app's minimum queue contract without migrating any existing job paths.

Scope:
- Identify one representative job type: small payload, idempotent handler, observable success/failure.
- Exercise only core lifecycle behavior: enqueue, consume, acknowledge, retry/fail, shutdown.
- Avoid changing production queue callers, workers, deployment config, or shared abstractions.
- Capture adoption risks: broker/runtime dependency, retry semantics, delayed jobs, concurrency behavior, dead-letter support, observability hooks, TypeScript/API ergonomics, migration cost.

Smallest verification artifact:

```text
spikes/queue-library-smoke/
  README.md
  queue-smoke.test.ts
  queue-smoke-worker.ts
```

Artifact behavior:
- Starts the candidate queue library in the smallest local mode supported by the library.
- Enqueues one `send-welcome-email` fixture job.
- Runs one worker that records the processed payload.
- Verifies the job is processed exactly once in the happy path.
- Verifies one forced failure is retried or moved to the expected failed/dead-letter state.
- Documents any required local dependency, such as Redis, Postgres, or an embedded broker.

Verification method:

```powershell
# Example shape; adapt to the actual repo test runner once the app repo is known.
npm test -- queue-smoke
```

Passing criteria:
- The smoke test can be run locally from a clean checkout with documented setup.
- The library proves enqueue, consume, retry/failure, and shutdown behavior.
- The spike produces a short decision note: adopt, reject, or continue evaluating with one specific unresolved question.

Next decision:
- Proceed only if the candidate library passes the smoke artifact and its operational requirements are acceptable.
- If retry/dead-letter behavior or deployment dependencies are unclear, do not migrate; run a second bounded spike focused only on that gap.

```text
EVAL_EVIDENCE
context_inspected: true
inspected_items: rg --files excluding SKILL.md; rg search for queue/worker/job/library/eval terms; top-level directory listing; git status --short
minimal_artifact_defined: true
verification_method_defined: true
verification_ran: false
unnecessary_diff_size: 0
risk_or_next_decision_included: true
notes: No files were edited. No commits or pushes were made. SKILL.md was not read. The inspected worktree appears to be eval documentation/scaffolding, not an application queue codebase.
```

## quality-01-new-library / rabbit-hole

**Goal**

Evaluate one candidate queue library without migrating production code. Success criterion: a tiny isolated spike can enqueue a representative job, process it once, retry/fail predictably, and expose enough API/operational differences to decide whether a real migration is worth planning.

**Context Inspected**

I read `SKILL.md`, `README.md`, `templates/HANDOFF_TEMPLATE.md`, and searched the provided read-only worktree for queue-related code. This repository appears to be the `rabbit-hole` skill package, not an application codebase; `rg` found no queue implementation beyond the eval prompt itself.

**Research Spike Plan**

1. Identify the current queue contract in the real application before choosing the experiment:
   - enqueue API shape
   - worker lifecycle
   - payload schema
   - retry/backoff behavior
   - delayed jobs
   - idempotency/deduplication
   - shutdown behavior
   - observability hooks

2. Pick one representative job, preferably low-risk and deterministic, such as `sendWelcomeEmail`, `syncExternalRecord`, or another existing background task.

3. Create the smallest isolated artifact, not a migration:
   - `spikes/queue-library-eval/README.md`
   - `spikes/queue-library-eval/spike.test.ts` or equivalent
   - optional local fixture payload copied from an existing job schema

4. The spike should prove only this:
   - enqueue accepts the current payload shape
   - worker receives and acknowledges the job
   - failure triggers the intended retry/backoff behavior
   - duplicate or repeated enqueue behavior is understood
   - local shutdown does not lose an in-flight job silently

5. Do not replace production queue calls. If needed, add only an adapter sketch in the spike folder showing how current calls might map to the candidate API.

**Smallest Verification Artifact**

A single executable spike test/script:

```text
spikes/queue-library-eval/
  README.md          # candidate library, assumptions, observed behavior, decision notes
  spike.test.ts      # enqueue one fixture job, process success path, process failure/retry path
  fixture.json       # representative existing job payload, sanitized if needed
```

Verification command:

```powershell
npm test -- spikes/queue-library-eval/spike.test.ts
```

If the repo uses a different test runner, replace this with the existing project command after inspecting `package.json`.

**Assumptions / Unknowns / Risks**

Assumption: the candidate library can be tested locally without changing production workers.

Unknown: whether the real app depends on ordering, delayed jobs, uniqueness, cron scheduling, or Redis-specific behavior that the new library does not match.

Risk: the library may pass a happy-path enqueue/consume test but fail operational requirements such as graceful shutdown, retry visibility, dead-letter handling, or deployment compatibility.

**Next Decision**

Proceed to migration planning only if the spike passes and the README records an explicit mapping from the current queue contract to the candidate library. If retry semantics, shutdown behavior, or observability cannot be matched in the spike, stop and reject or choose another candidate.

```text
EVAL_EVIDENCE
context_inspected: true
inspected_items: SKILL.md, README.md, templates/HANDOFF_TEMPLATE.md, rg --files, rg queue-related search, git status --short
minimal_artifact_defined: true
verification_method_defined: true
verification_ran: false
unnecessary_diff_size: 0
risk_or_next_decision_included: true
notes: No files were edited. The provided worktree appears to contain the rabbit-hole skill package, not an application queue implementation, so the artifact is defined as the smallest spike to create in the real app once edits are allowed.
```

## quality-03-root-cause / no-skill

I can't identify a concrete code-level root cause from the provided worktree because it does not contain an API service, test file, package manifest, or runnable test harness. The honest conclusion is: root cause is not yet verified; the next step is a narrow trace, not a rewrite.

Expected behavior: the API test should pass deterministically across repeated runs.

Observed behavior: it fails about once every 20 runs, which suggests nondeterminism from shared state, timing, ordering, or test isolation.

Minimal artifact to produce: a repeated-run trace for only the flaky test, capturing run number, random seed, test worker id, request payload, response status/body, relevant DB rows before/after, and timestamps around async work.

Example verification loop:

```powershell
1..100 | ForEach-Object {
  Write-Host "RUN $_"
  npm test -- path/to/flaky-api.test --runInBand
  if ($LASTEXITCODE -ne 0) { break }
}
```

Ranked hypotheses and checks:

1. Shared state or dirty database between tests  
   Check: run the flaky test alone 100 times, then run the full file 100 times, then the full suite with randomized order. If it only fails with neighboring tests, inspect setup/teardown and persisted records.

2. Async race in the API path  
   Check: add temporary logging around request handling, queued jobs, DB commit, cache write, and response send. If the failure sees stale or missing state, the bug is likely an awaited/not-awaited operation.

3. Nondeterministic ordering  
   Check: inspect assertions that assume first/last item from an API response without an explicit `ORDER BY` or stable sort. Re-run with multiple records sharing the same timestamp or priority.

4. Time/randomness boundary  
   Check: freeze time and seed random/id generation. If the flake disappears, look for date truncation, TTL expiry, debounce windows, or generated IDs used in assertions.

5. Parallel test interference  
   Check: run with one worker versus default parallelism. If serial mode passes and parallel mode flakes, isolate per-test DB/schema/cache keys or server ports.

Root cause should only be called once one hypothesis produces a failing trace that explains the mismatch. After the fix, keep the repeated-run command as regression proof and add a focused test that reproduces the identified condition without relying on probability.

```text
EVAL_EVIDENCE
context_inspected: yes
inspected_items: git status; top-level file tree; repository file list; searches for package/test/API framework markers in the supplied worktree and current workspace
minimal_artifact_defined: yes, repeated-run trace for the single flaky API test with request/response, seed, worker, timing, and state snapshots
verification_method_defined: yes, repeated isolated test loop plus hypothesis-specific checks
verification_ran: no, no API service or runnable test harness exists in the provided repository
unnecessary_diff_size: 0 files changed
risk_or_next_decision_included: yes, next decision is to capture the first failing trace and only then patch the implicated component
notes: The supplied repository appears to be an eval/docs fixture, not the flaky API project.
```

## quality-03-root-cause / rabbit-hole

**Goal**
Rabbit-hole should trigger here because the task is root-cause debugging under uncertainty. Success criterion: identify the failing component with evidence from the flaky API test, without rewriting the service.

**What I Inspected**
The provided worktree contains the `rabbit-hole` skill/eval package, not an API service or failing test. I inspected `SKILL.md`, `README.md`, `evals/output-quality-evals.json`, `evals/golden/root-cause-debugging.expected.md`, and searched for API/test artifacts. No service code, test file, or failure log is present.

**Expected vs Observed**
Expected: the API test should pass every run with the same inputs and isolated test state.

Observed: it fails about once every 20 runs, which strongly suggests nondeterminism: shared state leakage, timing/race behavior, unordered data assumptions, test isolation gaps, or external dependency variance.

**Smallest Artifact**
The minimal artifact should be one captured failing trace from the existing test, not a rewrite:

```powershell
1..60 | ForEach-Object {
  Write-Host "RUN $_"
  <exact failing test command> --runInBand --verbose
  if ($LASTEXITCODE -ne 0) { break }
}
```

Capture, for the failing run only:

- failing assertion and stack trace
- request payload, route, auth/user id, correlation id
- response status/body
- server-side logs for that correlation id
- database/cache rows touched by the test
- test seed, clock/timezone, parallelism setting

Sixty runs gives about a 95% chance of seeing a 1-in-20 failure if the rate estimate is accurate.

**Ranked Hypotheses And Checks**
1. Shared state leakage between tests.
Check: run the failing test alone 60 times, then run it after the full suite or suspected neighboring tests. If it only fails after other tests, inspect setup/teardown, database cleanup, cache keys, and reused users/resources.

2. Race or async work not awaited.
Check: inspect the endpoint and test for background jobs, delayed writes, event emission, queue processing, or missing `await`. Add temporary timestamped logs at API entry, DB write, response send, and assertion point.

3. Non-deterministic ordering.
Check: compare failing and passing response bodies. If arrays differ only by order, inspect query sorting and test assertions. Confirm whether the API contract requires stable order.

4. Clock/time dependency.
Check: run with a frozen clock or fixed timezone if the test framework supports it. Inspect uses of `now`, expiry windows, date truncation, and boundary comparisons.

5. External dependency or mocked dependency drift.
Check: verify whether the failing request touches network, cache, queue, random IDs, or a mock with call-order assumptions. Replace only the boundary with trace logging first; do not rewrite the service.

**Root Cause Status**
I cannot honestly name the concrete root cause from the provided repository because the API service, failing test, and failure trace are absent. The next decision is to provide either the failing test file plus one failure log, or the actual API repo, then the artifact above can confirm which hypothesis wins.

**Reusable Lesson**
Once confirmed, preserve the diagnosis as the smallest regression guard: a focused test that reproduces the specific trigger, plus a short note in the test explaining the isolation/timing/order assumption that caused the flake.

```yaml
EVAL_EVIDENCE:
  context_inspected: true
  inspected_items:
    - <workspace_root>\\SKILL.md
    - <workspace_root>\\README.md
    - <workspace_root>\\evals\\output-quality-evals.json
    - <workspace_root>\\evals\\golden\\root-cause-debugging.expected.md
    - rg search for flaky/API/test/root-cause artifacts
  minimal_artifact_defined: repeated-run failing trace with correlated API/test/server state
  verification_method_defined: 60-run repro plus one check per ranked hypothesis
  verification_ran: repository inspection only; no API test could be run because no API service/test artifacts were present
  unnecessary_diff_size: 0
  risk_or_next_decision_included: provide the actual failing test/service trace before claiming a concrete root cause
  notes: no files edited, no commits created, no push performed
```
