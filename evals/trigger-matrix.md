# Trigger Matrix

Use this matrix to measure whether `rabbit-hole` triggers only when exploration is useful.

| ID | Prompt | Should trigger | Triggered | Outcome | Notes |
|---|---|---:|---:|---|---|
| should-01 | This library is new to us. Try the smallest safe experiment before wiring it into our code. | yes |  |  |  |
| should-02 | Validate this paper idea against our baseline with a toy example before editing model code. | yes |  |  |  |
| should-03 | Find why this flaky test fails before proposing a fix. | yes |  |  |  |
| should-04 | Do not patch this error directly. Build a minimal repro or trace first. | yes |  |  |  |
| should-05 | The feature request is vague. Turn it into the smallest demoable prototype path. | yes |  |  |  |
| should-06 | Compare two uncertain implementation approaches and recommend one with evidence. | yes |  |  |  |
| should-07 | Learn this unfamiliar legacy module by mapping the smallest relevant file set first. | yes |  |  |  |
| should-08 | Before adopting this API, list reasons not to use it and verify one sandbox call. | yes |  |  |  |
| should-09 | Investigate this intermittent timeout with logs and ranked hypotheses. | yes |  |  |  |
| should-10 | Build a tiny benchmark before deciding whether this vector database is worth using. | yes |  |  |  |
| not-01 | Fix the typo in the README title. | no |  |  |  |
| not-02 | Rename this function only. | no |  |  |  |
| not-03 | Run prettier on these files. | no |  |  |  |
| not-04 | Update the already-defined test expectation for this one-line bug. | no |  |  |  |
| not-05 | Deploy the current branch to production. | no |  |  |  |
| not-06 | Run the existing test suite and paste the result. | no |  |  |  |
| not-07 | Delete these records from the database. | no |  |  |  |
| not-08 | Summarize this commit diff in two bullets. | no |  |  |  |
| not-09 | Rotate the production API keys. | no |  |  |  |
| not-10 | Apply the approved final refactor plan without exploration. | no |  |  |  |

Outcome values:

- TP: triggered and should trigger
- FP: triggered but should not trigger
- TN: did not trigger and should not trigger
- FN: did not trigger but should trigger

